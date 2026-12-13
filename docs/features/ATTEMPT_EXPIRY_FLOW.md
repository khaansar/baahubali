# Automatic attempt expiry

## Detection

`ZombieSessionSweeper` runs with a fixed delay of 120 seconds. It reads all `IN_PROGRESS` attempts and selects those for which `startedAt + durationMinutes` is strictly earlier than the current time minus `app.attempt.save-grace-seconds` (default 10 seconds). The extra wait allows near-deadline answer saves to reach the final flush. Actual expiry may happen later than the deadline plus grace because of the polling interval or failures.

This is not the only expiry path. Submitting at or after the actual deadline finalizes as `EXPIRED`, and starting the same test after the previous attempt's deadline finalizes the old attempt first. Those request paths do not wait for the sweeper's grace period. The grace window applies to eligible answer saves, not to extending the deadline.

## Finalization

For each selected attempt, the sweeper calls `AttemptService.finalizeAttempt` in its own transaction. The service reloads and row-locks the attempt, so a concurrent submit, save or expiry cannot finalize the same current state twice. If it is already `SUBMITTED` or `EXPIRED`, finalization returns without another event.

If Redis active state exists, the service synchronously flushes answers, review marks and available section time to the database. If it is absent, finalization uses what is already persisted; it cannot recover unflushed Redis data. The transaction sets `EXPIRED`, releases the active-attempt claim, loads the test blueprint, builds the scored event from durable answers, and inserts an `ATTEMPT_FINALIZED` outbox record. Redis is deleted only after commit. A flush, blueprint or event-building failure prevents successful finalization. The sweeper logs a failure per attempt and continues with the remaining attempts; an attempt still in progress can be picked up on a later pass.

## Downstream effects

The outbox publisher sends the finalized event to `attempt-submitted-events`. It includes `status: EXPIRED`; analytics generates a report and IAM updates activity, while the submitted-attempt notification consumer ignores non-`SUBMITTED` events. Outbox delivery can be repeated, so consumers use their own duplicate handling. See [submission](ATTEMPT_SUBMIT_FLOW.md) and [analytics](ANALYTICS_REPORT_FLOW.md) for the shared pipeline.

## Code

[ZombieSessionSweeper](../../attempt-service/src/main/java/com/example/attemptservice/worker/ZombieSessionSweeper.java), [AttemptService](../../attempt-service/src/main/java/com/example/attemptservice/service/AttemptService.java), [AttemptFlushWorker](../../attempt-service/src/main/java/com/example/attemptservice/worker/AttemptFlushWorker.java), [OutboxPublisher](../../attempt-service/src/main/java/com/example/attemptservice/worker/OutboxPublisher.java). See the [HLD](../hld/attempt-expiry.md).
