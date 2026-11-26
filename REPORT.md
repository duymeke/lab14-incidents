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

### 3.1 Before: the starter config

Starter alert and routing:

```yaml
- alert: ErrorsDetected
  expr: rate(http_requests_total{status=~"5.."}[1m]) > 0
  labels: { severity: page }
  annotations:
    summary: "errors!!!"
```

```yaml
route:
  receiver: everyone
  group_by: ["..."]      # every label combination = its own notification
  group_wait: 0s
  group_interval: 10s
  repeat_interval: 1m    # and again, every minute
```

Counting the notifications:

```bash
docker compose logs -t --no-log-prefix webhook > webhook-before.log
awk '$1>="2026-11-26T14:36" && $1<"2026-11-26T14:51"' webhook-before.log | grep -c FIRING
awk '$1>="2026-11-26T14:36" && $1<"2026-11-26T14:51"' webhook-before.log | grep -c RESOLVED
awk '$1>="2026-11-26T14:51" && $1<"2026-11-26T15:06"' webhook-before.log | grep -c FIRING
awk '$1>="2026-11-26T14:51" && $1<"2026-11-26T15:06"' webhook-before.log | grep -c RESOLVED
awk '$1>="2026-11-26T14:51" && $1<"2026-11-26T15:06"' webhook-before.log \
  | grep -o "'route': '[^']*', 'severity': '[^']*', 'status': '[^']*'" | sort | uniq -c
```

| Window (UTC) | payments | FIRING | RESOLVED | Total | Needed a human |
|---|---|---|---|---|---|
| 14:36–14:51 | 1.0.0 | 7 | 5 | 12 | 0 |
| 14:51–15:06 | 1.1.0 | 31 | 6 | 37 | 1 |
| **30 min** | | **38** | **11** | **49** | **1** |

By route (1.1.0 window): 12 × `/api/checkout 502`, 12 × `/api/pay 500`, 13 × `/api/search 500`.

![noisy alert in Prometheus](screenshots/task3-noisy.png)
![webhook before](screenshots/task3-before.png)

**Which notifications needed a human?** Only one: "payments fails for part of the checkouts"
after the 1.1.0 deploy. Everything else was noise:

- all 12 notifications on 1.0.0 and 13 on 1.1.0 are random 500s on `/api/search`
  (~0.5 % of searches): the user just retries, there is nothing to fix;
- the checkout 502 and the pay 500 are **the same incident** seen from two services,
  but `group_by: ["..."]` made a separate notification for every label combination;
- `repeat_interval: 1m` repeated the same still-firing alert every minute (12 times in 15 minutes);
- `rate(...) > 0` with no `for:` fires on a single failed request and resolves a few
  seconds later, so FIRING/RESOLVED flap all the time.

**1 useful notification out of 49 (2 %).** That is why the on-call engineer muted the channel.

### 3.2 The new alert (replaces ErrorsDetected)

```yaml
- alert: HighErrorRatio
  expr: |
    (
      sum by (job) (rate(http_requests_total{status=~"5.."}[5m]))
      / sum by (job) (rate(http_requests_total[5m]))
    ) > 0.02
    and
    sum by (job) (rate(http_requests_total[5m])) > 0.1
  for: 5m
  labels: { severity: page }
  annotations:
    summary: "{{ $labels.job }}: {{ $value | humanizePercentage }} of requests fail with 5xx (last 5m, threshold 2 %)"
    runbook_url: "https://github.com/duymeke/lab14-incidents/blob/main/runbooks/high-error-ratio.md"
```

| Requirement | How it is done |
|---|---|
| A ratio, not "any error" | 5xx rate / all requests rate, threshold 2 % |
| A minimum of traffic | `and ... > 0.1` req/s — 1 error out of 2 requests is not "50 % errors" |
| `for:` | `for: 5m` — a short spike does not page |
| Per service | `sum by (job)` — one alert per service, not per route/status/instance |
| Summary with the number | `{{ $value \| humanizePercentage }}`, e.g. "payments: 10.2 % of requests fail" |
| `runbook_url` | [runbooks/high-error-ratio.md](runbooks/high-error-ratio.md) |

Why 2 %: on 1.0.0 the shop has ~0.35 % errors (random search 500s) — silent;
on 1.1.0 payments has ~10 % and the shop ~3 % — fires.

