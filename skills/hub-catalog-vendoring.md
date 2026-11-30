---
title: "Hub Catalog Vendoring"
type: skill
summary: "Copy the hub catalog and team adapters into a target .ai/ by shell command as read-only mirrors, comparing with the hub instead of keeping a lock."
tags:
  - skills
  - vendoring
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
  - hub path
  - target root
  - adapter selection
outputs:
  - sync plan classified per file
  - copied catalog and team adapters
---

# Hub Catalog Vendoring

## Summary

Make a target's `.ai/` a faithful mirror of the hub catalog, and keep it that way across reruns, without passing file bodies through the executor's context. One command plans the sync by comparing every path with the hub. After approval, the same command with `-Apply` copies the new and changed files and rewrites the team adapters (subagents, `/orchestrate`, and `/cerber`) to point into `.ai/`. No lock or hash file is written: the hub is the only reference, and copied files are read-only.

## Use When

- [../prompts/ai-workspace-setup.md](../prompts/ai-workspace-setup.md) reaches its sync step, in CREATE, ADOPT, or UPDATE mode.
- A workspace needs its mirrors refreshed after the hub changed.

## Do Not Use When

- The executor cannot run commands — report BLOCKED with the command in the Reference, filled in, for a human to run.
- The files to write are project-owned (`AGENTS.md`, `.ai/AI.md`, `context/`, `rules/`) — those are authored, not copied; see [agents-md-authoring.md](./agents-md-authoring.md).

## Inputs

- Required:
  - the hub path, readable
  - the target root, writable after approval
- Optional:
  - the adapter selection (`cursor`, `claude`, `codex`, `copilot`) when team adapters are on

## Method

1. Save the Reference script to a temporary file outside the target, for example in the system temp folder. Never copy it into the target or the hub.
2. **Plan.** Run it without `-Apply`. It decides UPDATE mode from a well-formed `ai` block in `.ai/AI.md`, then classifies every path per [../knowledge/ai-workspace-contract.md](../knowledge/ai-workspace-contract.md) rule 10. Its output counts each class and lists every `update`, `collision`, and `orphan` path.
3. Put the counts and the listed paths into the approval gate. A `collision` is never overwritten. If its content is a project artifact worth keeping, rename it under the contract's rule 7 and plan again. An `update` overwrites a mirror; name each one so the user sees which local edits will be lost.
4. **Apply.** After approval, run the same command with `-Apply`. It writes only `new` and `update` files.
5. **Orphans.** For each approved `orphan`, back it up per [tool-adapter-generation.md](./tool-adapter-generation.md), delete it, and plan once more.
6. **Verify.** Plan a final time. Expect only `unchanged`, plus the `collision` and `orphan` paths already reported.
7. Delete the temporary script.

## Quality Bar

- The final plan shows no `new` or `update` entries.
- No `collision` file, and no project-owned file listed in `.ai/README.md`, changed during apply.
- No lock, hash, or date file was written into the target.
- No hub file body was read into the executor's context to copy it.

## Reference

PowerShell 5.1 or later, or `pwsh` 7 on any OS. Run it with `powershell -NoProfile -ExecutionPolicy Bypass -File <temp>/ai-hub-sync.ps1 -Hub <AI_HUB> -Target <root> [-Adapters cursor,claude,codex,copilot] [-Apply]`, or use `pwsh` in place of `powershell`.

