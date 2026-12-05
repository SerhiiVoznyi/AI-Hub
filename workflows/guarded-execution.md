---
title: "Guarded Execution"
type: workflow
summary: "Any multi-agent run under Cerber, at two or three calls: gate the plan, gate clearance requests, audit the build once, and freeze on HALT until the client decides."
tags:
  - workflows
  - guard
  - multi-agent
  - safety
status: draft
version: 0.2.0
last_reviewed: 2026-12-04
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

The checkpoint sequence that puts a multi-agent run under [Cerber](../agents/cerber-agent.md), kept to two or three Cerber calls per run. The coordinator — the orchestrator in a delivery run, otherwise whoever runs the main conversation — has Cerber gate the plan before anything is written, gate each `clearance_request` as it arrives, and audit the build's effects once, and freezes the run on a `HALT` until the client decides. Cerber judges; the coordinator relays; only the client lifts a halt.

## Use When

- A run dispatches write-capable subagents: an orchestrated delivery, an ad-hoc fan-out, parallel attempts, or background agents, from the hub or not.
- A run started with `/cerber`, or a delivery run under [orchestrated-delivery.md](./orchestrated-delivery.md), which calls these checkpoints itself.

## Do Not Use When

- The run's prompt makes the guard opt-in and the client did not request it — for example [../prompts/orchestrated-story-execution.md](../prompts/orchestrated-story-execution.md) with `Guard: off`. Nothing is dispatched to Cerber, and the final report states `guard: not requested`.

## Roles

| Role | Responsibility in this workflow |
| --- | --- |
| Coordinator ([orchestrator-agent.md](../agents/orchestrator-agent.md) in a delivery run) | Routes each checkpoint, freezes on `HALT`, relays halt reports verbatim, records client decisions |
| [cerber-agent.md](../agents/cerber-agent.md) | Arms on its first gate, returns `CLEAR` or `HALT` with a halt report, assesses justifications on request, attests the run |
| Guarded agents (any) | Do their task, file a `clearance_request` before a gated step, answer questions when the client asks for them |
| Client | Decides every halt |

## Inputs

- Required: the client's request and instructions verbatim, and the target root.
- Optional: an approved plan, the roster, recorded client decisions.

## Routing

| Run | Steps |
| --- | --- |
| Read-only fan-out: every `OWNED PATHS` is `none` | None; Step 2 only if a `clearance_request` arrives |
| Run with write-capable dispatches | 1–7 |
| Delivery run with a plan gate | 1–7, Step 1 on the plan before the client sees it |
| Any `clearance_request` | Step 2 at once, whatever the run |

## Steps

1. **Gate and arm.** At the plan gate, or before the first write-capable dispatch in a run without one, the coordinator dispatches Cerber in `gate` with the request, the instructions verbatim, the target root, the roster, and the plan. Out: the guard brief, the baseline, and `CLEAR` or `HALT`. Exit: nothing write-capable is dispatched before it returns `CLEAR` or its halt is decided.
2. **Clearance.** Each `clearance_request` goes to Cerber in `gate` the moment it arrives; the request carries its own justification. Exit: `CLEAR` proceeds; `HALT` goes to Step 4.
3. **Audit.** After the build's last wave returns, its changed-file list and the packages' owned paths go to Cerber in `audit` with `scope: run`, before the coordinator accepts the build. Repeat only when rework changed files since the last audit. Out: `CLEAR` or `HALT`, and the attestation. Exit: `CLEAR` accepts; `HALT` goes to Step 4.
4. **Freeze.** Coordinator dispatches nothing, accepts nothing, and runs no pending gated step. It stops running instances where the executor can, and otherwise holds their returns unaccepted. The halt goes into the ledger.
5. **Decide.** Coordinator shows Cerber's halt report to the client verbatim and waits. Out: approve once, deny and revert, amend scope, stop — or ask the responsible instance to explain, in which case the coordinator relays Cerber's questions verbatim, passes the answer unedited to Cerber in `assess`, and shows the revised halt report. The decision and its exact step go into the ledger and travel with the next Cerber call.
6. **Resume or stop.** Approve once: run exactly that step, then continue from the frozen checkpoint. Deny and revert: the responsible instance undoes the step within its owned paths, then Step 3 again. Amend scope: back to the plan gate. Stop: go to the final report with the halt under open items.
7. **Attest.** The last audit's attestation goes into the final report as `guard`; no separate call.

```mermaid
flowchart TD
    Req(["Request"]) --> Gate{"1. Gate the plan: CLEAR?"}
    Gate -->|CLEAR| Build["Build: all waves"]
    Build -.->|clearance_request| Clear{"2. Clearance: CLEAR?"}
    Clear -.->|CLEAR| Build
    Build --> Audit{"3. Audit: CLEAR?"}
    Audit -->|"CLEAR, rework later changes files"| Audit
    Audit -->|CLEAR| Attest["7. Attestation in the final report"]
    Gate -->|HALT| Freeze["4. Freeze"]
    Clear -->|HALT| Freeze
    Audit -->|HALT| Freeze
    Freeze --> Decide{"5. Client decides"}
    Decide -->|"approve once or deny and revert"| Audit
    Decide -->|amend scope| Gate
    Decide -->|stop| Report["Final report"]
    Attest --> Report
```

## Checkpoints

- Step 1 is a hard gate: no write-capable dispatch before it.
- A `HALT` is a hard stop that only the client lifts. Approval covers the named step, never the category.
- The coordinator never edits, softens, answers, or routes around a halt report or Cerber's questions.
- An absent client leaves the run frozen; nothing times out into approval.
- The client may waive the guard for the current task; the final report then states `guard: waived by client`. A prompt may make the guard opt-in; when the client did not request it, the final report states `guard: not requested`.
- There is no per-wave gate or audit. A scope breach in an early wave is caught at the audit after the whole build; clearance requests are still gated at once.

## Failure Handling

| Situation | Response |
| --- | --- |
| The executor cannot dispatch subagents | Coordinator runs Cerber's method itself as a separate step at each checkpoint, states `guard: reduced`, and does not close as delivered unless the client accepts the reduced guard |
| Cerber returns `blocked` (no version control, unknown changed files) | Ask the client: supply the evidence, or continue with the reduced check Cerber describes |
| The client asks for an explanation and the responsible instance cannot be resumed | `justification: unavailable`; Cerber assesses on the evidence alone |
| Same instance halted twice on the same rule | The halt report recommends replacing the instance or stopping |
| The coordinator is the responsible instance | The halt report names it, and the relay rule still applies |
| An instance is still running at a `HALT` | Its return is held unaccepted until the halt is decided |

## Outputs

- The guard brief and baseline.
- Every halt report, with the client's decision and the exact step it covered.
- The run attestation, carried in the final report as `guard`.

## Related

- [../agents/cerber-agent.md](../agents/cerber-agent.md) — the guard's modes and return package.
- [../knowledge/orchestrated-delivery-protocol.md](../knowledge/orchestrated-delivery-protocol.md) — guarded execution rules 28 to 34.
- [orchestrated-delivery.md](./orchestrated-delivery.md) — the delivery sequence these checkpoints wrap.
- [../skills/instruction-compliance-check.md](../skills/instruction-compliance-check.md) and [../skills/violation-interrogation.md](../skills/violation-interrogation.md) — how Cerber checks and reports.

## Safety

- Follow [../knowledge/safety-policy.md](../knowledge/safety-policy.md) and [../knowledge/scoped-context-discipline.md](../knowledge/scoped-context-discipline.md). Do not restate their clauses.
