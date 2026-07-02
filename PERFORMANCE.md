# PERFORMANCE.md — Performance Checklist

> Performance is a feature with a budget. Set the budget first, measure against it, and fix the biggest offender — never guess.

---

## Set budgets before you optimize

Define explicit targets so "fast enough" is a fact, not an opinion:

- **API latency:** p50 and p95/p99 per endpoint (e.g. p95 < 300 ms).
- **Page load / interaction:** time to interactive, largest contentful paint.
- **Background jobs:** throughput and max lag.
- **Cost:** money per request / per tenant, where it matters.

A change that blows the budget is a regression, even if it "works."

---

## Measure, don't guess

- Profile before optimizing. The bottleneck is rarely where intuition says.
- Optimize the **dominant cost** first (Amdahl's law): shaving 50% off 2% of runtime is noise.
- Load-test against production-like data volumes, not toy datasets. Behavior at 10 rows lies about behavior at 10 million.

---

## The usual suspects (check these first)

1. **N+1 queries.** The single most common backend performance bug. Batch/join instead of looping queries. (`DATABASE.md`)
2. **Missing indexes.** Every query that filters/sorts/joins on a column at scale needs an index. Confirm with the query planner.
3. **Unbounded results.** Always paginate. Never `SELECT *` an entire growing table into memory.
4. **Chatty network calls.** Batch, parallelize independent calls, and cache what's stable.
5. **Work on the hot path that could be async.** Move non-critical work (emails, analytics, thumbnails) to background jobs.
6. **Serialization overhead.** Large payloads, redundant fields, no compression.

---

## Caching (carefully)

- Cache is a correctness risk, not just a speedup. Every cache needs a **tenant-scoped key** and an **invalidation story**.
- Prefer computing truth at write time and caching the read model (`ARCHITECTURE.md` §6) over recomputing on every read.
- Know your staleness tolerance per value. Stale money/permissions data is a bug; stale "trending" data is fine.

---

## Frontend

- Ship less JavaScript; code-split by route.
- Lazy-load below-the-fold and heavy components.
- Optimize and correctly size images/assets.
- Avoid layout thrash and unnecessary re-renders; memoize expensive derived state.

---

## Before you call it fast

- [ ] Budget defined for the affected paths.
- [ ] Measured with production-like data.
- [ ] No N+1; indexes confirmed via the planner.
- [ ] Results paginated/bounded.
- [ ] Cache keys tenant-scoped with a clear invalidation path.
- [ ] Regression guard: a test or monitor that catches a future slowdown.
