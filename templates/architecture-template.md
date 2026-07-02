# Architecture: <PRODUCT NAME>

> Fill this at project startup (`CHECKLISTS/startup.md`) and keep it current. It is the map of your system: layers, owners, data flow, and the decisions behind them. Pair it with the canonical-owners table in your project `CLAUDE.md`.

## 1. Layers (this stack)
Map the kit's layers (`ARCHITECTURE.md`) to concrete choices:

| Layer | This product | Notes |
|-------|-------------|-------|
| UI | <framework/design system> | no business logic |
| API | <framework> | thin; auth/validation/serialization |
| Services | <> | orchestration |
| Domain | <> | pure rules, framework-free |
| Infrastructure | <DB driver, queue, cache, external APIs, AI> | behind ports |
| Database | <engine + version> | source of truth |

## 2. Canonical owners (authoritative)
Every concept, exactly one owner. Mirror this into project `CLAUDE.md`.

| Concept | Owner (module/path) | Who writes | Who reads | Source of truth or derived? |
|---------|--------------------|------------|-----------|-----------------------------|
| <Metric> | <> | <> | <> | derived read model |
| <Conversation> | <> | <> | <> | source of truth |
| <Campaign> | <> | <> | <> | |
| <Lead> | <> | <> | <> | |
| <User> | <> | <> | <> | |
| <Workspace> | <> | <> | <> | |
| <Settings> | <> | <> | <> | |
| <Permissions> | <> | <> | <> | |
| <Notifications> | <> | <> | <> | |
| <AI> | <> | suggestions only | <> | never SoT (see AI.md) |
| <Payments/Billing> | <> | <> | <> | source of truth |

## 3. Data flow
- **Primary write path:** <e.g. UI intent → API → service → domain owner → DB>
- **Primary read path:** <e.g. API → read model → UI>
- **Async/event flows:** <producers → events → consumers, and why decoupled>

## 4. Multi-tenancy
- **Tenant key:** <e.g. workspace_id on every row>
- **Enforcement point:** <RLS / repository layer / …>
- **Non-tenant/global data:** <list + reason>

## 5. Source of truth vs. derived
- **Computed at write time, stored:** <which values>
- **Derived read models (rebuildable):** <which>
- **Never dual-authoritative:** confirm no concept has two authorities.

## 6. External dependencies (behind ports)
| Dependency | Purpose | Interface/port | Failure/degradation plan |
|------------|---------|----------------|--------------------------|
| <> | <> | <> | <> |

## 7. Architecture Decision Records (ADRs)
Append one per significant decision (new/moved owner, major dependency, strangler cutover):

### ADR-001: <title> — <date>
- **Context:** <>
- **Decision:** <>
- **Consequences:** <>
- **Rejected alternatives:** <>
