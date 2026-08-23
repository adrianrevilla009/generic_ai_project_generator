---
description: How to document and test core domain-specific calculation/business-rule logic in {{PRODUCT_NAME}} (pricing, scoring, eligibility, TDEE/macros, or whatever your domain's equivalent is). This file is a meta-skill/template — replace section 2 with your actual formulas before implementing {{computation-service}}.
---

# Domain Calculation Conventions

Almost every product has at least one piece of core business logic whose
correctness matters more than the rest of the codebase — a pricing formula,
a risk score, an eligibility rule, a nutritional calculation. This skill
defines *how* such logic must be documented, versioned, and tested,
regardless of domain. Section 2 is a placeholder — fill it in with your
actual domain rules; do not leave it empty, an agent needs a documented
source of truth to implement against.

## 1. General Rules (domain-agnostic — keep these)

- **Cite the source.** Every formula must reference where it came from
  (a named method, a regulation, a published standard, or an explicit
  internal decision) directly in the docstring of the implementing
  function. If a different method is ever needed for a specific case,
  document that choice as an ADR before implementing it — never fork
  silently.
- **Traceability.** Every computed result must be traceable: store which
  formula version and which inputs produced it. This is a natural fit for
  an event-sourced model if the owning service uses one — see
  `.claude/skills/cqrs-event-sourcing/SKILL.md`.
- **No false precision.** If a result is an estimate, present it as such
  (a range, a margin, or explicit "estimate" framing) — never a single
  precise number implying certainty the calculation doesn't have.
- **Never silently reinterpreted as professional advice.** If the domain
  borders on medical, legal, or financial advice, every user-facing
  result must be framed as informational, not a diagnosis/professional
  recommendation, unless the product is explicitly built and licensed to
  provide that.
- **Test against known reference values.** Every formula implementation
  must have unit tests against independently verifiable reference values
  (published examples, regulatory worked examples, or a second
  independent implementation), to catch regressions. Mutation testing is
  recommended for this module specifically — see `docs/testing-strategy.md`
  section 4.
- **Recomputation is explicit, never a silent in-place update.** A stored
  computed value is recomputed (producing a new versioned event, not a
  silent write) when its inputs change *or* when a bug fix corrects the
  formula itself — in which case, document the correction and consider
  whether historical computed values should be reprocessed.

## 2. Your Domain's Calculations (replace this section entirely)

{{Document your actual formulas/business rules here: name each one, its
inputs, its source/justification, and any bounds or reference tables it
depends on. Example structure kept below from this template's original
nutrition-tracking instantiation, for reference only — delete it once you
have your own.}}

<details>
<summary>Worked example from the original instantiation (nutrition domain) — for reference only, delete when done</summary>

### TDEE (Total Daily Energy Expenditure)
Formula: Mifflin-St Jeor.
- Men: `(10 x weight_kg) + (6.25 x height_cm) - (5 x age) + 5`
- Women: `(10 x weight_kg) + (6.25 x height_cm) - (5 x age) - 161`

Multiply the result (BMR) by an activity factor (sedentary 1.2 through
extremely active 1.9).

### Macronutrient Repartition
- Protein: 1.6-2.2 g/kg of body weight (a range) for body-composition goals.
- Fat: minimum 20% of total calories.
- Carbohydrates: the remainder after protein and fat are fixed.

This example shows the expected level of detail and the "cite the
method + document exceptions as ADRs" pattern — apply the same rigor to
your own domain's rules.
</details>
