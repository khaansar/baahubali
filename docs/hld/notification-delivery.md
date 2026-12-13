# Notification delivery

```mermaid
sequenceDiagram
    participant Kafka
    participant Consumer as Notification consumer
    participant Notify as Notification service
    participant IAM as IAM service
    participant DB as Notification database
    participant Provider as In-app or SMTP provider
    participant Worker as Retry worker
    actor Client
    Kafka->>Consumer: Domain event or finalized attempt
    Consumer->>Consumer: Filter non-submitted attempt events
    Consumer->>Notify: Process event and select channels
    loop Each selected channel
        Notify->>DB: Check event and channel for duplicate
        opt Email recipient absent
            Notify->>IAM: Resolve verified contact
        end
        Notify->>DB: Create PENDING notification
        Notify->>DB: Mark PROCESSING and load active template
        Notify->>Provider: Deliver rendered notification
        Provider-->>Notify: Delivery result
        Notify->>DB: Save result and SENT or FAILED status
        opt In-app notification
            Notify-->>Client: SSE notification after commit if connected
        end
    end
    loop Retry failed records
        Worker->>DB: Find oldest FAILED notifications
        Worker->>Notify: Retry up to configured maximum
    end
    Client->>Notify: GET inbox or mark notification read
    Notify->>DB: Read or update user's in-app item
    Notify-->>Client: Inbox response
```

Email without a supplied or resolvable verified recipient is skipped. In-app SSE is instance-local and the database-backed inbox supports recovery after disconnect. [Detailed flow](../features/NOTIFICATION_DELIVERY_FLOW.md).
