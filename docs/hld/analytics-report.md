# Analytics and report generation

```mermaid
sequenceDiagram
    participant Attempt as Attempt service
    participant Outbox as Attempt outbox
    participant Kafka
    participant Analytics as Analytics service
    participant ADB as Analytics database
    participant Redis
    actor Client
    Attempt->>Outbox: Store finalized event with attempt transaction
    Outbox->>Kafka: Publish attempt-submitted-events
    Kafka->>Analytics: Deliver submitted or expired attempt
    Analytics->>ADB: Register attempt and claim report as PROCESSING
    alt Report already completed
        Analytics-->>Kafka: Skip duplicate
    else New or retryable report
        Analytics->>Analytics: Analyze section results
        Analytics->>Redis: Update ranking and calculate peer statistics
        Analytics->>Attempt: Update final score
        Analytics->>ADB: Save report and section and topic data
        Analytics->>Redis: Evict report cache after commit
        Analytics->>Redis: Publish report-ready signal
    end
    Client->>Analytics: GET report or subscribe to report stream
    Analytics->>Redis: Check cached report and owner
    opt Cache miss
        Analytics->>ADB: Load report and verify owner
        Analytics->>Redis: Cache completed report
    end
    Analytics-->>Client: Report or processing status
```

Failures mark non-completed reports failed where possible and enter Kafka retry/dead-letter handling. Report results are asynchronous and peer statistics reflect processing time. [Detailed flow](../features/ANALYTICS_REPORT_FLOW.md).
