# Notification delivery

## Event sources and channels

`DomainEventConsumer` listens to `iam-events`, `payment-events`, `test-events` and `platform-events`. A separate consumer reads `attempt-submitted-events`, accepts only events with `status=SUBMITTED`, and converts them to an `ATTEMPT_SUBMITTED` notification event. Expired attempts are ignored by that consumer. Events lacking an event ID, event type or user ID are ignored by the orchestrator.

| Event | Channels selected by the orchestrator |
| --- | --- |
| `ATTEMPT_SUBMITTED` | In-app |
| `PAYMENT_CAPTURED` | In-app and email |
| `STREAK_AT_RISK` | Email |
| `ACCESS_GRANTED`, `ACCESS_REVOKED` | In-app and email |
| Other types | Payload `channel`, or email by default |

## Creation and delivery

For each selected channel, the service checks `(eventId, channel)` and inserts a notification with `PENDING` status. A database uniqueness constraint also guards that pair. An email event may supply a recipient; otherwise the service asks IAM for the user's notification contact and uses it only if the email is verified. If no verified contact is resolved, that email channel is skipped without creating a notification to retry.

The orchestrator adds channel-specific content and links, selects the latest active template named `<eventType>_<channel>_V1`, and attempts delivery. The attempt increments `attemptCount` and moves the record through `PROCESSING` to `SENT` or `FAILED`. A provider result creates a notification-attempt row. Exceptions are caught and set the notification to `FAILED`; an exception before a provider result does not necessarily create an attempt row.

The SMTP provider sends rendered HTML mail. The in-app provider validates that there is a user ID and marks delivery successful; the notification record is the inbox item. An in-app stream event is scheduled after transaction commit. `SENT` for in-app means the record was accepted by the provider, not that a user saw it. Similarly, SMTP success does not prove the recipient read the email.

## Retries and limitations

The retry worker polls up to 100 oldest `FAILED` records at a fixed delay, default 30 seconds. It calls delivery again until the configured maximum attempt count (default 5) is reached. At the limit the record remains `FAILED` with a maximum-attempts error. A missing template or SMTP problem can prevent delivery. Provider selection occurs before the delivery error handler, so a missing provider can propagate and roll back event processing instead of leaving a failed record for this worker. Delivery runs as part of notification processing, and external SMTP delivery cannot be rolled back if a later database transaction fails; duplicate suppression does not provide exactly-once email delivery.

The in-app stream keeps subscribers in memory on each service instance. It pushes to subscribers on that instance after commit and sends keepalives (default 25 seconds). It is not a durable delivery channel or a cross-instance broadcast. A disconnected client can fetch its inbox after reconnecting.

## Client endpoints

All use gateway-authenticated `X-User-Id`:

- `GET /notifications-api/notifications` returns the latest 50 in-app notifications for the user.
- `GET /notifications-api/notifications/unread-count` returns the unread count.
- `PATCH /notifications-api/notifications/{id}/read` marks the user's item read, or returns `404` if it is not found for that user.
- `GET /notifications-api/notifications/stream` opens the in-app SSE stream.

## Code

[Domain consumer](../../notification-service/src/main/java/com/example/notification/consumer/DomainEventConsumer.java), [attempt consumer](../../notification-service/src/main/java/com/example/notification/consumer/AttemptSubmittedEventConsumer.java), [orchestrator](../../notification-service/src/main/java/com/example/notification/service/NotificationOrchestrator.java), [retry worker](../../notification-service/src/main/java/com/example/notification/worker/NotificationRetryWorker.java), [in-app stream](../../notification-service/src/main/java/com/example/notification/service/InAppNotificationStream.java), [inbox controller](../../notification-service/src/main/java/com/example/notification/controller/StudentNotificationController.java). See the [HLD](../hld/notification-delivery.md).
