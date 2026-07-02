# Service: <name>

> A service orchestrates the domain and infrastructure to fulfil use cases. It coordinates; the domain decides. Keep it free of business rules (those belong to the domain owner) and free of transport concerns (those belong to the API).

## Purpose
- **This service fulfils:** <the use cases / operations it coordinates>
- **Canonical concept(s) it serves:** <from the owners table — a service orchestrates around owners, it does not become a second owner>

## Public operations (contract)
| Operation | Input (typed) | Output (typed) | Errors | Idempotent? |
|-----------|---------------|----------------|--------|-------------|
| <op> | <> | <> | <> | <yes/no> |

## Dependencies (injected, behind interfaces)
- **Domain:** <which domain modules it calls>
- **Infrastructure (ports):** <DB repo, queue, external API, AI provider — all interfaces, not concretes>
- **Other services:** <explicit contracts only>

## Rules this service must respect
- [ ] Contains no business rules — delegates decisions to the domain owner.
- [ ] Contains no transport/serialization — that's the API layer.
- [ ] Every operation is tenant-scoped.
- [ ] External calls have timeouts + retries/backoff + a degradation path (`SCALABILITY.md`).
- [ ] Mutating operations that can be retried are idempotent.
- [ ] Emits logs/metrics with correlation IDs.

## Failure behavior
- **On a downstream timeout/outage:** <degrade / queue / fail — how>
- **On partial failure of a multi-step op:** <transaction / compensating action>

## Tests
- [ ] Integration tests for each operation against real infra (containerized DB, faked external APIs).
- [ ] Failure-path tests (timeout, downstream error, retry).
- [ ] Tenant-isolation test.
