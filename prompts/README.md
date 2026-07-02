# Prompts

Ready-to-run agent prompts, one per engineering operation. Each references the kit docs so the agent follows the same process every time. Fill the `<...>` placeholders and paste into Claude Code (or any agent) that has already read the kit's `CLAUDE.md`.

| Prompt | When to use |
|--------|-------------|
| [`retrofit.prompt.md`](retrofit.prompt.md) | Assess an existing codebase and produce a safe, prioritized remediation roadmap (no rewrite). |
| [`feature.prompt.md`](feature.prompt.md) | Drive a whole feature end-to-end (orchestrates the others). |
| [`architecture.prompt.md`](architecture.prompt.md) | Decide where logic lives before building. |
| [`audit.prompt.md`](audit.prompt.md) | Understand a concept / diagnose before changing. |
| [`implementation.prompt.md`](implementation.prompt.md) | Build to an approved design. |
| [`bugfix.prompt.md`](bugfix.prompt.md) | Root-cause a bug (no band-aids). |
| [`api.prompt.md`](api.prompt.md) | Design or review an endpoint. |
| [`security.prompt.md`](security.prompt.md) | Security review before shipping. |
| [`scalability.prompt.md`](scalability.prompt.md) | Performance & scale review of a hot path. |
| [`deployment.prompt.md`](deployment.prompt.md) | Deploy staging → production. |
| [`release.prompt.md`](release.prompt.md) | Final go/no-go release gate. |

**Convention:** prompts never authorize deploys, pushes, or destructive/outward actions on their own — those always require explicit human approval per `../CLAUDE.md` §3.
