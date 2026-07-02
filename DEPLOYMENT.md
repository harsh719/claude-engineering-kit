# DEPLOYMENT.md — Staging → Production

> Deployment is a process, not an event. The same sequence runs every time. Predictability is the point.

---

## Principles

- **Repo is the source of truth.** You deploy an immutable, tagged commit — never local uncommitted state, never a hand-edit on the server.
- **Staging mirrors production.** Same engine versions, same config shape, same feature-flag system. If staging isn't production-like, it isn't staging.
- **Every deploy is reversible.** You know the rollback command before you run the deploy command.
- **Dark-launch risk.** Risky changes ship behind a flag, off, then ramp.

---

## The sequence

```
Repo → Tests → Staging → Manual QA → Production → Smoke Test → Monitoring → Rollback Window
```

1. **Repo** — merge to the release branch; tag the commit. Nothing deploys that isn't tagged.
2. **Tests** — full CI green (unit, integration, e2e). No green, no deploy.
3. **Staging** — deploy the tagged commit to staging. Run migrations (additive, reversible).
4. **Manual QA** — exercise the real customer workflow through the browser (`CHECKLISTS/staging.md`).
5. **Production** — deploy the *same* tagged commit. Run migrations. Keep the feature flag in its planned launch state.
6. **Smoke test** — run the production smoke suite immediately (auth, core workflow, health endpoints).
7. **Monitoring** — watch error rate, latency, and the feature's success metric.
8. **Rollback window** — stay attentive for a defined window (e.g. 30–60 min). Do not walk away from a fresh deploy.

---

## Migrations during deploy

Use expand → migrate → contract so old and new code coexist safely:

1. **Expand** — additive schema change (new column/table), deployed first. Old code ignores it.
2. **Migrate** — backfill and start writing the new shape (dual-write if needed).
3. **Contract** — remove the old shape only after all code uses the new one, in a *later* deploy.

Never combine a destructive change with the deploy that stops using the old shape. See `DATABASE.md`.

---

## Rollback

- **Code:** redeploy the previous tagged commit. This must be a single, known command.
- **Schema:** because migrations are additive and reversible, rolling back code does not require rolling back schema (the expand step is backward-compatible). If you must revert schema, run the migration's `down`.
- **Flags:** the fastest rollback is turning a feature flag off — prefer it for feature-level issues.
- **Decide the trigger in advance:** what metric threshold or error signature means "roll back now" rather than "debug in place."

---

## Environments

| Env | Purpose | Data | Who deploys |
|-----|---------|------|-------------|
| Local | Development | Disposable | Anyone |
| Staging | Production-like validation | Synthetic / anonymized | Anyone, after tests |
| Production | Real users | Real | Only with approval (`CLAUDE.md` §3) |

---

## Hard rules

- No hotfixing production directly (`CLAUDE.md` §1). The fix goes through the sequence — pressure does not exempt it.
- No deploy without a rollback path.
- No deploy on top of a red build.
- One tagged commit flows all the way through; you do not build a different artifact for prod than you QA'd on staging.
