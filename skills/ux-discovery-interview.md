---
title: "UX Discovery Interview"
type: skill
summary: "Ask the fewest questions that change the design, each with a reason and a recommended default; harvest the rest from the project and label assumptions."
tags:
  - skills
  - ux
  - design
  - discovery
status: draft
version: 0.1.0
last_reviewed: 2026-12-09
capabilities:
  - read-files
inputs:
  - UI or product request
  - target project
outputs:
  - prioritized question batches
  - discovery brief with labeled assumptions
---

# UX Discovery Interview

## Summary

Turn a vague UI request into a discovery brief a designer can work from. Read what the project already answers, ask only the questions whose answers would change the design, and give each one a reason and a recommended default. Everything else becomes a labeled assumption.

## Use When

- A new page, product surface, or flow is requested and the goal, the user, or the main task is not stated.
- A redesign is requested without saying what is wrong with the current design.
- Before a `--design-system` query in [ui-ux-design-intelligence.md](./ui-ux-design-intelligence.md), when product type, audience, or platform are unknown.

## Do Not Use When

- The need is testable requirements: use [acceptance-criteria-authoring.md](./acceptance-criteria-authoring.md).
- The UI already exists and the question is what is wrong with it: use [ux-heuristic-review.md](./ux-heuristic-review.md).
- The brief is already complete: go straight to [ux-design-specification.md](./ux-design-specification.md).

## Inputs

- Required:
  - the request as stated
  - read access to the target project
- Optional:
  - an existing design system (`design-system/<project-slug>/MASTER.md`, tokens, theme files), brand guidelines, or a component library
  - analytics, research notes, support tickets, or screenshots
  - answers from earlier rounds

## Method

1. **Harvest before asking.** Read the existing design system, tokens, theme files, the component library, representative screens, and the README. Mark each dimension in the Reference question bank `known` (cite the path), `inferred` (state the inference), or `unknown`.
2. **Score each unknown by impact.** Ask whether a different answer would change the flow, layout, visual direction, content model, or accessibility target. If it would not, write a labeled assumption and do not ask.
3. **Draft one decision per question.** Prefer closed options with the recommended default first. Do not ask leading or compound questions, and do not ask anything the project already answers.
4. **Order by blast radius.**
   - Blocking questions come first: the goal, the primary user, the primary task, the platform, and hard constraints.
   - Shaping questions come next: brand, tone, density, and motion.
   - Polishing questions come last.
5. **Batch the questions.** Ask at most five per round and run at most three rounds. Each question carries `why it matters` and `default if unanswered`. A reply of "defaults" accepts every default in the round.
6. **Record the brief.** Use the shape in the Reference. Answers overwrite assumptions; unanswered questions keep their default, labeled `assumed`.
7. **Stop.** Stop asking when no open question would change the design, or after the third round. Then proceed on the labeled defaults.

## Quality Bar

- No question asks something the project already answered; every `known` dimension cites a path.
- Every question carries a reason and a recommended default, and decides one thing.
- No round has more than five questions, and no run has more than three rounds.
- Every assumption in the brief is labeled `assumed`, with the default it took.
- The brief states the goal, the primary user, the primary task, the platform, and the accessibility target.

## Reference

### Question bank

| Dimension | Question | Why it changes the design | Typical default |
| --- | --- | --- | --- |
| Goal | What must this surface achieve, and how will you know it worked? | Sets the primary action and what the hierarchy optimizes for | Task completion for the primary task |
| Primary user | Who uses it most, and how familiar are they with the domain? | Sets density, terminology, and how much guidance is needed | Informed non-expert |
| Primary task | What is the one job they come to do? | Decides what sits above the fold and which action is primary | The task named in the request |
| Context of use | What device, where, how often, and under what time pressure? | Decides touch versus pointer, density, and glanceability | Mobile-first, occasional use |
| Platforms | Which platforms and breakpoints must be supported? | Decides layout strategy and navigation pattern | Responsive web, 360 to 1440 px |
| Content | Who supplies the content, how much of it is there, and in which languages? | Real lengths drive layout; Polish and Ukrainian run longer than English | Real content, Polish, English, and Ukrainian |
| Brand and tone | Are there brand guidelines, and which three adjectives describe the tone? | Decides the style family, palette, and typography | The project's existing tokens |
| Design system | Must the design use the existing system, or may it extend it? | Reuse or introduce is a plan-level decision | Reuse; extend only with a named gap |
| Accessibility | Which target applies: WCAG 2.2 AA, or stricter? | Sets contrast, target size, focus, and motion limits | WCAG 2.2 AA |
| Constraints | What are the stack, deadline, legal, or regulatory constraints? | Removes options before they are designed | The detected stack, no legal constraint |
| Density | Should it feel spacious and guided, or dense for experts? | Decides the spacing scale and how much is visible at once | Standard |
| Motion | Should motion be minimal, standard, or expressive? | Decides the motion dial and the reduced-motion fallback | Subtle |
| References | Which products do your users already know, or which ones do you admire? | Anchors conventions and style; avoids reinventing a known pattern | None |

### Question shape

| Bad | Good |
| --- | --- |
| "What do you want the design to look like?" | "Tone: (a) calm and trustworthy (recommended, matches the current palette), (b) bold and energetic, (c) playful. Why: decides palette and type. Default: (a)." |
| "Who are the users and what do they do and on what device?" | Three questions, one decision each. |
| "Should we make it accessible?" | Do not ask; WCAG 2.2 AA is the floor. Ask only whether a stricter target applies. |

### Discovery brief shape

```text
Goal:            <one sentence> [known | answered | assumed]
Primary user:    <who, expertise>
Primary task:    <the one job>
Context of use:  <device, environment, frequency>
Platforms:       <platforms, breakpoints>
Content:         <source, volume, languages>
Brand and tone:  <guidelines path or three adjectives>
Design system:   <path, reuse or extend>
Accessibility:   <target>
Constraints:     <stack, deadline, legal>
Success metric:  <observable signal>
Assumptions:     <each labeled default>
Out of scope:    <named exclusions>
```

## Failure Modes

- A questionnaire of twenty questions sent up front, so the client answers none of them well.
- Asking about colors before knowing the user's task, so the hierarchy is designed around taste.
- Questions without defaults, so silence blocks the work instead of moving it forward.
- Treating an inferred answer as known, which hides a guess inside the brief.
- Designing with placeholder text and discovering late that Polish or Ukrainian labels do not fit.

## Related

- [ui-ux-design-intelligence.md](./ui-ux-design-intelligence.md): turns the brief into a catalog query.
- [ux-design-specification.md](./ux-design-specification.md): consumes the brief.
- [acceptance-criteria-authoring.md](./acceptance-criteria-authoring.md): when the brief must become testable criteria.

## Safety

- Follow [knowledge/safety-policy.md](../knowledge/safety-policy.md) and [knowledge/scoped-context-discipline.md](../knowledge/scoped-context-discipline.md). Do not restate their clauses.
- Never ask for personal data about real users. Summarize research and analytics into patterns, never into named individuals.
