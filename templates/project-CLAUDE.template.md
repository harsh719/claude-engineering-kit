# CLAUDE.md — <PRODUCT NAME>

> This is **your product's** constitution. It sits in the project root and is loaded first, every session. It inherits the Claude Engineering Kit and then makes it specific to this product. Fill every `<placeholder>`; delete guidance you don't need.

## Read first (in this order)
1. This file.
2. The Claude Engineering Kit: `CLAUDE.md` → `ARCHITECTURE.md` → `AUDIT.md` (path: `<where the kit lives, e.g. docs/engineering-os/>`).
3. Then any area-specific kit doc relevant to the task (`DATABASE.md`, `API.md`, `UI.md`, `AI.md`, `SECURITY.md`, …).

**The kit's non-negotiable principles (`CLAUDE.md` §1) apply here in full.** This file only adds product-specific truth and any deliberate, signed-off exceptions.

---

## 1. Identity
- **Product:** <one sentence — what it does and for whom>
- **Owner / maintainer:** <name, email>
- **Stage:** <prototype | private beta | production with real users>
- **Who builds on it:** <you, team, contractors — all follow the kit>

## 1a. Adoption status (delete if greenfield)
- **Type:** <greenfield (new) | brownfield (existing, being retrofitted)>
- **If brownfield — retrofit phase:** <Assess | Stabilize | Establish ownership | Harden | Sustain> (see `ADOPTION.md`)
- **Safety net status:** secrets rotated <y/n> · backup+restore tested <y/n> · rollback proven <y/n> · observability <y/n> · characterization tests started <y/n>
- **Concepts already given a single canonical owner:** <list>
- **Concepts still with multiple owners (in progress / queued):** <list>
- **Debt register location:** <link — the ranked remaining items from the Phase 1 assessment>

## 2. Product context
- **The job the product does:** <the core user outcome>
- **ICP / primary users:** <who>
- **What "trust" means here:** <the values users must be able to rely on — e.g. reported metrics, money, deliverability>

## 3. Stack
- **Language(s) / runtime:** <>
- **Frontend:** <framework, design system — reuse it, don't redesign>
- **Backend / services:** <>
- **Database (prod engine + version):** <e.g. Postgres 16 — this is the parity engine to test against>
- **Local dev DB:** <e.g. SQLite — beware engine divergence, see kit DATABASE.md>
- **Infra / hosting:** <>
- **AI providers/models (if any):** <kept behind an interface, swappable>

## 4. Canonical owners (fill from `templates/architecture-template.md`)
Every concept has exactly one owner. This table is authoritative.

| Concept | Canonical owner (module/path) | Who may write | Notes |
|---------|-------------------------------|---------------|-------|
| <e.g. Lead> | <domain/leads/> | <leads service> | |
| <e.g. Metric> | <domain/metrics/> | <metrics service> | derived read model |
| … | … | … | |

## 5. Multi-tenancy
- **Isolation model:** <how tenant scoping is enforced — e.g. workspace_id on every row + RLS>
- **Global (non-tenant) data, if any:** <list, with reason>

## 6. Environments & deploy
- **Local:** <how to run>
- **Staging:** <url, how to deploy, what data>
- **Production:** <url, deploy command, approval required>
- **Feature flags:** <system used>
- **Rollback:** <exact command/steps>
- **Observability:** <logs, metrics, error tracking, alerting locations>

## 7. Project-specific rules
<Anything true for this product that isn't in the kit. Keep it minimal — if it's general, it belongs in the kit, not here.>

## 8. Deliberate exceptions to the kit
<Any place this project intentionally deviates from a kit rule, with: which rule, why, blast radius, who signed off, date. If empty, say "none".>

## 9. What the agent may do without asking (this project)
<Start from `CLAUDE.md` §2; add/remove project specifics.>

## 10. What needs approval first (this project)
<Start from `CLAUDE.md` §3; add project specifics — e.g. "sending to real users' inboxes", "touching billing".>
