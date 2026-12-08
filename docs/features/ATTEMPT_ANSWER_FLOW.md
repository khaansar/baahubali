# Attempt-answer flow

## Purpose and scope

This flow saves a student's current answer, marked-for-review state, navigation position, and section timing while an attempt remains active. It prioritizes low-latency Redis writes and copies the state to MySQL asynchronously. The endpoint is:

```text
PATCH /attempts-api/{attemptId}
```

The API gateway authenticates the request and supplies the trusted `X-User-Id` header. `AttemptController` passes that identity to `AttemptService`; the request body cannot choose a different user.

## Request contract

```json
{
  "questionId": "question-123",
  "selectedOption": "B",
  "markedForReview": true,
  "currentQuestionIndex": 4,
  "currentSectionId": "section-1",
  "version": 7
}
```

| Field | Required | Meaning |
| --- | --- | --- |
| `questionId` | Yes, non-blank | Question whose selection or review flag is being saved. |
| `selectedOption` | No | Value stored against the question. It may be `null`; the implementation writes the provided value into the answer map. |
| `markedForReview` | No | `true` adds the question to the marked set, `false` removes it, and `null` preserves the existing flag. |
| `currentQuestionIndex` | Yes | Client navigation position saved with the attempt state. |
| `currentSectionId` | No | Current section. A change updates accumulated section time. |
| `version` | Yes | Optimistic-concurrency version returned by the preceding GET or successful PATCH. |

Before editing, the client should obtain state with `GET /attempts-api/{attemptId}`. The response includes the current state plus `meta.attemptVersion`. Every successful PATCH returns the next version in the same metadata location.

## State locations

The attempt has two layers of state.

| Layer | Store | Contents | Role |
| --- | --- | --- | --- |
| Durable attempt | MySQL `attempts` | Owner, test, start time, duration, lifecycle status, question order, persisted section timing | Authoritative lifecycle and recovery record. |
| Active working state | Redis `attempt:<attemptId>` hash | Answers JSON, review-mark JSON, navigation index, section state/timing, optimistic version, dirty flag, TTL | Fast autosave state during an in-progress attempt. |
| Durable answers | MySQL `attempt_answers` | One row per `(attempt_id, question_id)`, selected option, review flag, updated time | Write-behind snapshot used for recovery, finalization, review, and analytics. |

The `attempt_answers` unique constraint makes each question one logical answer per attempt. Redis is initialized when an attempt is created. If an active Redis hash is unavailable when state is read, the service rehydrates it from MySQL answers and attempt metadata.

## Save sequence

```text
Client PATCH (version N)
  -> Gateway authenticates and injects X-User-Id
  -> Attempt service locks the MySQL attempt row
  -> verifies ownership, IN_PROGRESS status, and time limits
  -> reads Redis state and verifies version N
  -> atomically updates the Redis hash to version N + 1 and sets dirtyFlag=true
  -> updates the MySQL attempt updatedAt timestamp
  -> returns success + attemptVersion N + 1
```

More specifically, `AttemptService.patchAttempt`:

1. Locks the attempt row with `SELECT ... FOR UPDATE`. This serializes answer saves with finalization, preventing a new answer from appearing in Redis after finalization has flushed and removed the hash.
2. Verifies the attempt belongs to the authenticated user and is still `IN_PROGRESS`; otherwise it returns `410 Gone`.
3. Requires the active Redis hash and checks the attempt deadline plus configured save grace period.
4. Compares the submitted version with the Redis version. A mismatch is a conflict rather than a last-write-wins overwrite.
5. Tracks time spent in the outgoing section when `currentSectionId` changes. If the section did not change, it checks that section's time limit.
6. Merges the answer into `answersJson`, applies the review-flag change if supplied, and increments the version.
7. Executes a Lua compare-and-set against Redis. The script rechecks both the expected version and deadline immediately before writing, then updates the full active state and marks it dirty.
8. Touches the MySQL attempt's `updatedAt` and responds with the new version.

The actual Redis write is atomic, so two requests that each believe their version is current cannot both win.

