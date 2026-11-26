# Postmortem: checkout failures after the payments 1.1.0 release

**Date:** 2026-11-26  **Duration:** 22 min (15:52:30 – 16:14:34 UTC)  **Severity:** SEV-2 (part of customers can't pay; 2 min full checkout outage)
**Author:** <name>  **Status:** resolved  **Format:** blameless

---

## Summary

At 15:52 UTC payments 1.1.0 was deployed; its new unionpay client does not support the KZT currency,
so every unionpay payment (~10 % of checkouts) failed with HTTP 500 and customers saw "payment failed" (shop 502).
At 16:07 the payments service was down for 2 minutes, which made **every** checkout fail with "payments unreachable";
after it came back the unionpay failures continued, because the same broken version was started again.
The rollback to payments 1.0.0 at 16:14 ended the incident: **278 of 1 548 checkouts failed (18 %)**, about **2 % of the 30-day error budget**.

## Impact

| | Value | Evidence |
|---|---|---|
| Failed checkouts | **≈ 278** | `sum(increase(http_requests_total{job="shop",route="/api/checkout",status=~"5.."}[24m]))` @ 16:16:00Z |
| All checkouts in the window | ≈ 1 548 | `sum(increase(http_requests_total{job="shop",route="/api/checkout"}[24m]))` @ 16:16:00Z |
| Failure share | **18 %** | 278 / 1 548 |
| — of them during the 2-min outage | ≈ 149 (all checkouts) | `sum(increase(...status=~"5.."}[150s]))` @ 16:10:00Z |
| — of them unionpay on 1.1.0 | ≈ 129 | 278 − 149 |
| Duration | 22 min 04 s | deploy 15:52:30 → rollback 16:14:34 (`final-timeline.txt`) |
| Customers affected | every unionpay customer for 20 min, every customer for 2 min | LogQL by card, see Root cause |

**Error budget (SLO 99.5 % of checkouts succeed over 30 days):**

- Traffic: 1 548 checkouts / 24 min ≈ 64.5 checkouts/min → 30 days ≈ 2.79 M checkouts.
- Budget = 0.5 % ≈ **13 900 failed checkouts** (= 216 min of full outage).
- Spent: 278 failed checkouts ≈ 278 / 64.5 ≈ **4.3 min of full outage** → 4.3 / 216 ≈ **2.0 % of the monthly budget** in 22 minutes.
- At the peak the budget burned **15.3× faster** than allowed (`CheckoutErrorBudgetFastBurn`).

## Timeline (UTC)

| Time | Event | Evidence |
|---|---|---|
| 15:52:30 | **Deploy** payments 1.1.0 | `final-timeline.txt`; `changes(process_start_time_seconds{job="payments"}[1h])` = 4 restarts in the last hour |
| ~15:52:3x | **First error:** unionpay payment → payments 500 "currency KZT not supported by the new unionpay client", shop 502 | `{service="payments"} \| json \| level="ERROR" \| msg != "request"` (first line after the deploy) |
| 15:59:27 | **First alert = first useful alert:** `HighErrorRatio{job="payments"}` (page) — "payments: 10.58% of requests fail with 5xx" | webhook log; `ALERTS{alertname="HighErrorRatio"}` |
| 16:00:37 | `HighErrorRatio{job="shop"}` (page) — "shop: 3.538%" — a symptom of the same failure | webhook log |
| 16:07:32 | **Outage:** payments stopped; every checkout fails, shop logs "payments unreachable" | `final-timeline.txt`; `{service="shop"} \|= "payments unreachable"` |
| 16:08:42 | `TargetDown{job="payments"}` (page) — "payments is down" | webhook log; `up{job="payments"} == 0` |
| 16:09:23 | `CheckoutErrorBudgetSlowBurn` (ticket) — 7.8× | webhook log |
| 16:09:34 | payments started again — **still 1.1.0**, unionpay failures continue | `final-timeline.txt`; `changes(process_start_time_seconds{job="payments"}[1h])` |
| 16:11:58 | `CheckoutErrorBudgetFastBurn` (page) — 15.3×, pushed over 14.4 by the outage | webhook log; `ALERTS{alertname=~"Checkout.*"}` |
| 16:13:42 | `TargetDown` resolved | webhook log |
| 16:14:34 | **Rollback** to payments 1.0.0 — errors stop | `final-timeline.txt`; `checkout:error_ratio:rate5m` drops to 0 |
| [hh:mm:ss] | **Resolved:** `HighErrorRatio` and Checkout burn alerts RESOLVED | `docker compose logs -t webhook \| grep RESOLVED` |

## Detection

- **Which alert told us first?** `HighErrorRatio{job="payments"}` at 15:59:27, **7 minutes after the deploy**
  (`for: 5m` + 5-minute rate window + `group_wait: 30s`). It pointed at the right service and
  had the number in the text (10.58 %), so it was the first *and* the first useful alert.
- **Useful:** `HighErrorRatio{payments}` (the cause), `TargetDown{payments}` (the outage, 70 s after the stop),
  `CheckoutErrorBudgetFastBurn` (business impact, page).
- **Noise / duplicates:**
  - `HighErrorRatio{shop}` — the same incident seen from the caller; shop only forwards payments' 500 as 502.
  - `CheckoutErrorBudgetSlowBurn` and `FastBurn` during the outage — already explained by `TargetDown`, should be inhibited.
  - With the **old** starter rule `ErrorsDetected` the same night would have produced dozens of notifications
    (49 in 30 min in our Task 3 measurement, plus a repeat every minute) and the channel was muted — nobody would have reacted.
- **Late:** the fast-burn page fired only at 16:11:58 (19.5 min after the deploy). With 10 % errors the burn rate
  is ~20×, and the 1h window needs ~43 min to cross 14.4×; only the 2-minute outage (100 % errors) pushed it over.
  `SlowBurn` (ticket) came 17 min after the deploy.

## Root cause

**1. payments 1.1.0 cannot process unionpay payments in KZT.**
The new unionpay client in 1.1.0 rejects the currency KZT, and payments answers 500 for every unionpay card.
The shop treats any upstream error as "payment failed" and answers the customer 502.
Nothing in the release process tested unionpay + KZT before 100 % of traffic got the new version.

```promql
# who returns the errors and who causes them: shop 502 on /api/checkout, payments 500 on /api/pay
sum by (job, route, status) (rate(http_requests_total{status=~"5.."}[5m]))
```

```logql
# all failing payments are unionpay
sum by (card) (count_over_time({service="payments"} | json | status >= 500 [10m]))

# the error message, version 1.1.0 only
{service="payments"} | json | level="ERROR" | msg != "request"
# → "currency KZT not supported by the new unionpay client"

# one customer's request across both services
{service=~"shop|payments"} |= "<request_id>"
```

**2. The 2-minute outage** (payments stopped 16:07:32–16:09:34): with payments unreachable the shop had no fallback,
so every checkout failed with 502 "payments unreachable" (149 failures in 2.5 min).

```logql
{service="shop"} | json | path="/api/checkout" |= "payments unreachable"
```

**3. Recovery restarted the broken version.** `docker compose start` started the same 1.1.0 container,
so the unionpay failures continued for 5 more minutes until the rollback.

**Contributing factor — card numbers in logs.** payments 1.1.0 also writes the full `card_number` into every log line
(`{service="payments"} |~ "[0-9]{16}"`), now stored in Loki for 7 days (`retention_period: 168h`).

## What went well

- The new alerting (Task 3) worked: one clear page with the service name and the error ratio 7 min after the deploy,
  instead of a muted channel full of `errors!!!`.
- `TargetDown` caught the outage in 70 seconds.
- The request_id is propagated shop → payments, so one LogQL query showed the full story of a failed checkout
  and the exact error message in minutes.
- The SLO burn-rate alerts and the RED dashboard showed the business impact (budget spent) next to the technical signals.
- Rollback is one command and took 2 seconds.

## What went badly

- The release went to 100 % of traffic at once, with no canary and no test for unionpay + KZT.
- Detection took 7 minutes and the fast-burn page 19.5 minutes; a partial failure (10 % of customers) is "quiet"
  for ratio alerts, although for unionpay customers checkout was 100 % broken.
- The recovery after the outage restarted the bad version instead of rolling back; the rollback came 5 minutes later.
- Duplicate pages for one incident (payments + shop, burn alerts during TargetDown).
- No deploy markers on the dashboard — the link "errors started right after the deploy" had to be found by hand.
- Card numbers leaked into the logs.

## Action items

| # | Action | Type | Owner | Status |
|---|---|---|---|---|
| 1 | Canary release for payments (week 12): 5 % of traffic on the new version, automatic rollback if `HighErrorRatio` or the 5m burn rate rises | prevent / mitigate | <name> | todo |
| 2 | Contract test in CI: every card type (visa, mastercard, unionpay) × currency KZT against `/api/pay` | prevent | <name> | todo |
| 3 | Alert on errors **per card type** (`sum by (card)` from logs or a `card` label on a payments metric), so "one payment method is 100 % broken" pages in minutes | detect | <name> | todo |
| 4 | Alertmanager inhibition: while `TargetDown{job="payments"}` or `HighErrorRatio{job="payments"}` fires, suppress shop / checkout error alerts | detect | <name> | todo |
| 5 | Log redaction in payments: never log more than the last 4 digits of `card_number`; delete the affected Loki data | prevent | <name> | todo |
| 6 | Runbook + tooling: "after an outage of a freshly deployed service, roll back, don't just start it"; one-command rollback script | mitigate | <name> | todo |
| 7 | Deploy annotations on the ShopLab — RED dashboard (and `changes(process_start_time_seconds[…])` panel) | detect | <name> | todo |
| 8 | Graceful degradation in the shop: a clear "payment method temporarily unavailable" + retry instead of a generic 502 | mitigate | <name> | todo |

---

*Blameless: this postmortem describes how the system allowed a broken release to reach all customers and stay there
for 22 minutes — no test for the failing case, no canary, no per-payment-method alert, a recovery path that restarted
the bad version — not who deployed it.*
