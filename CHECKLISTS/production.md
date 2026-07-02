# CHECKLIST — Production Deploy

> Run at the moment of production release. Approval required first (`CLAUDE.md` §3).

## Immediately before
- [ ] Human approval to deploy obtained.
- [ ] Staging checklist fully passed (`CHECKLISTS/staging.md`).
- [ ] CI green on the exact tagged commit being deployed.
- [ ] Rollback command/steps written and ready to paste.
- [ ] Rollback triggers agreed (error %, latency, error signature, success metric) (`RELEASE.md`).
- [ ] Someone is assigned to watch the deploy and owns the rollback decision.

## Deploy
- [ ] Deploy the **same tagged commit** that passed staging.
- [ ] Run migrations (additive; contract steps deferred to a later release) (`DATABASE.md`).
- [ ] Feature flag set to its launch state (off / small ramp for risky changes).

## Immediately after
- [ ] Production **smoke test** passes: auth, core workflow, health endpoints.
- [ ] Error rate at/near baseline.
- [ ] p95/p99 latency within budget.
- [ ] The feature's **success metric** is being recorded.
- [ ] No new error signatures in tracking.

## Rollback window
- [ ] Watch actively for the defined window (e.g. 30–60 min) — no fire-and-forget.
- [ ] If a rollback trigger fires: flag off (feature-level) or redeploy previous tag (code-level). Don't debug in place on prod.

## Close out
- [ ] Ramp the flag as confidence grows; record final state.
- [ ] Confirm the success metric moved as intended.
- [ ] Update changelog/docs; feed any surprise back into the kit.
