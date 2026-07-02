# CHECKLIST — Staging & Manual QA

> Run before promoting a change from staging to production. This is the human/agent gate that catches what tests can't.

## Deploy state
- [ ] The exact tagged commit intended for production is what's on staging (not a different build).
- [ ] Migrations applied cleanly on the production-parity engine; ran `up` and verified rollback (`down`).
- [ ] Feature flag is in its planned launch state.

## Functional QA (through the real UI)
- [ ] The **whole customer workflow** completes end to end — not just the changed screen (`AUDIT.md` layer 8).
- [ ] Happy path works.
- [ ] Empty states show the reason + next action.
- [ ] Error states are honest and offer a way forward.
- [ ] Loading states don't cause layout shift or dead ends.
- [ ] Edge cases: boundary values, large inputs, unusual but valid data.

## Cross-cutting
- [ ] **Tenant isolation:** as tenant A you cannot see or affect tenant B's data (`SECURITY.md`).
- [ ] Permissions: each role sees/does only what it should.
- [ ] No console errors; no failed network calls in the browser.
- [ ] Responsive/mobile if in scope; keyboard + contrast if user-facing (`UI.md`).

## Non-functional
- [ ] Performance within budget on production-like data — no N+1, no unbounded queries (`PERFORMANCE.md`).
- [ ] New endpoints authenticated, authorized, validated, rate-limited (`API.md`).
- [ ] Logs/metrics for the new behavior are actually emitting on staging.
- [ ] AI features (if any) return structured, validated output and don't auto-mutate SoT (`AI.md`).

## Sign-off
- [ ] Acceptance criteria from the requirement are met (`IMPLEMENTATION.md` stage 1).
- [ ] Rollback plan and rollback triggers are written down (`RELEASE.md`).
- [ ] QA sign-off recorded (who, when).
