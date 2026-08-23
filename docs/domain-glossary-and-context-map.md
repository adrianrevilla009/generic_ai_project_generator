# Domain Glossary & Bounded Context Map

Standard DDD artifacts this template was missing: a shared vocabulary
(ubiquitous language) and an explicit map of how the bounded contexts in
CLAUDE.md section 2.2 relate to each other. Both must be filled in as
part of `DOMAIN-SETUP.md` — an agent implementing any service should read
this document first to know the exact meaning of a term before writing a
single entity or event name that uses it.

## 1. Domain Glossary (Ubiquitous Language)

{{Fill in your domain's actual vocabulary. Every term used in an entity
name, event name, or API field across every bounded context must appear
here with one unambiguous definition — if two services would define the
same word differently, that is itself a signal the word needs
disambiguating (e.g. "Account" meaning a login credential in
`identity-service` vs. a billing account in a billing service are two
different terms, not one overloaded one).}}

| Term | Definition | Owning bounded context |
|---|---|---|
| `{{CoreEntity}}` | {{The primary thing users create/manage — e.g. "an Order", "a LogEntry", "a Claim"}} | `{{core-service}}` |
| `{{ComputedValue}}` | {{The derived value computed from CoreEntity data — e.g. "a Target", "a Score"}} | `{{computation-service}}` |
| `{{ReferenceItem}}` | {{An item in the reference/catalog data, if applicable}} | `catalog-service` |
| Tenant / Organization | {{Only if ADR-0018 selects multi-tenancy — the billing/access unit above an individual user}} | `identity-service` |
| User | An individual authenticated principal — never conflated with Tenant/Organization above | `identity-service` |

## 2. Bounded Context Map

Document the relationship type between each pair of bounded contexts that
communicate, using standard DDD context-mapping patterns. Not every pair
needs a relationship — only document ones that actually integrate.

| Upstream context | Downstream context | Relationship pattern | Notes |
|---|---|---|---|
| `identity-service` | every other service | **Shared Kernel** (the `user_id`/tenant identity concept) via **Open Host Service** (JWT claims validated at Kong) | `identity-service` never changes the token contract without an ADR (`docs/authorization-model.md`) |
| `catalog-service` | `{{core-service}}` | **Customer-Supplier** | `{{core-service}}` consumes catalog data as a customer; catalog-service's roadmap is somewhat influenced by what `{{core-service}}` needs, but catalog-service is not obligated to conform |
| `{{core-service}}` | `{{computation-service}}` | **Customer-Supplier** via published domain events | `{{computation-service}}` reacts to `{{core-service}}`'s events; it does not call back synchronously (CLAUDE.md section 2.2) |
| `{{media-service}}` (if applicable) | `{{core-service}}` | **Anticorruption Layer** | External vision/LLM provider concepts (confidence scores, provider-specific labels) are translated into `{{core-service}}`'s own domain vocabulary at the `{{media-service}}` boundary — `{{core-service}}` never sees a provider-specific type |
| `{{ai-assistant-service}}` (if applicable) | `{{core-service}}`, `{{computation-service}}`, `analytics-service` | **Conformist** | The assistant's retrieval layer conforms to the read models these services already publish, rather than requesting new integration points |
| Any external third-party API (payment processor, vision/LLM provider) | the owning service | **Anticorruption Layer** | Per `.claude/skills/resilience-patterns/SKILL.md` — the port abstraction (e.g. `RecognitionPort`) already enforces this at the code level; this row makes the DDD pattern name explicit |

## 3. How This Interacts with Section 2.2's Service Table

CLAUDE.md section 2.2 lists bounded contexts by their technical shape
(one service, one database). This document adds the *semantic*
relationships between them — which context's model is authoritative for
a shared concept, and which context has to adapt to the other. When the
two disagree (e.g. a service table entry implies two contexts are more
tightly coupled than their actual relationship pattern here suggests),
this document is the tiebreaker for architectural review, since it
reflects deliberate DDD analysis rather than just a service inventory.

## 4. Maintenance

Update this document in the same pull request that introduces a new
bounded context, a new cross-context integration, or a term whose meaning
would otherwise be ambiguous across two services. `architecture-agent`
checks new entity/event names against the glossary during
`/implementation-review` and flags any term used with a meaning that
doesn't match its glossary entry (or any new domain term introduced
without being added here).
