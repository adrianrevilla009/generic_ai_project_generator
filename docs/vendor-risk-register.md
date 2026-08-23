# Vendor / Third-Party Risk Register

`docs/data-protection-and-privacy.md` section 3 requires a DPA before any
vendor processes real user data, and `docs/compliance-mapping.md` requires
BAAs for any vendor touching PHI under HIPAA. This document is the single
tracked register those requirements point to — without a register, "we
have a DPA with our vendors" is an unverifiable claim during an audit.

## Format per Vendor

```
### <Vendor name>
- Purpose: <what this vendor is used for, and which service integrates it>
- Data shared: <which data categories this vendor receives — reference
  docs/data-protection-and-privacy.md section 0/5's categories>
- Data processing agreement: <in place? date signed? link to the document>
- Data retention/training policy: <does the vendor retain submitted data?
  train on it? zero-retention tier available and used?>
- Compliance relevance: <which framework(s) from docs/compliance-mapping.md
  this vendor's agreement supports>
- Risk tier: Low | Medium | High (based on data sensitivity shared + how
  critical the vendor is to core function)
- Review cadence: <how often this entry is re-verified — annual minimum
  for any Medium/High tier vendor>
- Owner: <which agent/human is responsible for this vendor relationship>
```

---

## Registered Vendors (worked example — replace with your actual vendors)

### {{LLM Provider}} (e.g. used by `{{ai-assistant-service}}`)
- Purpose: {{RAG assistant response generation}}
- Data shared: {{user's own retrieved context, per docs/data-protection-and-privacy.md section 3}}
- Data processing agreement: {{status}}
- Data retention/training policy: {{document the provider's actual policy here — do not assume}}
- Compliance relevance: SOC 2 (vendor management control), HIPAA if applicable
- Risk tier: High (core-function-critical + processes user data directly)
- Review cadence: Annual, or on any provider policy change
- Owner: `ai-assistant-agent` (technical integration), `security-agent` (agreement review)

### AWS (infrastructure: EKS, RDS, S3, Secrets Manager, SES, SNS)
- Purpose: Core infrastructure hosting (CLAUDE.md section 2.9)
- Data shared: All operational data (infrastructure-level, not a
  third-party API integration in the usual sense, but still a vendor
  relationship requiring its own DPA/BAA depending on data sensitivity)
- Data processing agreement: AWS's standard DPA (accept as part of AWS
  account setup) — verify it covers the specific compliance framework
  selected in ADR-0020 (e.g. AWS's HIPAA-eligible services list, if PHI
  applies)
- Data retention/training policy: N/A (infrastructure provider, not a
  model-training concern)
- Compliance relevance: SOC 2, HIPAA (if applicable — verify only
  HIPAA-eligible AWS services are used for PHI)
- Risk tier: High
- Review cadence: Annual
- Owner: `infra-agent`, `security-agent`

### {{Payment Processor}} (only if ADR-0015 accepted)
- Purpose: {{Billing/payment handling}}
- Data shared: {{Ideally none — cardholder data should never reach this
  product's own infrastructure; verify the integration is tokenized/
  hosted-checkout, per docs/compliance-mapping.md section 3}}
- Data processing agreement: {{status}}
- Compliance relevance: PCI-DSS
- Risk tier: High
- Review cadence: Annual
- Owner: {{billing-service owner once ADR-0015 is implemented}}

---

## Ownership & Review

`security-agent` maintains this register and flags, during any
`/implementation-plan` that introduces a new external API integration,
whether a new vendor entry is required before the integration ships —
adding a new third-party dependency without a corresponding entry here is
treated as an incomplete implementation, not a follow-up task.
