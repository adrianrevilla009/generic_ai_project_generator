# ADR-0020: Target Compliance Framework

## Status
**Proposed — pending product decision.** Which framework(s) actually
apply depends on your customers (enterprise B2B vs. consumer), your data
(health/financial/children's data or not — see
`docs/data-protection-and-privacy.md` section 0), and your market
(EU/GDPR, US/HIPAA, payments/PCI-DSS). Select and accept the applicable
rows below in `DOMAIN-SETUP.md` before treating any compliance claim in
this repo as more than "good practice aligned with common frameworks."

## Date
2026-08-23

## Context
`docs/security-and-compliance.md` and `docs/data-protection-and-privacy.md`
already specify strong practices (encryption, audit trails, consent,
crypto-shredding, SAST/SBOM). None of them are currently **mapped to a
named compliance framework's actual control list** — which matters
because "we follow good security practice" and "we can produce evidence
for a SOC 2 Type II audit" are different claims requiring different
artifacts (control ownership, evidence collection cadence, an actual
audit).

## Decision (proposed)
- **Baseline target: SOC 2 Type II (Security + Availability +
  Confidentiality trust service criteria)** as the default recommendation
  for a B2B SaaS product with no stronger regulatory driver — it is the
  framework most enterprise customers' procurement teams ask for first,
  and its control families (access control, change management, incident
  response, vendor management) are ones this repo already substantially
  implements as engineering practice.
- **Add HIPAA** if `docs/data-protection-and-privacy.md` section 0
  confirms the product handles US-based protected health information —
  this adds Business Associate Agreements with every vendor in
  `docs/vendor-risk-register.md` and stricter encryption-at-rest/audit
  requirements than SOC 2 alone.
- **Add PCI-DSS** only if the product directly handles cardholder data
  (card numbers, not just "has billing," per ADR-0015) — most products
  should instead delegate this entirely to a PCI-compliant payment
  processor (Stripe, etc.) and never touch raw card data, which keeps
  PCI-DSS scope to "self-assessment questionnaire A," not a full audit.
- **Add ISO 27001** only if a specific target market (EU enterprise,
  government contracts) requires it — its control set overlaps heavily
  with SOC 2, so treat it as an extension of the same evidence base, not
  a parallel compliance program.
- Map each framework's control families to the existing doc that
  implements it (see `docs/compliance-mapping.md`), rather than writing
  duplicate policy documents per framework — one set of engineering
  controls, multiple compliance narratives referencing the same evidence.

## Considered Alternatives
- **No formal compliance framework, "good practice" only** — acceptable
  for a pre-revenue/early-stage product with no enterprise customers yet,
  but revisit the moment a customer's procurement process asks for a SOC
  2 report or a security questionnaire — retrofitting evidence collection
  after 6 months of undocumented practice is far more expensive than
  starting the evidence trail from `identity-service`'s first
  implementation.
- **Pursuing every framework simultaneously from day one** — wasteful;
  SOC 2 alone covers the controls most customers ask for, and the
  marginal frameworks (HIPAA, PCI-DSS, ISO 27001) are only worth their
  overhead when a specific data type or market requires them.

## Consequences
### Positive
- Every security/privacy practice already in this repo has a place to be
  cited as evidence, rather than compliance being a separate retrofit
  project later.

### Negative / Trade-offs
- SOC 2 Type II specifically requires demonstrating controls operated
  effectively **over a period of time** (typically 6-12 months), not a
  point-in-time check — this means evidence collection (audit logs,
  access reviews, incident records) must start well before the first
  audit is scheduled.

### Follow-up actions
- Fill in `docs/compliance-mapping.md` once the target framework(s) are
  selected.
- Add "compliance evidence retention" as an explicit category in
  `docs/backup-and-disaster-recovery.md`'s retention table (audit logs
  specifically must survive at least the framework's required lookback
  window).
- `security-agent` treats any weakening of a control mapped to an active
  compliance framework as requiring not just human approval (already
  mandatory, CLAUDE.md section 7) but an explicit compliance-impact note
  in that approval.

## References
- `docs/compliance-mapping.md`
- `docs/security-and-compliance.md`
- `docs/data-protection-and-privacy.md`
- `docs/vendor-risk-register.md`
- ADR-0015 (billing — PCI-DSS trigger)
