---
title: "UX Heuristic Review"
type: skill
summary: "Audit an existing UI against Nielsen's 10 heuristics and WCAG 2.2 AA, with each finding located, evidenced, severity-rated 0 to 4, and paired with a fix."
tags:
  - skills
  - ux
  - accessibility
  - review
status: draft
version: 0.1.0
last_reviewed: 2026-12-09
capabilities:
  - read-files
  - run-commands
inputs:
  - screens or flows in scope
  - primary tasks
outputs:
  - UX findings with severity, evidence, and fix
  - top issues summary
---

# UX Heuristic Review

## Summary

Judge an existing interface by walking its primary tasks, checking each step against Nielsen's 10 usability heuristics and the WCAG 2.2 AA success criteria. Every finding points at a screen or element, says where its evidence came from, carries a severity from 0 to 4, and comes with a concrete fix.

## Use When

- A UI exists and the request is to review, audit, or improve its UX.
- A redesign needs a baseline of what is wrong before anything is designed.
- A delivered UI change needs a UX verdict alongside the code review.

## Do Not Use When

- Nothing exists yet: use [ux-discovery-interview.md](./ux-discovery-interview.md), then [ux-design-specification.md](./ux-design-specification.md).
- The concern is only the state coverage and keyboard behavior of one known component during build: use [frontend-ui-states-and-accessibility.md](./frontend-ui-states-and-accessibility.md).
- The concern is code quality, not experience: use [change-set-review.md](./change-set-review.md).

## Inputs

- Required:
  - the screens, flows, or paths in scope
  - the primary tasks users perform there, or the means to infer them
- Optional:
  - a running build or screenshots; analytics or support tickets
  - the project's design system and accessibility target

## Method

1. **Fix the scope.** List the screens and flows in scope and the one to three primary tasks they serve. Do not review outside the list.
2. **Label the evidence source.** For each screen, the evidence is one of:
   - `observed`: from a running UI or a screenshot.
   - `code`: from markup, styles, and components opened in this run.
   - `code-inferred`: rendering deduced from code that was not observed.
   `code-inferred` findings cap confidence at Medium.
3. **Walk each task.** At every step, ask four questions: Will the user know what to do? Will they see how to do it? Will they recognize that it worked? Can they recover if it did not?
4. **Check the heuristics and criteria.** At each step, use the Reference tables. Search the catalog with one observable outcome per query, per [ui-ux-design-intelligence.md](./ui-ux-design-intelligence.md) step 4.
5. **Rate severity.** Use 0 to 4, judged by frequency, impact, and persistence. Any WCAG 2.2 A or AA failure that blocks a task is at least 3.
6. **Write each finding.** Use `UX-n`, location, the heuristic or WCAG success criterion, the evidence source and pointer, what happens, the severity, the fix, and an effort estimate of S, M, or L.
7. **Merge duplicates into root causes.** One missing focus style across forty buttons is one finding with forty locations, not forty findings.
8. **Summarize.** Give the top three findings by severity times reach, and any heuristic with no findings, stated as checked.

## Quality Bar

- Every finding names a location and an evidence source; no finding rests on taste alone.
- Every finding cites a heuristic or a WCAG 2.2 success criterion, and carries a fix.
- Severity follows the Reference scale, and every task-blocking A or AA failure is rated at least 3.
- Duplicates are merged into root causes.
- `code-inferred` findings are labeled, and their confidence is no higher than Medium.

## Reference

### Severity scale

| Severity | Meaning | Typical action |
| --- | --- | --- |
| 0 | Not a usability problem | None |
| 1 | Cosmetic | Fix when convenient |
| 2 | Minor: slows users, workaround obvious | Schedule |
| 3 | Major: users fail or abandon often; any task-blocking A or AA failure | Fix before release |
| 4 | Catastrophic: task impossible, data loss, or legal exposure | Fix now |

### Heuristics

