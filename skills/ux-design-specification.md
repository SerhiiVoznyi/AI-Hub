---
title: "UX Design Specification"
type: skill
summary: "Write the hand-off a frontend developer builds from without guessing: flows, screens, state matrix, components, tokens, and copy slots, traced to criteria."
tags:
  - skills
  - ux
  - design
  - handoff
status: draft
version: 0.1.0
last_reviewed: 2026-12-09
capabilities:
  - read-files
  - edit-files
inputs:
  - discovery brief
  - acceptance criteria
  - design direction
outputs:
  - UX specification document
  - criterion-to-spec map
  - open design decisions
---

# UX Design Specification

## Summary

Turn a discovery brief and a design direction into a specification that a frontend developer can implement and a verifier can check. It covers flows, structure, screens, every state, component reuse, tokens, accessibility annotations, and copy slots, and every element traces to an acceptance criterion or is labeled a proposal.

## Use When

- A design direction is chosen and the surface must be handed to implementation.
- A redesign has been agreed after a review, and the new behavior must be pinned down.
- Frontend work packages need design notes that cover more than the happy path.

## Do Not Use When

- The goal, user, or task is still unknown: use [ux-discovery-interview.md](./ux-discovery-interview.md) first.
- The visual direction is still open: use [ui-ux-design-intelligence.md](./ui-ux-design-intelligence.md) first.
- The question is component structure in code: use [frontend-component-design.md](./frontend-component-design.md).

## Inputs

- Required:
  - the discovery brief
  - the acceptance criteria, or `none` with derived criteria marked as proposals
  - the design direction, mapped to the project's tokens
- Optional:
  - the existing component library and design-system files
  - real content, or the copywriter's drafts

## Method

1. **Flows first.** For each primary task, list the entry point, the steps, the decision points, the success exit, and every error branch. A flow without its error branches is incomplete.
2. **Information architecture.** Define the navigation structure, the page hierarchy, and labels in the user's vocabulary, in each language the product ships in.
3. **Screen inventory.** For each screen, give its purpose, its one primary action, and its content priority order. Layout follows priority, not the other way round.
4. **Layout by breakpoint, mobile first.** Describe regions and their order at each breakpoint against the project's grid and spacing tokens. Describe structure; leave pixel mockups to design tools.
5. **Component map.** Reuse existing components first, named by their project names. A new component needs a stated gap and goes in the open decisions list.
6. **State matrix.** For every screen and component, cover initial, loading, empty, partial, success, each distinct error, unauthorized, and offline where it applies. Give each state its rendering and its next action, per [frontend-ui-states-and-accessibility.md](./frontend-ui-states-and-accessibility.md).
7. **Interaction and motion.**
   - Feedback timing for every action.
   - Focus placement on route change and when a dialog opens or closes.
   - Keyboard paths through each flow.
   - A reduced-motion fallback for every animation.
8. **Tokens.** Map every color, type, spacing, radius, and elevation choice to a semantic project token. No raw values in the specification.
9. **Accessibility annotations.** Specify heading order, landmarks, accessible names for icon-only controls, focus order, and the live-region announcements.
10. **Copy slots.** For each label, heading, message, and empty or error text, give a draft, a maximum length, and its languages. Allow for Polish and Ukrainian expansion. Hand the slots to the copywriter for final text.
11. **Trace.** Map each acceptance criterion to the spec section that satisfies it. Flag every criterion with no section. Label every spec element with no criterion `derived` and treat it as a proposal.
12. **Open decisions.** List each choice the client or architect must make, with options and a recommendation.

## Quality Bar

- Every primary task has a flow with its error branches.
- Every screen names exactly one primary action.
- The state matrix has no empty cell for a state the screen can reach.
- Every visual value maps to a project token; no raw hex or pixel values in components.
- Every acceptance criterion maps to a section, and every unmapped element is labeled `derived`.
- Every copy slot has a draft, a maximum length, and its languages.

## Reference

### Specification layout

Write to the path in `OWNED PATHS`. When none is given, propose `docs/ux/<feature-slug>.md` in the target project.

```text
# <Feature> UX specification
## Brief              (link or summary of the discovery brief)
## Flows              (one subsection per primary task, with error branches)
## Information architecture
## Screens            (purpose, primary action, content priority)
## Layout             (regions per breakpoint)
## Components         (component map)
## States             (state matrix)
## Interaction and motion
## Tokens
## Accessibility
## Copy slots
## Criteria trace
## Open decisions
```

### Table shapes

| Table | Columns |
| --- | --- |
| Component map | `component (project name) \| reused or new \| variant \| used on \| gap, if new` |
| State matrix | `screen or component \| state \| trigger \| rendering \| message slot \| next action` |
| Copy slots | `slot ID \| location \| draft \| max length \| languages \| tone note` |
| Criteria trace | `AC-ID \| spec section \| explicit or derived` |
| Open decisions | `decision \| options \| recommendation \| who decides` |

## Failure Modes

- A specification of the happy path only, so the error states get improvised during build.
- Two primary actions on one screen, so neither one wins.
- A new component specified where an existing one would do, which splits the design system.
- Raw color and pixel values in the specification, so they drift from the tokens.
- Copy written only in English, then truncated in Polish or Ukrainian.
- Spec elements that trace to no criterion, presented as requirements.

## Related

- [ux-discovery-interview.md](./ux-discovery-interview.md): the brief this specification starts from.
- [ui-ux-design-intelligence.md](./ui-ux-design-intelligence.md): the design direction and the token mapping.
- [frontend-component-design.md](./frontend-component-design.md): how the developer structures what this specifies.
- [web-copy-rewriting.md](./web-copy-rewriting.md): how the copywriter turns copy slots into final text.

## Safety

- Follow [knowledge/safety-policy.md](../knowledge/safety-policy.md) and [knowledge/scoped-context-discipline.md](../knowledge/scoped-context-discipline.md). Do not restate their clauses.
