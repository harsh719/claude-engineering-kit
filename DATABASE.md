# DATABASE.md — Database Rules

> The database is the source of truth for durable state. It outlives every rewrite of the code above it. Treat schema changes with more care than code changes — they are harder to undo.

---

## Migrations

- **Additive and reversible only.** Every migration is expand-safe and has a working `down`. Never a destructive change by default.
- **Expand → migrate → contract** (`DEPLOYMENT.md`):
  1. **Expand:** add the new column/table; deploy. Old code still works.
  2. **Migrate:** backfill; dual-write old and new if needed.
  3. **Contract:** drop the old column/table only after *all* code uses the new shape, in a later deploy.
- **Never** rename-in-place or drop a column in the same deploy that stops using it. Add-new + backfill + switch reads + drop-later.
- Test every migration up **and** down, and verify data is preserved/transformed correctly (`TESTING.md`).
- Backfills on large tables run in batches, off the hot path, and are resumable.

## Integrity

- Enforce invariants in the database, not only in application code: `NOT NULL`, foreign keys, `UNIQUE`, `CHECK` constraints. The DB is the last line of defense against corrupt state.
- Use transactions for multi-statement writes that must be atomic. Know your isolation level.
- Prefer explicit constraints over hoping the app never writes bad data. Apps have bugs; constraints don't get tired.

## Queries

- **Always parameterize.** Never concatenate user input into SQL (`SECURITY.md`).
- **No N+1.** Batch or join instead of querying in a loop (`PERFORMANCE.md`).
- **Index for real query patterns.** Confirm with the planner (`EXPLAIN`). Remove unused indexes — they cost writes.
- **Paginate everything** that can grow. Never load an unbounded table into memory.
- **No duplicate SQL.** The same query in two places will diverge. It belongs in the canonical owner (`ARCHITECTURE.md`).

## Multi-tenancy

- Every tenant-scoped table has a tenant/workspace key, indexed.
- Enforce scoping at the lowest layer — prefer row-level security so a forgotten filter can't leak data.
- A query without a tenant scope is presumed a bug until proven global on purpose.

## Engine parity (a real bug source)

Behavior differs between engines. What passes on a dev engine can throw in production:

- Develop and test against the **same engine and version as production** before shipping (`IMPLEMENTATION.md` stage 7).
- Watch known divergences: `ON CONFLICT` / upsert semantics, ambiguous column references in `DO UPDATE` (qualify them), case sensitivity/collation, type coercion, `NULL` ordering, boolean handling, auto-increment vs. sequences.
- When in doubt, be explicit: qualify columns, name constraints, pin types.

## Source of truth & derived data

- Compute authoritative values at write time; store them; read cheaply (`ARCHITECTURE.md` §6).
- Derived/aggregated read models are fine — but they are *derived*, rebuildable, and never the authority.
- Never let two tables both claim to be authoritative for the same fact.

---

## Before you touch the schema

- [ ] Change is additive and reversible; `down` written and tested.
- [ ] Expand/migrate/contract sequenced across deploys — nothing destructive this deploy.
- [ ] Backfill is batched and resumable if the table is large.
- [ ] New columns have appropriate constraints and indexes.
- [ ] Tenant scoping present and indexed.
- [ ] Verified on production-parity engine.
- [ ] No duplicate SQL introduced; queries live in the canonical owner.
