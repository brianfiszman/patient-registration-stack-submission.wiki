# Local Development

The Patient Registration stack runs locally in two ways: **Docker Compose**
(container-only, fast) or **kind + Tilt** (Kubernetes development environment
with hot reload). The opt-in observability stack runs only on Kubernetes.

**Related:** [Home](Home) · [Quick Links](Quick-Links) ·
[Architecture](Architecture) · [Observability Stack](Observability-Stack) ·
[Operations and Troubleshooting](Operations-and-Troubleshooting) ·
[Health and Verification](Health-and-Verification).

Authoritative references:
[docs/kubernetes-dev.md](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/docs/kubernetes-dev.md) ·
[README.md](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/README.md) ·
[compose.yaml](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/compose.yaml) ·
[Makefile](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/Makefile).

## Workflows at a glance

| Workflow | Best for | Entry point | Kubernetes? | Observability? |
|---|---|---|---|---|
| Docker Compose | Quickest local run, app debugging with bind mounts | `make install` / `make up` / `make down` | No | No |
| kind + Tilt | Hot reload without rebuilds, migration ordering, probes, PVCs | `make dev-up` (Tilt foreground) | Yes, kind cluster `patient-registration` | Opt-in via `make obs-up` in a separate `observability` namespace |

Both workflows use the same app code (`backend/` Laravel 13 + queue worker,
`frontend/` React 19/Vite, PostgreSQL 17) and the same PostgreSQL database name
`patient_registration`. There is no Redis in either workflow; the Laravel queue
uses the `database` connection.

## Prerequisites

