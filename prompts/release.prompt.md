# Prompt: Release Gate

Use as the final gate before a production release. This is a go/no-go, not a build step.

---

You are running the release gate for `<RELEASE>`. Follow `RELEASE.md` and `CHECKLISTS/production.md`. Your job is to give a clear **GO** or **NO-GO** with reasons, then execute only on GO + human approval.

**Verify every gate (report pass/fail for each):**
- Repo: change merged and tagged; nothing uncommitted.
- Tests: full CI green, including all regression tests.
- Migrations: additive, reversible, tested up/down, correctly sequenced.
- Feature flags: risky behavior behind a flag in its launch state.
- Security: pre-ship checklist passed; no secrets in the diff.
- Rollback: exact command/steps written; triggers defined (error %, latency, signature, success metric).
- Observability: logs/metrics/alerts for the new behavior exist; "healthy" is defined.
- Staging + QA: `CHECKLISTS/staging.md` fully passed on the exact tag.

**Deliver:**
1. A gate-by-gate pass/fail table.
2. **GO** or **NO-GO** with the blocking reasons if NO-GO.
3. On GO: the ordered execution steps (deploy tag → migrate → smoke → monitor) and who owns the rollback decision.

Do not proceed past NO-GO. Do not proceed to production without explicit human approval (`CLAUDE.md` §3).
