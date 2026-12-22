# Grafana and PromQL

[Home](Home) · [Observability Stack](Observability-Stack) · [Health and Verification](Health-and-Verification) · [Operations and Troubleshooting](Operations-and-Troubleshooting)

Authoritative references:
[docs/observability.md](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/docs/observability.md) ·
[docs/promql-queries.md](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/docs/promql-queries.md) ·
[observability-dashboards skill](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/.opencode/skills/observability-dashboards/SKILL.md) ·
[observability-stack skill](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/.opencode/skills/observability-stack/SKILL.md) ·
[observability-verification skill](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/.opencode/skills/observability-verification/SKILL.md)

Local access after `make obs-up` and `make obs-urls`:

| Service | URL | Notes |
|---|---|---|
| Grafana | http://localhost:3000 | Login with `GRAFANA_ADMIN_USER` / `GRAFANA_ADMIN_PASSWORD` from `.env` (never commit credentials) |
| Grafana Explore | http://localhost:3000/explore | Select Prometheus, Loki or Tempo datasource |
| Prometheus | http://localhost:9090 | Graph/Table UI, `/targets`, `/alerts`, `/api/v1/*` |
| Tempo | http://localhost:3200 | `/ready`, `/api/search`, `/api/metrics/query_range` |

## Dashboards

All seven dashboards are provisioned as code from
`observability/manifests/*dashboard-configmap.yaml`. Open them directly at
`http://localhost:3000/d/<uid>` after `make obs-urls`.

