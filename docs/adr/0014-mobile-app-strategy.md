# ADR-0014: Mobile App Strategy

## Status
**Proposed — pending product decision.** Unlike the other ADRs in this
repo, this one records a recommendation and the trade-offs, not a
made decision. Nothing here is implemented or scaffolded until a human
explicitly accepts this ADR (or a revised version of it).

## Date
2026-08-23

## Context
Whether the product (README.md, CLAUDE.md section 1) is mobile-first
(the core action, media capture, and reminders being mobile-native
behaviors) is a product decision this ADR does not make. The current
architecture specifies only a web frontend (React + Next.js,
`docs/frontend-architecture.md`). Whether a native mobile app is in scope
changes several already-specified decisions: push notification delivery
(ADR-0011 already anticipates this via SNS fan-out to APNs/FCM), the
`{{media-service}}` capture UX (if applicable), and
`packages/shared-contracts` (would need to serve a third client, not two).

## Decision (proposed)
**If** a native mobile app is confirmed in scope, recommend **React
Native** over Flutter or two separate native codebases:
- Reuses TypeScript/Zod contracts from `packages/shared-contracts`
  (`docs/monorepo-tooling.md`) directly, rather than duplicating type
  definitions in Dart or Swift/Kotlin.
- Reuses a meaningful share of business/state logic (TanStack Query hooks,
  validation) with the Next.js frontend, reducing the surface two
  independent frontend codebases would otherwise duplicate.
- A dedicated `mobile-agent` and `.claude/skills/mobile-conventions/SKILL.md`
  would be added, following the same pattern as every other domain in
  CLAUDE.md section 5 — not created speculatively as part of this ADR
  since no scope decision exists yet.

**If** a native app is *not* in scope (e.g. a responsive/PWA web experience
is sufficient for the target user), the existing Next.js frontend spec
already covers this with no additional decision needed — see
`docs/frontend-architecture.md`.

## Considered Alternatives
- **Flutter** — strong single-codebase cross-platform story and good
  performance, but no code/type sharing with the existing
  TypeScript/Zod/Next.js stack; would mean maintaining validation and
  contract types twice (Dart + TypeScript).
- **Separate native (Swift/Kotlin)** — best possible platform-native UX,
  but doubles engineering surface for a project currently sized around a
  single team/agent-assisted workflow; likely disproportionate before
  product-market fit is established.
- **PWA only, no native app** — lowest cost, ships fastest, but weaker
  camera/media-capture UX for `{{media-service}}` and no reliable push
  notification delivery on iOS Safari (a real constraint for the reminder
  feature in ADR-0011). Reasonable if photo-based logging and push
  reminders are not core to the initial launch.

## Consequences (if accepted)
### Positive
- Meaningful contract/logic reuse with the existing web stack.
- `notification-service`'s SNS-based push design (ADR-0011) already
  anticopates a native client, so no rework needed there.

### Negative / Trade-offs
- A new client to test (`docs/testing-strategy.md` would need a mobile
  section, e.g. Detox for React Native E2E) and release (app store review
  cycles, a process with no equivalent in the web deploy pipeline in
  `docs/ci-cd-strategy.md`).
- A new agent (`mobile-agent`) and skill add to the surface every future
  architectural change needs to consider.

### Follow-up actions (only once accepted)
- Add `mobile-agent` to CLAUDE.md section 5 and `.claude/agents/`.
- Add `.claude/skills/mobile-conventions/SKILL.md`.
- Add an app-store release stage to `docs/ci-cd-strategy.md` and
  `docs/environments-and-promotion.md`.
- Add a mobile section to `docs/testing-strategy.md`.

## References
- `docs/frontend-architecture.md`
- `docs/monorepo-tooling.md`
- ADR-0011
