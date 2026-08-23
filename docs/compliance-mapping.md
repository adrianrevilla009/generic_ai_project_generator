# Compliance Mapping

Full rationale for which framework(s) apply: ADR-0020. This document maps
each framework's control families to the existing engineering doc/practice
that implements it — the goal is one set of engineering controls,
referenced by multiple compliance narratives, never duplicate policy
documents per framework.

**Do not treat any row below as an active compliance claim until ADR-0020
is Accepted with specific frameworks selected.**

## 1. SOC 2 (Security, Availability, Confidentiality)

| Trust Service Criteria | Implemented by |
|---|---|
| Access control (logical & physical) | `docs/authorization-model.md`, `docs/secrets-management.md` (IRSA scoping) |
| Change management | CLAUDE.md section 6 (human-in-the-loop pipeline), `.claude/hooks/` guardrails |
| System monitoring | `docs/observability-slo.md`, `docs/observability-and-audit.md` |
| Incident response | `docs/incident-response.md` |
| Risk assessment & vendor management | `docs/vendor-risk-register.md` |
| Availability commitments | `docs/observability-slo.md` (internal SLOs), `docs/sla-and-contracts.md` (external commitments) |
| Confidentiality of data | `docs/data-protection-and-privacy.md`, `docs/secrets-management.md` |
| Backup & disaster recovery | `docs/backup-and-disaster-recovery.md`, `docs/disaster-recovery-runbook.md` |
| Vulnerability management | `docs/supply-chain-security.md` (SAST/DAST/container scan), `docs/code-quality.md` |

## 2. HIPAA (only if `docs/data-protection-and-privacy.md` section 0 confirms PHI)

| Requirement | Implemented by |
|---|---|
| Access controls & audit controls | `docs/authorization-model.md`, `docs/observability-and-audit.md` |
| Encryption at rest & in transit | `docs/secrets-management.md`, `docs/security-and-compliance.md` |
| Business Associate Agreements | `docs/vendor-risk-register.md` (every vendor touching PHI must have a signed BAA before use) |
| Breach notification | `docs/incident-response.md` (extend severity classification with a PHI-breach-specific notification clock) |
| Data minimization | `docs/data-protection-and-privacy.md` section 2 |

## 3. PCI-DSS (only if the product directly handles cardholder data — see ADR-0020)

| Requirement | Implemented by |
|---|---|
| Never store raw cardholder data | Delegate entirely to a PCI-compliant processor (Stripe or equivalent) — if this row can't be satisfied, PCI-DSS scope is far larger than SAQ-A and this needs its own ADR |
| Network segmentation | `docs/terraform-and-infrastructure.md` (VPC boundaries), `docs/containerization-and-orchestration.md` (NetworkPolicy) |

## 4. ISO 27001 (only if a specific market requires it — see ADR-0020)

Largely overlaps with the SOC 2 mapping above (ISO 27001's Annex A
controls map closely to SOC 2's trust service criteria). Add
ISO-specific gaps here only if a gap analysis against SOC 2's evidence
base identifies one — do not duplicate the SOC 2 table.

## 5. Evidence Collection

- Every control above must have **collectible evidence**, not just a
  policy statement — e.g. "access control" evidence is an actual,
  periodic access review log, not just the existence of
  `docs/authorization-model.md`.
- Evidence retention periods are defined in
  `docs/backup-and-disaster-recovery.md`'s retention table and must meet
  or exceed the selected framework's audit lookback window (typically
  6-12 months for SOC 2 Type II).
- `security-agent` is responsible for flagging, in any implementation
  review, when a change affects a control mapped above — not for
  collecting the evidence itself, which is an ongoing operational
  process, not a one-time engineering task.

## 6. Ownership & Review Cadence

Reviewed whenever ADR-0020 is revisited (new framework added) or a new
service is scaffolded that touches a mapped control family. `security-agent`
owns keeping this mapping current as the underlying docs evolve.
