# Prompt: Audit

Use when you need to understand a concept or diagnose a bug before changing anything. Paste into the agent, filling the `<...>`.

---

You are auditing `<CONCEPT or SYMPTOM>` in this codebase. Follow `AUDIT.md` and produce the output in `CHECKLISTS/audit.md`.

**Rules:**
- Audit **bottom-up**: Database → Business logic → Canonical owner → API → Frontend → UI → Browser → Customer workflow. Do not start from the UI and guess.
- Do not propose a fix yet. First understand.
- Actively hunt for duplicate business logic, duplicate SQL, second owners, and divergent derivations.

**Deliver:**
1. The full path this concept takes through all eight layers, with the real data/rows you found at the DB layer.
2. The canonical owner — and any illegitimate second owners.
3. Every duplicate (logic/SQL/owner/derivation) with a plan for each: consolidate now / delete after cutover / log as debt.
4. The specific layer where the defect *originates* (not where it's visible).
5. The regression test that would prove a fix and prevent the class.
6. If a new or moved owner is implied, flag that it needs an ADR + human sign-off (`ARCHITECTURE.md` §8).

Be concrete: cite files and line numbers. If you can't confirm something from the code/DB, say so — don't infer.
