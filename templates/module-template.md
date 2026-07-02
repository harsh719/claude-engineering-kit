# Module: <name>

> A module is a cohesive unit that owns one concept (or a tight cluster). If it's a canonical owner, it is the *single* place that concept's rules and writes live.

## Ownership
- **Concept(s) owned:** <the domain concept — must match the owners table in project CLAUDE.md>
- **Is this the canonical owner?** <yes / no — if it duplicates another owner, that's a bug to resolve>
- **Invariants it enforces:** <the rules that must always hold for this concept>

## Public surface
- **Exports (contract):** <functions/types other layers may use — typed>
- **Does NOT expose:** <internal state/logic that must not leak>

## Boundaries
- **Depends on (inward only):** <domain-only for pure logic; ports for I/O>
- **Must not depend on:** <frameworks, transport, other owners' internals>
- **Who calls this module:** <services / API — never the reverse for domain logic>

## State & data
- **Owns which tables/state:** <>
- **Reads (but doesn't own):** <>
- **Tenant scoping:** <how enforced>

## Rules
- [ ] Single owner — no other module writes this concept's state.
- [ ] Pure/testable if it's domain logic (no hidden I/O).
- [ ] No duplicate logic/SQL with any other module.
- [ ] Changes to ownership require an ADR (`ARCHITECTURE.md` §8).

## Tests
- [ ] Unit tests for every invariant and edge.
- [ ] The invariant that "this is the only writer" is preserved (reviewed, not just asserted).
