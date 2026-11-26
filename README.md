# lab14-incidents — Observability: incidents, alerts, SLOs and logs

**Variant:** A  **Student:** <name>

ShopLab: two Flask services (`shop`, `payments`), a traffic generator, Prometheus, Alertmanager,
Loki, Alloy and Grafana — all in Docker Compose.

## Start

```bash
docker compose up -d --build
docker compose ps                  # 9 services, all Up
docker compose logs -f webhook     # alert notifications
```

| Tool | URL |
|---|---|
| Prometheus | http://localhost:9090 |
| Alertmanager | http://localhost:9093 |
| Grafana (dashboard "ShopLab — RED" in folder lab14) | http://localhost:3000 |
| Loki API | http://localhost:3100 |

## Release / rollback of payments

```bash
PAYMENTS_VERSION=1.1.0 docker compose up -d payments   # deploy 1.1.0
docker compose up -d payments                          # roll back to 1.0.0
```

## What is where

| Path | Content |
|---|---|
| `app/` | the services and the traffic generator |
| `monitoring/rules.yml` | `TargetDown`, `HighErrorRatio` (replaces the starter `ErrorsDetected`), checkout SLO recording rules and burn-rate alerts |
| `monitoring/alertmanager.yml` | grouping by `alertname, job`, `repeat_interval: 4h` |
| `dashboards/shoplab.json` | ShopLab — RED dashboard, provisioned automatically |
| `runbooks/` | one runbook per alert |
| `REPORT.md` | Tasks 1–5: queries, screenshots, answers |
| `POSTMORTEM.md` | Final Challenge |

## Stop

```bash
docker compose down
docker image rm shoplab-app:1
```
