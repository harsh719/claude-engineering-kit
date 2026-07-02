# API.md — API Conventions

> The API is a contract. Once something consumes it, changing it carelessly breaks them. Design contracts deliberately; version them; keep the layer thin.

---

## The API layer is thin

The API authenticates, validates, maps to a service call, and serializes the result. It does **not** contain business logic (`ARCHITECTURE.md`). If you're writing a business rule in a controller/handler, it's in the wrong layer.

---

## Design conventions

- **Consistent resource naming.** Nouns for resources, plural collections (`/campaigns`, `/campaigns/{id}/leads`). Verbs live in HTTP methods, not URLs.
- **Predictable methods.** `GET` (read, safe, idempotent), `POST` (create), `PUT`/`PATCH` (replace/update), `DELETE` (remove). Reads never mutate.
- **Meaningful status codes.** 2xx success, 4xx client error (400 validation, 401 unauthenticated, 403 unauthorized, 404 missing, 409 conflict, 429 rate-limited), 5xx server error. Don't return 200 with an error body.
- **Consistent envelopes.** Same shape for success and error across the whole API. Errors carry a stable machine-readable `code`, a human `message`, and enough detail to act — never a raw stack trace.
- **Pagination, filtering, sorting** are standard and consistent across list endpoints. Every collection is paginated (`PERFORMANCE.md`).

---

## Contracts & compatibility

- **Explicit, typed schemas** for every request and response. Validate input at the boundary; reject unknown fields (`SECURITY.md`).
- **Backward compatibility by default.** Additive changes (new optional field, new endpoint) are safe. Removing/renaming a field or changing its type/meaning is breaking.
- **Version when you must break.** Prefer additive evolution; when a real break is needed, version the endpoint and deprecate the old one with a timeline, not a surprise.
- **Contract tests** guard against silent frontend/backend drift (`TESTING.md`).

---

## Security & safety

- Authenticate and **authorize at this boundary and below** — never rely on the client. Every request is tenant-scoped (`SECURITY.md`).
- **Rate-limit** every public endpoint; return 429 with `Retry-After`.
- **Idempotency keys** for unsafe operations that clients may retry (payments, creates) so a retry doesn't double-charge or double-create (`SCALABILITY.md`).
- Validate and bound payload sizes.

---

## Errors & observability

- Errors are structured and logged with correlation/request IDs so one request can be traced end to end.
- Don't leak internals (stack traces, SQL, secrets) in responses.
- Emit metrics per endpoint: latency (p50/p95/p99), error rate, throughput (`PERFORMANCE.md`).

---

## Documentation

- The contract is documented (OpenAPI/schema) and generated from or verified against the code, so docs can't silently drift from reality.
- Every endpoint documents: purpose, auth, params, success and error shapes, and rate limits.

---

## Before you ship an endpoint

- [ ] Thin — no business logic in the handler.
- [ ] Input validated against an explicit schema; unknown fields rejected.
- [ ] Authenticated, authorized, tenant-scoped, rate-limited.
- [ ] Consistent envelope and status codes; stable error `code`s.
- [ ] Paginated if it lists.
- [ ] Backward-compatible, or versioned + deprecation plan.
- [ ] Contract test + docs updated.
