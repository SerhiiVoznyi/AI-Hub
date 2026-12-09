---
title: "Orchestrated Delivery"
type: workflow
summary: "End-to-end delivery run: triage, analysis, design, budget, client gate, parallel build, panel verification, bounded rework."
tags:
  - workflows
  - orchestration
  - delivery
  - multi-agent
status: draft
version: 0.5.0
last_reviewed: 2026-12-09
capabilities:
  - read-files
  - edit-files
  - run-commands
  - delegate
  - ask-user
inputs:
  - client request
  - target project
outputs:
  - approved plan
  - implemented change with evidence
  - final report to the client
---

# Orchestrated Delivery

## Summary

The sequence the team in [../agents/README.md](../agents/README.md) follows from a client request to a delivered change. The orchestrator owns the sequence and the client relationship; each specialist owns one step. The run is sized to the request first, so a question never pays for a full delivery cycle.

## Use When

- A request needs more than one competency, or needs verification independent of whoever implements it.
- Work must be split across roles that cannot negotiate with each other mid-task.
- A change needs a client decision before anything is written.

## Roles

| Role | Responsibility in this workflow |
| --- | --- |
| [orchestrator-agent.md](../agents/orchestrator-agent.md) | Owns the sequence, dispatches every step, is the only contact with the client |
| [task-analyst-agent.md](../agents/task-analyst-agent.md) | Triage: classifies the request, decomposes it, recommends the path |
| [business-analyst-agent.md](../agents/business-analyst-agent.md) | Story, acceptance criteria, feasibility |
| [solution-architect-agent.md](../agents/solution-architect-agent.md) | Design, contracts, work packages; bug diagnosis |
| [ui-ux-designer-agent.md](../agents/ui-ux-designer-agent.md) | UX discovery and specification at Step 3 when a UI surface has no settled design; UX review at Step 7 when one changed |
| [token-optimizer-agent.md](../agents/token-optimizer-agent.md) | Budgets and context packs for the steps that follow |
| [backend-developer-agent.md](../agents/backend-developer-agent.md) · [frontend-developer-agent.md](../agents/frontend-developer-agent.md) | Implement one work package each |
| [copywriter-agent.md](../agents/copywriter-agent.md) | Owns content packages: user-facing text in Polish, English, and Ukrainian, edited inside text-only owned paths |
| [qa-engineer-agent.md](../agents/qa-engineer-agent.md) | Authors acceptance tests, then verifies independently |
| [code-reviewer-agent.md](../agents/code-reviewer-agent.md) | Review lead; runs the specialist panel and merges one verdict |
| [cerber-agent.md](../agents/cerber-agent.md) | Guards the run per [guarded-execution.md](./guarded-execution.md), when the run is guarded: gates the plan at Step 5 and every `clearance_request`, audits the build once before Step 7, halts on violations, and its last audit is the attestation for Step 9 |

## Inputs

- Required: a client request, and a target project the specialists can read.
- Optional: existing acceptance criteria; architectural constraints and priorities; repository knowledge files — a `docs/` knowledge base, and a `README.md` and `docs/` per project — from [../prompts/repository-knowledge-graph-creation.md](../prompts/repository-knowledge-graph-creation.md).

## Routing

Step 1 decides the path. Running steps a request does not need is the most common way this workflow wastes effort. Every path runs under [guarded-execution.md](./guarded-execution.md), sized by its own routing table, unless the run's prompt makes the guard opt-in and the client did not request it. The Cerber steps below apply only to guarded runs.

| Request | Path |
| --- | --- |
| Question or investigation | Step 1, then the orchestrator answers or dispatches one read-only investigation. No build, no panel. |
| Bug | Steps 1, 3 (diagnose), 5, 6, 7, 9 |
| Small change: one layer, few files, no safety flags | Steps 1, 5, 6, 7, 9 — the orchestrator writes 1–3 criteria itself at Step 1 |
| Feature or story | All steps |
| Unfamiliar or large repository | Add Step 4 to any path above |

## Steps