`TargetDown` also got a `runbook_url` → [runbooks/target-down.md](runbooks/target-down.md).

### 3.3 The new alertmanager.yml

```yaml
route:
  receiver: everyone
  group_by: [alertname, job]   # one notification per problem per service, not per label combination
  group_wait: 30s              # wait a bit to collect related alerts into one message
  group_interval: 5m           # new alerts in an existing group: at most every 5 minutes
  repeat_interval: 4h          # remind about a still-firing alert every 4 hours, not every minute

receivers:
  - name: everyone
    webhook_configs:
      - url: http://webhook:8080/everyone
        send_resolved: true
```

Validation and reload:

```bash
docker run --rm -v "$PWD/monitoring:/m" --entrypoint promtool prom/prometheus:v3.16.0 check rules /m/rules.yml
# SUCCESS: 8 rules found
docker run --rm -v "$PWD/monitoring:/m" --entrypoint amtool prom/alertmanager:v0.35.0 check-config /m/alertmanager.yml
# SUCCESS
curl -X POST localhost:9090/-/reload
curl -X POST localhost:9093/-/reload
```

### 3.4 After: the same scenario with the new alert and routing

| Time (UTC) | Event |
|---|---|
| 15:11 | new rules and routing applied, payments still on 1.1.0 |
| 15:17:31 | payments rolled back to 1.0.0 |
| 15:17:31–15:32:31 | payments 1.0.0 (15 min) |

```bash
docker compose logs -t --no-log-prefix webhook > webhook-after.log
awk '$1>="2026-11-26T15:12:40" && $1<"2026-11-26T15:32:31"' webhook-after.log
```

(15:12:40 cuts off the two transitional `RESOLVED ErrorsDetected` sent when the old rule was removed.)

```text
15:13:07 [FIRING]   HighErrorRatio {job: payments} :: payments: 9.44% of requests fail with 5xx (last 5m, threshold 2 %)
15:13:07 [FIRING]   HighErrorRatio {job: shop}     :: shop: 3.128% of requests fail with 5xx (last 5m, threshold 2 %)
15:20:43 [FIRING]   CheckoutErrorBudgetSlowBurn {severity: ticket} :: Checkout burns the error budget 6.2x too fast (6h window)
15:23:07 [RESOLVED] HighErrorRatio {job: shop}     :: shop: 2.039% ...
15:23:07 [RESOLVED] HighErrorRatio {job: payments} :: payments: 2.022% ...
15:25:43 [RESOLVED] CheckoutErrorBudgetSlowBurn {severity: ticket} :: ... 6.0x ...
```

![webhook after](screenshots/task3-after.png)

Note: the 1.1.0 part of the "after" run was shorter (~5 min, 15:12–15:17) because payments was
rolled back at 15:17:31. With `repeat_interval: 4h` a longer run would not add any notifications —
the firing alerts are not repeated — so the comparison stays valid.

### 3.5 Before / after

| | Before (starter) | After (new alert + routing) |
|---|---|---|
| Notifications while payments = 1.1.0 | 37 (31 FIRING + 6 RESOLVED) | 2 (2 FIRING) |
| Notifications while payments = 1.0.0 | 12 (7 FIRING + 5 RESOLVED) | 4 (1 FIRING + 3 RESOLVED, all about the same incident ending) |
| **Total** | **49** | **6** |
| Noise from random /api/search 500s | 25 | **0** |
| Repeats of the same alert | every 1 min | none (`repeat_interval: 4h`) |
| Notifications that needed a human | 1 | 1 page (payments) + 1 ticket (SLO) |
| Useful share | 2 % | ~67 % of FIRING (2 of 3) |
| Summary text | `errors!!!` | `payments: 9.44% of requests fail with 5xx` |
| Runbook link | — | yes |

What is left to improve: `HighErrorRatio{job="shop"}` is a **symptom** of the payments failure
(shop returns 502 because payments returns 500), so the same incident still produced two pages.
An inhibition rule ("suppress shop errors while payments errors fire") would reduce it to one.

### Explain

**What is alert fatigue and why is it dangerous?**

Alert fatigue is what happens when people get so many alerts, most of them useless, that they
stop reacting: they mute the channel, ignore the phone, or close notifications without reading.
It is dangerous because the important alert arrives in the same channel as the noise and gets
ignored too. Here 48 of 49 notifications were noise, so the one real incident (customers can't
pay) would have been missed. A noisy alert is worse than no alert: it trains people to ignore
the monitoring system.

