[Home](../README.md) · [AI.md](../AI.md) · [Agents](../agents/README.md) · [Skills](../skills/README.md) · [Prompts](./README.md) · [Workflows](../workflows/README.md) · [Knowledge](../knowledge/README.md) · [Templates](../templates/README.md)

# Prompts

Reusable prompt patterns: the copyable block, plus the wrapper that documents what it needs and what it returns.

Each prompt runs as a single executor acting as a Principal Software Engineer: every claim cited, reads scoped, and any change gated behind explicit authorization. The exceptions are [orchestrated-story-execution.md](./orchestrated-story-execution.md) and [orchestrated-review-comment-resolution.md](./orchestrated-review-comment-resolution.md): their executor is the orchestrator, which spawns the delivery team from [../agents/](../agents/README.md) and coordinates rather than implements.

New prompts: copy [../templates/prompt-template.md](../templates/prompt-template.md).

## Available prompts

| Prompt | Purpose | Capabilities |
| --- | --- | --- |
| [project-evaluation.md](./project-evaluation.md) | Codebase audit across 14 criteria, with scored evidence, a tokenized verdict, and a dated report file | read, write |
| [documentation-evaluation.md](./documentation-evaluation.md) | Documentation-only audit across 8 criteria, returned as one table of score, confidence, evidence, and references, with checked claims, navigation probes, a tokenized verdict, and a dated report file | read, write |
| [open-source-safety-evaluation.md](./open-source-safety-evaluation.md) | `/safety-check`: is a downloaded open-source project safe to install and run? Static audit that marks every dependency and checks 19 points — install, open-time, and runtime execution, network, telemetry, tracking, recording, credential access — returning result, severity, and confidence per point, a SAFE-to-UNSAFE verdict with a run-locally recommendation, and a dated report file | read, write, run, web |
| [story-acceptance-criteria-confirmation.md](./story-acceptance-criteria-confirmation.md) | Can this project build the story? Per-criterion feasibility, prerequisites, and a gated plan | read |
| [story-development-completion-evaluation.md](./story-development-completion-evaluation.md) | Was it built? Per-criterion status with verbatim code evidence, and what is left | read |
| [orchestrated-story-execution.md](./orchestrated-story-execution.md) | Delivers a pasted story with the agent team: the orchestrator staffs the run to the story, spawns sub-agents in waves, gates writes on approval, and closes on independent evidence | read, write, run, delegate, ask |
| [orchestrated-review-comment-resolution.md](./orchestrated-review-comment-resolution.md) | Answers pasted code-review comments with the agent team: a ruling and a ready-to-post reply per comment, fixes only for accepted comments behind the plan gate, and independent verification | read, write, run, delegate, ask |
| [bug-fix-diagnosis-and-resolution.md](./bug-fix-diagnosis-and-resolution.md) | Bug triage with root cause, offending-code table, and a gated fix | read, write, run |
| [ai-workspace-setup.md](./ai-workspace-setup.md) | `/setup-ai`: gives any folder a self-contained `.ai/` copied from the hub, a root `AGENTS.md` with the Principal Software Engineer and AI expert perspective, and thin tool adapters, merging existing AI tool rules strictest-wins behind an approval gate | read, write, run, ask |
| [ui-ux-design-consultation.md](./ui-ux-design-consultation.md) | Runs the UI/UX designer on one request: asks only the questions that change the design, then returns a catalog-backed direction and buildable spec, or a severity-rated UX and WCAG 2.2 AA review, writing files only on approval | read, write, run, ask |
| [website-copy-rewrite.md](./website-copy-rewrite.md) | Runs the copywriter on website content in Polish, English, or Ukrainian: audit, edit, rewrite, or localize, with facts locked in a claim ledger, every change logged with its rule, doubtful claims flagged, and edits applied only on approval | read, write, ask |
| [repository-knowledge-graph-creation.md](./repository-knowledge-graph-creation.md) | Builds or refreshes a project root's documentation layer from the folder as it exists now — a `docs/` knowledge base with the projects table and graph, a `README.md` and `docs/` per project, and a docs-first `AGENTS.md` — so agents navigate without searching it all | read, write |

## Related

- Skills: [../skills/README.md](../skills/README.md)
- Contracts: [../knowledge/README.md](../knowledge/README.md)
- Agents: [../agents/README.md](../agents/README.md) — delivery roles reuse these prompts as procedures. The business analyst runs the feasibility prompt, QA the completion prompt, and the architect the bug-fix prompt, rather than duplicating them. [orchestrated-story-execution.md](./orchestrated-story-execution.md) and [orchestrated-review-comment-resolution.md](./orchestrated-review-comment-resolution.md) work the other way round: each is one prompt that drives the whole team.

---

[↑ Back to AI-Hub](../README.md)
