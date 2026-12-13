# Analytics and report generation

## Trigger and event

Attempt finalization writes an outbox record in the attempt database. The outbox publisher sends it to Kafka topic `attempt-submitted-events`, keyed by user ID. Both submitted and expired attempts follow this path. The payload contains identifiers, elapsed time and per-section/topic summaries calculated from the blueprint and persisted answers. Current event construction leaves section and topic `timeSpentSeconds` null. Publication is asynchronous and may be repeated.

## Processing pipeline

1. `AttemptSubmittedEventListener` deserializes the event and invokes the orchestrator. It validates required identifiers, elapsed time and section answers.
2. `ReportPersistenceService.claim` registers the attempt for first-attempt tracking and creates or locks the report. A `COMPLETED` report is skipped; `FAILED` and `PROCESSING` reports are eligible for reprocessing. A concurrent insert conflict is rechecked.
3. The section analysis engine aggregates the event's section results. The Redis ranking engine atomically inserts an attempt once into a per-test sorted set and calculates rank, participant count, average, topper and percentile. Equal scores are ordered by shorter time, then attempt ID. The peer result reflects the leaderboard at processing time, not a live recalculation of previously stored reports.
4. Analytics calls the attempt service's internal, idempotent final-score update. It assembles report JSON and, in a short database transaction, stores the report and section rows, updates topic aggregates and marks the report `COMPLETED`. Report cache eviction runs after commit.
5. A report-ready application event is published. `ReportNotificationService` uses Redis pub/sub to notify report-status SSE subscribers across instances.

The orchestrator is not one long database transaction: ranking and the score update occur before report completion. They are designed to tolerate retry. A processing exception attempts to mark a non-completed report `FAILED` and is propagated to Kafka handling. Analytics config retries retryable failures three times at one-second intervals before sending them to the original topic's `.DLT`; invalid attempt events are non-retryable.

## Reading a report

The authenticated endpoints are `GET /analytics-api/reports/{attemptId}` and `GET /analytics-api/reports/{attemptId}/stream`. The report read checks Redis first, verifies the cached owner, and falls back to the database if needed. The database path also checks ownership. Completed report JSON is normalized to two decimal places and cached for 30 days; report changes evict the cache after commit.

| Condition | Result |
| --- | --- |
| Completed report available | `200` and report data |
| Report is processing | `202` |
| Report generation failed | `422` |
| Report or report data absent | `404` |
| Different owner | `403` |

The stream subscribes before checking the current report, reducing the race between subscription and completion. A completed report produces `REPORT_READY`; when processing, the client waits for notification. A report may initially be absent before the Kafka consumer has created its processing record.

The service also exposes performance, topic and first-attempt leaderboard endpoints under `/analytics-api/reports`. The first-attempt leaderboard is a separate view from the per-attempt peer statistics stored in an individual report.

## Code

[Listener](../../analytics-service/src/main/java/com/example/analyticsservice/core/event/AttemptSubmittedEventListener.java), [orchestrator](../../analytics-service/src/main/java/com/example/analyticsservice/core/service/AnalyticsOrchestrator.java), [ranking engine](../../analytics-service/src/main/java/com/example/analyticsservice/core/service/RedisRankingEngine.java), [persistence](../../analytics-service/src/main/java/com/example/analyticsservice/core/service/ReportPersistenceService.java), [report reads](../../analytics-service/src/main/java/com/example/analyticsservice/web/service/ReportCacheService.java), [controller](../../analytics-service/src/main/java/com/example/analyticsservice/web/controller/AnalyticsController.java). See the [HLD](../hld/analytics-report.md).
