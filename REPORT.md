# Lab 14 — Observability: incidents, alerts, SLOs and logs

**Student:** <Suleimenov Dinmukhamed>
**Variant:** A
**Repository:** lab14-incidents

## How to run

```bash
docker compose up -d --build
docker compose ps            # 9 services, all Up
docker compose logs -f webhook
```

- Prometheus — http://localhost:9090
- Alertmanager — http://localhost:9093
- Grafana — http://localhost:3000 (Explore → Prometheus / Loki)
- Loki API — http://localhost:3100

### Deploy log (UTC, `date -u`)

| Time (UTC) | Action |
|---|---|
| | deploy payments 1.1.0 |
| | rollback to 1.0.0 |

---

## Task 1 — "Search is slow"

### 1.1 Average vs p50 vs p95 per route

Average:
```promql
sum by (route) (rate(http_request_duration_seconds_sum{job="shop"}[5m]))
/ sum by (route) (rate(http_request_duration_seconds_count{job="shop"}[5m]))
```

p50:
```promql
histogram_quantile(0.50, sum by (route, le) (rate(http_request_duration_seconds_bucket{job="shop"}[5m])))
```

p95:
```promql
histogram_quantile(0.95, sum by (route, le) (rate(http_request_duration_seconds_bucket{job="shop"}[5m])))
```

| route       |        avg          |          p50         |       p95        |
|-------------|---------------------|----------------------|------------------|
| /api/search | 0.12133453336351911 | 0.045132211538461545 | 1.39951923076923 |
| /api/checkout| 0.06266790137101387 | 0.06706349206349206 | 0.09671626984126984 |

![avg, p50, p95](screenshots/task1-latency.png)

### 1.2 Share of searches slower than 0.5 s

```promql
1 - (
  sum(rate(http_request_duration_seconds_bucket{job="shop",route="/api/search",le="0.5"}[5m]))
  / sum(rate(http_request_duration_seconds_count{job="shop",route="/api/search"}[5m]))
)
```

Result: **[ 0.07973856209150332 ] %** of searches are slower than 0.5 s.

![slow share](screenshots/task1-slow-share.png)

### 1.3 Slow searches in the logs

```logql
{service="shop"} | json | path="/api/search" and duration_ms > 500 | line_format "{{.duration_ms}}ms q={{.query}}"
```

![slow searches](screenshots/task1-slow-logs.png)

Fast searches for comparison:
```logql
{service="shop"} | json | path="/api/search" and duration_ms < 100 | line_format "{{.duration_ms}}ms q={{.query}}"
```

![fast searches](screenshots/task1-fast-logs.png)

**Pattern:** <what the slow queries have in common>

### 1.4 Bonus — proving the pattern

```logql
avg by (long) (
  avg_over_time(
    {service="shop"} | json | path="/api/search"
    | label_format long=`{{ if gt (len .query) 20 }}yes{{ else }}no{{ end }}`
    | unwrap duration_ms | __error__="" [5m]
  )
)
```

| long | avg duration_ms |
|---|---|
| yes | 1200 |
| no | 43.4 |

![bonus](screenshots/task1-bonus.png)

### Explain

**Why does the average look fine while some users wait more than a second?**

The average mixes all requests into one number. About 92 % of searches are fast
(~40 ms), and only ~[8] % are slow (~1–1.4 s), so the average is
≈ 0.92 · 0.04 + 0.08 · 1.2 ≈ [0.13] s. That looks healthy, and the p50 (~[0.04] s)
looks even better, because the median only describes the "typical" request.
The slow minority disappears inside the mean. The p95 (~[1.2] s) shows the
experience of the worst 5 % of requests, and that is exactly where the slow
searches are. That is why latency must be measured with percentiles or with
"share of requests slower than X" (here [8] % slower than 0.5 s),
not with the average.

**Why do you need both metrics and logs to answer "why"?**

Metrics are cheap aggregates: they told us *where* (route /api/search),
*how much* (p95 > 1 s) and *for what share* ([8] % > 0.5 s), but they have
no per-request details. The query text is not a metric label and should not
be one, because every query is unique and that would explode cardinality.
Logs keep the details of every single request, so only the logs could show
*what* the slow requests have in common: all of them are long queries
(6 words, more than 20 characters). Metrics find the problem, logs explain it,
and only then do we open the code (`if len(q) > 20: time.sleep(...)` in app.py)
to confirm the cause.

