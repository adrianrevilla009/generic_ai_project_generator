# Sagas and Distributed Transactions

Full rationale: ADR-0019. This document is the living catalog of every
saga in the system — the cross-service equivalent of
`docs/events-catalog.md`, since a saga is defined by a chain of events
across multiple services, not a single service's schema.

## Format per Saga

```
### <SagaName>
- Trigger: <the initiating event/command and originating service>
- Style: Choreography | Orchestration
- Steps:
  1. <service> does <action> -> emits <EventName>
  2. <service> reacts to <EventName> -> does <action> -> emits <EventName>
  ...
- Compensations:
  - If step N fails after step M succeeded: <service> reacts to
    <FailureEvent> -> emits <CompensatingEvent> -> <service that did step M>
    reverses its effect.
- Idempotency: <how each step's consumer deduplicates>
- Observability: <correlation_id used to trace the full saga end-to-end>
```

---

## Planned Sagas (worked example — replace with your domain's actual
cross-service business transactions)

### {{CoreActionWithDownstreamEffects}}
*Example shape: a core write that must trigger a computed-value update
and a confirmation notification, where any downstream failure must not
leave the record silently un-reflected in the computed values.*

- Trigger: user performs the core action in `{{core-service}}`.
- Style: Choreography (3 steps — within the threshold in ADR-0019 for
  staying choreography-based rather than promoting to orchestration).
- Steps:
  1. `{{core-service}}` validates and records the action -> emits
     `{{EntityAction}}`.
  2. `{{computation-service}}` consumes `{{EntityAction}}` -> recomputes
     the affected derived value -> emits `{{ComputedTargetUpdated}}`.
  3. `notification-service` consumes `{{ComputedTargetUpdated}}` (if the
     change crosses a threshold worth notifying about) -> sends a push
     notification.
- Compensations:
  - If step 2 fails permanently (e.g. the computation is undefined for
    this input after retries are exhausted per
    `.claude/skills/resilience-patterns/SKILL.md`): `{{computation-service}}`
    emits `{{RecomputationFailed}}`; `{{core-service}}` consumes it and
    marks the action as "recorded, pending recomputation" in its read
    model, surfaced to the user rather than silently showing a stale
    computed value as current.
  - Step 3 has no compensation required — a failed/delayed notification
    is a degraded experience, not a data-consistency problem; it is
    retried per standard resilience patterns, not compensated.
- Idempotency: `{{computation-service}}`'s consumer deduplicates on
  `event_id`; recomputation itself is idempotent (recomputing from the
  same recorded actions twice yields the same result), so duplicate
  delivery is safe beyond the dedup check alone.
- Observability: `correlation_id` set at step 1, propagated through
  every subsequent event's metadata (CLAUDE.md section 2.3), letting a
  single trace reconstruct the full saga in Jaeger.

---

Add new sagas above this line as new cross-service business transactions
are introduced. Every saga listed here must also have its individual
events already documented in `docs/events-catalog.md` — this document
adds the *sequence and compensation* view on top, it does not replace the
per-event schema documentation.

## Ownership

`architecture-agent` reviews any new multi-step cross-service flow to
determine whether it constitutes an undocumented saga per ADR-0019's
definition (2+ services, ordered steps, an all-or-nothing business
outcome) before approving an `/implementation-plan` that introduces it.
