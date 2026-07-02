# AUDIT.md — Audit Methodology

> Audit **bottom-up**, from the durable truth to the user experience. Never top-down from the UI to a guess to a patch. This single discipline prevents most regressions.

---

## The wrong way (how regressions are born)

```
UI → guess → patch
```

You see something wrong on a screen, guess a cause, and patch near the symptom. The real owner is untouched, a second owner is often created, and the bug returns in a new costume.

## The right way

```
Database → Business Logic → Canonical Owner → API → Frontend → UI → Browser → Customer Workflow
```

Start where truth is durable (the database), work up through where truth is computed (domain/owner), then through how it's exposed (API), then how it's presented (frontend/UI), then how it's actually experienced (browser, full workflow). By the time you reach the UI, you understand the system — you're not guessing.

---

## The eight layers of an audit

1. **Database** — What is actually stored? Inspect the real rows, types, constraints, indexes, and tenant scoping. Is the data itself correct, or just displayed wrong?
2. **Business Logic** — What rules transform that data? Where are they? Are they consistent?
3. **Canonical Owner** — Who *owns* this concept (`ARCHITECTURE.md`)? Is there exactly one owner, or has ownership leaked into several places?
4. **API** — How is it exposed? Does the contract match what the frontend expects? Is validation and auth correct and tenant-scoped?
5. **Frontend** — How does the client fetch and hold this state? Is it deriving business truth it shouldn't?
6. **UI** — How is it rendered? Are empty/error/loading states honest about *why*?
7. **Browser** — What actually happens in a real session? Network calls, console errors, timing, caching.
8. **Customer Workflow** — Does the end-to-end job the user came to do actually work? The screen can be perfect while the workflow is broken.

---

## Finding duplicates (the highest-value output of an audit)

While tracing a concept, actively hunt for:

- **Duplicate business logic** — the same rule implemented in two places (they will diverge).
- **Duplicate SQL** — the same query or aggregation written more than once.
- **Second owners** — two modules that both write the same state.
- **Divergent derivations** — the same value computed differently in different places.

Every duplicate you find is either consolidated now or logged as debt with an owner. A duplicate left unmentioned is a silent landmine.

---

## Audit output

An audit ends with a written map, not a vibe:

- The path the concept takes through all eight layers.
- The canonical owner (and any illegitimate second owners).
- Every duplicate of the logic/SQL, with a plan: consolidate now / delete after cutover / log as debt.
- The specific layer where the defect actually originates (not where it's visible).
- The regression test that will prove the fix and prevent recurrence.

---

## When to run a full audit

- Before fixing any non-trivial bug (`BUGS.md`).
- Before changing a concept that has more than one consumer.
- When onboarding to an unfamiliar area of the codebase.
- Periodically, per concept, as a health check — pick a canonical owner and prove it's still the only owner.

See `CHECKLISTS/audit.md` for the copy-paste version.
