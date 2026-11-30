---
title: "Tool Adapter Generation"
type: skill
summary: "Write thin per-tool adapters that point into .ai/: sibling CLAUDE.md files, team adapters, and approved conversions of tool files, with backups."
tags:
  - skills
  - adapters
  - workspace
  - setup
status: draft
version: 0.3.0
last_reviewed: 2026-11-26
capabilities:
  - read-files
  - edit-files
  - run-commands
inputs:
  - adapter selection and team setting
  - traceability table from the merge
  - approved conversion list
outputs:
  - sibling CLAUDE.md files
  - team adapters
  - converted tool files and their backups
---

# Tool Adapter Generation

## Summary

Make every selected tool reach the single source in `.ai/` through files it already reads, and leave no second copy of policy behind. This skill writes three kinds of adapter: a sibling `CLAUDE.md` beside each generated `AGENTS.md`, the team adapters for subagents, `/orchestrate`, and `/cerber`, and pointers that replace original tool files once their directives are merged and the conversion is approved.

## Use When

- [../prompts/ai-workspace-setup.md](../prompts/ai-workspace-setup.md) has written `.ai/` and `AGENTS.md`, and adapters or conversions remain.
- A new tool was added to `ADAPTERS`, or a tool file appeared after the last setup.

## Do Not Use When

- The directives in a source file are not yet traced — finish [instruction-merge.md](./instruction-merge.md) first, because conversion would lose them.
- The change is to a role's behavior — edit `.ai/agents/<role>-agent.md`, never its adapter.

## Inputs

- Required:
  - `ADAPTERS` (`cursor`, `claude`, `codex`, `copilot`) and the resolved `TEAM` setting
  - the traceability table, and the conversions approved at the gate
- Optional:
  - `CONVERT_SOURCES: keep`, which turns conversions into a report

## Method

1. **Backups first.** Create the backup root once per run, as `.ai-setup-backup/<YYYYMMDD-HHmm>/` under the target. Before replacing or deleting any existing file, copy it there at the same relative path (Reference). Never back up into `.ai/`.
2. **Sibling `CLAUDE.md`** (when `claude` is selected). Beside every generated `AGENTS.md`:
   - No `CLAUDE.md`: create one holding `@AGENTS.md`.
   - One exists and conversion is approved: back it up, then write `@AGENTS.md`, followed only by directives the merge marked adapter-only for Claude.
   - Otherwise, report it with the import line to add.
   Claude reads `AGENTS.md` natively only when no `CLAUDE.md` exists above it, so the import keeps every level reachable.
3. **Team adapters** (when `TEAM` is on). Run [hub-catalog-vendoring.md](./hub-catalog-vendoring.md) with `-Adapters` set to the selection. It copies the hub's subagent, `/orchestrate`, and `/cerber` adapters, rewrites their hub paths into `.ai/`, binds `AGENTS.md`, and keeps them as read-only mirrors. List every hand-written adapter in the `.ai/README.md` project table, so the sync does not report it as an orphan. Adapters for roles merged from the project are written by hand in the same shape, with permissions derived from the role's `capabilities` per [../agents/README.md](../agents/README.md).
4. **Convert originals.** For each approved source whose directives all have a disposition, back it up, then write the pointer form from [../knowledge/ai-tool-artifact-catalog.md](../knowledge/ai-tool-artifact-catalog.md). Keep only the routing frontmatter the tool needs (catalog rule 5). Files the catalog says to remove are deleted after backup. Superseded files from a merged nested `.ai/` are deleted the same way, and the folder gets a nested `AGENTS.md` per [agents-md-authoring.md](./agents-md-authoring.md).
5. **Keep mode.** With `CONVERT_SOURCES: keep`, change nothing. List each original with the one-line pointer a human should add.
6. **Never touch** personal files, config files, files inside independent roots, or the adapters of tools outside the selection.
7. **Verify.**
   - Every pointer's target path exists.
   - Each adapter's frontmatter still parses: YAML between `---` fences, or TOML keys.
   - No adapter exceeds 15 lines.
   - Every replaced file is present in the backup.

## Quality Bar

- Every replaced or deleted file has a byte-identical copy under the run's backup root.
- No adapter carries policy: frontmatter plus at most two pointer lines.
- Every adapter path resolves from the target root, and none points at the hub's absolute path.
- Scoped originals keep their scope selectors (`globs`, `applyTo`, `paths`, `trigger`) in the pointer.

## Reference

Back up one file before replacing it (PowerShell, from the target root):

```powershell
$backup = Join-Path (Get-Location) ".ai-setup-backup/$(Get-Date -Format yyyyMMdd-HHmm)"
$rel = '.cursor/rules/react.mdc'
New-Item -ItemType Directory -Force -Path (Split-Path -Parent (Join-Path $backup $rel)) | Out-Null
Copy-Item -LiteralPath $rel -Destination (Join-Path $backup $rel)
```

POSIX: `mkdir -p "$backup/$(dirname "$rel")" && cp -p "$rel" "$backup/$rel"`.

Pointer examples:

```markdown
---
description: React component conventions
globs: src/**/*.tsx
alwaysApply: false
---
Follow .ai/rules/react.md.
```

```markdown
---
name: artbook-spreads
description: Composing spreads, sheets, plates and depth. Use when editing a spread or the reader chrome.
---
Read .ai/skills/artbook-spreads/SKILL.md and follow it.
```

## Failure Modes

- Converting a source before its directives are traced, which deletes constraints that exist nowhere else.
- Dropping `globs` or `applyTo` from a pointer, which turns a scoped rule into an always-on one or into dead text.
- Leaving an always-on rule file next to `AGENTS.md` with the same content, so every conversation loads the policy twice.
- Writing adapters that point at the hub's absolute path, which breaks for teammates and cloud agents.

## Related

- [../knowledge/ai-tool-artifact-catalog.md](../knowledge/ai-tool-artifact-catalog.md) — pointer forms and what never to convert.
- [../knowledge/ai-workspace-contract.md](../knowledge/ai-workspace-contract.md) — conversion approval and backups (rules 19 to 23).
- [hub-catalog-vendoring.md](./hub-catalog-vendoring.md) — writes and mirrors the team adapters.

## Safety

- Follow [knowledge/safety-policy.md](../knowledge/safety-policy.md) and [knowledge/scoped-context-discipline.md](../knowledge/scoped-context-discipline.md). Do not restate their clauses.
- A conversion overwrites a non-empty file outside the code change set. Do it only for files listed and approved at the gate, one backup per file.
