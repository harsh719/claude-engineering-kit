# Prompt: Retrofit Assessment (Existing Codebase)

Use to assess an existing product against the kit and produce a safe, prioritized remediation roadmap. This is the Phase 1 tool of `ADOPTION.md`. It does **not** change code.

---

You are assessing an existing codebase to bring it onto the Claude Engineering Kit. Follow `ADOPTION.md` (Phase 1) and audit bottom-up per `AUDIT.md`. **Do not change any code or propose a rewrite.** Your job is to map reality and produce a risk-ranked roadmap.

**Assess, concretely (cite files/line numbers):**

1. **Actual architecture** — where does business logic *really* live (UI? controllers? SQL? scattered)? Map the layers as they are, not as intended.
2. **Ownership conflicts** — for each core concept (User, Auth, Billing, Metric, and the product's own concepts), list **every** place that writes it. Flag every concept with more than one writer as an ownership conflict.
3. **Duplicates** — duplicated business logic, duplicated SQL, and the same value derived differently in different places.
4. **Risk inventory** — exposed secrets; queries missing tenant scoping; destructive/irreversible migrations; missing backups/rollback; missing tests; missing observability.
5. **Blast radius ranking** — order every issue by worst-case impact: data loss > data leak > money > trust > annoyance.

**Deliver:**
1. The current-state architecture + ownership map (fill `templates/architecture-template.md` with reality).
2. The ownership-conflict list and duplicate inventory.
3. The risk-ranked remediation backlog.
4. A **phased roadmap** mapped to `ADOPTION.md`:
   - Phase 2 (Stabilize) — the safety nets to build first (secrets, backup/restore, rollback, observability, first characterization tests).
   - Phase 3 (Ownership) — which single concept to strangle first, and the strangler steps for it.
   - Phase 4 (Harden) — the sprint order by risk.
5. An explicit "**do not rewrite**" note and, for the first Phase 3 target, the smallest safe first step.

Be honest and specific. If the foundation is weak, say exactly where and why, with evidence from the code. Do not sugarcoat and do not propose boiling the ocean — the value is a safe, incremental path.
