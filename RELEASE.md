# RELEASE.md — Release Checklist

> Every release follows the same invariant sequence. It does not vary under deadline pressure — that's when it matters most. If you can't complete the sequence, you're not releasing.

---

## The invariant sequence

```
Repo → Tests → Staging → Manual QA → Production → Smoke Test → Monitoring → Rollback Window
```

This is the same spine as `DEPLOYMENT.md`, framed as a release gate. Each arrow is a gate you must pass, not a step you may skip.

---

## Pre-release gates

- [ ] **Repo** — change is merged to the release branch and tagged. Nothing releases that isn't a tagged commit. No local/uncommitted state.
- [ ] **Tests** — full CI green: unit, integration, e2e, and every regression test. Red build = no release.
- [ ] **Migrations** — additive, reversible, tested up/down, and sequenced (expand this release; contract in a later one) (`DATABASE.md`).
- [ ] **Feature flags** — new risky behavior is behind a flag in its planned launch state (off / small ramp).
- [ ] **Security** — pre-ship security checklist passed; no secrets in the diff (`SECURITY.md`).
- [ ] **Rollback plan** — the exact rollback command/steps are written down before deploying.
- [ ] **Observability** — logs/metrics/alerts for the new behavior are in place; you know what "healthy" looks like.

---

## Release gates

- [ ] **Staging** — the tagged commit deployed and green in a production-like env.
- [ ] **Manual QA** — the real customer workflow exercised through the browser (`CHECKLISTS/staging.md`).
- [ ] **Production** — the *same* tagged commit deployed; migrations run.
- [ ] **Smoke test** — production smoke suite passes immediately (auth, core workflow, health).
- [ ] **Monitoring** — error rate, latency, and the feature's success metric watched live.
- [ ] **Rollback window** — someone stays attentive for the defined window (e.g. 30–60 min). No fire-and-forget.

---

## Post-release

- [ ] Ramp the feature flag as confidence grows; note the final state.
- [ ] Confirm the success metric moved as intended (`IMPLEMENTATION.md` stage 11).
- [ ] Close the loop: update docs, changelog, and — if anything surprised you — **this kit**.

---

## Rollback triggers (decide before you ship)

Write these down *before* release so no one is making the call under adrenaline:

- Error rate crosses `X%` over baseline → roll back.
- p95 latency crosses `Y ms` → roll back.
- A specific error signature appears → roll back.
- The feature's success metric moves the wrong way → flag off.

Fastest rollback for a feature-level problem is turning the flag **off**. For a code-level problem, redeploy the previous tagged commit.

---

## Hard rules

- No release on a red build. No release without a rollback path. No release straight to production skipping staging + QA. Pressure does not create exceptions (`CLAUDE.md`).
