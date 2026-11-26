# Runbook: HighErrorRatio

## What it means
More than 2 % of a service's requests fail with 5xx for 5 minutes (with at least 0.1 req/s of traffic).
The `job` label says which service.

## Check
Which routes and status codes:
```promql
sum by (job, route, status) (rate(http_requests_total{status=~"5.."}[5m]))
```
Error messages:
```logql
{service="<job>"} | json | level="ERROR"
```
Was there a deploy? `changes(process_start_time_seconds{job="<job>"}[1h])`

## Mitigate
- Started after a deploy → roll back (`docker compose up -d payments`).
- shop fails with 502 → the cause is usually payments, check payments first.

## Escalate
Owner of the service in `job`, if not fixed in 15 minutes.
