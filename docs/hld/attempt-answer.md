# Attempt answer: high-level design

**Endpoint:** `PATCH /attempts-api/{attemptId}`  
**Purpose:** Save an answer, review flag, navigation position and section timing during an active attempt.

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant Gateway as API gateway
    participant Attempt as Attempt service
    participant DB as Attempt database
    participant Redis as Redis active state
    participant Worker as Flush worker

    Client->>Gateway: GET /attempts-api/{attemptId}
    Gateway->>Attempt: Authenticate and forward user identity
    Attempt->>DB: Read attempt and verify owner
    Attempt->>Redis: Read active state
    opt Redis state missing
        Attempt->>DB: Read saved answers and attempt metadata
        Attempt->>Redis: Rebuild active state (version 0)
    end
    Attempt-->>Client: State and attemptVersion

    Client->>Gateway: PATCH answer, position, review flag, version
    Gateway->>Attempt: Authenticate and forward user identity
    Attempt->>DB: Lock attempt row and verify owner and status
    Attempt->>Redis: Read state and check version and time limits
    alt Active, within save window, version matches
        Attempt->>Redis: Lua compare-and-set: update state, increment version, mark dirty
        Attempt->>DB: Update attempt timestamp
        Attempt-->>Client: 200 and new attemptVersion
    else Stale version
        Attempt-->>Client: 409 - reload state and retry
    else Finalized or save deadline passed
        Attempt-->>Client: 410
    end

    loop Approximately every 15 seconds
        Worker->>Redis: Read dirty state and version
        Worker->>DB: Upsert answers and review flags and persist section time
        Worker->>Redis: Clear dirty flag only if version is unchanged
    end
```

- The database row lock serializes saves with finalization. Redis checks the version again atomically at the write.
- A successful response confirms the Redis update; the scheduled database flush is asynchronous. A Redis loss before flush can lose the latest acknowledged changes. GET rehydrates from the last persisted snapshot, resetting the version and some navigation/section state.
- The configured save grace period defaults to 10 seconds; it does not extend the submission deadline. A missing Redis hash on PATCH is rejected; GET performs rehydration.
- The current PATCH implementation does not validate question membership or answer format against the test blueprint.

**Implementation:** [AttemptController](../../attempt-service/src/main/java/com/example/attemptservice/controller/AttemptController.java), [AttemptService](../../attempt-service/src/main/java/com/example/attemptservice/service/AttemptService.java), [AttemptFlushWorker](../../attempt-service/src/main/java/com/example/attemptservice/worker/AttemptFlushWorker.java). See the [detailed flow](../features/ATTEMPT_ANSWER_FLOW.md).
