# Operations & Troubleshooting

Day-to-day lifecycle, long-running shells and the incident fixes we have
already paid for. Authoritative details live in
[docs/kubernetes-dev.md](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/docs/kubernetes-dev.md)
and
[docs/observability.md](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/docs/observability.md);
this page is the quick map.

**Related:** [Home](Home) · [Quick Links](Quick-Links) ·
[Local Development](Local-Development) · [Observability Stack](Observability-Stack) ·
[Health and Verification](Health-and-Verification) ·
[Grafana and PromQL](Grafana-and-PromQL) ·
[Agents and Memory](Agents-and-Memory).

## Environments and lifecycle

| Environment | Where it runs | Namespaces | Start / stop | Data behavior |
|---|---|---|---|---|
| Docker Compose | Local Docker Engine | none (containers) | `make install` (build/start + migrate + storage link), `make up`, `make down`, `make check` | Named Docker volume `pgsql-data`; `make reset` deletes it (`down -v`). |
| kind + Tilt dev stack | kind cluster `patient-registration`; kubectl context `kind-patient-registration` | `patient-registration` | `make dev-up` (foreground Tilt), `make dev-down` | PVCs and completed Jobs survive `dev-down`; `make dev-destroy` deletes the namespace and all data. |
| Observability add-on (opt-in) | Same kind cluster | `observability` | `make obs-up`, `make obs-down` | Ephemeral `emptyDir` only; `obs-down` removes the namespace, never touches app data. |

### Compose (Docker)

```bash
make install   # docker compose up -d --build + migrate + storage-link
make up        # start/build services
make down      # stop services, keep volumes
make check     # backend + frontend quality checks
```

Also available: `make migrate`, `make fresh`, `make reset`, `make storage-link`,
`make logs`, `make ps`, `make sync` (pull Git subtrees). Compose is the
container-only path; it does not use k8s, Tilt or the observability stack.
See [Local Development](Local-Development) for prerequisites and startup.

### kind + Tilt (Kubernetes dev)

```bash
make dev-up        # creates kind cluster + .env, builds images, runs migrations, starts Tilt (foreground)
make dev-status    # pods, services, PVCs
make dev-health    # pods + recent events
make dev-logs SERVICE=backend|worker|frontend|postgres
make dev-restart SERVICE=backend|worker|frontend|postgres
make dev-migrate   # manual php artisan migrate inside the backend pod
make dev-sh SERVICE=backend|worker|frontend|postgres
make dev-down      # removes app workloads, keeps PVC data and completed Jobs
make dev-destroy   # deletes the app namespace and persistent data
```

- Cluster/context: `make dev-cluster` creates the kind cluster if missing;
  `Tiltfile` calls `allow_k8s_contexts('kind-patient-registration')` so Tilt
  refuses any other context.
- App URLs: backend `http://localhost:8000` (`/up` health, `/metrics`),
  frontend `http://localhost:5173`, Postgres forwarded on `localhost:5434`.
- Migrations run in a `patient-registration-migrate-<digest>` Job before the
  backend/worker; a changed migration digest creates a new Job.
- Hot reload: Tilt syncs `backend/`/`frontend/` source into running pods; the
  worker process restarts in place on sync (`docker_build_with_restart`).

### Observability add-on (opt-in)

```bash
make obs-up        # obs-check + obs-secrets, Helm releases, ServiceMonitors/rules/dashboards
make obs-status    # Helm release status + observability pods/services
make obs-urls      # foreground port-forwards: Grafana :3000, Prometheus :9090, Tempo :3200
make obs-down      # removes observability namespace only
```

- `make obs-check` refuses to run unless the kubectl context is
  `kind-patient-registration` and that kind cluster exists.
- `make obs-up` creates Secrets `grafana-admin` and
  `postgres-exporter-datasource` from the untracked `.env`
  (`make obs-secrets` generates `GRAFANA_ADMIN_USER` /
  `GRAFANA_ADMIN_PASSWORD` if missing); never commit `.env` or Secrets.
- Override ports with `OBS_GRAFANA_PORT`, `OBS_PROMETHEUS_PORT`,
  `OBS_TEMPO_PORT`.
- Grafana has 7 dashboards (panels `23/15/9/9/16/18/21`). Dashboards and
  datasources are ConfigMaps in `observability/manifests/`, applied by
  `make obs-up`. Details: [Observability Stack](Observability-Stack).

