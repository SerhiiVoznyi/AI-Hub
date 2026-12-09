![AI-Hub](.assets/banner.png)

# AI-Hub

AI-Hub is a curated collection of AI artifacts, patterns, and frameworks focused on competency, not tools.

**Start here:** [AI.md](AI.md) — canonical entry point for repository structure, the artifact schema, and contribution rules.

## Browse

| Folder | What lives here |
| --- | --- |
| [agents/](agents/README.md) | Delivery team roles, including the review panel |
| [skills/](skills/README.md) | Atomic capabilities and techniques |
| [prompts/](prompts/README.md) | Prompt patterns and reusable task setups |
| [workflows/](workflows/README.md) | Multi-step execution patterns |
| [knowledge/](knowledge/README.md) | Stable concepts, glossaries, and shared contracts |
| [templates/](templates/README.md) | Starter files, the frontmatter schema, and the body rules |

## Quick links

- [Safety policy](knowledge/safety-policy.md) — operational guardrails for every agent, prompt, and skill
- [Orchestrated delivery](workflows/orchestrated-delivery.md) — triage, design, client gate, parallel build, panel verification
- [Orchestrator agent](agents/orchestrator-agent.md) — owns a request end to end and is the only role that talks to the client
- [Delivery protocol](knowledge/orchestrated-delivery-protocol.md) — packets, returns, budgets, loop limits, and guarded execution
- [Cerber agent](agents/cerber-agent.md) — execution guardian for multi-agent runs (opt-in for the orchestrated prompts): halts on instruction or safety violations and asks you
- [Guarded execution](workflows/guarded-execution.md) — `/cerber`: gate the plan, gate clearance requests, audit the build once, freeze on `HALT`, decide
- [Project evaluation](prompts/project-evaluation.md) — Principal-Engineer codebase audit across 14 criteria
- [Documentation evaluation](prompts/documentation-evaluation.md) — documentation-only audit of human onboarding and AI friendliness across 8 criteria
- [Open-source safety evaluation](prompts/open-source-safety-evaluation.md) — `/safety-check`: can a downloaded project be run locally? Every dependency marked; auto-execution, network, telemetry, tracking, and credential access checked; SAFE-to-UNSAFE verdict
- [Story completion evaluation](prompts/story-development-completion-evaluation.md) — is the story implemented, and is every criterion met
- [Bug fix diagnosis and resolution](prompts/bug-fix-diagnosis-and-resolution.md) — triage, root cause, gated fix
- [AI workspace setup](prompts/ai-workspace-setup.md) — `/setup-ai`: a self-contained `.ai/` copied from this hub, a root `AGENTS.md` with the Principal Software Engineer and AI expert perspective, and thin tool adapters, merging existing AI tool rules
- [UI/UX design consultation](prompts/ui-ux-design-consultation.md) — asks the questions that change the design, then returns a catalog-backed direction and spec, or a UX and WCAG 2.2 AA review; run by the [UI/UX designer agent](agents/ui-ux-designer-agent.md)
- [Website copy rewrite](prompts/website-copy-rewrite.md) — audits, corrects, rewrites, or localizes website content in Polish, English, and Ukrainian, with facts locked and every change logged; run by the [copywriter agent](agents/copywriter-agent.md)
- [Repository knowledge graph creation](prompts/repository-knowledge-graph-creation.md) — a `docs/` knowledge base, a `README.md` and `docs/` per project, and a docs-first `AGENTS.md`, so agents navigate any repository without searching it all

## Tool adapters

Thin, tool-specific adapters. They point back to [AI.md](AI.md) and the role files in [agents/](agents/README.md), and must not become alternate sources of truth:

- [`.cursor/rules/ai-hub.mdc`](.cursor/rules/ai-hub.mdc) — Cursor entry rule
- [`.coding-assistant/instructions.md`](.coding-assistant/instructions.md) — generic coding-assistant adapter
- [`.coding-assistant/context.md`](.coding-assistant/context.md) — short purpose context
- `.cursor/agents/`, `.claude/agents/`, `.codex/agents/` — agent adapters, one thin file per role
- `.claude/skills/orchestrate/`, `.agents/skills/orchestrate/` — the `/orchestrate` entry skill
- `.claude/skills/cerber/`, `.agents/skills/cerber/` — the `/cerber` entry skill for guarded multi-agent runs
- `.claude/skills/setup-ai/`, `.agents/skills/setup-ai/` — the `/setup-ai` entry skill; copy both folders to `~/.claude/skills/` and `~/.agents/skills/` to use it in any folder
- `.claude/skills/safety-check/`, `.agents/skills/safety-check/` — the `/safety-check` entry skill; install it the same way as `/setup-ai`
