# Prompt: Implementation

Use to build a feature after its architecture is decided and it's been audited.

---

You are implementing `<FEATURE>`. The design is `<link/summary>` and the audit is `<link/summary>`. Follow `IMPLEMENTATION.md` stages 4–5 and the `templates/feature-template.md`.

**Rules:**
- Put the logic in the canonical owner. Do **not** add a second owner "for now."
- Delete the duplicate logic/SQL the audit found, as part of this change.
- Keep the Domain framework-free and testable; keep the API thin (`ARCHITECTURE.md`).
- Additive, reversible migration only; write and test the `down` (`DATABASE.md`).
- Put risky behavior behind the feature flag.
- Add logs/metrics while you're in the code (`IMPLEMENTATION.md` — observability).
- Keep the diff small and reviewable — the diff is the proposal.

**Deliver:**
1. The implementation, in the right layers.
2. Tests: unit (domain + edges), integration (the seam), one e2e (customer workflow), plus a regression test if this fixes a bug.
3. The migration (up + down) and confirmation it runs on the production-parity engine.
4. A short note of what duplicates were removed and what's now observable.

Do not deploy. Do not commit/push unless I say "push it" (`CLAUDE.md` §3). Stop and ask if you hit anything requiring approval.