**What makes an alert actionable?**

- It describes a **user-visible problem** (failed checkouts, a burning error budget),
  not just "something happened".
- It fires only when **a human must do something now** (or soon, for a ticket).
- It is **precise**: a ratio with a threshold, a minimum of traffic and a `for:`,
  so it doesn't fire on one random error and doesn't flap.
- It says **what and how bad** in the summary (which service, which number),
  and has a **runbook** that tells you what to check and how to mitigate.
- It arrives **once per problem**, grouped, and repeats only after hours, not every minute.

**Why does a single 500 on /api/search not deserve a page?**

One failed search out of thousands is within normal behaviour: ~0.5 % random errors,
and the user simply searches again. Nobody is hurt, nothing is broken, and no human action
would help — by the time someone wakes up, the error is long gone. A page means "wake up and
fix it now", so it must be reserved for problems that hurt users and need action. If the share
of search errors grew (e.g. above 2 % for 5 minutes) or the search SLO were at risk, that would
be worth an alert — a single error is not.

---

## Task 4 — Follow one checkout across two services

### 4.1 A failing checkout from the logs

Failing checkouts in the shop (payments 1.1.0):

```logql
{service="shop"} | json | status=502
```

199 failed checkouts in the last hour; all of them have `card=unionpay` and `upstream_status=500`.
Picked request_id: **`bc90dc6c781b46bf`** (15:17:12 UTC).

All lines of this request from both services with one query:

```logql
{service=~"shop|payments"} |= "bc90dc6c781b46bf"
```

| Service | Line | Meaning |
|---|---|---|
| payments 1.1.0 | `ERROR currency KZT not supported by the new unionpay client` | the root cause |
| payments 1.1.0 | `request` POST /api/pay → **500**, card=unionpay | payments fails |
| shop 1.0.0 | `request` POST /api/checkout → **502**, upstream_status=500 | the customer sees "payment failed" |

![one request across two services](screenshots/task4-request.png)

### 4.2 My own request

```bash
curl -si -X POST localhost:8000/api/checkout -H 'X-Request-ID: lab-duymeke-1' \
  -H 'Content-Type: application/json' \
  -d '{"card":"unionpay","amount":1000,"card_number":"4000000000000000"}'
```

The response is `200 {"order":"accepted"}` (payments was back on 1.0.0) and carries the header
`X-Request-ID: lab-duymeke-1`.

![curl](screenshots/task4-curl.png)

```logql
{service=~"shop|payments"} |= "lab-duymeke-1"
```

Two lines with the same ID: shop `/api/checkout` 200 and payments `/api/pay` 200.

![my request in Loki](screenshots/task4-my-request.png)

### 4.3 Where the ID is passed on

```python
# 1. start(): take the ID from the incoming request, or create a new one
g.request_id = request.headers.get("X-Request-ID") or uuid.uuid4().hex[:16]

# 2. checkout(): pass the same ID on to payments
req = urllib.request.Request(f"{PAYMENTS_URL}/api/pay", data=json.dumps(order).encode(),
                             headers={"Content-Type": "application/json",
                                      "X-Request-ID": g.request_id})  # pass it on!

# 3. observe(): return it to the client and write it into every log line
response.headers["X-Request-ID"] = g.request_id
log.log(level, "request", extra={"fields": {"request_id": g.request_id, ...}})
```

**What would break without line 2:** payments would not receive the header, so its `start()`
would generate a new random ID. The shop line and the payments lines of the same checkout
would have **different** request_ids. The query `|= "bc90dc6c781b46bf"` would find only the shop
line (502, upstream_status=500) — we would see *that* payments failed, but not *why*.
To find the payments error we would have to guess by timestamps and card type, which does not
work with several requests per second. The customer's screenshot with the X-Request-ID would
lead only halfway.

### 4.4 Why `service` is a Loki label but `request_id` is not

Loki indexes only **labels**: every unique combination of labels is a separate **stream** with its
own index entry and chunks. `service` has a handful of values (shop, payments, traffic, …), so it
creates a few streams — cheap, and perfect for selecting *which* logs to read.

