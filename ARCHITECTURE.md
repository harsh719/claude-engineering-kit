# ARCHITECTURE.md — Canonical Architecture Blueprint

> Architecture is decided *before* implementation. This document defines the layers every product uses and the single-owner rule that keeps the system from rotting. Fill in the product-specific owners in your project's `CLAUDE.md`.

---

## 1. The layers

Data and control flow in one direction. Each layer may only call the layer directly below it (or a shared infrastructure layer). No layer reaches around another.

```
┌──────────────┐
│      UI      │  Presentation. No business logic. Renders state, captures intent.
├──────────────┤
│     API      │  Transport & contract. Auth, validation, serialization. Thin.
├──────────────┤
│   Services   │  Orchestration. Coordinates domain + infra to fulfil a use case.
├──────────────┤
│    Domain    │  Business rules. Pure, testable, framework-free. The heart.
├──────────────┤
│Infrastructure│  Adapters: DB, queues, external APIs, cache, storage, AI providers.
├──────────────┤
│   Database   │  Persistence. Source of truth for durable state.
└──────────────┘
```

Rules:

- **UI has no business logic.** If a rule can change an outcome, it does not live in the UI.
- **API is thin.** It validates, authenticates, maps to a service call, and serializes the response. It does not compute business results.
- **Services orchestrate; the Domain decides.** Services wire things together. The Domain owns the *rules* and stays free of frameworks and I/O so it is trivially testable.
- **Infrastructure is swappable.** Every external dependency sits behind an interface the Domain defines. Swapping Postgres, a queue, or an AI provider should not touch the Domain.
- **Dependencies point inward.** The Domain depends on nothing outward. Infrastructure implements Domain-defined ports.

---

## 2. Canonical owners (the single-owner rule)

For every concept in the product, there is **exactly one** module that owns its rules, its writes, and its invariants. Everyone else *asks* that owner — no one reimplements it.

Common concepts that need an owner (adapt per product in your project `CLAUDE.md`):

```
Metric        Conversation   Campaign      Lead
User          Workspace      Settings      Permissions
Notifications AI             Payments      Billing/Usage
```

For each, your project manifest declares:

| Concept | Canonical owner (module/file) | Who may write it | Who may read it |
|---------|------------------------------|------------------|-----------------|
| Metric  | `domain/metrics/`            | metrics service  | anyone (read model) |
| …       | …                            | …                | …               |

**The test:** if two places can independently change the same concept's state or recompute the same value differently, you have two owners — which means you have a bug waiting to happen. Consolidate.

---

## 3. State vs. classification vs. lifecycle

A frequent source of tangled architecture is conflating three different things onto one field. Keep them separate:

- **State** — where the entity *is* (e.g. `lead.status = contacted`). Owned, transitions are explicit.
- **Classification** — what the entity *is like* (e.g. `lead.tier = enterprise`). Derived or assigned, not a lifecycle.
- **Lifecycle / messaging** — what has *happened to* it over time (events, timeline). Append-only.

One field should not try to be all three. One entity owns one responsibility.

---

## 4. Communication between modules

- **Synchronous** (direct call) when the caller needs the result to proceed and latency is acceptable.
- **Asynchronous / event-driven** when you want to decouple producers from consumers, absorb spikes, or fan out. Use events to *reduce coupling*, not to hide ordering bugs.
- **Contracts are explicit.** Every cross-module call has a typed input and output. No passing raw request objects across layers.

---

## 5. The strangler pattern (evolving legacy)

When replacing an existing system or module, do not rewrite in place. Wrap it:

1. Put the new canonical owner behind the same interface.
2. Route a slice of traffic/data to the new owner behind a flag.
3. Verify parity (shadow reads, diffing).
4. Ramp up; retire the old path.
5. **Delete the old logic** once cutover is complete — a retired-but-present duplicate is a second owner.

---

## 6. Write-time truth

Compute and validate truth **at write time**, store the result, and read it cheaply — rather than recomputing business truth on every read in multiple places (which invites divergent implementations). Derived read models are fine; scattered re-derivation of *authoritative* values is not.

---

## 7. Multi-tenancy

Isolation is the default, not a feature:

- Every persistent row carries a tenant/workspace key.
- Every query is scoped by tenant at the lowest possible layer (ideally enforced, e.g. row-level security).
- Every cache key, file path, queue name, and log line is tenant-scoped.
- A missing tenant scope is treated as a security bug, not a style nit.

---

## 8. When architecture must change

Adding or moving a canonical owner is an architecture decision (see `CLAUDE.md` §3). Write it down first — a short ADR (Architecture Decision Record): *context, decision, consequences, rejected alternatives.* Amend the project manifest. Never let ownership drift implicitly.