```powershell
param(
  [Parameter(Mandatory)] [string] $Hub,
  [Parameter(Mandatory)] [string] $Target,
  [string[]] $Adapters = @(),
  [switch] $Apply
)
$ErrorActionPreference = 'Stop'
$Hub = (Resolve-Path -LiteralPath $Hub).Path.TrimEnd('\', '/')
$Target = $Target.TrimEnd('\', '/')
$hubFwd = $Hub.Replace('\', '/')
$ai = Join-Path $Target '.ai'
$utf8 = New-Object System.Text.UTF8Encoding $false
$sha = [System.Security.Cryptography.SHA256]::Create()
$Adapters = @($Adapters | ForEach-Object { $_ -split ',' } | ForEach-Object { $_.Trim().ToLowerInvariant() } | Where-Object { $_ })
$catalog = 'agents', 'skills', 'prompts', 'workflows', 'knowledge', 'templates'

function HashBytes([byte[]] $b) { -join ($sha.ComputeHash($b) | ForEach-Object { $_.ToString('x2') }) }
function HashFile([string] $p) { if (Test-Path -LiteralPath $p -PathType Leaf) { HashBytes ([IO.File]::ReadAllBytes($p)) } }
function RelOf([string] $root, [string] $full) { $full.Substring($root.Length + 1).Replace('\', '/') }

# Mode (AI workspace contract rule 24): UPDATE once .ai/AI.md carries a well-formed ai block.
$aiMd = Join-Path $ai 'AI.md'
$isUpdate = $false
if (Test-Path -LiteralPath $aiMd) {
  $t = [IO.File]::ReadAllText($aiMd)
  $b = $t.IndexOf('<!-- ai:begin'); $e = $t.IndexOf('<!-- ai:end -->')
  $isUpdate = ($b -ge 0) -and ($e -gt $b) -and ($t.LastIndexOf('<!-- ai:begin') -eq $b)
}

# Sources: catalog files keep their bytes; team adapters point into .ai/ and bind AGENTS.md.
$items = New-Object System.Collections.ArrayList
foreach ($f in $catalog) {
  Get-ChildItem -LiteralPath (Join-Path $Hub $f) -Recurse -File | ForEach-Object {
    $rel = RelOf $Hub $_.FullName
    [void]$items.Add([pscustomobject]@{ Kind = 'files'; Rel = $rel; Dest = (Join-Path $ai $rel); Bytes = [IO.File]::ReadAllBytes($_.FullName) })
  }
}
$adapterDirs = @{
  cursor  = @('.cursor/agents')
  claude  = @('.claude/agents', '.claude/skills/orchestrate', '.claude/skills/cerber')
  codex   = @('.codex/agents', '.agents/skills/orchestrate', '.agents/skills/cerber')
  copilot = @('.agents/skills/orchestrate', '.agents/skills/cerber')
}
$anchor = "Resolve relative links in it from that file's folder."
$bind = "$anchor AGENTS.md at the workspace root and the .ai/rules/ files it applies also bind you."
$dirs = @($Adapters | ForEach-Object { $adapterDirs[$_] } | Sort-Object -Unique)
foreach ($d in $dirs) {
  $src = Join-Path $Hub $d
  if (-not (Test-Path -LiteralPath $src)) { continue }
  Get-ChildItem -LiteralPath $src -Recurse -File | ForEach-Object {
    $rel = RelOf $Hub $_.FullName
    $text = [IO.File]::ReadAllText($_.FullName).Replace("$hubFwd/", '.ai/').Replace($anchor, $bind)
    [void]$items.Add([pscustomobject]@{ Kind = 'adapters'; Rel = $rel; Dest = (Join-Path $Target $rel); Bytes = $utf8.GetBytes($text) })
  }
}

# Classify (AI workspace contract rule 10).
$plan = New-Object System.Collections.ArrayList
$seen = @{}
foreach ($i in $items) {
  $seen[$i.Dest.ToLowerInvariant()] = $true
  $t = HashFile $i.Dest
  $class = if (-not $t) { 'new' } elseif ($t -eq (HashBytes $i.Bytes)) { 'unchanged' } elseif ($isUpdate) { 'update' } else { 'collision' }
  [void]$plan.Add([pscustomobject]@{ Kind = $i.Kind; Path = $i.Rel; Class = $class; Item = $i })
}

# Orphans: files in mirrored folders that the hub lacks and .ai/README.md does not list as project-owned.
$readme = Join-Path $ai 'README.md'
$index = if (Test-Path -LiteralPath $readme) { [IO.File]::ReadAllText($readme).Replace('\', '/') } else { '' }
$scan = @($catalog | ForEach-Object { [pscustomobject]@{ Kind = 'files'; Root = $ai; Dir = (Join-Path $ai $_) } }) +
        @($dirs | ForEach-Object { [pscustomobject]@{ Kind = 'adapters'; Root = $Target; Dir = (Join-Path $Target $_) } })
foreach ($s in $scan) {
  if (-not (Test-Path -LiteralPath $s.Dir)) { continue }
  Get-ChildItem -LiteralPath $s.Dir -Recurse -File | ForEach-Object {
    if ($seen[$_.FullName.ToLowerInvariant()]) { return }
    $rel = RelOf $s.Root $_.FullName
    if ($index.Contains($rel)) { return }
    [void]$plan.Add([pscustomobject]@{ Kind = $s.Kind; Path = $rel; Class = 'orphan'; Item = $null })
  }
}

if ($Apply) {
  foreach ($p in @($plan | Where-Object { $_.Class -in 'new', 'update' })) {
    New-Item -ItemType Directory -Force -Path (Split-Path -Parent $p.Item.Dest) | Out-Null
    [IO.File]::WriteAllBytes($p.Item.Dest, $p.Item.Bytes)
  }
}

# Report: mode, counts, then every path that needs a human decision.
'mode           ' + $(if ($isUpdate) { 'UPDATE' } else { 'CREATE or ADOPT' })
$plan | Group-Object Class | Sort-Object Name | ForEach-Object { '{0,-14} {1}' -f $_.Name, $_.Count }
$plan | Where-Object { $_.Class -in 'update', 'collision', 'orphan' } | Sort-Object Class, Path |
  ForEach-Object { '{0,-14} {1}: {2}' -f $_.Class, $_.Kind, $_.Path }
```

Without PowerShell, a CREATE run with no collisions can use POSIX tools: for each catalog folder, run `cp -R "<AI_HUB>/<folder>" "<root>/.ai/"`. Check first that none of the destination paths exist, because `cp -R` overwrites. Adapters and reruns need the script.

## Failure Modes

- Copying with a recursive force-copy on a first run, which silently overwrites a hand-made `.ai/` file that sits at a hub path.
- Reading each hub file and writing it back through the editor, which costs a large share of the context and can alter bytes.
- Editing a mirror to fit the project, then losing the edit on the next run; project changes belong in project-owned files.
- Deleting `orphan` files without approval and backup.

## Related

- [../knowledge/ai-workspace-contract.md](../knowledge/ai-workspace-contract.md) — layout, mirrors, and classes (rules 5 to 11).
- [tool-adapter-generation.md](./tool-adapter-generation.md) — the adapters this script does not write, and the backup procedure.
- [ai-artifact-discovery.md](./ai-artifact-discovery.md) — supplies the mode.

## Safety

- Follow [knowledge/safety-policy.md](../knowledge/safety-policy.md) and [knowledge/scoped-context-discipline.md](../knowledge/scoped-context-discipline.md). Do not restate their clauses.
- The script reads only the hub and writes only under the target. Never point `-Target` at the hub, at a parent of the target, or at an independent root.