`request_id` is unique for **every request** (~3 per second here, millions per day in production).
As a label it would create a new stream for every request: the index would explode
(high cardinality), chunks would be tiny, ingestion and queries would get slow, and Loki would
start rejecting streams over its limits. So `request_id` stays inside the log line and is found
at query time with a line filter (`|= "…"`) or `| json`. Rule: labels for *where* to look
(low cardinality), content for *what* to find (high cardinality).

### Explain

**How does a request_id turn logs from two services into one story?**

Each service only knows its own part: the shop knows that the checkout failed with 502,
payments knows that it failed with 500 because of KZT and unionpay. Without a common key these
are just unrelated lines among thousands. The request_id is created once at the entry point,
passed in the `X-Request-ID` header to every downstream call, written into every log line and
returned to the client. Then one query by this ID collects all lines of that single request from
all services in time order: the customer's "payment failed" → shop 502 → payments 500 →
"currency KZT not supported". The support ticket, the shop and payments become one story.

**What would a trace add to it?**

A trace (OpenTelemetry + Tempo/Jaeger) uses the same idea (a trace ID propagated in headers) but
records **spans**: the start, end and duration of each operation, and the parent → child relation
between them. It adds:

- a **waterfall** of the whole call tree: what called what and in which order;
- **where the time went**: e.g. 70 ms total, 60 ms of it in payments;
- automatic propagation by instrumented libraries, without a hand-written header in every call;
- links from metrics and logs to traces (exemplars, trace_id in logs), and sampling to keep it cheap.

Logs tell *what* happened inside a service (the error message, the card); a trace shows the
*structure and timing* of the request across services. Together they answer both
"what failed" and "where and how long".

---

## Task 5 — The dashboard, as code

Dashboard **ShopLab — RED** is stored in git as [`dashboards/shoplab.json`](dashboards/shoplab.json)
and provisioned by Grafana from `monitoring/grafana/dashboards/provider.yml`
(folder `lab14`, path `/var/lib/grafana/dashboards`).

| Panel | Query | Unit |
|---|---|---|
| Rate by service / route | `sum by (job, route) (rate(http_requests_total[5m]))` | req/s, min 0 |
| 5xx ratio by service | `(sum by (job) (rate(http_requests_total{status=~"5.."}[5m])) or sum by (job) (rate(http_requests_total[5m])) * 0) / sum by (job) (rate(http_requests_total[5m]))` — threshold line at 2 % | percentunit, min 0 |
| p95 latency by route | `histogram_quantile(0.95, sum by (job, route, le) (rate(http_request_duration_seconds_bucket[5m])))` | s, min 0 |
| Checkout error budget: burn rate | `(checkout:error_ratio:rate5m or vector(0)) / 0.005`, same for `rate1h` and `rate6h` — threshold lines at **6** and **14.4** | none, min 0 |
| Errors in logs (Loki) | `{service=~"shop|payments"} \| json \| level="ERROR"` | logs |

(`or ... * 0` and `or vector(0)` show 0 instead of "No data" when there are no errors.)

![dashboard](screenshots/task5-dashboard.png)

Proof that it loads by itself:

```bash
docker compose down && docker compose up -d
```

![dashboard after restart](screenshots/task5-after-restart.png)

### Explain

**Why keep dashboards in git instead of only in Grafana?**

A dashboard that lives only in Grafana's database is lost when the container or the database is
recreated, and nobody knows who changed a panel or why. In git the dashboard is code: it is
versioned (history, diff, rollback), reviewed in pull requests together with the alerts and
recording rules it depends on, and reproducible — the same JSON is provisioned on every laptop
and in every environment (dev, staging, prod) with one `docker compose up`. If somebody breaks a
panel during an incident, we restore it from git in a minute.

**Who is each row of the dashboard for?**

- **Top row — Rate, Errors, Duration (RED)** is for the **on-call engineer** and the service
  teams: is traffic normal, which service returns errors, which route is slow. It answers "what
  is broken and where" in the first minute of an incident.
- **Bottom row, left — checkout burn rate** is for the **product owner / SRE and management**:
  are we keeping the 99.5 % promise to customers, how fast the error budget burns, should we
  freeze releases.
- **Bottom row, right — errors in logs** is for the **developer who fixes it**: the actual error
  messages ("currency KZT not supported…") that explain *why*, right next to the graphs that
  show *when*.

---

## Final Challenge

See [POSTMORTEM.md](POSTMORTEM.md).
