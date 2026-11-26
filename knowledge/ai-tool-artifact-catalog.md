---
title: "AI Tool Artifact Catalog"
type: knowledge
summary: "Where each AI coding tool keeps instructions, how it scopes them, what to extract when merging, and the pointer that replaces them."
tags:
  - knowledge
  - catalog
  - tools
  - adapters
  - discovery
status: draft
version: 0.1.0
last_reviewed: 2026-11-24
capabilities: []
inputs:
  - any artifact that finds, merges, or replaces tool-specific instruction files
outputs:
  - per-tool instruction file locations and scope semantics
  - extraction targets and pointer forms
  - sensitivity markers
---

# AI Tool Artifact Catalog

## Summary

A lookup table of the instruction files AI coding tools read from a repository: where they live, how each one is activated, where its content goes in `.ai/`, and the thin pointer that replaces it after an approved conversion. Discovery searches these locations; merging uses the scope semantics; adapter generation writes the pointer forms.

## Scope

Lists locations and shapes only. Which directive wins is in [instruction-precedence.md](./instruction-precedence.md); where content lands and when conversion is allowed is in [ai-workspace-contract.md](./ai-workspace-contract.md).

## Rules

1. Match file and folder names case-insensitively. Skip `node_modules`, `bin`, `obj`, `dist`, `build`, `target`, `vendor`, `.git`, and the backup folder.
2. Every location below is a merge **source** unless it is marked personal or config.
3. **Personal** files are never merged or converted (contract rule 22). **Config** files are not converted. Their permission and deny rules are read as safety directives, and their secrets are never copied.
4. A file not listed here that clearly instructs an AI tool is a source too. Never convert it without naming it at the gate.
5. Pointer bodies are one or two lines. Paths in instruction text are relative to the target root, which is the agent's working directory; Markdown links are relative to the file holding them. Keep the frontmatter the tool needs to route or scope the file (`name`, `description`, `globs`, `applyTo`, `paths`, `trigger`), and drop the rest.

### Cross-tool

| Path | Read by | Scope | Extract to | Pointer after conversion |
| --- | --- | --- | --- | --- |
| `AGENTS.md`, nested `**/AGENTS.md`, `AGENT.md` | Codex, Cursor, Copilot, Claude Code (no `CLAUDE.md` above), Gemini (configured), Zed, Windsurf | Always; nested ones apply to their subtree | Perspective, `rules/`, `context/` | Becomes the generated `AGENTS.md` (Perspective plus `ai` block) |
| `AGENTS.override.md` | Codex | Local override | — | Personal: report only |
| `.ai/` without a lock, `AI.md`, `.coding-assistant/` | Hand-made setups | Read on request | Fit in place (contract rule 7), or merge | Superseded files are backed up, then deleted or turned into one-line links |

### Claude Code

| Path | Scope | Extract to | Pointer after conversion |
| --- | --- | --- | --- |
| `CLAUDE.md`, `.claude/CLAUDE.md`, nested `**/CLAUDE.md` | Always; `@path` imports expand | `rules/`, `context/`, Perspective | `@AGENTS.md` |
| `CLAUDE.local.md` | Personal | — | Report only |
| `.claude/rules/*.md` | `paths:` frontmatter scopes it, else always | `rules/` with Applies To | Keep `paths:`; body: `Follow .ai/rules/<topic>.md.` |
| `.claude/skills/<name>/SKILL.md` | Model- or user-invoked skill | `.ai/skills/<name>/SKILL.md` | Keep `name`, `description`; body: `Read .ai/skills/<name>/SKILL.md and follow it.` |
| `.claude/commands/*.md` | Slash command (legacy) | `.ai/prompts/<name>.md` | Body: `Read .ai/prompts/<name>.md and follow it.` |
| `.claude/agents/*.md` | Subagent | `.ai/agents/<name>-agent.md` | Keep frontmatter; body points at the role file |
| `.claude/settings.json` | Config: permissions, hooks | Deny and ask rules become safety directives | Not converted |
| `.claude/settings.local.json` | Personal config | — | Report only |
| `.mcp.json` | Config; may hold secrets | Server names only | Not converted |

### Cursor

| Path | Scope | Extract to | Pointer after conversion |
| --- | --- | --- | --- |
| `.cursor/rules/**/*.mdc` | `alwaysApply`, auto-attached by `globs`, agent-requested by `description`, or manual | Always and globbed rules go to `rules/`; requested and manual ones become skills | Globbed: keep `globs`, body `Follow .ai/rules/<topic>.md.`; always-on files collapse into one `.cursor/rules/ai.mdc` pointing at `AGENTS.md` |
| `.cursorrules` | Always (legacy) | `rules/` | Backed up, then removed; `AGENTS.md` covers it |
| `.cursor/commands/*.md` | Slash command | `.ai/prompts/<name>.md` | Body: `Read .ai/prompts/<name>.md and follow it.` |
| `.cursor/skills/<name>/SKILL.md` | Skill | `.ai/skills/<name>/SKILL.md` | As for Claude Code skills |
| `.cursor/agents/*.md` | Subagent | `.ai/agents/<name>-agent.md` | Keep frontmatter; body points at the role file |
| `.cursor/mcp.json` | Config; may hold secrets | Server names only | Not converted |
| `.cursorignore`, `.cursorindexingignore` | Config | Patterns become read-deny safety directives | Not converted |

