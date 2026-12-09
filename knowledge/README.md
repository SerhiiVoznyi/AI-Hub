[Home](../README.md) · [AI.md](../AI.md) · [Agents](../agents/README.md) · [Skills](../skills/README.md) · [Prompts](../prompts/README.md) · [Workflows](../workflows/README.md) · [Knowledge](./README.md) · [Templates](../templates/README.md)

# Knowledge

Stable concepts and shared contracts. Agents, prompts, skills, and workflows **link** these documents and cite their numbered rules instead of restating them.

New knowledge docs: copy [../templates/knowledge-template.md](../templates/knowledge-template.md).

## Available knowledge

| Document | Purpose |
| --- | --- |
| [safety-policy.md](./safety-policy.md) | Operational guardrails: destructive operations, secrets, scope and approvals, supply chain, AWS, untrusted input, coding posture |
| [scoped-context-discipline.md](./scoped-context-discipline.md) | What may be read or searched into context, and how to bound it |
| [orchestrated-delivery-protocol.md](./orchestrated-delivery-protocol.md) | Delivery topology, dispatch packet, return packages, budgets, output economy, rework limits, final report, guarded execution |
| [principal-perspective.md](./principal-perspective.md) | The default role for every conversation: Principal Software Engineer and AI expert, and the role-override rule |
| [instruction-precedence.md](./instruction-precedence.md) | Which instruction wins at runtime, and strictest-wins rules for merging instruction files |
| [ai-workspace-contract.md](./ai-workspace-contract.md) | What `/setup-ai` produces: `.ai/` layout, ownership and sync, managed blocks, file shapes, roots, validation |
| [ai-tool-artifact-catalog.md](./ai-tool-artifact-catalog.md) | Where each AI tool keeps instructions, how it scopes them, and the pointer that replaces them |
| [polish-copy-conventions.md](./polish-copy-conventions.md) | Polish web copy: typography, non-breaking spaces, capitalization, forms of address, number formats, common errors |
| [english-copy-conventions.md](./english-copy-conventions.md) | English web copy: one variant, punctuation, numbers, plain language, inclusive wording, errors typical of Polish and Ukrainian writers |
| [ukrainian-copy-conventions.md](./ukrainian-copy-conventions.md) | Ukrainian web copy: 2019 orthography, typography, euphony, forms of address, number formats, Russianisms to remove |

## Who should link what

| Consumer | Prefer these |
| --- | --- |
| Anything that changes systems | [safety-policy.md](./safety-policy.md) |
| Anything that reads a repository | [scoped-context-discipline.md](./scoped-context-discipline.md) |
| Any role in [../agents/](../agents/README.md) | [safety-policy.md](./safety-policy.md), [scoped-context-discipline.md](./scoped-context-discipline.md), [orchestrated-delivery-protocol.md](./orchestrated-delivery-protocol.md) |
| Anything that sets up or merges AI instructions in a target | [ai-workspace-contract.md](./ai-workspace-contract.md), [instruction-precedence.md](./instruction-precedence.md), [ai-tool-artifact-catalog.md](./ai-tool-artifact-catalog.md) |
| A workspace's `AGENTS.md` Perspective | [principal-perspective.md](./principal-perspective.md) |
| Anything that writes, edits, or localizes website copy | [polish-copy-conventions.md](./polish-copy-conventions.md), [english-copy-conventions.md](./english-copy-conventions.md), [ukrainian-copy-conventions.md](./ukrainian-copy-conventions.md), for each language involved |

Cite a clause by number — "safety policy rule 12" — rather than quoting it.

---

[↑ Back to AI-Hub](../README.md)
