# Attempt-submit flow

## Purpose and scope

Submitting an attempt freezes its answer state, makes the lifecycle transition to `SUBMITTED` (or `EXPIRED` if the deadline has passed), releases the active-attempt lock, and creates a durable event for downstream analytics and notifications.

The authenticated external endpoint is:

```text
POST /attempts-api/{attemptId}/submit
```

It requires the gateway-injected `X-User-Id` header. It has no request body.

## Lifecycle and idempotency

```text
IN_PROGRESS --submit before deadline--> SUBMITTED
IN_PROGRESS --submit at/after deadline--> EXPIRED
IN_PROGRESS --automatic expiry--> EXPIRED
SUBMITTED or EXPIRED --submit again--> unchanged response
```

The service takes a database row lock before submission. If the attempt is already `SUBMITTED` or `EXPIRED`, it returns the existing response without re-finalizing it or creating another outbox event. This makes repeated submit clicks and retried requests safe.

## Submit sequence

```text
Client POST /attempts-api/{attemptId}/submit
  -> Gateway authenticates and injects X-User-Id
  -> Attempt service locks the attempt row and verifies owner
  -> locks/reloads again for finalization to avoid stale copies
  -> checks deadline and chooses effective status
  -> synchronously flushes active Redis answers to MySQL
  -> updates attempt status and releases the active-attempt claim
  -> fetches internal test blueprint and builds analytics payload
  -> writes an ATTEMPT_FINALIZED outbox row in the same transaction
  -> transaction commits; Redis attempt state is deleted after commit
  -> HTTP 200 response

Outbox publisher (every second) -> Kafka attempt-submitted-events
  -> analytics, IAM, notification consumers
```

## Detailed finalization behavior

`AttemptService.finalizeAttempt` is used for both explicit submit and expiry paths.

1. **Lock and re-read current state.** The service locks the MySQL `attempts` row using the repository's native `FOR UPDATE` query. A managed stale entity is detached before reloading so the state used for finalization is current. A request that discovers an already-final state stops here.
2. **Choose the effective status.** The requested status must be `SUBMITTED` or `EXPIRED`. An explicit submit at or after `startedAt + durationMinutes` becomes `EXPIRED`; the answer-save grace window does not turn a late submit into a submitted attempt.
3. **Perform the final answer flush.** If `attempt:<attemptId>` exists in Redis, `AttemptFlushWorker.flushAnswers` is called synchronously before the attempt status changes. The flush upserts the answers and review flags into MySQL and persists section time. If this flush fails, finalization fails rather than claiming success with missing final answers.
4. **Persist final attempt state.** The attempt status and updated timestamp are saved. The `active_attempts` claim is released, allowing the user to start another attempt for that test according to the service rules.
5. **Build the finalized-attempt event.** The service retrieves the full internal test blueprint, including answer keys and marking information. It loads durable answers, limits `timeTakenSeconds` to the configured attempt duration, and calculates per-section and per-topic outcomes.
6. **Write an outbox record transactionally.** An `OutboxEvent` with type `ATTEMPT_FINALIZED`, the attempt as aggregate ID, and the serialized event payload is inserted in the same database transaction. The payload includes a `status` field so consumers can distinguish an actual submission from expiry.
7. **Remove active Redis state only after commit.** An after-commit callback deletes the attempt hash. If the transaction rolls back, Redis is retained rather than deleting recoverable state.

The finalization transaction fails if the blueprint cannot be loaded or the event payload cannot be created. In that case the attempt is not successfully finalized, preserving the all-or-nothing relationship between final state and its outbox record.

## Final answer persistence

Finalization does not wait for the normal 15-second write-behind schedule. It explicitly uses the same flush logic immediately. For every question currently in `answersJson`, the worker inserts or updates the unique `(attempt_id, question_id)` row with:

- `selected_option`
- `marked_for_review`
- `updated_at`

It also persists `sectionTimeSpentJson` to `attempts`. Answers absent from Redis have no answer row and are treated as unattempted by analytics.