---

## Task 2 — An SLO for checkout, and a burn-rate alert

### 2.1 Error budget

SLO = 99.5 % over 30 days → error budget = 0.5 %
30 days × 24 h × 60 min = 43 200 min → 43 200 × 0.005 = **[ ] minutes** of full outage.

### 2.2 Recording rules

The checkout error ratio is pre-computed over 4 windows, so the alerts stay short and cheap.

```yaml
- record: checkout:error_ratio:rate5m
  expr: |
    sum(rate(http_requests_total{job="shop",route="/api/checkout",status=~"5.."}[5m]))
    / sum(rate(http_requests_total{job="shop",route="/api/checkout"}[5m]))
- record: checkout:error_ratio:rate30m
  expr: |
    sum(rate(http_requests_total{job="shop",route="/api/checkout",status=~"5.."}[30m]))
    / sum(rate(http_requests_total{job="shop",route="/api/checkout"}[30m]))
- record: checkout:error_ratio:rate1h
  expr: |
    sum(rate(http_requests_total{job="shop",route="/api/checkout",status=~"5.."}[1h]))
    / sum(rate(http_requests_total{job="shop",route="/api/checkout"}[1h]))
- record: checkout:error_ratio:rate6h
  expr: |
    sum(rate(http_requests_total{job="shop",route="/api/checkout",status=~"5.."}[6h]))
    / sum(rate(http_requests_total{job="shop",route="/api/checkout"}[6h]))
```

### 2.3 Alerts (fast burn / slow burn)

Burn rate = error ratio / 0.005. Fast burn 14.4× = the 30-day budget is gone in ~2 days (page),
slow burn 6× = gone in ~5 days (ticket). Long window = "is it serious", short window = "is it still happening".

```yaml
- alert: CheckoutErrorBudgetFastBurn
  expr: |
    checkout:error_ratio:rate1h / 0.005 > 14.4
    and
    checkout:error_ratio:rate5m / 0.005 > 14.4
  for: 2m
  labels: { severity: page }
  annotations:
    summary: "Checkout burns the error budget {{ $value | printf \"%.1f\" }}x too fast (1h window), budget gone in < 2 days"
    runbook_url: "https://github.com/duymeke/lab14-incidents/blob/main/runbooks/checkout-slo.md"

- alert: CheckoutErrorBudgetSlowBurn
  expr: |
    checkout:error_ratio:rate6h / 0.005 > 6
    and
    checkout:error_ratio:rate30m / 0.005 > 6
  for: 5m
  labels: { severity: ticket }
  annotations:
    summary: "Checkout burns the error budget {{ $value | printf \"%.1f\" }}x too fast (6h window), budget gone in < 5 days"
    runbook_url: "https://github.com/duymeke/lab14-incidents/blob/main/runbooks/checkout-slo.md"
```


Check:
```bash
docker run --rm -v "$PWD/monitoring:/m" --entrypoint promtool prom/prometheus:v3.16.0 check rules /m/rules.yml
curl -X POST localhost:9090/-/reload
```

Runbook: [runbooks/checkout-slo.md](runbooks/checkout-slo.md)

### 2.4 Deploy 1.1.0 and the result

| Time (UTC) | Event |
|---|---|
| | deploy payments 1.1.0 |
| | CheckoutErrorBudgetFastBurn pending/firing |
| | CheckoutErrorBudgetSlowBurn pending/firing |

Burn rate at that moment:
```promql
# your burn-rate query
```

```promql
ALERTS{alertname=~"Checkout.*"}
```

![alerts](screenshots/task2-alerts.png)
![burn rate](screenshots/task2-burn-rate.png)

### Explain

**Why alert on the burn rate instead of "error ratio > 0.5 %"?**

"Error ratio > 0.5 %" fires on any short spike: three failed checkouts in one minute already
break 0.5 %, although they cost almost nothing of the monthly budget. It also says nothing
about urgency. The burn rate is tied to the SLO: it shows how fast we are spending the
30-day budget. 14.4× means the whole budget is gone in ~2 days, so someone must act now
(page); 6× means ~5 days, so it can wait for working hours (ticket). The threshold
describes business impact, not just "some errors exist".

**Why two windows per alert?**