| # | Heuristic | Check | Related WCAG 2.2 |
| --- | --- | --- | --- |
| 1 | Visibility of system status | Loading, progress, save confirmation, current location | 4.1.3 Status Messages |
| 2 | Match between system and the real world | User vocabulary, natural order, familiar formats per language | 3.1.2 Language of Parts |
| 3 | User control and freedom | Undo, cancel, back, close, escape from overlays | 2.1.2 No Keyboard Trap |
| 4 | Consistency and standards | Same thing, same name, same place; platform conventions | 3.2.3 Consistent Navigation, 3.2.4 Consistent Identification, 3.2.6 Consistent Help |
| 5 | Error prevention | Constraints, confirmations for destructive or financial steps, safe defaults | 3.3.4 Error Prevention (Legal, Financial, Data) |
| 6 | Recognition rather than recall | Visible options, persistent labels, no re-entry of known data | 3.3.7 Redundant Entry, 3.3.2 Labels or Instructions |
| 7 | Flexibility and efficiency of use | Keyboard paths, sensible defaults, shortcuts that can be remapped | 2.1.1 Keyboard, 2.1.4 Character Key Shortcuts |
| 8 | Aesthetic and minimalist design | One primary action, clear hierarchy, no competing emphasis | 1.4.3 Contrast (Minimum), 1.4.11 Non-text Contrast |
| 9 | Help users recognize, diagnose, and recover from errors | Plain message, cause, next step, error placed at the field | 3.3.1 Error Identification, 3.3.3 Error Suggestion |
| 10 | Help and documentation | Help findable where the task happens | 3.3.2 Labels or Instructions, 3.2.6 Consistent Help |

### WCAG 2.2 AA quick checks

| Criterion | Pass condition |
| --- | --- |
| 1.1.1 Non-text Content | Informative images have alt text; decorative ones have empty alt |
| 1.3.1 Info and Relationships | Headings, lists, tables, and labels are expressed in markup |
| 1.4.3 Contrast (Minimum) | Text 4.5:1; large text 3:1 |
| 1.4.10 Reflow | No two-dimensional scrolling at 320 CSS px width |
| 1.4.11 Non-text Contrast | Controls and focus indicators 3:1 against adjacent colors |
| 1.4.12 Text Spacing | No loss of content when line, letter, and word spacing increase |
| 2.4.3 Focus Order | Focus order follows meaning |
| 2.4.7 Focus Visible | Every focusable element shows focus |
| 2.4.11 Focus Not Obscured (Minimum) | Focused element not fully hidden by sticky headers or overlays |
| 2.5.7 Dragging Movements | Every drag has a single-pointer alternative |
| 2.5.8 Target Size (Minimum) | Targets at least 24×24 CSS px, or spaced; the hub's recommended size is 44×44 |
| 3.3.8 Accessible Authentication (Minimum) | No memory or transcription test without an alternative; paste allowed |
| 4.1.2 Name, Role, Value | Every control exposes an accessible name, role, and state |

### Finding shape

`UX-ID | location | heuristic or WCAG SC | evidence (observed / code / code-inferred: pointer) | what happens | severity 0–4 | fix | effort S/M/L`

## Failure Modes

- Reporting taste as a finding ("looks dated") with no heuristic, criterion, or task impact.
- Rating everything 3 or 4, so the severity scale stops ranking anything.
- Listing one root cause forty times, burying the other findings.
- Calling a rendering from code a fact, when it was never observed.
- A fix that only says "improve the UX" instead of naming the change.

## Related

- [ui-ux-design-intelligence.md](./ui-ux-design-intelligence.md): catalog searches for the governing UX rule.
- [frontend-ui-states-and-accessibility.md](./frontend-ui-states-and-accessibility.md): the state and keyboard rules that fixes must satisfy.
- [ux-design-specification.md](./ux-design-specification.md): when findings justify a redesign.

## Safety

- Follow [knowledge/safety-policy.md](../knowledge/safety-policy.md) and [knowledge/scoped-context-discipline.md](../knowledge/scoped-context-discipline.md). Do not restate their clauses.
- Screenshots and recordings may show personal data. Describe the interface, and never transcribe user data into findings.