### Codex

| Path | Scope | Extract to | Pointer after conversion |
| --- | --- | --- | --- |
| `.codex/config.toml` | Config: sandbox, approvals | Approval settings become safety directives | Not converted |
| `.codex/agents/*.toml` | Subagent | `.ai/agents/<name>-agent.md` | Keep `name`, `description`; `developer_instructions` points at the role file |
| `.agents/skills/<name>/SKILL.md` | Skill (also read by Cursor and Copilot) | `.ai/skills/<name>/SKILL.md` | As for Claude Code skills; keep `agents/openai.yaml` |

### GitHub Copilot

| Path | Scope | Extract to | Pointer after conversion |
| --- | --- | --- | --- |
| `.github/copilot-instructions.md` | Always | `rules/`, `context/` | `Follow AGENTS.md at the repository root and the files it links.` |
| `.github/instructions/*.instructions.md` | `applyTo` glob | `rules/` with Applies To | Keep `applyTo`; body `Follow .ai/rules/<topic>.md.` |
| `.github/prompts/*.prompt.md` | Slash prompt | `.ai/prompts/<name>.md` | Keep frontmatter; body points at the prompt |
| `.github/agents/*.agent.md`, `.github/chatmodes/*.chatmode.md` | Custom agent or mode | `.ai/agents/<name>-agent.md` | Keep frontmatter; body points at the role file |
| `.github/skills/<name>/SKILL.md` | Skill | `.ai/skills/<name>/SKILL.md` | As for Claude Code skills |

### Other tools

Verify these paths against the tool's current documentation before converting them; they change more often than the four tools above.

| Tool | Paths | Scope notes | Pointer after conversion |
| --- | --- | --- | --- |
| Gemini CLI | `GEMINI.md` (nested allowed), `.gemini/settings.json` (config), `.gemini/commands/*.toml` | Always; settings can name `AGENTS.md` as a context file | `Read AGENTS.md in this folder and follow it.` |
| Windsurf | `.windsurfrules`, `.windsurf/rules/*.md`, `.windsurf/workflows/*.md` | `trigger`: always on, glob, model decision, or manual | Keep `trigger` and glob; body points into `.ai/` |
| Cline, Roo Code | `.clinerules` (file or folder), `.roo/rules/`, `.roo/rules-<mode>/`, `.roorules`, `.roomodes` | Always, or per mode | Body points into `.ai/` |
| Continue | `.continue/rules/*.md`, `.continue/prompts/*` | Rule frontmatter may glob | Body points into `.ai/` |
| Aider | `CONVENTIONS.md`, `.aider.conf.yml` (config) | Loaded through `read:` in the config | `CONVENTIONS.md` body: `Follow AGENTS.md.` |
| JetBrains Junie and AI Assistant | `.junie/guidelines.md`, `.aiassistant/rules/*.md` | Always | Body points into `.ai/` |
| Amazon Q, Kiro | `.amazonq/rules/*.md`, `.kiro/steering/*.md` | Kiro `inclusion`: always, file match, or manual; `.kiro/specs/` holds project docs, not instructions | Keep inclusion frontmatter; body points into `.ai/` |
| Zed | `.rules` | Always; Zed also reads several of the files above | `Follow AGENTS.md.` |
| Augment | `.augment/rules/`, `.augment-guidelines` | Always or manual | Body points into `.ai/` |

## Rationale

- Rule 5 keeps routing working after conversion. A pointer that loses `globs` or `applyTo` silently turns a scoped rule into an always-on one, or into dead text.
- Config files stay in place (rule 3) because tools enforce them mechanically; a prose copy in `.ai/` is a record, not an enforcement.

## Exceptions

- Locations change with tool releases. A location missing from this table is still a source under rule 4, so discovery never relies on the table being complete.

## Related

- [ai-workspace-contract.md](./ai-workspace-contract.md) — when conversion is allowed and where content lands.
- [instruction-precedence.md](./instruction-precedence.md) — how scope selectors and activation modes translate.
- [../skills/ai-artifact-discovery.md](../skills/ai-artifact-discovery.md) — searches these locations.
- [../skills/tool-adapter-generation.md](../skills/tool-adapter-generation.md) — writes the pointer forms.

## Notes

- Load this document by path at runtime; do not paste its body into another artifact.
- Re-verify the Cursor, Claude Code, Codex, and Copilot rows against vendor documentation when `last_reviewed` is older than six months.
- Navigation belongs in [README.md](./README.md), not in frontmatter.