## Time limits and grace period

The true attempt deadline is:

```text
startedAt + durationMinutes
```

An answer save is accepted strictly before the attempt deadline plus `app.attempt.save-grace-seconds` (`ATTEMPT_SAVE_GRACE_SECONDS`, default 10 seconds; valid range 0–120). This narrow tolerance protects a last-moment answer from client autosave or network delay. It does **not** extend the attempt itself: submitting at or after the actual deadline finalizes it as `EXPIRED`.

For the active section, a save is rejected when tracked time exceeds that section's configured limit plus the same grace period. Switching sections has separate endpoint behavior, but a PATCH that changes `currentSectionId` persists the accumulated timing for the previous section.

## Write-behind persistence

`AttemptFlushWorker` runs every 15 seconds. For each dirty Redis hash it:

1. Deserializes the answer map and review-mark set.
2. Loads existing MySQL answer rows for that attempt.
3. Inserts or updates one row per answer, setting its selected option, review flag, and `updatedAt`.
4. Copies `sectionTimeSpentJson` to the durable `attempts` record.
5. Clears `dirtyFlag` only if the Redis version is unchanged from the version it read.

The final check is important: if the student saves again while the worker is flushing, the version changes and the worker leaves the hash dirty for the next pass. It therefore cannot clear the dirty marker for newer data it did not write.

## Responses and error behavior

A successful PATCH returns HTTP 200:

```json
{
  "success": true,
  "status": 200,
  "message": "Attempt updated successfully",
  "data": {
    "success": true,
    "createdAt": "2026-12-08T10:00:00Z",
    "updatedAt": "2026-12-08T10:03:00Z"
  },
  "meta": {
    "attemptVersion": 8
  }
}
```

Dates above are illustrative. Standard envelope metadata also includes timestamp and API version.

| Situation | HTTP status | Meaning / client recovery |
| --- | --- | --- |
| Invalid or missing required body field | 400 | Correct the request. |
| Attempt does not exist | 404 | The attempt ID is unknown. |
| Attempt is submitted or expired | 410 | Stop saving; retrieve final state/review as appropriate. |
| Attempt or section save deadline passed | 410 | Stop saving; the attempt may need finalization. |
| Supplied version is stale | 409 | GET the latest state, merge/reapply user intent if valid, then retry using the returned version. |

## Client requirements

- Serialize local autosaves per attempt, or handle `409 Conflict` by reloading state before retrying.
- Treat HTTP 200 as confirmation that the data is in active Redis state; MySQL persistence happens asynchronously unless finalization forces it.
- Send the latest known `attemptVersion`, not a guessed increment.
- Keep the `X-User-Id` header server-controlled; it is a trusted gateway-to-service header, not a browser identity field.
- Do not rely on grace-period acceptance to submit late; it is only designed to protect answer autosaves near the deadline.

## Current validation boundary and interview discussion point

The PATCH path validates required request fields, ownership, lifecycle state, timing, and the optimistic-lock version. It does not, in this method, validate that `questionId` belongs to the attempt's test blueprint or that `selectedOption` is a permitted answer format for that question type. An interviewer may reasonably identify this as an integrity gap.

A production hardening approach would load or cache the immutable attempt blueprint, validate question membership and answer shape before the Redis update, and reject invalid input with `400 Bad Request`. The validation must remain efficient enough not to undermine the low-latency autosave design.

## Relevant code

- `attempt-service/.../controller/AttemptController.java` — PATCH and GET endpoints.
- `attempt-service/.../service/AttemptService.java` — ownership, timing, optimistic concurrency, Lua update, and rehydration.
- `attempt-service/.../redis/AttemptRedisHash.java` — Redis active-state schema.
- `attempt-service/.../worker/AttemptFlushWorker.java` — 15-second write-behind persistence.
- `attempt-service/.../entity/AttemptAnswer.java` — durable answer schema and uniqueness rule.
- `attempt-service/.../config/AttemptTimingProperties.java` — grace-period validation.
