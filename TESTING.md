# TESTING.md — Validation Standards

> If you can't assert it, it isn't done. Tests are how behavior survives refactors, migrations, and new hands on the code.

---

## The testing pyramid

```
        ▲  E2E / workflow      — few, high-value: the customer's actual job
       ▲▲  Integration         — the seams: API↔service, service↔DB, adapters
      ▲▲▲  Unit                — many, fast: domain rules in isolation
```

- **Unit (most of them):** pure domain logic, no I/O. Fast, deterministic, run on every save. This is where business rules are proven.
- **Integration (fewer):** the seams between layers and against real infrastructure (a real DB in a container, not a mock) — this is where engine differences and contract mismatches surface.
- **E2E (fewest):** the full customer workflow through the real interface. Expensive, so reserve them for the paths that generate revenue or lose trust.

---

## What every change must have

- **New behavior** → tests that assert the behavior and its edges (empty, boundary, error).
- **A bug fix** → a regression test that *fails before the fix and passes after*, placed so the whole class is covered (`BUGS.md`).
- **A migration** → a test that the migration applies, rolls back, and preserves/transforms data correctly.
- **A contract (API)** → a contract test so the frontend and backend can't silently drift.

---

## Standards

- **Deterministic.** No dependence on wall-clock time, network flakiness, random ordering, or shared mutable state. Inject clocks and randomness.
- **Isolated.** Tests set up and tear down their own data, scoped to a test tenant. No test depends on another's leftovers.
- **Fast where it matters.** The unit suite runs in seconds so people actually run it. Slow suites run in CI.
- **Readable as spec.** A test name states the behavior: `computes_reply_rate_excluding_bounced`. A failing test should tell you what broke without spelunking.
- **Test behavior, not implementation.** Assert outcomes and contracts, not private internals — otherwise every refactor breaks the suite for no reason.

---

## Multi-tenant testing

- Every integration/e2e test runs as a specific tenant.
- Add at least one test that proves **isolation**: tenant A cannot read or mutate tenant B's data. A leaked-scope test is a security test.

---

## Coverage, honestly

Coverage percentage is a smell detector, not a goal. 100% coverage of trivial getters proves nothing; 60% coverage that includes every business rule and every past bug is strong. Target the *risk*, not the number. Untested code paths in the Domain and around money, auth, and tenant scoping are unacceptable regardless of the headline number.

---

## Before you call it done

- [ ] New/changed behavior has tests, including edges.
- [ ] Any bug fixed has a regression test that failed before the fix.
- [ ] Migrations tested up and down.
- [ ] Tenant isolation asserted where relevant.
- [ ] The suite is green in CI, not just locally.
