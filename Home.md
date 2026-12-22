# Patient Registration Stack — Wiki

Welcome to the team wiki for the **Patient Registration** full-stack challenge:
a Laravel 13 API + queue worker, a React 19 client, PostgreSQL 17, and a full
opt-in observability stack for the local Kubernetes development environment.

> **New here?** Read [Local Development](Local-Development) to run the stack,
> then [Architecture](Architecture) for how everything fits together. Looking
> for a URL or dashboard? Jump straight to [Quick Links](Quick-Links).

## Start here

| I want to... | Go to |
|---|---|
| Run the app locally (Docker Compose or kind + Tilt) | [Local Development](Local-Development) |
| Understand the repo layout, request flow and observability topology | [Architecture](Architecture) |
| See metrics, logs, traces, alerts, budgets and hardening | [Observability Stack](Observability-Stack) |
| Open Grafana dashboards or use PromQL/TraceQL queries | [Grafana and PromQL](Grafana-and-PromQL) |
| Verify the stack is healthy or sign off a change | [Health and Verification](Health-and-Verification) |
| Fix a broken environment or understand known issues | [Operations and Troubleshooting](Operations-and-Troubleshooting) |
| Find every local URL, dashboard link, GitHub issue and project | [Quick Links](Quick-Links) |
| Work as an agent: skills, memory, rules and team protocol | [Agents and Memory](Agents-and-Memory) |
| See what we are working on next | [Backlog and Projects](Backlog-and-Projects) |

## What is in this repository

The stack repository is the distribution and orchestration layer around the two
standalone application repositories (vendored with Git subtree):

| Path | What it holds |
|---|---|
| `backend/` | Laravel API, migrations, queue worker, tests (upstream: `patient-registration-backend`) |
| `frontend/` | React + TypeScript + Vite client (upstream: `patient-registration-frontend`) |
| `compose.yaml`, `Makefile` | Docker Compose quickstart and shared quality/dev commands |
| `charts/patient-registration/`, `Tiltfile`, `dev/docker/` | kind + Tilt Kubernetes development environment with hot reload |
| `observability/` | Opt-in Prometheus/Grafana, Loki/Alloy, OTel Collector/Tempo stack and dashboards |
| `docs/` | Authoritative runbooks, PromQL guide, Kubernetes dev reference and agent memory |
| `.opencode/skills/` | Reusable playbooks loaded by AI agents before changing the stack |

## Source-of-truth documents (in the repository)

- [README.md](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/README.md) — quickstart and command overview
- [docs/observability.md](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/docs/observability.md) — observability architecture, runbook, verification evidence and limitations
- [docs/promql-queries.md](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/docs/promql-queries.md) — prebuilt PromQL query guide validated against the live stack
- [docs/kubernetes-dev.md](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/docs/kubernetes-dev.md) — Kubernetes/Tilt environment architecture and hot reload details
- [docs/agent-context.md](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/docs/agent-context.md) — durable project memory: current state, decisions, incidents and known issues
- [AGENTS.md](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/AGENTS.md) and [observability/AGENTS.md](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/observability/AGENTS.md) — agent rules and directory conventions

## Repositories, issues and projects

- **Stack repository:** https://github.com/brianfiszman/patient-registration-stack-submission
- **Issues:** https://github.com/brianfiszman/patient-registration-stack-submission/issues
- **Active backlog (Project #9):** https://github.com/brianfiszman/projects/9
- **Standalone backend:** https://github.com/brianfiszman/patient-registration-backend
- **Standalone frontend:** https://github.com/brianfiszman/patient-registration-frontend

These links, plus all local service/dashboard URLs and the open backlog items,
are collected in [Quick Links](Quick-Links).

## How this wiki is maintained

- GitHub Wiki is the human-facing encyclopedia; the repository `docs/` and
  `.opencode/skills/` remain authoritative for detailed procedures. Wiki pages
  summarize and link back to them.
- Pages use Markdown in English, one topic per page, with links between pages
  by page name (for example `[Architecture](Architecture)`).
- Keep it current: when a decision, incident or workflow changes, update the
  relevant wiki page and
  [docs/agent-context.md](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/docs/agent-context.md).
  Track follow-ups in [Backlog and Projects](Backlog-and-Projects).
- Never put credentials or `.env` values in the wiki. Mention variable names
  only (`GRAFANA_ADMIN_USER`, `GRAFANA_ADMIN_PASSWORD`, `APP_KEY`, etc.).
- While several agents work in parallel, one writer owns each page; validate
  links before pushing.
