# Prompt: Feature (end-to-end)

Use to drive a whole feature through the lifecycle. This orchestrates the other prompts.

---

You are delivering `<FEATURE>` end-to-end. Follow `IMPLEMENTATION.md` and fill `templates/feature-template.md` as you go. Move through the stages in order; do not skip.

1. **Requirement** — restate the user outcome, acceptance criteria, and the success metric. Confirm scope and non-goals.
2. **Architecture** — run `prompts/architecture.prompt.md`. Get the owner + seam decided. Stop for sign-off if a new/moved owner or approval item arises.
3. **Audit** — run `prompts/audit.prompt.md` on the concept. Surface duplicates to consolidate.
4. **Implement** — run `prompts/implementation.prompt.md`. Right layers, delete duplicates, add observability.
5. **Test** — unit + integration + e2e + regression; tenant isolation where relevant (`TESTING.md`).
6. **DB** — migration up/down locally, then on the production-parity engine (`DATABASE.md`).
7. **QA** — walk the whole customer workflow via the real UI (`CHECKLISTS/staging.md`).
8. **Release** — only on approval; follow `RELEASE.md` / `CHECKLISTS/production.md`.
9. **Monitor** — confirm the success metric moved; ramp the flag.

**Rules:** the diff is the proposal; keep changes small; no stage-skipping; no deploy/commit without approval (`CLAUDE.md` §3). At each stage, produce the stage's exit artifact before moving on. If you feed a lesson back into the kit, note it.