## Long-running shells

- `make dev-up` (Tilt) and `make obs-urls` (port-forwards) intentionally run in
  the foreground and are often left running for the user. Do not kill them
  unless asked or required; when backgrounded, record who owns them and how to
  stop them (Ctrl-C; `make obs-down` also stops observability port-forwards).
- `observability/port-forward.sh` starts three `kubectl port-forward` processes
  and watches them; **if any single port-forward dies, the script kills the rest
  and exits**. A Tempo/Grafana/Prometheus pod rollout or restart therefore ends
  `make obs-urls`: simply run `make obs-urls` again once the pod is Ready.
- If ports are busy, find the stale listener (`lsof -nP -iTCP:3000 -sTCP:LISTEN`)
  or use the `OBS_*_PORT` overrides.
- Prometheus scrape/eval is `30s`; after `make obs-up` allow **~60-90s** for new
  ServiceMonitors/rules to be discovered/evaluated. On a Grafana cold start,
  allow **~1-2 minutes** for bundled plugin installation and sequential dashboard
  provisioning.

## Troubleshooting and known issues

| Symptom | Cause | Fix / validation |
|---|---|---|
| `Refusing to manage observability on context ...` or Tilt context guard | kubectl context is not `kind-patient-registration` | Run `kubectl config current-context`; switch to `kind-patient-registration` or create it with `make dev-cluster`. |
| Missing `APP_KEY` / `DB_PASSWORD` / Grafana password | untracked `.env` incomplete | Run `make dev-secrets` (APP_KEY, DB defaults) or `make obs-secrets` (Grafana credentials); inspect variable names in `.env` but never commit or paste values. |
| Grafana `"database": "failing"`, 404 dashboards, sidecar timeout/context-canceled logs | cold-start provisioning exceeds sidecar reload timeout while plugins install and SQLite is busy | Hardening is already in `observability/kube-prometheus-stack-values.yaml`: sidecar `REQ_TIMEOUT=120`, `HEALTH_PORT` `8084`/`8082`, Grafana `70m/700m` CPU and `192Mi/640Mi` memory. Wait 1-2 min; if wedged from old settings, delete the Grafana pod once and confirm sidecars log `POST ... reload: 200 OK`. |
| Dashboards/datasources not visible in Grafana | sidecars still syncing, or ConfigMap missing label/namespace | Wait 10-20s on re-runs (1-2 min cold); ConfigMaps need `grafana_dashboard: "1"` / `grafana_datasource: "1"` in `observability`; check `kubectl logs -n observability deploy/obs-grafana -c grafana-sc-dashboard` and `-c grafana-sc-datasources`. |
| Grafana Drilldown → Traces shows "No data"; Tempo returns 500 `... error finding generators: empty ring` | Tempo metrics-generator disabled or `local-blocks` override missing | Keep `observability/tempo-values.yaml` with `metricsGenerator.enabled: true`, `local_blocks` (`filter_server_spans: false`, `flush_to_storage: false`), `/tmp/tempo` + `/tmp/traces`, and `overrides.defaults.metrics_generator.processors: [local-blocks]`. Apply with `make obs-up`; generate traffic (`/api/patients`) and wait ~20-30s; test `GET /api/metrics/query_range` with a `rate()` TraceQL query. |
| `GET /status/ring` returns empty reply / Tempo logs panic | known separate Tempo 2.9.0 status-handler bug (`httpsnoop` nil pointer) | Does not block TraceQL metrics or Drilldown once the generator is enabled; validate `/api/metrics/query_range` instead and treat `/status/ring` as a known limitation. |
| `make obs-urls` exits unexpectedly | one port-forward died after a pod rollout/restart; script exits all | Re-run `make obs-urls`; ensure 3000/9090/3200 are free or override with `OBS_*_PORT`. |
| Prometheus target or rule shows `unknown` right after `make obs-up` | manifests are applied at the end; Prometheus reloads config and evaluates later | Wait ~60-90s; check ServiceMonitor label `release: obs`, service port names (`http` backend, `metrics` collector) and the Prometheus target page. |
| Prometheus target down / missing metrics | wrong ServiceMonitor selector/port or endpoint failure | Check `release: obs` label, port name, backend `/metrics` (or `kubectl exec`), ServiceMonitor `namespaceSelector`; verify Prometheus targets API. |
| No traces in Tempo | app OTel disabled/endpoint wrong, collector/Tempo unhealthy, or no recent traffic | Confirm `OTEL_ENABLED`, `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_SERVICE_NAME` in `patient-registration-config`; `kubectl logs -n observability deploy/otel-collector`; `curl http://localhost:3200/ready`; generate `/api/patients` traffic and search again. |
| No logs in Loki | app logging to file instead of stderr, Alloy not tailing, wrong namespace filter | Confirm `LOG_CHANNEL=stderr` in the dev ConfigMap, `kubectl logs` of the pod shows lines, check `kubectl logs -n observability ds/alloy`; query `{namespace="patient-registration"}`. Multi-line stack traces can appear as separate lines. |
| Observability memory approaching 2 GB | extra dashboards/rules/processes or retention growth | Query `sum(container_memory_working_set_bytes{namespace="observability",container!="",container!="POD"})/1024/1024`; keep the ~0.9-1.1 GiB baseline, avoid adding components/recording rules, keep ephemeral storage and retention. |
| Queue jobs stuck/failing or DB errors | worker failure, failed jobs, bad migration/connection | Check `laravel_queue_depth` / `laravel_queue_failed_jobs` on `/metrics`, worker logs (`make dev-logs SERVICE=worker`), and retry with `kubectl exec -n patient-registration deploy/patient-registration-backend -- php artisan queue:retry all`; inspect migration Job logs/events. |
| Test alert still firing after cleanup | `increase()` window lasts 10-15 minutes; Alertmanager is disabled | Wait out the window or delete test resources; verify `/api/v1/alerts` on Prometheus. Alerts exist only in Prometheus (no notifications). |
| `make obs-down` / namespace hangs terminating | Prometheus CR finalizer | Use `make obs-down` (deletes the Prometheus CR first while the operator runs, then uninstalls releases and deletes the namespace); inspect `kubectl get ns observability -o yaml` for stuck finalizers. |
| App data lost after restart | expected with `dev-destroy` / Compose `reset`; `dev-down` keeps PVCs | Use `make dev-down` to stop without deleting; `make dev-destroy` intentionally removes the namespace/PVCs; Compose `make reset` deletes the database volume. |

