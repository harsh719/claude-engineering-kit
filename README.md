# Claude Engineering Kit

A reusable **Engineering Operating System** for building clean, scalable, and sustainable SaaS products with Claude Code (or any capable engineering agent).

This is not a collection of one-off prompts. It is a *foundation* — a set of principles, processes, checklists, templates, and prompts that every new product inherits from day one. Instead of re-explaining your engineering philosophy on every project, you point the agent (and your collaborators) at this kit, and they build to the same standard automatically.

> **The core idea:** every production issue you solve should become an improvement to this kit — not just a fix in one app. You improve the foundation once; every future product inherits it.

---

## Who this is for

- **You**, starting a new product and wanting a strong foundation from commit #1.
- **Collaborators / contractors / teammates** you bring in — they read this first and build the way you build.
- **Claude Code and other agents** — they load `CLAUDE.md` first and follow the documented process.

---

## How to use it (new project)

1. **Copy or reference** this kit into your new project (as a `docs/engineering-os/` folder, a git submodule, or a cloned sibling repo).
2. **Fill in the project manifest.** Copy [`templates/project-CLAUDE.template.md`](templates/project-CLAUDE.template.md) into your project root as `CLAUDE.md` and fill every `<placeholder>`. This is where the generic kit becomes *your specific product*: its canonical owners, stack, ICP, and constraints.
3. **Point the agent at it.** In your project's `CLAUDE.md`, keep the line: *"Read the Claude Engineering Kit before acting: start with `CLAUDE.md`, then `ARCHITECTURE.md`, then `AUDIT.md`."*
4. **Build against the process.** Use [`IMPLEMENTATION.md`](IMPLEMENTATION.md) for the feature lifecycle, the [`prompts/`](prompts/) for repeatable operations, and the [`CHECKLISTS/`](CHECKLISTS/) at each gate.
5. **Feed lessons back.** When something breaks in production, fix the app *and* update the relevant kit doc so the class of bug becomes impossible to reintroduce.

---

## What's inside

| File | Purpose |
|------|---------|
| [`CLAUDE.md`](CLAUDE.md) | The constitution — non-negotiable engineering rules. Read first. |
| [`ARCHITECTURE.md`](ARCHITECTURE.md) | Canonical layering and single-owner architecture blueprint. |
| [`IMPLEMENTATION.md`](IMPLEMENTATION.md) | The lifecycle every feature follows. |
| [`AUDIT.md`](AUDIT.md) | Bottom-up audit methodology (DB → workflow), not top-down guessing. |
| [`DEPLOYMENT.md`](DEPLOYMENT.md) | Staging → production process with rollback. |
| [`TESTING.md`](TESTING.md) | Validation standards and the testing pyramid. |
| [`SECURITY.md`](SECURITY.md) | Security checklist and defaults. |
| [`PERFORMANCE.md`](PERFORMANCE.md) | Performance budgets and checklist. |
| [`SCALABILITY.md`](SCALABILITY.md) | Scale guidelines and failure modes. |
| [`DATABASE.md`](DATABASE.md) | Database rules — migrations, isolation, integrity. |
| [`API.md`](API.md) | API conventions and contracts. |
| [`UI.md`](UI.md) | Frontend architecture principles. |
| [`AI.md`](AI.md) | Standards for integrating AI safely into a product. |
| [`PRODUCT.md`](PRODUCT.md) | Product design principles learned in the field. |
| [`BUGS.md`](BUGS.md) | Root-cause methodology — read before fixing anything. |
| [`RELEASE.md`](RELEASE.md) | The invariant release sequence. |
| [`CHECKLISTS/`](CHECKLISTS/) | Copy-paste gates: startup, staging, production, audit. |
| [`templates/`](templates/) | Feature, service, module, architecture, and project-CLAUDE templates. |
| [`prompts/`](prompts/) | Ready-to-run agent prompts for each engineering operation. |

---

## The philosophy in one screen

- Repository is the single source of truth. Never hotfix production.
- Architecture before implementation. Audit before fixing. Root cause before patching.
- One canonical owner for every business concept. No duplicate logic. No duplicate SQL.
- Additive, reversible migrations only. Multi-tenant isolation by default.
- Staging before production. Browser QA before production. Rollback ready for every deploy.
- Everything observable. Everything testable. Every bug ends in a regression test.
- AI recommends; it never silently mutates source-of-truth state.

Read [`CLAUDE.md`](CLAUDE.md) for the full contract.

---

## License

MIT — see [`LICENSE`](LICENSE). Use it, fork it, adapt it. If it saves you a production incident, that's the point.
