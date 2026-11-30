---
title: "AI Artifact Discovery"
type: skill
summary: "Inventory a target folder for AI setup: roots and git boundaries, projects, stacks, commands, convention configs, and existing AI instruction files."
tags:
  - skills
  - discovery
  - workspace
  - setup
status: draft
version: 0.2.0
last_reviewed: 2026-11-26
capabilities:
  - read-files
inputs:
  - target root folder
  - hub path
outputs:
  - discovery inventory with cited facts
  - setup mode
---

# AI Artifact Discovery

## Summary

Build the cited inventory an AI workspace setup starts from: which folder is the root, where its git boundaries are, which projects and stacks it holds, which commands and convention configs exist, and which AI instruction files are already present. The output decides the setup mode and feeds the merge.

## Use When

- Setting up or refreshing an AI workspace with [../prompts/ai-workspace-setup.md](../prompts/ai-workspace-setup.md).
- Auditing which AI tools a repository is already configured for, and where their instructions live.

## Do Not Use When

- One task needs orientation — use [context-pack-construction.md](./context-pack-construction.md).
- You need full per-project documentation — use [../prompts/repository-knowledge-graph-creation.md](../prompts/repository-knowledge-graph-creation.md).

## Inputs

- Required:
  - the target root folder, readable
  - the hub path, to rule out the hub as the target
- Optional:
  - an existing `.ai/AI.md` with an `ai` block, `.ai/context/`, or `docs/README.md` to start from

## Method

1. **Root.** Apply [../knowledge/ai-workspace-contract.md](../knowledge/ai-workspace-contract.md) rules 1 and 2. When the root's resolved path equals the hub path, or the root holds the hub's `AI.md` and `agents/orchestrator-agent.md`, stop as BLOCKED.
2. **Git boundaries.** Note whether the root holds `.git`. Find nested `.git` directories or files at most four levels down, skipping the folders in catalog rule 1. Each one is an independent root (contract rule 3): record its path and whether it has an `AGENTS.md`, and never read further inside it.
3. **Projects.** Locate manifests without reading them whole: `package.json`, `*.csproj`, `*.sln`, `*.slnx`, `pom.xml`, `build.gradle*`, `go.mod`, `Cargo.toml`, `pyproject.toml`, `requirements.txt`, and deploy files (`serverless.*`, SAM or CDK, Terraform, `Dockerfile`, Helm). A project is the smallest folder with its own manifest. Give each a kebab-case id from its folder name, prefixing the parent segment on a clash. A root with no manifest is docs-only.
4. **Stacks.** From each manifest, cite the language, framework, test runner, and cloud runtime (`path:line`). Map each stack to the hub skill group it matches in [README.md](./README.md).
5. **Commands.** Cite install, build, test, lint, and run from manifest scripts, task runners, or CI steps; write `unknown` when nothing shows one.
6. **Convention configs.** List lint, format, compiler, editor, and test configs by path (`.editorconfig`, `eslint.config.*`, `.prettierrc*`, `tsconfig*.json`, `Directory.Build.props`, `.ruff.toml`, and the like). The merge reads them as evidence; list them only, here.
7. **AI artifacts.** Search every location in [../knowledge/ai-tool-artifact-catalog.md](../knowledge/ai-tool-artifact-catalog.md), case-insensitively, inside the root and outside independent roots. Record each hit's tool, class (source, personal, or config), scope frontmatter, and line count. Read the frontmatter only at this step.
8. **Existing workspace.** Note `.ai/`, managed markers in `AGENTS.md`, `.ai/AI.md`, and `.ai/README.md` (a well-formed `ai` block in `.ai/AI.md` means UPDATE), other generators' blocks (`kb:begin`), and a `docs/README.md` knowledge base.
9. **Mode.** Apply contract rule 24: CREATE, ADOPT, UPDATE, or BLOCKED, with the reason.
10. **Stop** once every inventory section is filled or marked none. Do not open source code beyond the entry points that confirm a project's type.

## Quality Bar

- Every project, stack, and command cites `path:line`, or is marked `unknown`.
- Every catalog location was searched; absences name the scope searched.
- No file inside an independent root, and no secret-bearing file, was opened.
- The mode follows from the inventory alone, with its reason stated.

## Reference

Inventory shape, in this order:

| Section | Content |
| --- | --- |
| Root | Path, git root or not, mode and reason |
| Independent roots | Path, `AGENTS.md` present or not |
| Projects | id, path, type, stack, manifest citation |
| Commands | Per project or repository-wide, cited |
| Convention configs | Paths |
| AI artifacts | Path, tool, class, scope, lines |
| Existing workspace | `.ai/` contents, `ai` markers, `kb` block, `docs/` knowledge base |
| Skipped | Secret-bearing and excluded paths, names only |

## Failure Modes

- Walking up to a parent folder, or into an independent repository, and merging rules the target never owned.
- Treating a test project or a workspace-only `package.json` as a project, which inflates the context files.
- Reading every instruction file in full at this step, then again during the merge.
- Reporting "no AI setup" after searching only `AGENTS.md` and `.cursor/`.

## Related

- [instruction-merge.md](./instruction-merge.md) — consumes the AI artifacts list.
- [hub-catalog-vendoring.md](./hub-catalog-vendoring.md) — uses the mode.
- [../knowledge/ai-tool-artifact-catalog.md](../knowledge/ai-tool-artifact-catalog.md) — the locations step 7 searches.

## Safety

- Follow [knowledge/safety-policy.md](../knowledge/safety-policy.md) and [knowledge/scoped-context-discipline.md](../knowledge/scoped-context-discipline.md). Do not restate their clauses.
- MCP and settings files may hold tokens: read only server names and permission rules from them, and record any secret as `REDACTED`.