- Docker (running)
- Git
- For Compose: Docker Compose
- For Kubernetes: [kind](https://kind.sigs.k8s.io/), `kubectl`,
  [Helm](https://helm.sh/) 3+ and [Tilt](https://tilt.dev/)

On macOS with Homebrew:

```bash
brew install kind kubectl helm tilt-dev/tap/tilt
```

The `Tiltfile` calls `allow_k8s_contexts('kind-patient-registration')`, so
Tilt refuses any other Kubernetes context.

## Quick start

### Docker Compose

```bash
git clone https://github.com/brianfiszman/patient-registration-stack-submission.git
cd patient-registration-stack-submission
cp .env.example .env
make install
```

`make install` builds/starts all services (`docker compose up -d --build`),
runs migrations, and links public storage for document photos. Services:

| Service | URL / endpoint |
|---|---|
| Frontend | http://localhost:5173 |
| Backend API | http://localhost:8000 (`/up` health, `/metrics` for Prometheus) |
| PostgreSQL | `localhost:5434` (user/database defaults in `.env.example`) |

Compose writes application mail to `backend/storage/logs/laravel.log`
(`MAIL_MAILER=log`). Stop with `make down` (keeps the database volume) or reset
with `make reset` (deletes the database volume).

### kind + Tilt

```bash
make dev-up
```

`make dev-up` is the entry point:

1. `dev-cluster` creates the kind cluster `patient-registration` and namespace
   `patient-registration` if missing.
2. `dev-secrets` creates an untracked `.env` from `.env.example` if missing and
   generates `APP_KEY` if absent.
3. `tilt up` renders the Helm chart, builds development images on first use,
   runs the migration Job, then starts the workloads in dependency order.

Leave `make dev-up` running (foreground Tilt) and open:

| Service | URL / endpoint |
|---|---|
| Frontend (Vite + HMR) | http://localhost:5173 |
| Backend API | http://localhost:8000 (`/up` health, `/metrics`) |
| PostgreSQL | `localhost:5434` (forwarded by Tilt) |
| Tilt UI | http://localhost:10350 (while `make dev-up` runs) |
| Grafana / Prometheus / Tempo (opt-in) | http://localhost:3000 / `:9090` / `:3200` after `make obs-up` + `make obs-urls` |

Edit files under `backend/` or `frontend/` normally; changes are synced into
running pods without rebuilding images or recreating pods. Stop Tilt with
`Ctrl-C`, then:

```bash
make dev-down      # removes workloads, keeps database and storage PVCs
make dev-destroy   # removes the namespace and all persistent data
```

The opt-in observability stack is installed from a second shell with
`make obs-up`; use `make obs-urls` for foreground port-forwards (they exit when
a forwarded pod restarts; rerun the command). See
[Observability Stack](Observability-Stack) and
[Operations and Troubleshooting](Operations-and-Troubleshooting).

## Command reference

### Docker Compose

| Command | Purpose |
|---|---|
| `make install` | `docker compose up -d --build`, migrate, link public storage |
| `make up` / `make down` | Start/build or stop services; `down` keeps `pgsql-data` volume |
| `make reset` | Stop services and delete the database volume (`down -v`) |
| `make migrate` / `make fresh` | Run migrations / recreate schema |
| `make storage-link` | Link `storage/app/public` for document photos |
| `make logs` / `make ps` | Follow logs / show service status |
| `make check` | Backend + frontend quality gates (`backend-test`, `frontend-test`) |
| `make sync` | Pull both app subtrees from their upstream repositories |

### kind + Tilt

| Command | Purpose |
|---|---|
| `make dev-up` | Ensure cluster/`.env`, build images, run migrations, start Tilt (foreground) |
| `make dev-down` | Delete app Deployments/Services/ConfigMaps/Secrets; keep PVCs and completed Jobs |
| `make dev-destroy` | Delete the `patient-registration` namespace (PVCs + Jobs included) |
| `make dev-status` / `make dev-health` | Show pods/services/PVCs / pods + recent events |
| `make dev-logs SERVICE=backend` | Follow logs for `backend`, `worker`, `frontend` or `postgres` |
| `make dev-restart SERVICE=backend` | Restart one Deployment |
| `make dev-sh SERVICE=backend` | Open a shell inside one service |
| `make dev-migrate` | Run `php artisan migrate --force` manually in the backend pod |
| `make dev-cluster` / `make dev-secrets` | Create cluster+namespace / `.env`+`APP_KEY` only |

### Observability (opt-in, kind only)

| Command | Purpose |
|---|---|
| `make obs-up` | Context check, secrets, Helm releases and manifest/dashboard apply |
| `make obs-status` | Helm release status and observability pods/services |
| `make obs-urls` | Foreground port-forwards: Grafana `:3000`, Prometheus `:9090`, Tempo `:3200` |
| `make obs-down` | Remove the `observability` namespace only; app data untouched |

`make obs-check` refuses any context except `kind-patient-registration`.
Override forward ports with `OBS_GRAFANA_PORT`, `OBS_PROMETHEUS_PORT`,
`OBS_TEMPO_PORT`. Credentials are generated into untracked `.env`; the Secrets
`grafana-admin` and `postgres-exporter-datasource` are created by `make obs-up`.
Never commit `.env` or Secrets.

## Startup sequence (kind + Tilt)

Tilt `resource_deps` plus Kubernetes probes enforce the order; it is not just
documentation:

1. **PostgreSQL** — Deployment has TCP `pg_isready` startup, readiness and
   liveness probes (TCP only succeeds once the real Postgres server starts, not
   the socket-only init server).
2. **Migrations** — a Kubernetes Job runs `php artisan migrate --force` before
   the backend and worker resources are applied. If the Job fails, Tilt does not
   create/update the dependent Deployments.
3. **Backend and worker** — both depend on Postgres and the migration Job;
   the backend starts only after the Job completes and its `/up` probe passes.
4. **Frontend** — depends on the backend Deployment being healthy.

### Migration Job behavior

The Job name is `patient-registration-migrate-<10-char-digest>`, where the digest
is derived from the contents of every file in `backend/database/migrations/`:

- Unchanged migration files → same Job name → the completed Job is left alone;
  edits, reloads and restarts do not rerun migrations.
- New/edited migration files → new digest/name → Tilt creates the new Job, waits
  for completion, then prunes the old one.
- A failed migration stays failed and blocks updates to backend/worker until
  fixed.
- It is a plain Job (not a Helm hook) because Tilt renders with
  `helm template`, which omits hooks.

## Hot reload

Development images bake Composer/npm dependencies before copying source, so
normal source edits do not invalidate dependency layers.

| Service | Synced paths | Mechanism | Rebuild/rollout needed when |
|---|---|---|---|
| Backend | `app/`, `config/`, `database/`, `routes/`, `resources/`, `public/`, `bootstrap/app.php`, `bootstrap/providers.php`, `artisan` | Tilt `sync` copies files into the running container; `php artisan serve` reads files per request | `composer.json`/`composer.lock`, dev Dockerfile, or container config changes |
| Worker | Same as backend | Same `sync` plus Tilt `restart_process` supervisor restarts `queue:work` in place so long-lived workers load new code | Same as backend |
| Frontend | `src/`, `public/`, `index.html`, `vite.config.ts` | Tilt `sync` copies into `/app`; Vite detects changes and pushes an HMR update over its WebSocket on port 5173 | `package.json`/`package-lock.json`, dev Dockerfile, or container config changes |

- The worker uses its own image reference (`patient-registration-backend-worker`)
  so Tilt can attach a different live-update policy; it shares the same
  Dockerfile and build cache as the backend.
- `php artisan serve` runs with `--no-reload`: when a `.env` file exists, the
  serve command otherwise strips env vars outside its allowlist before spawning
  PHP, hiding ConfigMap/Secret `DB_*` variables. The mounted `.env` is static,
  so auto-reload is unnecessary.
- Dependency changes trigger a rebuild of only the affected image. Development
  Dockerfiles live in `dev/docker/`, outside the app subtrees.

## Persistence

Two PersistentVolumeClaims survive `make dev-down` → `make dev-up`:

- `patient-registration-postgres-data` — PostgreSQL data directory.
- `patient-registration-storage` — Laravel `storage/` shared by backend and
  worker, including uploaded document photos under `storage/app/public`.

`make dev-destroy` deletes the namespace and both claims. In Compose, the
`pgsql-data` Docker volume survives `make down` and is deleted by `make reset`.

## Configuration and secrets

- `charts/patient-registration/values.yaml`: environment-independent defaults.
- `charts/patient-registration/values-dev.yaml`: development overrides
  (logging to `stderr`, telemetry endpoint, storage size, dev image tags).
- `charts/patient-registration/templates/`: Deployments, Services, PVCs,
  ConfigMap, Secrets, migration Job.
- `.env` (git-ignored) is the local source of truth. `make dev-up` exports it;
  the Tiltfile passes `APP_KEY` (`app.key`) and `DB_PASSWORD`
  (`postgres.auth.password`) to Helm via `--set`; these are required and never
  committed.
- Non-secret Laravel variables mirror `compose.yaml` and render into the app
  ConfigMap. `APP_KEY` is mounted as a small `.env` file inside the container;
  the entrypoint sees the existing key and does not run `key:generate`.
- `make obs-secrets` / `make obs-up` add `GRAFANA_ADMIN_USER` and
  `GRAFANA_ADMIN_PASSWORD` to `.env` if missing. Refer only to variable names;
  never commit values.

## Key files

| Path | Role |
|---|---|
| `compose.yaml` | Docker Compose services (`pgsql`, `backend`, `worker`, `frontend`) |
| `Makefile` | `dev-*`, `obs-*` and Compose entry points |
| `Tiltfile` | Chart rendering, image builds, live-update sync, dependency graph, port-forwards |
| `charts/patient-registration/` | Helm chart and values (`values.yaml`, `values-dev.yaml`, `templates/`) |
| `dev/docker/backend.Dockerfile`, `dev/docker/frontend.Dockerfile` | Development images with dependencies baked in |
| `observability/` | Opt-in observability values, manifests and `AGENTS.md` |
| `docs/kubernetes-dev.md` | Detailed architecture, verification evidence and limitations |

## Limitations

- Single-node local kind cluster only; `patient-registration-storage` is
  `ReadWriteOnce` and shared by backend/worker (multi-node would need
  `ReadWriteMany` or pod affinity).
- The migration Job references the backend image, so a backend image rebuild can
  recreate the Job; `migrate --force` is idempotent and reports `Nothing to
  migrate` when the schema is current.
- The chart is for local development: no Ingress, TLS, external secret manager
  or production replicas.
- `make dev-up` and `make obs-urls` are foreground processes; stop Tilt with
  `Ctrl-C` before `make dev-down`.

## References

- [docs/kubernetes-dev.md](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/docs/kubernetes-dev.md)
  — architecture, startup sequence, verification evidence, limitations.
- [docs/observability.md](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/docs/observability.md)
  — observability architecture, runbook, hardening, troubleshooting.
- [docs/agent-context.md](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/docs/agent-context.md)
  — durable state, decisions, incidents.
- [AGENTS.md](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/AGENTS.md) and
  [observability/AGENTS.md](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/observability/AGENTS.md)
  — agent editing rules.
- Skills:
  [patient-registration-stack](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/.opencode/skills/patient-registration-stack/SKILL.md),
  [observability-stack](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/.opencode/skills/observability-stack/SKILL.md),
  [observability-verification](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/.opencode/skills/observability-verification/SKILL.md).
