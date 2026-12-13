# Attempt submission: high-level design

**Endpoint:** `POST /attempts-api/{attemptId}/submit`  
**Purpose:** Finalize an attempt and initiate downstream reporting and notifications.

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant Gateway as API gateway
    participant Attempt as Attempt service
    participant Redis as Redis active state
    participant DB as Attempt database
    participant Test as Test service
    participant Publisher as Outbox publisher
    participant Kafka
    participant Analytics as Analytics service
    participant IAM as IAM service
    participant Notify as Notification service

    Client->>Gateway: POST /attempts-api/{attemptId}/submit
    Gateway->>Attempt: Authenticate and forward user identity
    Attempt->>DB: Lock attempt and verify owner
    alt Already submitted or expired
        Attempt-->>Client: 200 with stored final status
    else In progress
        Note over Attempt,DB: Finalization runs in the database transaction
        Attempt->>Redis: Read active state, if present
        Attempt->>DB: Flush saved answers and section time
        Attempt->>DB: Set SUBMITTED or EXPIRED and release active claim
        Attempt->>Test: Fetch test blueprint and answer keys
        Test-->>Attempt: Blueprint
        Attempt->>DB: Read answers and insert finalized-event outbox row
        Attempt->>DB: Commit transaction
        Attempt->>Redis: Delete active state after commit
        Attempt-->>Client: 200 with status and current finalScore
    end

    loop Poll unpublished outbox rows
        Publisher->>DB: Read unpublished events
        Publisher->>Kafka: Publish attempt-submitted-events
        Publisher->>DB: Mark published after successful send
    end
    par Analytics
        Kafka->>Analytics: Finalized event
        Analytics->>Attempt: Update final score
        Analytics->>Analytics: Persist report and rankings
    and Activity
        Kafka->>IAM: Finalized event
        IAM->>IAM: Update attempt count and activity
    and Notification
        Kafka->>Notify: Finalized event
        Notify->>Notify: Create in-app notification for SUBMITTED only
    end
```

- A submit at or after the actual deadline becomes `EXPIRED`; automatic expiry also uses finalization. Repeated submission returns the existing final state without another outbox event.
- The answer flush, final status, active-claim release and outbox insert share the database transaction. Failure to flush or obtain the blueprint prevents successful finalization; Redis deletion occurs only after commit.
- Publication is asynchronous and can be repeated after a failure, so consumers must handle duplicate delivery. Analytics and IAM also process expiry events; the notification consumer filters them out.
- `finalScore` may be null in the immediate response; analytics updates it later. See [detailed flow](../features/ATTEMPT_SUBMIT_FLOW.md).

**Implementation:** [AttemptService](../../attempt-service/src/main/java/com/example/attemptservice/service/AttemptService.java), [OutboxPublisher](../../attempt-service/src/main/java/com/example/attemptservice/worker/OutboxPublisher.java), [AnalyticsOrchestrator](../../analytics-service/src/main/java/com/example/analyticsservice/core/service/AnalyticsOrchestrator.java), [IAM consumer](../../iam-service/src/main/java/com/example/iam/event/AttemptSubmittedEventConsumer.java), [notification consumer](../../notification-service/src/main/java/com/example/notification/consumer/AttemptSubmittedEventConsumer.java).
