# CHECKLIST — Adoption (Existing Product Retrofit)

> Run when bringing an *existing* codebase onto the kit. Follows `ADOPTION.md`. Do the phases in order — do not start refactoring (Phase 3) before the safety net (Phase 2) exists.

## Phase 1 — Assess (no code changes yet)
- [ ] Actual layer map written (where business logic *really* lives, not where it should).
- [ ] Ownership map: for each core concept, **every** place that writes it is listed (`templates/architecture-template.md`, current-state version).
- [ ] Duplicate inventory: duplicated logic, duplicated SQL, divergent derivations.
- [ ] Risk inventory: exposed secrets, missing tenant scoping, destructive migrations, no backup, no rollback, no tests, no observability.
- [ ] Backlog ranked by blast radius (data loss / data leak / money / trust first).
- [ ] Assessment written down (this is the retrofit backlog). Run `prompts/retrofit.prompt.md`.

## Phase 2 — Stabilize (safety net before refactoring)
- [ ] Any exposed secret rotated; secrets moved out of the repo (`SECURITY.md`).
- [ ] Database backup exists **and** a restore has been test-run.
- [ ] Rollback proven: deploying the previous tagged commit actually works (`DEPLOYMENT.md`).
- [ ] Observability in place: logging + error tracking + a few key metrics.
- [ ] Characterization tests written for the first area to be changed (capture current behavior).
- [ ] Destructive habits frozen: additive/reversible migrations only; no production hot-edits (`DATABASE.md`).

## Phase 3 — Establish ownership (one concept per cycle)
- [ ] Highest-risk concept selected from Phase 1.
- [ ] Canonical owner defined for it.
- [ ] Existing scattered logic wrapped behind the owner's interface.
- [ ] Callers routed through the owner behind a feature flag; parity verified (dual-write / shadow-read / diff).
- [ ] Cut over **and old duplicate logic deleted** (not left behind).
- [ ] "Single writer" invariant locked in with tests.
- [ ] Repeat for the next concept (new cycle).

## Phase 4 — Harden (sprint by risk, ship between sprints)
- [ ] Data & tenant safety sprint (`DATABASE.md`, `SECURITY.md`).
- [ ] Security sprint (`SECURITY.md`).
- [ ] Correctness sprint — regression tests for historical incidents (`BUGS.md`).
- [ ] Performance sprint — hot-path N+1s and indexes (`PERFORMANCE.md`).
- [ ] API/UI contract sprint (`API.md`, `UI.md`).
- [ ] Each sprint shipped independently, reversibly, system still working.

## Phase 5 — Sustain
- [ ] All new work follows the kit (`IMPLEMENTATION.md`, one owner, tests, observability).
- [ ] Boy Scout rule active: touched files leave cleaner; coverage only ratchets up.
- [ ] Debt register created (remaining items, each with owner + risk); it shrinks, never silently grows.
- [ ] Lessons fed back into the kit.
