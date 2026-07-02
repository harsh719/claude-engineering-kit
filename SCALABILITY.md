# SCALABILITY.md — Scale Guidelines

> Scalability is about *not falling over* as load, data, and tenants grow — and about failing gracefully when a dependency does. Design for the next 10×, not the next 1000× (that's premature).

---

## Design principles

- **Stateless services.** Keep application servers stateless so you can scale horizontally by adding instances. Push state to the database, cache, or object store.
- **Scale the stateful tier deliberately.** The database is usually the first bottleneck. Plan read replicas, connection pooling, and partitioning *before* you need them, adopt them *when* you need them.
- **Bound everything.** Every queue, list, batch, and result set has a maximum. Unbounded growth is the root of most outages.
- **Idempotency.** Any operation that can be retried (jobs, webhooks, payments) must be safe to run twice. Use idempotency keys.
- **Backpressure.** When a downstream is slow, shed or queue load — don't pile it on until everything collapses.

---

## Data at scale

- Index for your real query patterns; watch for indexes that stop fitting in memory.
- Partition/shard large tables by a natural key (often tenant or time) when a single table gets unwieldy.
- Archive or roll off cold data; hot tables should stay hot.
- Prefer append-only event tables for high-write timelines over hot-updating a single row.

---

## Async & decoupling

- Move slow or spiky work to background workers and queues (`ARCHITECTURE.md` §4).
- Decouple producers from consumers so a burst in one doesn't take down the other.
- Make consumers idempotent and able to retry with backoff.

---

## Multi-tenancy at scale

- Watch for **noisy neighbors** — one tenant's spike degrading everyone. Rate-limit and quota per tenant.
- Keep tenant scoping enforced at the data layer so scaling out never risks cross-tenant leakage.
- Know your largest tenant's size; it defines your real scale requirements, not the average.

---

## Failure modes (design for these)

- **A dependency is down.** Timeouts + circuit breakers + graceful degradation. Never hang forever waiting on an external call.
- **A dependency is slow.** Timeouts are as important as retries. A slow dependency without a timeout is an outage.
- **Retries cause storms.** Exponential backoff + jitter. Cap retries. Idempotency makes them safe.
- **Cache stampede.** Guard expensive recomputes so a cold cache doesn't hammer the DB simultaneously.
- **Thundering herd on restart.** Stagger reconnects and warmups.

---

## Don't over-engineer

Scalability work has a cost. Match it to trajectory:

- Build for the **next order of magnitude**, with clean seams so the *following* one is possible.
- Measure real growth; add capacity and complexity when the data says so, not on speculation.
- A clean single-node system you can reason about beats a distributed system you can't — until the numbers force the change.

---

## Before you call it scalable

- [ ] Services that need to scale are stateless.
- [ ] Every queue/batch/result set is bounded.
- [ ] Retryable operations are idempotent with backoff.
- [ ] External calls have timeouts and a degradation path.
- [ ] Per-tenant limits prevent noisy neighbors.
- [ ] Load-tested at the next 10× of real volume.
