## Summary

<!-- What does this change do, and why? One or two sentences. -->

## Link to plan

<!-- Link to the /implementation-plan and /test-plan output this PR
implements, or the ADR if this is an architectural change. Every non-trivial
PR should trace back to an approved plan per CLAUDE.md section 6. -->

- Implementation plan:
- Test plan:
- Related ADR (if any):

## Checklist (CLAUDE.md section 6 gates)

- [ ] Implementation plan approved by a human
- [ ] Test plan approved by a human
- [ ] `/implementation-review` run and findings addressed
- [ ] `/test-review` run — tests assert real behavior, coverage/mutation thresholds met
- [ ] No hook-guarded action bypassed (no direct `terraform apply`, no destructive migration, no forced push)
- [ ] Docs updated if this changes an API (`docs/api-catalog.md`), an event (`docs/events-catalog.md`), or an ADR-level decision
- [ ] `STATUS.md` updated per `docs/project-status-tracking.md` if this changes implementation state

## Risk / blast radius

<!-- Which services/consumers are affected? Any migration, event schema
change, or infra change? Call out anything a reviewer should scrutinize
more closely. -->

## Screenshots / evidence (if applicable)
