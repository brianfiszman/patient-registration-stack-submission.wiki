# Observability Stack

[Home](Home) · [Architecture](Architecture) ·
[Grafana and PromQL](Grafana-and-PromQL) ·
[Health and Verification](Health-and-Verification) ·
[Operations and Troubleshooting](Operations-and-Troubleshooting) ·
[Authoritative runbook](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/docs/observability.md)

The observability stack is **opt-in** and runs in its own namespace on the
local kind cluster `patient-registration`. Everything is provisioned as code in
`observability/` and driven by `make obs-*`.

## Components and pinned versions

| Component | Chart / image | Role |
|---|---|---|
| kube-prometheus-stack (`obs`) | chart `96.9.1`, Prometheus `v3.17.0-distroless`, Grafana `13.4.0` | Prometheus, Grafana, kube-state-metrics, node-exporter, Prometheus Operator |
| postgres-exporter | chart `8.4.0`, `quay.io/prometheuscommunity/postgres-exporter:v0.21.1` | PostgreSQL connection, transaction, lock and DB-size metrics |
| Loki (`loki`) | chart `7.7.0`, `grafana/loki:3.6.11` | Logs, SingleBinary, ephemeral `emptyDir`, 48h retention |
| Grafana Alloy (`alloy`) | chart `1.17.0`, `grafana/alloy:v1.23.0` | DaemonSet tailing stderr/stdout from pods in `patient-registration` |
| OpenTelemetry Collector (`otel-collector`) | chart `0.185.0`, contrib image `0.167.0` | Receives OTLP traces from Laravel backend/worker, exports to Tempo |
| Tempo (`tempo`) | chart `1.24.4`, `grafana/tempo:2.9.0` | Trace storage, TraceQL search, metrics-generator `local-blocks`, 24h retention |

Pinned versions live in `Makefile` (`*_CHART_VERSION`) and per-component
values files in `observability/`. Sources:
[Metrics/Logs/Traces values and runbook](https://github.com/brianfiszman/patient-registration-stack-submission/tree/main/observability).

## Data pipelines

- **Metrics:** Prometheus scrapes kubelet/cAdvisor, kube-state-metrics,
  node-exporter, Grafana, Prometheus/operator, postgres-exporter, Laravel
  backend `/metrics`, Tempo and OTel Collector. Laravel exports HTTP counters
  and duration summary plus queue depth/processed/failed counters; PostgreSQL
  exporter supplies `pg_up`, connections, transactions, locks and WAL/DB size.
- **Logs:** Laravel backend/worker/migration use `LOG_CHANNEL=stderr`; Alloy
  tails every pod in `patient-registration` and ships to Loki. Logs carry trace
  context for trace-to-log correlation.
- **Traces:** backend HTTP requests and queue jobs export OTLP/HTTP spans to the
  OTel Collector, which forwards OTLP/gRPC to Tempo. Tempo search works over
  `/api/search`; TraceQL metrics (`| rate()`, `histogram_over_time`) are served
  by the metrics-generator.
- **Tempo metrics-generator (`local-blocks`):** required for Grafana Traces
  Drilldown and TraceQL metrics. `observability/tempo-values.yaml` enables
  `metricsGenerator.enabled: true` with `local_blocks`
  (`filter_server_spans: false`, `flush_to_storage: false`), storage
  `/tmp/tempo`, traces storage `/tmp/traces` and override processors
  `[local-blocks]`. It intentionally avoids remote-writing generator metrics to
  Prometheus. Without it, Drilldown returns `500 ... empty ring`.

## Provisioned datasources and dashboards

Grafana provisions three datasources with fixed UIDs: `prometheus`, `loki` and
`tempo`. Seven dashboards are provisioned as ConfigMaps labeled
`grafana_dashboard: "1"` and applied by `make obs-up`:

| Dashboard | UID | Panels |
|---|---|---:|
| Stack Overview | `patient-registration-overview` | 23 |
| PostgreSQL | `patient-registration-postgres` | 15 |
| Logs | `patient-registration-logs` | 9 |
| Traces | `patient-registration-traces` | 9 |
| Golden Signals & SLO | `patient-registration-golden-signals` | 16 |
| Infrastructure & Capacity | `patient-registration-infrastructure` | 18 |
| Observability Stack | `patient-registration-observability` | 21 |

Direct URLs and dashboard usage are in [Quick Links](Quick-Links) and
[Grafana and PromQL](Grafana-and-PromQL). A reusable guide of validated
PromQL queries lives in
[docs/promql-queries.md](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/docs/promql-queries.md).

## Alert rules

Prometheus evaluates five project-specific rules from
`observability/manifests/alert-rules.yaml` (Alertmanager is disabled in dev;
rules are visible in Prometheus):

- `PatientRegistrationMigrationJobFailed`
- `PatientRegistrationDeploymentUnavailable`
- `PatientRegistrationPodCrashLooping`
- `PatientRegistrationPodRestartingFrequently`
- `PatientRegistrationPostgresNotReady`

## Resource budget, storage and security

| Item | Value |
|---|---|
| Memory budget | <= 2 GB total working set including traces |
| Observed baseline | ~0.9-1.1 GiB for the `observability` namespace |
| Storage | Ephemeral `emptyDir` — no PVCs in `observability` |
| Retention | Prometheus 24h, Loki 48h, Tempo 24h |
| Grafana hardening | Sidecar `REQ_TIMEOUT=120`, `HEALTH_PORT`s `8084`/`8082`, Grafana requests `70m`/`192Mi`, limits `700m`/`640Mi` |
| Tempo hardening | `local-blocks` metrics-generator config above; Tempo requests `50m`/`128Mi`, limits `300m`/`384Mi` |
| Secrets | Grafana admin and postgres-exporter datasource secrets generated from untracked `.env` by `make obs-up`; never commit `.env` |

Per-component resource requests/limits and measured usage are documented in
[docs/observability.md](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/docs/observability.md#resource-budget).

## Known limitations and hard-won fixes

- **Grafana cold start:** installing bundled plugins and writing SQLite can
  exceed the sidecar default 10s timeout; the hardening above fixes it. Wait
  ~1-2.5 minutes for Grafana dashboards on a cold start and ~60-90s for
  Prometheus targets/rules on first install.
- **TraceQL Drilldown `empty ring`:** fixed by enabling the Tempo
  metrics-generator (`7a6b552`); see the config above.
- **Tempo `/status/ring` panic:** Tempo 2.9.0 status-handler bug, separate from
  metrics-generator/Drilldown. Use `/api/metrics/query_range` for TraceQL
  metrics validation.
- **`make obs-urls` exits on any port-forward death:** after a Tempo or Grafana
  pod restart, run `make obs-urls` again.
- **Ephemeral data:** `make obs-down`/`obs-up` clears Prometheus, Loki, Tempo and
  Grafana state. This is intentional for dev.
- **Tracing scope:** lightweight manual OTLP instrumentation for HTTP requests,
  SQL queries and queue jobs; no browser/frontend spans and SQL text is truncated.

## Commands

```bash
make obs-up       # install/upgrade metrics + logs + traces + rules/dashboards
make obs-status   # show Helm releases, pods and services
make obs-urls     # port-forward Grafana :3000, Prometheus :9090, Tempo :3200
make obs-down     # remove only the observability namespace; app data untouched
```

Validation steps live in [Health and Verification](Health-and-Verification);
troubleshooting in
[Operations and Troubleshooting](Operations-and-Troubleshooting); rules for
editing `observability/` in
[observability/AGENTS.md](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/observability/AGENTS.md).
