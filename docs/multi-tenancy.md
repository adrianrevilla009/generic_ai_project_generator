# Multi-Tenancy

Full rationale and option selection: ADR-0018. This document covers the
day-to-day engineering conventions once an option is selected — it is
written generically for whichever option `DOMAIN-SETUP.md` records, with
each section marked by which option(s) it applies to.

**Do not implement anything against this document until ADR-0018 is
Accepted with a specific option chosen** — it is Proposed by default.

## 1. Tenant Identification (Options B & C only)

- Every incoming request resolves a `tenant_id` exactly once, at the
  earliest possible point (token validation at Kong, or
  `identity-service` if resolved from a login flow), and propagates it
  through the same correlation metadata as `user_id`
  (`docs/authorization-model.md` section 2).
- A `tenant_id` is **never accepted from client-supplied request body or
  query parameters** for authorization purposes — only from the
  validated token. A client-supplied tenant identifier (e.g. in a URL
  path for readability) is cross-checked against the token's tenant, not
  trusted alone.

## 2. Data Isolation (Option B: shared schema)

- Every tenant-scoped table has a `tenant_id` column, `NOT NULL`, indexed
  as the leading column of any composite index used for tenant-scoped
  queries.
- **Postgres Row-Level Security (RLS)** is enabled on every tenant-scoped
  table as the enforcement backstop: the application sets the current
  tenant via `SET app.current_tenant_id` (or an equivalent session
  variable) at the start of each request's transaction, and RLS policies
  reject any row access outside that tenant — this catches a missed
  `WHERE tenant_id = ...` clause in application code before it becomes a
  data leak, rather than relying on code review alone.
- Every repository/adapter method that queries a tenant-scoped table is
  covered by the cross-tenant test category defined in
  `docs/authorization-model.md` section 4.

## 3. Data Isolation (Option C: schema/database per tenant)

- Tenant provisioning (creating a new schema/database, running its
  migration history) is itself a versioned, tested operation — never a
  manual one-off script. Document the provisioning flow in
  `docs/onboarding.md` once implemented.
- Connection pooling must account for N tenants each needing their own
  connection pool slice — size pools based on realistic concurrent-tenant
  activity, not `(pool size) x (tenant count)`, which does not scale.
- Cross-tenant reporting/analytics (if the product needs any aggregate
  view across tenants, e.g. for internal product analytics per ADR-0013)
  requires an explicit, documented data-export path out of each tenant's
  isolated store — never a direct cross-schema query from
  `analytics-service`, which would undermine the isolation this option
  exists to provide.

## 4. Tenant Lifecycle

- **Provisioning**: a new tenant's creation is itself a domain event
  (`{{TenantProvisioned}}`) that other services can react to (e.g.
  `{{computation-service}}` initializing tenant-level defaults).
- **Suspension**: a tenant can be suspended (e.g. for non-payment, per
  ADR-0015 once accepted) without deleting data — enforced as an
  authorization-layer check (`docs/authorization-model.md`), not a data
  deletion.
- **Offboarding/deletion**: follows the same right-to-erasure flow as
  individual user deletion (`docs/data-protection-and-privacy.md` section
  4), scoped to every row/schema/database belonging to that tenant. For
  Option C, this can be a physical schema/database drop (with the same
  human-confirmation guardrail as any destructive operation, CLAUDE.md
  section 7) rather than row-by-row deletion.

## 5. Testing Requirements

- Every new tenant-scoped feature includes the cross-tenant isolation
  test category from `docs/authorization-model.md` section 4 as part of
  its test plan, not as an afterthought — `qa-agent` blocks
  `/test-review` on a tenant-scoped change with no such test.
- Load testing (`docs/performance-testing.md`) for a multi-tenant product
  must include a "noisy neighbor" scenario: one tenant's high load must
  not degrade another tenant's SLO — if this can't be verified, document
  it as a known gap, not an assumed non-issue.

## 6. Ownership

`identity-agent` owns tenant identification and the provisioning/
offboarding lifecycle. `architecture-agent` reviews any new tenant-scoped
table or query path for isolation correctness. `security-agent` reviews
RLS policy changes (Option B) or provisioning automation (Option C) with
the same rigor as any other access-control change.
