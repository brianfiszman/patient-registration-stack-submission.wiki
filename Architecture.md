# Architecture Overview

[Home](Home) · [Local Development](Local-Development) ·
[Observability Stack](Observability-Stack) ·
[Repository docs: observability](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/docs/observability.md) ·
[Repository docs: Kubernetes dev](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/docs/kubernetes-dev.md)

## Repository layers

The stack repository wraps two vendored application subtrees with runnable
environments:

| Layer | Paths | Responsibility |
|---|---|---|
| Application | `backend/`, `frontend/` | Laravel 13 API + queue worker, React 19 + Vite client (synced from standalone repos via Git subtree) |
| Data | `compose.yaml`, kind PVCs | PostgreSQL 17 (`patient_registration` DB on host port `5434`), uploaded photos in Laravel storage |
| Docker Compose | `compose.yaml`, `Makefile` (`up/down/migrate/check/logs/sync`) | Simple local stack: frontend `:5173`, backend `:8000`, PostgreSQL `:5434` |
| Kubernetes dev | `charts/patient-registration/`, `Tiltfile`, `dev/docker/`, `Makefile` (`dev-*`) | kind cluster `patient-registration`, namespace `patient-registration`, Tilt hot reload, migration Job, PVCs for DB and storage |
| Observability (opt-in) | `observability/`, `docs/observability.md`, `Makefile` (`obs-*`) | Separate namespace `observability`: Prometheus/Grafana, kube-state-metrics, node-exporter, postgres-exporter, Loki/Alloy, OTel Collector/Tempo |
| Agent and docs | `AGENTS.md`, `observability/AGENTS.md`, `.opencode/skills/`, `docs/` | Rules, skills, memory, runbooks and agent guidance |

## Request, log and trace flow

```text
Browser ──► frontend :5173 (Vite HMR in kind)
                │  /api/patients
                ▼
        backend :8000 (php artisan serve, Laravel API)
           │                 │
     PostgreSQL        database queue ──► worker (queue:work)
     (PVC)                                  │ writes confirmation email to stderr log
           │                                │
           └── /metrics (Laravel HTTP/queue metrics) ──► ServiceMonitor ──► Prometheus
                                           │
Backend/worker OTLP traces ──► OTel Collector ──► Tempo (TraceQL search + metrics-generator local-blocks)
Pod stdout/stderr logs ──► Alloy ──► Loki
Prometheus scrapes kubelet/kube-state-metrics/node-exporter/postgres-exporter/Grafana/operator/Tempo/OTel
Grafana reads Prometheus, Loki and Tempo through provisioned datasources
```

- **HTTP path:** the React client calls the Laravel API; validation errors
  return `422`, successful patient creation persists to PostgreSQL, stores the
  JPG document photo on the shared storage PVC, and dispatches a queued
  confirmation email.
- **Queue path:** the worker consumes the database queue and writes the email
  to stderr/logs. W3C trace context propagates from the HTTP request into the
  queued job, so one trace contains backend spans and the worker's job span.
- **Metrics path:** Laravel exposes `/metrics` (HTTP counters/duration summary
  and queue counters); Prometheus scrapes it plus PostgreSQL, cAdvisor,
  kube-state-metrics, node-exporter and the observability components.
- **Logs path:** backend/worker/migration containers write to stderr; Alloy
  tails all `patient-registration` pods and pushes to Loki. Trace context is
  attached to log records for Loki↔Tempo correlation.
- **Traces path:** Laravel's lightweight OTLP exporter sends backend and worker
  spans to the OTel Collector, which exports to Tempo. Tempo's
  metrics-generator (`local-blocks`) powers TraceQL metrics and Grafana
  Traces Drilldown.

## Kubernetes dev startup sequence

`make dev-up` creates the kind cluster/namespace if needed, ensures `.env` has
an `APP_KEY`, then starts Tilt in the foreground. Tilt renders the Helm chart,
builds development images, syncs source changes into pods and enforces:

1. PostgreSQL Deployment ready (TCP probes).
2. Migration `Job` completes (its name includes a hash of migration files, so
   unchanged migrations do not re-run on restarts/edits).
3. Backend and worker Deployments become available.
4. Frontend Deployment is applied after backend readiness.

`make dev-down` deletes workloads but preserves the PostgreSQL and storage PVCs;
`make dev-destroy` removes the namespace and all persistent data. See
[Local Development](Local-Development) and the
[Kubernetes dev runbook](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/docs/kubernetes-dev.md).

## Observability topology

- Namespace `observability` is isolated from `patient-registration`.
  `make obs-down` must never touch app workloads, PVCs or the migration Job.
- All observability storage is ephemeral (`emptyDir`); retention is Prometheus
  24h, Loki 48h and Tempo 24h. Total working set must stay **< 2 GB** (observed
  ~0.9-1.1 GiB).
- Grafana sidecar provisioning hardening (`REQ_TIMEOUT=120`, distinct
  `HEALTH_PORT`s `8084`/`8082`, Grafana resources `70m/700m` CPU and
  `192Mi/640Mi` memory) prevents cold-start provisioning failures and must not
  be weakened without evidence.
- Access is through port-forwards: `make obs-urls` exposes Grafana `:3000`,
  Prometheus `:9090` and Tempo `:3200`; see [Quick Links](Quick-Links).

Detailed components, pinned versions, alert rules, budget and hardening are in
[Observability Stack](Observability-Stack).

## Repository conventions

- Application changes belong in the standalone repos and reach this repo via
  Git subtree (`make sync`); do not squash-merge subtree PRs.
- Keep documentation in English and preserve secret handling: `.env` is
  untracked and generated by `make dev-secrets` / `make obs-secrets`.
- Follow [Agents and Memory](Agents-and-Memory) for coordination, skills and
  durable project memory.

## Related pages

- [Local Development](Local-Development) — run the app and kind/Tilt environment
- [Observability Stack](Observability-Stack) — components, pipelines and limits
- [Grafana and PromQL](Grafana-and-PromQL) — dashboards and query guide
- [Health and Verification](Health-and-Verification) — live validation checks
- [Operations and Troubleshooting](Operations-and-Troubleshooting) — lifecycle and fixes
