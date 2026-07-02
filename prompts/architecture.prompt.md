# Prompt: Architecture / Design

Use before implementing a feature or when deciding where logic should live.

---

You are designing the architecture for `<FEATURE / CHANGE>`. Follow `ARCHITECTURE.md` and `IMPLEMENTATION.md` stage 2. Read the project `CLAUDE.md` canonical-owners table first.

**Rules:**
- Decide *where* the logic lives before any code. Respect the layers (UI / API / Services / Domain / Infrastructure / DB) and the single-owner rule.
- Do not introduce a second owner for an existing concept. If a new or moved owner is genuinely required, write an ADR and stop for human sign-off.
- Keep the Domain pure and framework-free; keep the API thin.
- Migrations must be additive and reversible.

**Deliver:**
1. The canonical owner for this change (existing, or a proposed new one with an ADR: context / decision / consequences / rejected alternatives).
2. The seam: typed inputs and outputs, and which layer each piece belongs to.
3. Sync vs. event-driven, with the reason.
4. The data-model change as an additive migration sketch (expand → migrate → contract).
5. The feature-flag and rollout plan for anything risky.
6. What existing duplicates this change should consolidate or delete.

Flag explicitly if this requires human approval per `CLAUDE.md` §3.
