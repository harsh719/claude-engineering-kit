# IMPLEMENTATION.md — The Feature Lifecycle

> Every feature, in every product, follows the same lifecycle. Consistency here is what makes velocity safe. No feature skips a stage; a skipped stage is a deferred incident.

---

## The lifecycle

```
Requirement → Architecture → Audit → Implementation → Regression tests
  → Local DB → Prod-parity DB → Staging → Manual/Browser QA → Production → Monitoring
```

Each stage has an entry condition and an exit artifact. You do not enter a stage until the previous stage's artifact exists.

---

### 1. Requirement
**Goal:** know exactly what user problem this solves and how you'll know it worked.
- Write the requirement as a user outcome, not a UI request. ("Users can trust the reported reply-rate" — not "add a number to the dashboard".)
- Define acceptance criteria and the metric that proves success.
- **Exit artifact:** a short written spec with acceptance criteria.

### 2. Architecture
**Goal:** decide where the logic lives before writing it.
- Identify the canonical owner (`ARCHITECTURE.md`). If it's new or moves, write an ADR and get sign-off.
- Design the seam: inputs, outputs, contracts, and the layer each piece belongs to.
- Decide sync vs. event, and the data model changes (additive).
- **Exit artifact:** the seam described + owner confirmed + migration sketch.

### 3. Audit
**Goal:** understand the current system bottom-up before touching it (`AUDIT.md`).
- Trace DB → domain → service → API → UI for the concept you're changing.
- Find every existing owner and every duplicate of the logic/SQL you're about to touch.
- **Exit artifact:** a map of what exists and what will change, including duplicates to consolidate or delete.

### 4. Implementation
**Goal:** build to the design, not around it.
- Put the logic in the canonical owner. Do not add a second owner "just for now."
- Delete duplicated logic you found in the audit as part of this change.
- Keep the Domain framework-free and testable; keep the API thin.
- Flag risky changes behind a feature flag.
- **Exit artifact:** a reviewable diff that matches the design.

### 5. Regression tests
**Goal:** lock the behavior in.
- Unit tests for the domain rules. Integration tests for the seam. One end-to-end path for the user outcome.
- If this fixes a bug, add the test that would have caught it (`BUGS.md`).
- **Exit artifact:** green tests, including the new ones, in CI.

### 6. Local DB
**Goal:** prove the migration and queries on your local database.
- Run the migration up *and down*. Confirm additive and reversible.
- **Exit artifact:** migration applies and rolls back cleanly locally.

### 7. Prod-parity DB
**Goal:** catch database-engine differences before they reach users.
- Run against the same engine/version as production (e.g. Postgres, not just SQLite). Engine differences (constraints, `ON CONFLICT`, collation, types) surface here.
- **Exit artifact:** migration + queries pass on a production-parity engine.

### 8. Staging
**Goal:** exercise the change in a production-like environment.
- Deploy to staging with the feature flag in its launch state.
- Run smoke tests and the affected workflows.
- **Exit artifact:** staging is green; the workflow works end to end.

### 9. Manual / Browser QA
**Goal:** a human (or agent) uses the real UI like a customer.
- Walk the actual customer workflow, not just the one screen. Check empty states and error states.
- **Exit artifact:** QA sign-off against the acceptance criteria.

### 10. Production
**Goal:** ship safely with a way back.
- Follow `RELEASE.md`. Deploy, run the smoke test, keep the rollback ready.
- Ramp the feature flag gradually if risky.
- **Exit artifact:** deployed, smoke-tested, rollback window observed.

### 11. Monitoring
**Goal:** confirm it's actually working for real users.
- Watch the success metric and error rates through the rollback window.
- **Exit artifact:** metric confirms the outcome; flag fully ramped or rolled back.

---

## Rules that apply across the whole lifecycle

- **No stage-skipping.** If you're tempted to skip, that's the stage that will bite you.
- **The diff is the proposal.** Keep changes small and reviewable; a giant diff hides the risk.
- **Consolidate as you go.** Every feature is also an opportunity to delete a duplicate you found.
- **Leave it observable.** Add the log/metric while you're in the code, not after the incident.
