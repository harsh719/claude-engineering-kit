# ADOPTION.md — Retrofitting an Existing Product

> The kit is not only for greenfield. Most products that need it most are *already built* — with a weak foundation, tangled ownership, or no tests. This is the playbook for bringing an existing codebase up to the standard **incrementally and safely, without a big-bang rewrite.**

> **The prime rule of retrofit: do not rewrite. Stabilize, then strangle.** A rewrite throws away years of hard-won edge-case knowledge and replaces a working-but-messy system with a broken-and-unfamiliar one. Improve the system you have, in place, one seam at a time.

---

## The five phases

```
1. Assess  →  2. Stabilize  →  3. Establish ownership  →  4. Harden  →  5. Sustain
   (map        (stop the        (one canonical owner       (sprint by     (kit is the
    reality)    bleeding)         at a time, strangle        risk)          default;
                                  duplicates)                                debt shrinks)
```

You move through them roughly in order, but 4 and 5 run forever. You do **not** start Phase 3 refactors before Phase 2 safety nets exist — changing tangled code with no tests and no observability is how retrofits cause outages.

---

## Phase 1 — Assess (map reality honestly)

Goal: know what you actually have before you touch it. Use `prompts/retrofit.prompt.md` and the bottom-up method in `AUDIT.md`.

- **Map the layers** as they *actually* are (not as intended): where does business logic really live? Is it in the UI? In SQL? Everywhere?
- **Map ownership.** For each core concept (User, Billing, Metric, …), list *every* place that writes it. Multiple writers = multiple owners = the root of most bugs. Fill `templates/architecture-template.md` with the *current* reality first.
- **Inventory duplicates:** duplicated business logic, duplicated SQL, divergent derivations of the same value.
- **Inventory risk:** exposed secrets, missing tenant scoping, destructive migration habits, no backups, no rollback, no tests, no observability.
- **Rank by blast radius:** what, if it breaks, loses data / leaks data / loses money / loses trust?

**Output:** a written assessment — current architecture map, ownership conflicts, duplicate inventory, and a risk-ranked list. This is your retrofit backlog. No code changes yet.

---

## Phase 2 — Stabilize (build the safety net before refactoring)

Goal: make change *safe* before you make it *clean*. You cannot refactor what you cannot observe or reverse.

- **Rotate any exposed secrets** immediately; move secrets out of the repo (`SECURITY.md`).
- **Backups + restore drill.** Confirm you can restore the database. An untested backup is not a backup.
- **Rollback path.** Establish "deploy the previous tagged commit" as a real, tested capability (`DEPLOYMENT.md`).
- **Observability.** Add logging, error tracking, and a few key metrics so you can *see* the effect of changes.
- **Characterization tests (the ratchet).** Before refactoring an area, write tests that capture its *current* behavior — even the quirky bits. These are your safety net: they let you refactor and prove you changed nothing you didn't mean to. (See "The ratchet" below.)
- **Freeze destructive habits.** From now on: additive, reversible migrations only; no more hot-editing production (`CLAUDE.md`, `DATABASE.md`).

**Output:** you can now change the system and know within minutes if you broke something — and undo it.

---

## Phase 3 — Establish ownership (strangle duplicates, one concept at a time)

Goal: give each concept a single canonical owner, using the **strangler pattern** (`ARCHITECTURE.md` §5) so nothing breaks during the transition.

Pick the **highest-pain, highest-risk concept first** (from Phase 1). For that one concept:

1. **Define the canonical owner** — the single module that will own its rules and writes.
2. **Wrap** the existing scattered logic behind that owner's interface.
3. **Route** callers through the owner, behind a feature flag; **dual-write / shadow-read** to verify parity with the old paths.
4. **Verify** the new owner produces identical results (diff old vs. new).
5. **Cut over** and **delete the old duplicated logic.** A retired-but-present duplicate is still a second owner — deletion is part of the job, not optional cleanup.
6. **Lock it in** with tests and the "single writer" invariant.

Then repeat for the next concept. One concept per cycle. Never try to fix all ownership at once.

**Output:** each pass converts one tangled concept into one clean owner, and the codebase gets measurably simpler — not larger.

---

## Phase 4 — Harden (sprint by risk)

Goal: close the risk gaps from Phase 1 in prioritized sprints, not all at once. Typical order (adapt to your risk ranking):

- **Sprint: Data & tenant safety** — tenant scoping on every query, DB constraints, additive-migration discipline, backup/restore (`DATABASE.md`, `SECURITY.md`).
- **Sprint: Security** — secrets management, authz below the UI, input validation, dependency scanning (`SECURITY.md`).
- **Sprint: Correctness** — kill the top duplicate-logic bugs; add regression tests for every historical incident (`BUGS.md`).
- **Sprint: Performance** — fix the N+1s and missing indexes on the hot paths (`PERFORMANCE.md`).
- **Sprint: API/UI contracts** — thin the API, formalize contracts, honest empty/error states (`API.md`, `UI.md`).

Each sprint is scoped, shippable, reversible, and leaves the system better and still working. Ship between sprints; don't accumulate a giant risky branch.

**Output:** the foundation is now sound in the areas that matter most, reached through a series of safe, individually shippable steps.

---

## Phase 5 — Sustain (make clean the default)

Goal: stop the debt from coming back.

- **New work follows the kit** from now on — full stop. Every new feature uses `IMPLEMENTATION.md`, has one owner, has tests, is observable.
- **The Boy Scout rule:** every file you touch for any reason leaves a little cleaner than you found it. Coverage only ratchets up.
- **Keep a debt register** — the remaining Phase 1 items you haven't reached yet, each with an owner and a risk note. It shrinks over time; it never silently grows.
- **Feed lessons back into the kit** so the whole class of problem is prevented in every product, not just patched here (`README.md`).

**Output:** the product now *stays* clean because clean is the path of least resistance, not a heroic effort.

---

## The ratchet (how to add tests to untested code)

You don't need 100% coverage retroactively — that would stall forever. You need a **ratchet**:

1. **Before touching an area,** write *characterization tests* that pin its current behavior (whatever it is). These don't judge the behavior; they capture it.
2. **Refactor** behind the safety net. If the characterization tests still pass, you preserved behavior. If you intended a behavior change, update the test deliberately.
3. **Coverage only goes up.** New and touched code is tested to the kit's standard; untouched legacy waits its turn. The number never regresses.

Over time the tested surface grows to match the code you actually work in — which is exactly the code that matters.

---

## What NOT to do

- ❌ **Big-bang rewrite.** You'll trade a working messy system for a broken unfamiliar one and lose the edge cases.
- ❌ **Refactor before the safety net.** No tests + no observability + no rollback = an outage waiting to happen.
- ❌ **Fix all owners at once.** One concept per cycle. Breadth kills retrofits.
- ❌ **Add a "clean" second owner beside the messy one and never delete the old.** That's just a new duplicate. Cutover includes deletion.
- ❌ **Chase 100% coverage before shipping anything.** Ratchet, don't gate.

---

## Where to start (today)

1. Run `prompts/retrofit.prompt.md` to produce the Phase 1 assessment.
2. Work `CHECKLISTS/adoption.md` to stand up the Phase 2 safety nets.
3. Pick the single highest-risk concept and run one Phase 3 strangler cycle.
4. From that point, every new change follows the kit (`CLAUDE.md`).
