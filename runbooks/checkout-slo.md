# Runbook: Checkout SLO — error budget burn

Alerts: `CheckoutErrorBudgetFastBurn` (severity: page), `CheckoutErrorBudgetSlowBurn` (severity: ticket)

## What it means

SLO: 99.5 % of checkouts succeed over 30 days. Error budget = 0.5 % = 216 minutes of full outage.

- **FastBurn** — the budget burns > 14.4× faster than allowed (1h and 5m windows).
  The whole monthly budget is gone in < 2 days. **Act now.**
- **SlowBurn** — the budget burns > 6× faster than allowed (6h and 30m windows).
  The budget is gone in < 5 days. Fix during working hours.

Users see: "payment failed" (HTTP 502 from shop on `/api/checkout`).

## 1. Confirm and scope

Current burn rate:
```promql
checkout:error_ratio:rate5m / 0.005
checkout:error_ratio:rate1h / 0.005
```

Who returns the errors and who causes them:
```promql
sum by (job, route, status) (rate(http_requests_total{status=~"5.."}[5m]))
```
shop 502 on `/api/checkout` + payments 500 on `/api/pay` → the cause is in **payments**.

## 2. Find what changed

Recent payments restarts / deploys:
```promql
changes(process_start_time_seconds{job="payments"}[1h])
```

Error messages from payments:
```logql
{service="payments"} | json | level="ERROR" | msg != "request"
```

Which customers are affected (by card type):
```logql
sum by (card) (count_over_time({service="payments"} | json | status >= 500 [10m]))
```

## 3. Mitigate

- Errors started after a payments deploy → **roll back first, investigate later**:
  ```bash
  docker compose up -d payments      # back to 1.0.0
  ```
- payments is down (`TargetDown{job="payments"}` firing) → start it:
  ```bash
  docker compose start payments
  ```
- Check the 5m burn rate drops to 0 within a few minutes.

## 4. Escalate

If rollback does not help within 15 minutes → payments team owner.

## 5. After the incident

Write a postmortem: impact (failed checkouts, minutes of budget used), timeline, root cause, action items.
