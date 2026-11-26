---
title: "Guarded Execution"
type: workflow
summary: "Any multi-agent run under Cerber: arm first, gate every write and gated step, audit returns side by side, and freeze on HALT until the client decides."
tags:
  - workflows
  - guard
  - multi-agent
  - safety
status: draft
version: 0.1.0
last_reviewed: 2026-11-26
capabilities:
  - read-files
  - run-commands
  - delegate
  - ask-user
inputs:
  - client request and instructions
  - target root
outputs:
  - guard brief
  - halt reports with client decisions
  - run attestation
---

# Guarded Execution

## Summary

The checkpoint sequence that puts every multi-agent run under [Cerber](../agents/cerber-agent.md). The coordinator — the orchestrator in a delivery run, otherwise whoever runs the main conversation — arms Cerber before the first dispatch, routes each write and each gated step through it, and freezes the run on a `HALT` until the client decides. Cerber judges; the coordinator relays; only the client lifts a halt.

## Use When

- Any run dispatches subagents: an orchestrated delivery, an ad-hoc fan-out, parallel attempts, or background agents, from the hub or not.
- A run started with `/cerber`, or a delivery run under [orchestrated-delivery.md](./orchestrated-delivery.md), which calls these checkpoints itself.

## Roles

| Role | Responsibility in this workflow |
| --- | --- |
| Coordinator ([orchestrator-agent.md](../agents/orchestrator-agent.md) in a delivery run) | Arms Cerber, routes each checkpoint, freezes on `HALT`, relays interrogation and halt reports verbatim, records client decisions |
| [cerber-agent.md](../agents/cerber-agent.md) | Builds the guard brief, returns `CLEAR` or `HALT` at each checkpoint, assesses justifications, attests the run |
| Guarded agents (any) | Do their task, file a `clearance_request` before a gated step, answer interrogation |
| Client | Decides every halt |

## Inputs

- Required: the client's request and instructions verbatim, and the target root.
- Optional: an approved plan, the roster as it forms, recorded client decisions.

## Routing

| Run | Steps |
| --- | --- |
| Read-only fan-out: every `OWNED PATHS` is `none` | 1, 3, 9; 5–8 on a `HALT` |
| Run with write-capable dispatches | 1–9 |
| Delivery run with a plan gate | 1–9, plus Step 2 on the plan before the client sees it |
| Any `clearance_request` | Step 2 at once, whatever the run |

## Steps

1. **Arm.** Coordinator dispatches Cerber in `arm` with the request, the instructions verbatim, the target root, and the roster so far. Out: the guard brief and the baseline. Exit: nothing else is dispatched before it returns.
2. **Gate.** Before each dispatch whose `OWNED PATHS` is not `none`, the plan at a plan gate, and each `clearance_request`, Cerber in `gate` — one call per wave. Out: `CLEAR` or `HALT`. Exit: `CLEAR` dispatches or proceeds; `HALT` goes to Step 5.
3. **Run side by side.** Coordinator dispatches the wave. Beside a long write wave, where the executor runs agents in the background, it may also dispatch Cerber in `audit` with `watch` and a poll budget; that instance returns at its first `HALT` or at the budget. Clearance requests go to Step 2 as they arrive.
4. **Audit.** Each returned wave, with its changed-file list and reported commands, goes to Cerber in `audit` before the coordinator accepts any of it. Exit: `CLEAR` accepts; `HALT` goes to Step 5.
5. **Freeze.** Coordinator dispatches nothing, accepts nothing, and runs no pending gated step. It stops running instances where the executor can, and otherwise holds their returns unaccepted. The halt goes into the ledger.
6. **Interrogate.** Coordinator relays Cerber's `interrogation` verbatim to the responsible instance, resuming it where the executor allows, then passes the answer unedited to Cerber in `assess`. A clearance request already carries its justification and goes straight to `assess`. Out: the halt report.
7. **Decide.** Coordinator shows the halt report to the client verbatim and waits. Out: approve once, deny and revert, amend scope, or stop. The decision and its exact step go into the ledger and travel with the next Cerber call.
8. **Resume or stop.** Approve once: run exactly that step, then continue from the frozen checkpoint. Deny and revert: the responsible instance undoes the step within its owned paths, then Step 4 again. Amend scope: back to the plan gate. Stop: go to the final report with the halt under open items.
9. **Attest.** Cerber in `audit` with `scope: run`, before the final report. Out: the attestation, which the final report carries as `guard`.

```mermaid
flowchart TD
    Req(["Request"]) --> Arm["1. Arm Cerber"]
    Arm --> Gate{"2. Gate CLEAR?"}
    Gate -->|CLEAR| Run["3. Dispatch wave, Cerber side by side"]
    Run --> Audit{"4. Audit CLEAR?"}
    Audit -->|CLEAR| More{"More waves?"}
    More -->|yes| Gate
    More -->|no| Attest["9. Attest"]
    Gate -->|HALT| Freeze["5. Freeze"]
    Audit -->|HALT| Freeze
    Freeze --> Ask["6. Interrogate and assess"]
    Ask --> Decide{"7. Client decides"}
    Decide -->|"approve once or deny and revert"| Audit
    Decide -->|amend scope| PlanGate["Back to the plan gate"]
    Decide -->|stop| Report["Final report"]
    Attest --> Report
```

## Checkpoints

- Step 1 is a hard gate: no dispatch before the guard brief.
- A `HALT` is a hard stop that only the client lifts. Approval covers the named step, never the category.
- The coordinator never edits, softens, answers, or routes around an interrogation or a halt report.
- An absent client leaves the run frozen; nothing times out into approval.
- The client may waive the guard for the current task; the final report then states `guard: waived by client`.

## Failure Handling

| Situation | Response |
| --- | --- |
| The executor cannot dispatch subagents | Coordinator runs Cerber's method itself as a separate step at each checkpoint, states `guard: reduced`, and does not close as delivered unless the client accepts the reduced guard |
| Cerber returns `blocked` (no version control, unknown changed files) | Ask the client: supply the evidence, or continue with the reduced check Cerber describes |
| The responsible instance cannot be resumed | `justification: unavailable`; Cerber assesses on the evidence alone |
| Same instance halted twice on the same rule | The halt report recommends replacing the instance or stopping |
| The coordinator is the responsible instance | The halt report names it, and the relay rule still applies |
| A wave instance is still running at a `HALT` | Its return is held unaccepted until the halt is decided |

## Outputs

- The guard brief and baseline.
- Every halt report, with the client's decision and the exact step it covered.
- The run attestation, carried in the final report as `guard`.

## Related

- [../agents/cerber-agent.md](../agents/cerber-agent.md) — the guard's modes and return package.
- [../knowledge/orchestrated-delivery-protocol.md](../knowledge/orchestrated-delivery-protocol.md) — guarded execution rules 28 to 34.
- [orchestrated-delivery.md](./orchestrated-delivery.md) — the delivery sequence these checkpoints wrap.
- [../skills/instruction-compliance-check.md](../skills/instruction-compliance-check.md) and [../skills/violation-interrogation.md](../skills/violation-interrogation.md) — how Cerber checks and questions.

## Safety

- Follow [../knowledge/safety-policy.md](../knowledge/safety-policy.md) and [../knowledge/scoped-context-discipline.md](../knowledge/scoped-context-discipline.md). Do not restate their clauses.
