---
description: Implementation conventions for multi-tenant data isolation and authorization, once ADR-0018 selects a tenancy option. Use whenever adding a new tenant-scoped table, query, or endpoint.
---

# Multi-Tenancy Conventions

Full rationale and option selection: ADR-0018. Day-to-day policy:
`docs/multi-tenancy.md`. This skill is the implementation checklist an
agent follows when actually writing tenant-scoped code — do not use this
skill (or implement anything tenant-scoped) until ADR-0018 is Accepted
with a specific option chosen.

## Before Adding Any Tenant-Scoped Table or Query

1. Confirm ADR-0018's chosen option (A/B/C) — the checklist below differs
   by option.
2. If Option A (no multi-tenancy): this skill does not apply — scope
   everything by `user_id` only, per the existing convention elsewhere
   in the codebase.

## Option B (Shared Schema) Checklist
- New table has a `tenant_id` column, `NOT NULL`, no default value (a
  missing tenant_id must fail loudly at insert time, never silently
  default to some value).
- `tenant_id` is the leading column in any composite index used for
  tenant-scoped lookups.
- Row-Level Security policy is added for the new table in the same
  migration that creates it — never a follow-up migration, since a
  window without RLS is a window with a possible cross-tenant leak.
- Every repository method touching this table sets the tenant context
  (`SET app.current_tenant_id`) from the authenticated request's token
  claim, never from a client-supplied parameter.
- A cross-tenant test is added: create data as tenant A, attempt to read
  it as tenant B via the same code path, assert empty/denied result.

## Option C (Schema/Database per Tenant) Checklist
- New tables are added to the shared migration history that is applied
  to every tenant schema/database identically — never a
  manually-diverging schema per tenant.
- Any query spanning tenants (for internal tooling/analytics) goes
  through the explicit export path defined in `docs/multi-tenancy.md`
  section 3, never a direct cross-schema join.
- Connection pool sizing accounts for concurrent-tenant activity
  realistically, not `(pool size) × (tenant count)` — verify this
  doesn't silently exhaust the database's max connections as tenant
  count grows.

## Testing Requirements (all options except A)
- Every tenant-scoped endpoint has the cross-tenant isolation test from
  `docs/authorization-model.md` section 4 — this is release-blocking per
  `docs/testing-strategy.md`, not optional coverage, regardless of how
  small the change is.
- Tenant provisioning/offboarding flows (`docs/multi-tenancy.md` section
  4) are tested end-to-end, including verifying offboarding actually
  removes/isolates all of a tenant's data, not just marks it inactive.

## Rules
- `tenant_id` (or the equivalent isolation key) is never accepted from
  request body or query parameters for authorization purposes — always
  derived from the validated token, per
  `docs/authorization-model.md` section 2.
- A code review or implementation review that cannot point to where
  tenant isolation is enforced for a new tenant-scoped path is treated
  as incomplete, not as an acceptable simplification to fix later.
- `security-agent` reviews every new RLS policy (Option B) or tenant
  provisioning script (Option C) with the same rigor as any other
  access-control change.
