# Onboarding

A practical "start here and actually get productive" runbook, distinct
from `README.md` (which maps the repository) and `CLAUDE.md` (which
defines the rules). This document is for a new human contributor or a
fresh Claude Code session that has never touched this repo before.

## 1. For a New Human Contributor

1. Read `README.md`, then `DOMAIN-SETUP.md` (if any `{{PLACEHOLDER}}`
   still exists in the repo, the project hasn't been instantiated yet —
   stop and finish that first), then `CLAUDE.md` in full — it is the
   single source of truth and everything else assumes you've read it.
2. Read `docs/domain-glossary-and-context-map.md` — every domain term
   used elsewhere assumes this vocabulary.
3. Set up the local environment: {{once `docker-compose.yml` and
   `.env.example` exist per the pipeline in CLAUDE.md section 6, document
   the actual setup steps here — clone, copy env file, `docker-compose
   up`, run migrations, etc.}}
4. Read the ADRs in `docs/adr/` in order — they explain *why*, not just
   *what*, and reading CLAUDE.md without them means missing the
   reasoning behind non-obvious choices (e.g. why RabbitMQ over Kafka,
   why no service mesh).
5. Pick a small, well-scoped first task and run it through the full
   human-in-the-loop pipeline (CLAUDE.md section 6) once, end to end,
   before taking on anything larger — the pipeline itself has a learning
   curve independent of the codebase.

## 2. For a Fresh Claude Code Session / New Agent

An agent starting cold on this repo (no prior conversation history)
should, before writing any plan:
1. Read `CLAUDE.md` in full.
2. Read the specific agent definition file in `.claude/agents/` matching
   the task at hand, and every skill it references.
3. Check `docs/project-status-tracking.md` (or run `/project-status`) to
   understand what is actually implemented versus still just specified —
   CLAUDE.md section 14 makes clear the spec and the implementation are
   not the same thing, and this is easy to forget mid-session.
4. Check `docs/domain-glossary-and-context-map.md` before introducing any
   new entity, event, or field name, to avoid inventing a synonym for an
   already-defined term.
5. Never skip a human-in-the-loop gate (CLAUDE.md section 6) because a
   session is "just exploring" — exploration that produces a plan or a
   diff is still subject to the same gates once it becomes a real
   change.

## 3. Common First-Task Pitfalls

- Implementing against a placeholder (`{{core-service}}`, etc.) literally
  instead of stopping to ask which real service it maps to —
  `DOMAIN-SETUP.md` must be complete before this can't happen.
- Assuming CQRS/event sourcing for a service where CLAUDE.md section 2.3
  doesn't mandate it — check the section before assuming the pattern
  applies uniformly.
- Writing an authorization check as an afterthought rather than as an
  explicit step in the command/query handler — see
  `docs/authorization-model.md` section 3.
- Introducing a cross-service call chain without checking whether it
  constitutes an undocumented saga per
  `docs/sagas-and-distributed-transactions.md`.

## 4. Where to Ask

{{Fill in for your actual team — a Slack channel, a GitHub Discussions
board, or "ask the human maintainer directly" for a solo project. Do not
leave this section blank; a new contributor with no clear escalation
path defaults to guessing, which this entire specification exists to
prevent.}}

## 5. Ownership

Kept current by whoever last onboarded using it — if a step in this
document was wrong or missing when you followed it, fixing this document
is part of finishing the onboarding, not a separate follow-up task.
