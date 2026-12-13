# Start or resume an attempt

## Entry point and identity

`POST /attempts-api` accepts a nonblank `testId`. The gateway authenticates the caller and the controller overwrites any body `userId` with the trusted `X-User-Id`. The endpoint responds with HTTP 201 for both a newly created attempt and an existing active attempt. The response contains `attemptId`, `deadline`, `createdAt`, and `updatedAt`; fetch `GET /attempts-api/{attemptId}` for answers, navigation state and `meta.attemptVersion`.

## Validation and access

The service first requests the internal test blueprint. A missing or unsuccessful response, or a nonpositive/missing duration, produces a `502` response. If the blueprint is not explicitly free, the attempt service checks the payment service for entitlement to the test or its series. Denied access produces `403`, while a failed payment-service request produces `503`. Invalid UUIDs in the paid access check are treated as denied. These checks happen even when the request eventually resumes an existing attempt.

## Existing attempt and concurrency

The service looks for the latest `IN_PROGRESS` attempt for the user and test. If its deadline (`startedAt + durationMinutes`) is in the future, it returns that attempt without resetting its start time or answers. If it has reached its deadline, the service finalizes it as `EXPIRED` before trying to start another. This start path does not wait for the save grace period; see [automatic expiry](ATTEMPT_EXPIRY_FLOW.md).

For a new attempt, the service claims the `(userId, testId)` active-attempt record. If a concurrent request already claimed it, the service returns the associated in-progress attempt if it can load it and it is still within its deadline. Otherwise it responds `409` and the client can retry. This claim is the database-level guard against concurrent starts.

## New attempt state

The service uses the blueprint duration, builds per-section question order (shuffling where configured), captures section durations and selects the first section. It saves an `IN_PROGRESS` attempt and the active claim in the database transaction. After commit it initializes the Redis hash with empty answers, version 0, section timing and a TTL of attempt duration plus one hour. The response supplies the deadline based on the original start time.

Redis initialization is an after-commit action, so it is not part of the database transaction. A subsequent GET can rebuild missing state from the attempt and persisted answer rows. Rehydration resets the version to 0, the question index to 0 and the current section to null; it restores persisted question order and section time but initializes section durations to an empty map. Changes that had not reached the database cannot be reconstructed.

The current `startAttempt` method does not insert an `ATTEMPT_STARTED` outbox event, even though an outbox publisher and analytics listener support that event type. Analytics also registers an attempt when it processes the finalized event.

## Code

[AttemptController](../../attempt-service/src/main/java/com/example/attemptservice/controller/AttemptController.java), [AttemptService](../../attempt-service/src/main/java/com/example/attemptservice/service/AttemptService.java), [PaymentClient](../../attempt-service/src/main/java/com/example/attemptservice/client/PaymentClient.java), [active claim repository](../../attempt-service/src/main/java/com/example/attemptservice/repository/ActiveAttemptRepository.java). See the [HLD](../hld/attempt-start-resume.md).
