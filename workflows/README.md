[Home](../README.md) · [AI.md](../AI.md) · [Agents](../agents/README.md) · [Skills](../skills/README.md) · [Prompts](../prompts/README.md) · [Workflows](./README.md) · [Knowledge](../knowledge/README.md) · [Templates](../templates/README.md)

# Workflows

Multi-step execution patterns where the sequence itself is the value: order of operations, role handoffs, checkpoints, and failure handling.

New workflows: copy [../templates/workflow-template.md](../templates/workflow-template.md).

## Available workflows

| Workflow | Purpose |
| --- | --- |
| [orchestrated-delivery.md](./orchestrated-delivery.md) | End-to-end run for the [agents/](../agents/README.md) team: triage, analysis, design, budget, client gate, parallel build, panel verification, bounded rework |
| [guarded-execution.md](./guarded-execution.md) | Any multi-agent run under Cerber, at two or three calls: gate the plan, gate clearance requests, audit the build once, freeze on `HALT` until the client decides |

## Related

- Roles: [../agents/README.md](../agents/README.md)
- Coordination rules: [../knowledge/orchestrated-delivery-protocol.md](../knowledge/orchestrated-delivery-protocol.md)
- Single-executor runs: [../prompts/README.md](../prompts/README.md) — evaluation, feasibility, completion, and bug fix are each one prompt

---

[↑ Back to AI-Hub](../README.md)
