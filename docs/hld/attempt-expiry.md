# Automatic attempt expiry

```mermaid
sequenceDiagram
    participant Sweeper as Expiry sweeper
    participant Attempt as Attempt service
    participant Redis
    participant DB as Attempt database
    participant Test as Test service
    participant Publisher as Outbox publisher
    participant Kafka
    participant Consumers as Analytics and IAM
    loop Every 120 seconds
        Sweeper->>DB: Find in-progress attempts past deadline plus grace
        loop Each expired candidate
            Sweeper->>Attempt: Finalize as EXPIRED
            Attempt->>DB: Lock and reload attempt
            alt Already final
                Attempt-->>Sweeper: No further changes
            else Still in progress
                Attempt->>Redis: Read active state if present
                Attempt->>DB: Flush available answers and timing
                Attempt->>DB: Set EXPIRED and release active claim
                Attempt->>Test: Fetch blueprint for event
                Attempt->>DB: Insert finalized outbox event and commit
                Attempt->>Redis: Delete active state after commit
            end
        end
    end
    Publisher->>DB: Read unpublished event
    Publisher->>Kafka: Publish finalized event
    Kafka->>Consumers: Process event including EXPIRED status
```

The sweeper waits for the save grace window, but late submit or a new start can finalize earlier. The notification consumer ignores expired attempts. [Detailed flow](../features/ATTEMPT_EXPIRY_FLOW.md).
