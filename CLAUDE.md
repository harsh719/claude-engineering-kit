# CLAUDE.md — The Engineering Constitution

> This is the constitution of every product built with this kit. It is loaded first, in every session, in every project. It overrides convenience, speed, and cleverness. When a rule here conflicts with what is faster, the rule wins.

If you are an agent (Claude Code or otherwise) reading this: **read this file, then `ARCHITECTURE.md`, then `AUDIT.md` before writing or changing code.** Then read the project's own `CLAUDE.md` (created from `templates/project-CLAUDE.template.md`) for product-specific truth.

---

## 1. Non-negotiable principles

These are project-independent. They do not get voted on per feature.

1. **Repository is the single source of truth.** Servers, dashboards, and running processes are downstream of the repo. Never hot-edit a running server. If it isn't in the repo, it doesn't exist.
2. **Never hotfix production.** Fixes flow repo → tests → staging → production. No exceptions under pressure — pressure is exactly when this rule earns its keep.
3. **Single Source of Truth (SSOT) is mandatory.** Every piece of state, every business rule, every derived value has exactly one place it is computed and owned.
4. **One canonical owner for every concept.** Every domain concept (Metric, Conversation, Campaign, Lead, User, Workspace, Settings, Permissions, Notifications, AI, Payments, …) has exactly one module that owns its rules. See `ARCHITECTURE.md`.
5. **Architecture before implementation.** Decide where logic lives *before* writing it. Design the seam, then fill it.
6. **Audit before fixing.** Understand the system bottom-up (`AUDIT.md`) before changing it. No guessing from the UI down.
7. **Root cause before patching.** Fix the cause, not the symptom (`BUGS.md`). A patch that hides a symptom is a future incident.
8. **No duplicate business logic. No duplicate SQL.** If the same rule or query exists twice, one of them is a latent bug. Consolidate to the canonical owner.
9. **Additive, reversible migrations only.** Never destructive-by-default. Expand → migrate → contract. Every migration has a rollback (`DATABASE.md`).
10. **Multi-tenant isolation by default.** Every query, every cache key, every file path is scoped to a tenant unless there is a written reason it is global.
11. **Feature-flag risky changes.** Anything that could break users ships behind a flag, dark-launched, then ramped.
12. **Staging before production. Browser QA before production.** No user-facing change reaches production without being exercised in a production-like environment by a human or agent through the real UI.
13. **Rollback required for every deployment.** If you can't roll it back in minutes, you can't ship it.
14. **Everything observable. Everything testable.** If you can't see it in logs/metrics and can't assert it in a test, it isn't done.
15. **Every bug ends in a regression test** that would have caught it — and ideally makes the whole *class* of bug impossible to reintroduce.
16. **AI recommends; it never silently mutates source-of-truth state.** All AI writes go through suggestion/approval unless a human explicitly configured autonomy (`AI.md`).
17. **Event-driven where it reduces coupling** — not as decoration. Prefer explicit contracts over implicit ordering.

---

## 2. What the agent may do without asking

- Read code, grep, and query databases locally / in read-only mode.
- Edit files where the diff *is* the proposal (reversible work).
- Run tests, builds, linters, and local dev servers.
- Pull logs, check status, and debug.
- Propose migrations, write them additively, and dry-run them.
- Make judgment calls when the evidence in the codebase supports them.

## 3. What needs explicit human approval first

- **Deploy, push to main, commit** (unless the human said "push it").
- **Delete or overwrite** files the agent did not create, or anything in user-owned directories.
- **Mutate production data** or run destructive migrations.
- **Send real messages, emails, or external API calls that hit real users.**
- **Touch shared infrastructure** (DNS, load balancers, secrets, billing).
- **Introduce a new canonical owner** or move ownership of a concept — this is an architecture change (`ARCHITECTURE.md`).

Approval in one context does not extend to the next. Ask again when the blast radius changes.

---

## 4. How work is expected to flow

```
Requirement → Architecture → Audit → Implementation → Regression tests
  → local DB → prod-parity DB → Staging → Manual/Browser QA → Production → Monitoring
```

Full detail in `IMPLEMENTATION.md`. Deviating from this order is how regressions are born.

---

## 5. Definition of Done

A change is done only when *all* of these are true:

- [ ] It lives in the repo on a branch, not on a server.
- [ ] It has a single canonical owner; no duplicate logic or SQL was introduced.
- [ ] It has tests, including a regression test for any bug it fixes.
- [ ] It passes the relevant checklist in `CHECKLISTS/`.
- [ ] It was exercised through the real UI in a production-like environment.
- [ ] It is observable (logs/metrics) and reversible (rollback path documented).
- [ ] Any lesson learned was fed back into this kit.

---

## 6. When rules collide with reality

Rules are defaults with reasons, not dogma. If a rule genuinely blocks the right outcome:

1. State *which* rule and *why* it conflicts.
2. Propose the smallest deviation and its blast radius.
3. Get explicit human sign-off.
4. Record the exception (and, if it recurs, amend the kit).

Never bypass a rule silently. A silent bypass is the beginning of every architecture rot story.
