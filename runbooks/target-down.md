# Runbook: TargetDown

## What it means
Prometheus cannot scrape `{{ job }}` for 30 s: the service is down or unreachable.

## Check
```bash
docker compose ps
docker compose logs --tail 50 <service>
```

## Mitigate
```bash
docker compose start <service>
```
If payments is down, every checkout fails with 502 "payments unreachable".

## Escalate
Owner of the service, if it does not stay up after a restart.
