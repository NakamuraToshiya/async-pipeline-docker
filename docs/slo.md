# Service Level Objectives (SLOs) — Async Pipeline

## Overview
Target system: Asynchronous job pipeline (`API -> SQS -> Worker -> S3`) on AWS (`ap-northeast-1`).
Note: This is a portfolio/verification setup (ECS tasks scale to 0 when idle to control costs), so SLOs below define target operational criteria rather than continuous 24/7 production guarantees.

## SLIs & SLO Targets (Reference Window: 30-Day Rolling)

| Metric | SLI | SLO Target | Monitoring / Alerting |
| :--- | :--- | :--- | :--- |
| **API Availability** | Non-5xx HTTP response ratio | **99.9%** | Structured JSON logs (`status_code`), CloudWatch Logs Insights, `ApiErrorCount` |
| **API Latency** | Request response time (`p95`) | **< 500 ms** | Application logs & CloudWatch Logs Insights |
| **Queue Backlog** | Visible messages in `pipeline-job-queue` | **< 100 messages** | `pipeline-sqs-backlog-high` alarm |
| **DLQ** | Messages sent to `pipeline-job-dlq` | **0 messages** | `pipeline-sqs-dlq-not-empty` alarm |

## Error Budget Concept
- 99.9% over 30 days equals ~43.2 minutes of allowed error/downtime budget.
- Planned verification/fault tests are separate from unplanned incidents, and stability takes priority when issues spike.
