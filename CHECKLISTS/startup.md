# CHECKLIST — Project Startup

> Run this once when starting a new product with the kit. It turns the generic kit into *your specific product's* foundation.

## Foundation
- [ ] Kit copied/referenced into the project (`docs/engineering-os/`, submodule, or sibling repo).
- [ ] `templates/project-CLAUDE.template.md` copied to project root as `CLAUDE.md`.
- [ ] Every `<placeholder>` in the project `CLAUDE.md` filled: identity, offer/ICP (if relevant), stack, environments, constraints.
- [ ] Project `CLAUDE.md` points the agent at the kit: "Read `CLAUDE.md`, then `ARCHITECTURE.md`, then `AUDIT.md`."

## Architecture
- [ ] Layers defined for this stack (UI / API / Services / Domain / Infrastructure / Database).
- [ ] **Canonical owners table filled** — every core concept has exactly one owner (`ARCHITECTURE.md` §2). Copy `templates/architecture-template.md`.
- [ ] Multi-tenancy model decided and written (how isolation is enforced).
- [ ] Source-of-truth vs. derived read models identified.

## Repo & process
- [ ] Repo initialized; `main` protected; branches + PR review required.
- [ ] `.gitignore` covers secrets/env/build artifacts.
- [ ] Secret manager chosen; no secrets in repo. Secret-scanning hook enabled (`SECURITY.md`).
- [ ] CI runs tests + lint on every PR; red build blocks merge.
- [ ] Migration tooling set up; additive/reversible convention enforced (`DATABASE.md`).
- [ ] Production-parity DB engine available for testing (`IMPLEMENTATION.md` stage 7).

## Environments
- [ ] Local, staging (production-like), production defined (`DEPLOYMENT.md`).
- [ ] Feature-flag system in place.
- [ ] Observability: logging, metrics, error tracking, alerting wired from day one.
- [ ] Rollback mechanism proven (deploy previous tag) *before* the first real release.

## Standards adopted
- [ ] Team/collaborators pointed at the kit and expected to follow it.
- [ ] `TESTING.md`, `SECURITY.md`, `API.md`, `UI.md`, `AI.md` reviewed for this stack.
- [ ] `DEFINITION OF DONE` (`CLAUDE.md` §5) agreed by everyone who ships.