| Dashboard | uid / direct link | Panels | Use it for |
|---|---|---|---|
| Stack Overview | [`patient-registration-overview`](http://localhost:3000/d/patient-registration-overview) | 23 | Pod readiness/restarts, Deployments, migration Job, PVCs, pod CPU/memory, Laravel HTTP/queue basics |
| PostgreSQL | [`patient-registration-postgres`](http://localhost:3000/d/patient-registration-postgres) | 15 | `pg_up`, connections, transactions/tuples, cache hit ratio, locks, deadlocks, WAL and DB size |
| Logs | [`patient-registration-logs`](http://localhost:3000/d/patient-registration-logs) | 9 | Loki log volume plus application/worker/Postgres/migration logs and errors |
| Traces | [`patient-registration-traces`](http://localhost:3000/d/patient-registration-traces) | 9 | OTel Collector spans/export failures and Tempo TraceQL trace tables |
| Golden Signals & SLO | [`patient-registration-golden-signals`](http://localhost:3000/d/patient-registration-golden-signals) | 16 | Availability, request rate, 5xx/4xx ratio, average latency by route, queue/job health, Deployment availability |
| Infrastructure & Capacity | [`patient-registration-infrastructure`](http://localhost:3000/d/patient-registration-infrastructure) | 18 | Node CPU/memory/disk/network, pod CPU/memory/throttling/limits, restarts, replicas, observability memory budget |
| Observability Stack | [`patient-registration-observability`](http://localhost:3000/d/patient-registration-observability) | 21 | Prometheus targets/TSDB/rules, OTel pipeline, Tempo metrics, stack pod readiness/memory, active alerts and down targets |

## Grafana datasources

Provisioned automatically with fixed UIDs:

| Datasource | Type | uid | Use |
|---|---|---|---|
| Prometheus | `prometheus` | `prometheus` | Metrics dashboards, Explore, Metrics Drilldown |
| Loki | `loki` | `loki` | Logs dashboards, Explore LogQL, traces-to-logs derived field |
| Tempo | `tempo` | `tempo` | Traces dashboard, Explore TraceQL, Traces Drilldown (TraceQL metrics) |

## Using Explore, Drilldown and the PromQL guide

- **Prometheus queries:** open http://localhost:9090 (Graph/Table), Grafana
  Explore with datasource `prometheus`, or a panel editor. Copy/paste
  ready-made queries from
  [docs/promql-queries.md](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/docs/promql-queries.md):
  service health/RED, queue/worker, Kubernetes workloads, capacity, PostgreSQL,
  traces, observability self-monitoring, alerts and gotchas.
- **Grafana Explore:** open http://localhost:3000/explore and select
  `prometheus`, `loki` or `tempo`; use split view to correlate logs/traces via
  the `TraceID` derived field.
- **Drilldown → Traces:** open Grafana → Drilldown → Traces with Tempo
  datasource and last 30m. Span rate and `histogram_over_time` views use Tempo
  TraceQL metrics (`/api/metrics/query_range`) and require the Tempo
  metrics-generator (`local_blocks` processor, enabled in
  `observability/tempo-values.yaml`). Plain trace search (`/api/search` in
  Explore/Traces dashboard) does not use the generator.
- **Grafana API checks** (credentials from `.env`): `/api/health`,
  `/api/search?type=dash-db`, `/api/dashboards/uid/<uid>`, and datasource
  proxy `/api/datasources/proxy/uid/<uid>/...`.

## Editing or adding dashboards

1. Create/edit `observability/manifests/<slug>-dashboard-configmap.yaml`:
   ConfigMap in namespace `observability`, label `grafana_dashboard: "1"`,
   data key `<uid>.json` with pretty JSON (`schemaVersion: 39`, unique panel
   `id`s, global datasource `{type: prometheus, uid: prometheus}`).
2. Register the manifest in the `obs-up` target of `Makefile` with
   `kubectl apply -f observability/manifests/... >/dev/null; \`.
3. Add the dashboard and its panel count to
   [docs/observability.md](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/docs/observability.md)
   and add reusable new queries to
   [docs/promql-queries.md](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/docs/promql-queries.md).
4. Validate: JSON parses, IDs/uids unique, every target runs successfully via
   Prometheus `query_range` and Grafana datasource proxy, `make obs-up` is
   idempotent, sidecar reloads dashboards (allow ~10-30s per new dashboard on
   re-runs; log shows `dashboards/reload: 200 OK`), and Grafana API reports the
   expected panel count.
5. See
   [observability-dashboards](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/.opencode/skills/observability-dashboards/SKILL.md)
   for conventions/checklist and
   [observability-verification](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/.opencode/skills/observability-verification/SKILL.md)
   for the live validation playbook.

## Key PromQL and TraceQL gotchas

- `or vector(0)` on a labeled metric adds an extra `{}` series with value `0`;
  aggregate first: `max(pg_up) or vector(0)` (not `pg_up or vector(0)`).
- Ratios/averages need `clamp_min(denominator, 1e-9)`; `0/0` yields `NaN`, and
  `or vector(0)` does not replace `NaN`.
- Binary operators match full label sets; use `scalar(max(...))` for
  `pg_settings_max_connections`.
- Laravel HTTP duration is a summary (`_sum` / `_count`, no buckets): only
  averages are possible, no `histogram_quantile`.
- Filter `connection="database"` for the worker queue; queue counters also
  carry a `connection="sync", queue="sync"` series.
- Scope labels: app `namespace="patient-registration"`, stack
  `namespace="observability"`, DB `datname="patient_registration"`; cAdvisor
  queries require `container!="", container!="POD"`.
- OTel Collector span metrics have no `_total` suffix
  (`otelcol_receiver_accepted_spans`, `otelcol_exporter_sent_spans`); failed
  export metric appears only after the first failure, so guard with
  `or vector(0)`.
- Expected-empty tables in a healthy stack (`ALERTS{alertstate=~"firing|pending"}`,
  `up == 0`, waiting reasons, OOMKilled, stuck queue) mean "no issue"; do not
  treat "No data" there as a broken panel.
- kind has no `/` filesystem mountpoint: use `mountpoint="/var"`; PVC usage comes
  from kube-state-metrics phase/requested storage. Loki and Alloy have no
  Prometheus scrape (`loki_*` / `alloy_*` metrics do not exist).
- Drilldown `empty ring` / `500 error finding generators`: enable the Tempo
  metrics-generator (`local-blocks`, `/tmp/tempo`, `/tmp/traces`) in
  `observability/tempo-values.yaml`; validate with
  `{nestedSetParent<0 && true && resource.service.name != nil} | rate() by(resource.service.name)`.
  The Tempo 2.9.0 `/status/ring` panic is a separate status-handler bug and
  does not block TraceQL metrics.

## When to use the guide vs a new panel

Use
[docs/promql-queries.md](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/docs/promql-queries.md)
for ad-hoc investigation, incident triage, Prometheus UI/Explore and
copy-paste queries. Create or extend a dashboard panel only for a signal needed
repeatedly as an operational view (thresholds, units, legends, layout). Keep
dashboards focused; do not invent percentiles from the Laravel summary.
