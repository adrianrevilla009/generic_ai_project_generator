# ADR-0015: Billing & Monetization

## Status
**Proposed — pending product/business decision.** This ADR records a
recommended approach and its architectural implications, not a made
decision. No `billing-service`, agent, or skill is created until a human
explicitly accepts this ADR (or a revised version) and confirms a business
model.

## Date
2026-08-23

## Context
Nothing in the current specification addresses monetization. This is a
legitimate gap only if the product intends to charge for anything
(subscription tiers, premium AI features, ads-free experience, etc.) — a
purely free product needs none of this. The decision matters
architecturally because it determines whether a new bounded context
(`billing-service`) and a payment processor integration are needed, and
because payment data handling has compliance implications
(`docs/data-protection-and-privacy.md`, PCI-DSS scope) distinct from the
health-adjacent personal data already handled carefully there.

## Decision (proposed, only if monetization is confirmed in scope)
- Introduce a dedicated **`billing-service`** (own bounded context, owned
  by a new `billing-agent`) rather than embedding subscription/payment
  logic in `identity-service` — keeps PCI-DSS-relevant surface isolated to
  one service, following the same isolation logic already applied to
  `notification-service` (ADR-0011).
- **Stripe** as the payment processor: Stripe Billing handles subscription
  lifecycle (trials, upgrades/downgrades, dunning for failed payments)
  without the project ever handling raw card data directly (Stripe.js /
  Stripe Elements tokenizes on the client), keeping the project **out of
  full PCI-DSS scope** (SAQ A eligibility) rather than in it.
- `billing-service` emits events (`SubscriptionActivated`,
  `SubscriptionCancelled`, `PaymentFailed`) that other services react to
  (e.g. `{{ai-assistant-service}}` gating a premium-tier feature) — never a
  synchronous "check if paid" call on every request, consistent with the
  event-driven pattern already used for cross-service reactions elsewhere
  in the system (CLAUDE.md section 2.4).

## Considered Alternatives
- **Paddle / LemonSqueezy (merchant-of-record)** — these act as the seller
  of record and handle sales-tax/VAT compliance globally, which Stripe
  Billing alone does not (Stripe Tax is a separate add-on). Worth
  reconsidering specifically if the product sells directly to consumers
  across many tax jurisdictions from day one; Stripe remains the default
  recommendation for a first launch given broader ecosystem maturity and
  documentation.
- **No payment processor abstraction, call Stripe directly from
  `identity-service`** — rejected per the Context above: mixes
  PCI-relevant surface into a service that also owns authentication,
  widening the blast radius of any billing-related incident or audit.
- **No monetization at all (fully free product)** — a completely valid
  outcome; if chosen, this ADR is simply rejected/closed with no
  architectural consequence, and no further action is needed.

## Consequences (if accepted)
### Positive
- Stripe.js tokenization keeps the project out of full PCI-DSS scope.
- Isolating billing logic in its own service keeps a compliance-sensitive
  surface small and auditable.

### Negative / Trade-offs
- A new service, agent, and skill to maintain.
- Subscription state becomes another thing `bff-service` aggregates for
  frontend screens (e.g. showing plan status), adding one more upstream
  dependency to that aggregation layer.

### Follow-up actions (only once accepted)
- Add `billing-agent` to CLAUDE.md section 5 and `.claude/agents/`.
- Add `.claude/skills/billing-conventions/SKILL.md` (webhook signature
  verification, idempotent webhook handling, dunning-event handling).
- Add `SubscriptionActivated`/`SubscriptionCancelled`/`PaymentFailed` to
  `docs/events-catalog.md`.
- Extend `docs/data-protection-and-privacy.md` with payment-data handling
  (even though Stripe holds the actual card data, subscription/billing
  history is still personal data).

## References
- `docs/data-protection-and-privacy.md`
- ADR-0011 (same isolation pattern applied to a compliance-sensitive
  concern)
