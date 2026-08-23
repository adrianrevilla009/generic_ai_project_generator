# ADR-0018: Multi-Tenancy Strategy

## Status
**Proposed — pending product decision.** Like ADR-0014 and ADR-0015, this
ADR cannot be resolved by the template itself: whether {{PRODUCT_NAME}} is
single-tenant (one account = one user/household, e.g. a consumer app) or
multi-tenant (one account = one organization with many users, e.g. a B2B
SaaS product) is a product decision, not an engineering one. **This must be
answered explicitly in `DOMAIN-SETUP.md` before `identity-service` is
implemented** — retrofitting tenancy after the write models exist is far
more expensive than deciding it up front.

## Date
2026-08-23

## Context
Every hexagonal service in this project has its own database (CLAUDE.md
section 2.5). Whether that database's tables need a `tenant_id`/
`organization_id` column on every row, whether authorization checks
(`docs/authorization-model.md`) are scoped per-user or per-organization,
and whether a support/billing feature needs to operate "on behalf of a
tenant" all depend on this decision. Left undecided, agents will guess
inconsistently across services.

## Decision (proposed — select one when instantiating)

**Option A — No multi-tenancy (single-tenant per account).** Every row is
scoped by `user_id` only; there is no organization/tenant concept above
the individual account. Simplest model; correct default if the product is
consumer-facing (B2C) with no concept of teams or shared data. This was
the default assumption in this template's original nutrition-tracking
instantiation.

**Option B — Shared-schema multi-tenancy (`tenant_id` column).** Every
tenant-scoped table gets a `tenant_id` (or `organization_id`) column,
enforced at the ORM/repository layer (never trusted from client input —
derived from the authenticated session, per
`docs/authorization-model.md`). Row-Level Security (Postgres RLS) is the
enforcement backstop, not just an application-layer `WHERE` clause, so a
missed filter in one code path cannot leak cross-tenant data. Cheapest
operationally (one database per service, same as today), the default
recommendation if the product is B2B SaaS without a specific isolation
requirement.

**Option C — Schema-per-tenant or database-per-tenant.** Strongest
isolation (a tenant's data physically cannot leak into another tenant's
queries), but multiplies operational cost (migrations run per-tenant
schema/database, connection pooling gets harder, `docs/backup-and-disaster-recovery.md`'s
RPO/RTO math changes per tenant). Only justified by a specific
compliance/contractual requirement (e.g. a named enterprise customer
requiring physical data isolation) — document that specific requirement
here if this option is chosen, not "more isolation is generally better."

## Considered Alternatives
Covered above as Options A/B/C — this ADR's alternatives *are* its
options, since the decision is which one applies to this product, not
whether to consider alternatives to a single default.

## Consequences
### Positive (of resolving this explicitly, regardless of which option)
- `identity-service`'s data model, every other service's row-scoping
  convention, and `docs/authorization-model.md`'s permission checks are
  all consistent from the first implementation plan, not retrofitted.

### Negative / Trade-offs
- Whichever option is NOT chosen becomes materially more expensive to
  switch to later, once real tenant data exists — this is a
  measure-twice-cut-once decision, unusually front-loaded compared to
  most ADRs in this repo (most of which explicitly favor deferring
  decisions until measured need, per ADR-0012's pattern). Tenancy is the
  deliberate exception to that general bias.

### Follow-up actions
- Once selected, update `CLAUDE.md` section 2.5 (Database Strategy) to
  state the chosen row-scoping convention explicitly.
- If Option B or C: add tenant-isolation test cases (cross-tenant query
  attempts, expected to fail/return empty) as a mandatory category in
  `docs/testing-strategy.md` for every service handling tenant-scoped
  data.
- If Option C: add tenant provisioning/deprovisioning as an explicit
  operational runbook in `docs/disaster-recovery-runbook.md` and
  `docs/onboarding.md`.

## References
- `docs/authorization-model.md`
- `CLAUDE.md` section 2.5
- ADR-0014, ADR-0015 (same "proposed, pending product decision" pattern)
