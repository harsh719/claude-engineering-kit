# Prompt: Deployment

Use to deploy a change through staging to production. Requires human approval for production (`CLAUDE.md` §3).

---

You are deploying `<CHANGE>`. Follow `DEPLOYMENT.md`, `CHECKLISTS/staging.md`, and `CHECKLISTS/production.md`. Deploy an immutable tagged commit — never local state, never a server hot-edit.

**Sequence (do not skip):**
1. **Repo/Tests** — confirm the change is merged, tagged, and CI is fully green on that tag.
2. **Staging** — deploy the tagged commit; run migrations (additive; contract steps deferred). Confirm the flag's launch state.
3. **Manual QA** — walk the whole customer workflow through the real UI; complete `CHECKLISTS/staging.md`. Verify tenant isolation.
4. **Approval gate** — stop and get explicit human approval before production.
5. **Production** — deploy the *same* tag; run migrations; set the flag to launch state.
6. **Smoke test** — auth, core workflow, health endpoints.
7. **Monitor** — error rate, p95/p99 latency, and the feature's success metric through the rollback window.

**Before you start, state:** the exact rollback command/steps and the rollback triggers (error %, latency, error signature, success metric). Fastest feature-level rollback is flag-off; code-level is redeploy previous tag.

**Do not** deploy to production without approval, deploy on a red build, deploy a different artifact than was QA'd, or walk away during the rollback window.