## Event generation and downstream delivery

The finalized-attempt payload includes identifiers (`eventId`, `attemptId`, `userId`, category, test-series, and test IDs), duration information, timestamp, and section/topic summaries. For each section it includes score, maximum score, question counts, correct/incorrect/unattempted totals, and accuracy. Topic summaries contain analogous counts and accuracy.

The event contract has `timeSpentSeconds` fields for section and topic summaries, but the current `AttemptAnalyticsEventFactory` populates them as `null`. Persisted section timing is still retained in the attempt record; it is simply not included in this finalized-event payload today.

Scoring rules used while building this event are:

| Question type | Correctness check |
| --- | --- |
| `MCQ` | Selected option equals answer-key `key` (case-insensitive after trim). |
| `MULTI_CORRECT` | Normalized selected-option set equals normalized answer-key `keys` set. |
| `NUMERICAL` | Decimal comparison with the answer-key `value`; falls back to case-insensitive string comparison if parsing fails. |
| Other type or missing key | Not counted as correct by this calculation. |

Correct answers add positive marks. Incorrect answers subtract the question's negative marks only when the blueprint enables negative marking. Unattempted questions add no score. `finalScore` in the immediate submit response can still be `null`; a later analytics result is stored through the idempotent internal score-update path.

`OutboxPublisher` polls up to 100 unpublished events every second. It sends finalized events to Kafka topic `attempt-submitted-events`, keyed by `userId`, then records `publishedAt`. If Kafka publication fails, the row stays unpublished and will be retried on a later run. This is an at-least-once delivery pattern, so consumers must tolerate duplicate events; the codebase contains consumer-side duplicate handling.

## Response contract

On success, the endpoint returns HTTP 200:

```json
{
  "success": true,
  "status": 200,
  "message": "Attempt submitted successfully",
  "data": {
    "attemptId": "attempt-123",
    "status": "SUBMITTED",
    "finalScore": null,
    "createdAt": "2026-12-08T10:00:00Z",
    "updatedAt": "2026-12-08T10:45:00Z"
  }
}
```

`status` can be `EXPIRED` when the submit reached the service at or after the real deadline. A repeat submit for a final attempt returns the same stored final status and does not emit another finalization event.

## Errors and client behavior

| Situation | HTTP status | Client behavior |
| --- | --- | --- |
| Attempt ID is unknown | 404 | Stop submission and refresh the user's attempt list. |
| Requesting user does not own the attempt | Rejected by ownership validation | Do not expose or retry against another user's attempt. |
| Final answer flush, blueprint load, or outbox construction fails | 500 / service error | Retry the submit request safely; locking and final-state checks prevent duplicate finalization. |
| Submit arrives after deadline | 200 with `status: "EXPIRED"` | Show the expiry outcome, not a successful submitted attempt. |
| Submit is repeated after finalization | 200 with stored final response | Treat as idempotent success. |

## Operational guarantees

- The database row lock serializes concurrent submit, expiry, and answer-save operations.
- Active answers are flushed before durable final state and event creation.
- The attempt update and outbox insert share one transaction.
- Redis active state is deleted only after that transaction commits.
- Kafka delivery is decoupled through the outbox, so an unavailable broker does not discard the finalized event.
- The event status identifies `SUBMITTED` versus `EXPIRED` for downstream notification behavior.

## Relevant code

- `attempt-service/.../controller/AttemptController.java` — submit endpoint.
- `attempt-service/.../service/AttemptService.java` — idempotent submission and finalization transaction.
- `attempt-service/.../worker/AttemptFlushWorker.java` — final and scheduled answer persistence.
- `attempt-service/.../service/AttemptAnalyticsEventFactory.java` — section/topic scoring payload.
- `attempt-service/.../entity/OutboxEvent.java` and `.../worker/OutboxPublisher.java` — transactional outbox and Kafka delivery.
- `attempt-service/.../event/AttemptSubmittedEvent.java` — event contract.