1. **Triage.** Task analyst. In: the client request. Out: classification, decomposition, recommended path, blocking questions. Exit: the orchestrator has a brief it can route, with material ambiguity resolved by the client.
2. **Analyze.** Business analyst. In: the brief. Out: story, `AC-1…n`, per-criterion feasibility. Exit: criteria are stable and no question blocks. A `NOT_FEASIBLE` verdict ends the run at Step 9.
3. **Design.** Solution architect. In: approved criteria, or a bug report in diagnose mode. Out: contracts, work packages with owned paths, test strategy, safety flags. Exit: every criterion maps to a package and a test, parallel packages own disjoint paths, and contracts precede their consumers. When a UI surface has no settled design, the UI/UX designer runs `discover`, then `design`, and its specification becomes the design notes for the frontend packages.
4. **Economize.** Token optimizer. In: the plan and the repository. Out: a budget per step and a context pack per package. Exit: each downstream packet can carry pointers instead of file bodies. Skip for small, familiar work.
5. **Plan gate.** Orchestrator and client. In: criteria, approach, packages, safety flags, and Cerber's gate findings on the plan. Out: approval, revision, or stop. Exit: the client has approved. Nothing is written before this.
6. **Build.** Developers in parallel where paths are disjoint, and the copywriter on any content package; QA authors acceptance tests alongside, from the criteria only. Cerber gates every `clearance_request`, and audits the build once after its last wave. In: one work package each. Out: implementation, tests, real command results, criterion-to-evidence map. Exit: every package returns `done`, `blocked`, or `failed`, and Cerber's audit of the build is `CLEAR` or its halt is decided.
7. **Verify.** QA verification and the review panel, in parallel, over the integrated build, joined by the UI/UX designer in `review` when a UI surface changed. In: criteria, plan, changed-file list, commands — never the implementers' narrative. Out: a `PASS`/`FAIL` verdict with evidence, and one merged `APPROVE`/`CHANGES_REQUESTED` with findings. Exit: both verdicts are in.
8. **Rework.** Orchestrator classifies the outcome, then returns findings to the specialist that produced the work. Out: corrected work. Exit: Step 7 passes, or the loop limit is reached and the run replans or escalates.
9. **Deliver.** Orchestrator, with Cerber's attestation from its last audit, re-audited first only when rework changed files since. Out: the final report, carrying the attestation as `guard`. Exit: the client has the outcome, the evidence, and the open items.

```mermaid
flowchart TD
    Client(["Client"]) <--> Orch["Orchestrator"]
    Orch <-.->|"if guarded, gate and audit: CLEAR or HALT"| Guard["Cerber guard"]
    Orch --> Triage["1. Triage"]
    Triage --> Analyze["2. Analyze"]
    Analyze --> Design["3. Design"]
    Design --> Econ["4. Economize"]
    Econ --> Gate{"5. Plan approved?"}
    Gate -->|revise| Design
    Gate -->|yes| Build["6. Build in parallel"]
    Build --> Verify["7. Verify: QA plus review panel"]
    Verify -->|"8. rework, max 2 rounds"| Build
    Verify -->|pass| Report["9. Deliver"]
    Report --> Orch
```

## Checkpoints

- **Step 5 is a hard gate.** No file is written until the client approves the plan.
- Every safety flag — destructive operations, secrets, IAM or infrastructure, public contracts, migrations, new dependencies — is surfaced as a client decision at Step 5, or the moment it is discovered.
- After two failed rework rounds on the same issue, the client decides.
- A Cerber `HALT` is a hard stop at any step; only the client lifts it, per [guarded-execution.md](./guarded-execution.md).
- Only the client may waive a checkpoint, and only for the current task.

## Failure Handling

| Situation | Response |
| --- | --- |
| Blocking question at any step | Orchestrator asks the client, then re-dispatches the same step with the answer |
| Specialist returns `blocked` | Orchestrator supplies the missing input, re-scopes the package, or escalates; it never widens the specialist's paths for it |
| Verification `FAIL` or review `CHANGES_REQUESTED` | Step 8, findings only, to the specialist that produced the work |
| Same issue survives two rework rounds | Stop reworking: back to Step 3, or to the client |
| Cause is the design, not the implementation | Back to Step 3 immediately; rework rounds cannot fix a planning defect |
| Criteria and verification rules are jointly unsatisfiable | Do not dispatch Step 6; resolve at Step 3 or with the client |

## Outputs

- Approved acceptance criteria with stable `AC-1…n` IDs.
- Implemented change inside the approved owned paths, with tests.
- Verification evidence: command results, criterion-to-evidence map, merged review verdict.
- Final report in the shape defined by [../knowledge/orchestrated-delivery-protocol.md](../knowledge/orchestrated-delivery-protocol.md).

## Related

- [../knowledge/orchestrated-delivery-protocol.md](../knowledge/orchestrated-delivery-protocol.md) — packets, returns, budgets, and loop limits this sequence relies on.
- [../agents/README.md](../agents/README.md) — the roles and the review panel.
- [guarded-execution.md](./guarded-execution.md) — the guard checkpoints a guarded run passes.
- [../prompts/README.md](../prompts/README.md) — single-assistant runs, when a full team is unnecessary.

## Safety

- Follow [../knowledge/safety-policy.md](../knowledge/safety-policy.md) and [../knowledge/scoped-context-discipline.md](../knowledge/scoped-context-discipline.md). Do not restate their clauses.
