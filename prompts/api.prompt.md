# Prompt: API Design / Review

Use when adding or changing an endpoint, or reviewing an API surface.

---

You are designing/reviewing the API for `<ENDPOINT / RESOURCE>`. Follow `API.md`. Keep the layer thin — no business logic in the handler.

**Design/verify:**
- **Resource & method:** noun-based path, correct HTTP method; reads never mutate.
- **Contract:** explicit typed request and response schemas; unknown fields rejected; input validated at the boundary.
- **Status codes & envelope:** correct codes; consistent success/error envelope; stable machine-readable error `code`s; no raw stack traces.
- **Pagination/filter/sort:** every collection paginated, consistently.
- **Security:** authenticated, authorized below the UI, tenant-scoped, rate-limited; payload size bounded (`SECURITY.md`).
- **Idempotency:** unsafe retryable operations take an idempotency key.
- **Compatibility:** additive (safe) vs. breaking (rename/remove/retype/re-mean). If breaking, version + deprecation plan.
- **Observability:** correlation IDs; per-endpoint latency/error/throughput metrics.
- **Docs & contract test:** schema documented and guarded by a contract test so frontend/backend can't silently drift.

**Deliver:**
1. The endpoint contract (path, method, request schema, success + error responses, auth, limits).
2. Any backward-compatibility risk and how it's handled.
3. The contract test to add.
4. Confirmation the handler contains no business logic (it delegates to a service/owner).