## Clean-checkout verification (summary)

For stack/observability changes, verify from a fresh clone and fresh kind
cluster before merging:

1. Commit/push the change, clone to a new directory and delete the local kind
   cluster (`kind delete cluster --name patient-registration`; destructive).
2. From the clone, `make dev-up` creates the cluster/`.env`, builds images, runs
   migrations in order and brings up Postgres/backend/worker/frontend (~80s);
   `curl -sf http://localhost:8000/up` returns 200.
3. `make obs-up` installs the stack from scratch (image pulls can take several
   minutes; cached images ~2 min). Wait ~60-90s for Prometheus targets/rules and
   1-2 min for Grafana dashboards on cold start.
4. Validate live: Grafana `database=ok`, 3 datasources and 7 dashboards with
   panel counts `23/15/9/9/16/18/21`; Prometheus 13/13 targets UP, 5 rules
   `health=ok`, 0 alerts; Tempo `/api/search` + TraceQL metrics query (`rate()`,
   `histogram_over_time`) return 200 with data; Loki query returns logs;
   observability memory < 2 GB.
5. A second `make obs-up` is idempotent (~7s, no pod restart); `make obs-down`
   removes only `observability` and leaves app pods/PVCs/migration Job intact.
   Record evidence in
   [docs/observability.md](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/docs/observability.md).

For the full checklists see [Health and Verification](Health-and-Verification)
and the
[observability-verification skill](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/.opencode/skills/observability-verification/SKILL.md).

## More detail

- Kubernetes lifecycle, hot reload, migrations and persistence:
  [docs/kubernetes-dev.md](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/docs/kubernetes-dev.md)
- Observability architecture, dashboards, alerts, hardening, known limitations:
  [docs/observability.md](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/docs/observability.md)
- Prebuilt PromQL/LogQL/TraceQL queries:
  [docs/promql-queries.md](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/docs/promql-queries.md)
- Durable decisions, incidents and state:
  [docs/agent-context.md](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/docs/agent-context.md)
- Editing rules for the observability directory:
  [observability/AGENTS.md](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/observability/AGENTS.md)
- Operating and verification skills:
  [observability-stack](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/.opencode/skills/observability-stack/SKILL.md),
  [observability-verification](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/.opencode/skills/observability-verification/SKILL.md)
