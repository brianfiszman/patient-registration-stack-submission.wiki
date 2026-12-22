# Agents and Memory

[Home](Home) · [Architecture](Architecture) ·
[Backlog and Projects](Backlog-and-Projects) ·
[Project memory](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/docs/agent-context.md)

This repository treats agent guidance, durable memory and reusable skills as
versioned project assets so context is not lost in chat sessions and mistakes
are not repeated.

## Entry points in the repository

| File | Purpose |
|---|---|
| [AGENTS.md](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/AGENTS.md) | Root rules: start here, source of truth, commands, workflow, conventions |
| [observability/AGENTS.md](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/observability/AGENTS.md) | Rules for `observability/`: single writer, manifest registration, live validation, hardening/budget, docs updates |
| [docs/agent-context.md](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/docs/agent-context.md) | Durable project memory: verified state, commit timeline, decisions, incidents/lessons, known issues, validation baseline and backlog links |
| [README.md](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/README.md) | Human quickstart and command overview |

For app-only work, load the standalone app guidance:
`patient-registration-backend/AGENTS.md` + `.opencode/skills/patient-registration-backend/SKILL.md`
and `patient-registration-frontend/AGENTS.md` +
`.opencode/skills/patient-registration-frontend/SKILL.md`. Changes under
`backend/`/`frontend/` belong upstream and arrive here via `make sync`.

## Skills in `.opencode/skills/`

| Skill | Load when |
|---|---|
| [patient-registration-stack](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/.opencode/skills/patient-registration-stack/SKILL.md) | Any stack change: Makefile, Compose, Tilt, Helm chart, docs, verification or coordination |
| [observability-stack](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/.opencode/skills/observability-stack/SKILL.md) | Operating/changing observability: `make obs-*`, Helm values, Grafana/Tempo/Loki/OTel ops, hardening, clean checkout |
| [observability-dashboards](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/.opencode/skills/observability-dashboards/SKILL.md) | Dashboard ConfigMaps, panels, PromQL/TraceQL queries, Drilldown, `docs/promql-queries.md` |
| [observability-verification](https://github.com/brianfiszman/patient-registration-stack-submission/blob/main/.opencode/skills/observability-verification/SKILL.md) | Live read-only validation, PASS/FAIL evidence, smoke checks, memory budget, release safety |

## Working agreement for parallel agents

1. **Scope + ownership first.** Assign each file to one writer. The author
   implements; the validator stays read-only against the live cluster; the
   release gate reviews the diff, checks docs/artifacts and pushes.
2. **Stay in the local kind context** (`kind-patient-registration`); preserve
   observability hardening and the < 2 GB memory budget.
3. **Validate live**, not just by reading code. Use
   [Health and Verification](Health-and-Verification) and the verification
   skill; report handoffs concisely (commit hash, files, evidence, pending).
4. **Keep context lean.** Grep targeted sections and inspect diffs instead of
   re-reading the full ~35 KB `docs/observability.md` or ~24 KB
   `docs/promql-queries.md`.
5. **Clean up and record.** Remove temporary jobs/namespaces/port-forwards;
   record intentionally long-running shells (`make dev-up`, `make obs-urls`).
   Update `docs/agent-context.md`, the relevant skill/AGENTS file and wiki
   pages after milestones/incidents; file follow-ups in
   [Backlog and Projects](Backlog-and-Projects).
6. **English only** in code, docs, issues and commits; never commit `.env`,
   credentials, tokens or generated artifacts. Do not touch a user's browser or
   secrets; use git/API tokens only through approved repository tooling.

## Memory maintenance checklist

After a milestone, incident or architectural decision:

- [ ] Update the affected wiki page in the GitHub Wiki (or add a new page and
      link it from Home and the sidebar).
- [ ] Update `docs/agent-context.md` with dated state/decision/lesson/known
      issue.
- [ ] Update the matching skill under `.opencode/skills/` if the lesson changes
      how agents should work; update `AGENTS.md` only for durable rules.
- [ ] Add or close GitHub issues in [Project #9](https://github.com/brianfiszman/projects/9)
      and sync the table in [Backlog and Projects](Backlog-and-Projects).
- [ ] Validate links, `git diff --check`, confirm no secrets and commit/push
      in English.

## GitHub Wiki repository

This wiki is a separate Git repository
(`https://github.com/brianfiszman/patient-registration-stack-submission.wiki.git`).
The repository `docs/` and `.opencode/skills/` remain authoritative for
detailed procedures; the wiki summarizes and links to them using absolute
GitHub URLs. Keep pages in English, one writer per page, and never include
credentials.