The long window (1h / 6h) makes sure the problem is big enough to matter — a short spike
cannot push the 1h average over 14.4×, so there are no false pages. The short window
(5m / 30m) makes sure the problem is still happening right now. Without it the alert would
keep firing for up to an hour after the rollback, because the long window still "remembers"
the old errors. Both conditions together give an alert that is precise and resolves fast.

**Why did (or didn't) the fast-burn alert fire soon after the deploy, although the error ratio jumped at once?**

The 5m ratio jumped immediately, but the fast-burn alert also needs the 1h ratio above
14.4 × 0.005 = 7.2 %. The 1h window averages the last hour, and right after the deploy most
of that hour was still error-free. With ~[10] % errors (burn rate ~[20]×) the 1h ratio grows
roughly linearly and crosses 7.2 % only after ~14.4/20 ≈ 72 % of the hour, i.e. ~[43] minutes,
plus `for: 2m`. Observed: [it fired after N minutes / it did not fire within 30–40 minutes].
The slow-burn alert needs only 6× (3 %), so its long window crossed the threshold earlier —
[N] minutes. This is the trade-off of multi-window alerts: fewer false alarms in exchange for
some detection delay. The error rate here (20×) is only slightly above the 14.4× page
threshold, so the page comes late; a total outage (200×) would page within a few minutes.

---

## Task 3 — The noisy alert

### 3.1 Before (starter config)

| Time (UTC) | payments version |
|---|---|
| | 1.0.0 (15 min) |
| | 1.1.0 (15 min) |

```bash
docker compose logs --since 30m webhook | grep -c FIRING
docker compose logs --since 30m webhook | grep -c RESOLVED
```

Which notifications needed a human: <answer>

### 3.2 New alert (replaces ErrorsDetected)

```yaml
# paste from monitoring/rules.yml
```

### 3.3 New alertmanager.yml

```yaml
# paste from monitoring/alertmanager.yml
```

```bash
docker run --rm -v "$PWD/monitoring:/m" --entrypoint amtool prom/alertmanager:v0.35.0 check-config /m/alertmanager.yml
curl -X POST localhost:9093/-/reload
```

### 3.4 Before / after

| | Before | After |
|---|---|---|
| FIRING notifications (30 min) | | |
| RESOLVED notifications (30 min) | | |
| Notifications that needed a human | | |

![webhook before](screenshots/task3-before.png)
![webhook after](screenshots/task3-after.png)

### Explain

**What is alert fatigue and why is it dangerous?**

**What makes an alert actionable?**

**Why does a single 500 on /api/search not deserve a page?**

---

## Task 4 — Follow one checkout across two services

### 4.1 A failing checkout from the logs

```logql
{service="shop"} | json | status=502
```

request_id: `<id>`

```logql
{service=~"shop|payments"} |= "<id>"
```

![one request, two services](screenshots/task4-request.png)

### 4.2 My own request

```bash
curl -si -X POST localhost:8000/api/checkout -H 'X-Request-ID: lab-<name>-1' \
  -H 'Content-Type: application/json' \
  -d '{"card":"unionpay","amount":1000,"card_number":"4000000000000000"}'
```

```logql
{service=~"shop|payments"} |= "lab-<name>-1"
```

![my request](screenshots/task4-my-request.png)

### 4.3 Where the ID is passed on

```python
# the lines from app.py
```

What would break without it:

### 4.4 Why `service` is a label and `request_id` is not

### Explain

**How does a request_id turn logs from two services into one story?**

**What would a trace add to it?**

---

## Task 5 — The dashboard, as code

Dashboard **ShopLab — RED**, file `dashboards/shoplab.json`.

| Panel | Query | Unit |
|---|---|---|
| Rate by service/route | | req/s |
| 5xx ratio by service | | percentunit |
| p95 by route | | s |
| Checkout burn rate (thresholds 14.4 and 6) | | — |
| Errors in logs (Loki) | | — |

![dashboard](screenshots/task5-dashboard.png)

Proof that it loads by itself:
```bash
docker compose down && docker compose up -d
```

![dashboard after restart](screenshots/task5-after-restart.png)

### Explain

**Why keep dashboards in git instead of only in Grafana?**

**Who is each row of the dashboard for?**

---

## Final Challenge

See [POSTMORTEM.md](POSTMORTEM.md).
