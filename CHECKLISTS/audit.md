# CHECKLIST — Audit

> The copy-paste version of `AUDIT.md`. Run before fixing a non-trivial bug or changing a concept with multiple consumers. Audit bottom-up.

## Scope
- [ ] Name the single concept being audited (e.g. "reply-rate metric", "lead status").
- [ ] State the symptom or the change you intend, in one sentence.

## Trace bottom-up (DB → workflow)
- [ ] **Database** — inspect real rows, types, constraints, indexes, tenant scoping. Is the *data* right?
- [ ] **Business logic** — where are the rules that transform this data? List every location.
- [ ] **Canonical owner** — who owns this concept? Is there exactly **one** owner? (`ARCHITECTURE.md`)
- [ ] **API** — how is it exposed? Contract vs. what the client expects? Auth + tenant scope correct?
- [ ] **Frontend** — how is state fetched/held? Is it deriving business truth it shouldn't?
- [ ] **UI** — rendering, empty/error/loading states honest?
- [ ] **Browser** — real session: network, console, timing, caching.
- [ ] **Customer workflow** — does the end-to-end job actually complete?

## Hunt for duplicates (the point of the audit)
- [ ] Duplicate business logic found? (list)
- [ ] Duplicate SQL found? (list)
- [ ] More than one owner writing this state? (list)
- [ ] Same value derived differently in different places? (list)

## Output
- [ ] The layer where the defect *originates* (not where it's visible) is identified.
- [ ] A plan for each duplicate: consolidate now / delete after cutover / log as debt with owner.
- [ ] The regression test that will prove the fix and prevent the class is specified (`BUGS.md`).
- [ ] If a new/moved owner is needed, an ADR is written and sign-off requested (`CLAUDE.md` §3).
