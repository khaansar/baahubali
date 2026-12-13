# Start or resume an attempt

```mermaid
sequenceDiagram
    actor Client
    participant Gateway
    participant Attempt as Attempt service
    participant Test as Test service
    participant Payment as Payment service
    participant DB as Attempt database
    participant Redis
    Client->>Gateway: POST /attempts-api with testId
    Gateway->>Attempt: Forward authenticated user identity
    Attempt->>Test: Request test blueprint
    Test-->>Attempt: Blueprint and duration
    opt Test is not free
        Attempt->>Payment: Check entitlement
        Payment-->>Attempt: Access decision
    end
    Attempt->>DB: Find in-progress attempt for user and test
    alt Existing attempt before deadline
        Attempt-->>Client: 201 with existing attempt and deadline
    else Existing attempt has expired
        Attempt->>DB: Finalize existing attempt as EXPIRED
        Note over Attempt,DB: Finalization includes flush and outbox
    end
    opt New attempt needed
        Attempt->>DB: Claim active user and test pair
        alt Claim succeeds
            Attempt->>DB: Save attempt and question order
            Attempt->>DB: Commit transaction
            Attempt->>Redis: Initialize active state after commit
            Attempt-->>Client: 201 with new attempt and deadline
        else Concurrent claim
            Attempt-->>Client: Existing active attempt or 409 retry
        end
    end
    Client->>Gateway: GET /attempts-api/{attemptId}
    Gateway->>Attempt: Forward authenticated identity
    Attempt->>Redis: Read state or rebuild from database
    Attempt-->>Client: State and attemptVersion
```

The deadline is never reset by resume. A paid attempt requires entitlement even on resume. GET rehydration uses the durable snapshot and can lose unflushed state. The expiry branch shown here can run immediately at the deadline, before the sweeper's grace wait. [Detailed flow](../features/ATTEMPT_START_RESUME_FLOW.md).
