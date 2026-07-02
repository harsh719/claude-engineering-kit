# Prompt: Scalability & Performance Review

Use when a change touches a hot path, large tables, or high-traffic endpoints.

---

You are reviewing `<CHANGE / AREA>` for performance and scalability. Follow `PERFORMANCE.md` and `SCALABILITY.md`. Measure and reason with production-like volumes, not toy data.

**Performance — check first:**
- **N+1 queries:** any query inside a loop? Batch/join instead.
- **Indexes:** every filter/sort/join column at scale is indexed; confirm with the query planner (`EXPLAIN`).
- **Unbounded results:** everything that can grow is paginated; no full-table loads into memory.
- **Hot-path work that should be async:** emails, analytics, thumbnails, etc. moved to background jobs.
- **Caching:** keys tenant-scoped; a clear invalidation story; staleness tolerance appropriate to the value.

**Scalability — check next:**
- Services that must scale are **stateless**.
- Queues/batches/result sets are **bounded**.
- Retryable operations are **idempotent** with backoff + jitter.
- External calls have **timeouts + circuit breakers + a degradation path**.
- Per-tenant **rate limits/quotas** prevent noisy neighbors.
- Behavior verified at the **next 10×** of real volume.

**Deliver:**
1. The dominant cost on the affected path (profile/estimate — don't guess).
2. Ranked issues with the concrete fix and expected impact.
3. A regression guard (test or monitor) so a future slowdown is caught.
4. Explicit note of anything intentionally left for later, with the trigger to revisit.
