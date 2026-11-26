---
title: "Hub Catalog Vendoring"
type: skill
summary: "Copy the hub catalog and team adapters into a target .ai/ by shell command, track every file in hub-lock.json, and never overwrite local edits."
tags:
  - skills
  - vendoring
  - workspace
  - setup
status: draft
version: 0.2.0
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
  - hub-lock.json
---

# Hub Catalog Vendoring

## Summary

Make a target's `.ai/` a faithful copy of the hub catalog, and keep it that way across reruns, without passing file bodies through the executor's context. One command plans the sync and classifies every file. After approval, the same command with `-Apply` copies, rewrites team adapters (subagents, `/orchestrate`, and `/cerber`) to point into `.ai/`, and records hashes in `.ai/hub-lock.json`.

## Use When

- [../prompts/ai-workspace-setup.md](../prompts/ai-workspace-setup.md) reaches its sync step, in CREATE, ADOPT, or UPDATE mode.
- A workspace needs its copied hub files refreshed after the hub changed.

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
2. **Plan.** Run it without `-Apply`. Its output counts each class and lists every `collision`, `kept-modified`, and `removed` path. Classes follow [../knowledge/ai-workspace-contract.md](../knowledge/ai-workspace-contract.md) rule 10.
3. Put the counts and the listed paths into the approval gate. A `collision` is never overwritten. If its content is a project artifact worth keeping, rename it under the contract's rule 7 and rerun the plan.
4. **Apply.** After approval, run the same command with `-Apply`. It writes only `new` and `update` files, then rewrites the lock if its file map changed.
5. **Removals.** For each approved `removed` path, back it up per [tool-adapter-generation.md](./tool-adapter-generation.md), delete it, and run the plan once more. The entry then drops out of the lock.
6. **Verify.** Run the plan a final time. Expect only `unchanged`, plus the `kept-modified` and `collision` paths already reported.
7. Delete the temporary script.

## Quality Bar

- The final plan shows no `new` or `update` entries.
- No file outside the lock, and no `kept-modified` or `collision` file, changed during apply.
- `hub-lock.json` has sorted keys, no dates, and a hash for every copied file and adapter.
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
$lockPath = Join-Path $ai 'hub-lock.json'
$utf8 = New-Object System.Text.UTF8Encoding $false
$sha = [System.Security.Cryptography.SHA256]::Create()
$Adapters = @($Adapters | ForEach-Object { $_ -split ',' } | ForEach-Object { $_.Trim().ToLowerInvariant() } | Where-Object { $_ })

function HashBytes([byte[]] $b) { -join ($sha.ComputeHash($b) | ForEach-Object { $_.ToString('x2') }) }
function HashFile([string] $p) { if (Test-Path -LiteralPath $p -PathType Leaf) { HashBytes ([IO.File]::ReadAllBytes($p)) } }
function RelOf([string] $full) { $full.Substring($Hub.Length + 1).Replace('\', '/') }

# Sources: catalog files keep their bytes; team adapters point into .ai/ and bind AGENTS.md.
$items = New-Object System.Collections.ArrayList
foreach ($f in 'agents', 'skills', 'prompts', 'workflows', 'knowledge', 'templates') {
  Get-ChildItem -LiteralPath (Join-Path $Hub $f) -Recurse -File | ForEach-Object {
    $rel = RelOf $_.FullName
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
foreach ($d in @($Adapters | ForEach-Object { $adapterDirs[$_] } | Sort-Object -Unique)) {
  $src = Join-Path $Hub $d
  if (-not (Test-Path -LiteralPath $src)) { continue }
  Get-ChildItem -LiteralPath $src -Recurse -File | ForEach-Object {
    $rel = RelOf $_.FullName
    $text = [IO.File]::ReadAllText($_.FullName).Replace("$hubFwd/", '.ai/').Replace($anchor, $bind)
    [void]$items.Add([pscustomobject]@{ Kind = 'adapters'; Rel = $rel; Dest = (Join-Path $Target $rel); Bytes = $utf8.GetBytes($text) })
  }
}

# Previous lock.
$old = @{ files = @{}; adapters = @{} }
if (Test-Path -LiteralPath $lockPath) {
  $j = Get-Content -LiteralPath $lockPath -Raw | ConvertFrom-Json
  foreach ($k in 'files', 'adapters') { if ($j.$k) { $j.$k.PSObject.Properties | ForEach-Object { $old[$k][$_.Name] = $_.Value } } }
}

# Classify (AI workspace contract rule 10).
$plan = New-Object System.Collections.ArrayList
$seen = @{}
foreach ($i in $items) {
  $seen["$($i.Kind)|$($i.Rel)"] = $true
  $h = HashBytes $i.Bytes; $t = HashFile $i.Dest; $l = $old[$i.Kind][$i.Rel]
  $class = if (-not $t) { 'new' } elseif ($t -eq $h) { 'unchanged' } elseif (-not $l) { 'collision' } elseif ($t -eq $l) { 'update' } else { 'kept-modified' }
  [void]$plan.Add([pscustomobject]@{ Kind = $i.Kind; Path = $i.Rel; Class = $class; Hash = $h; Item = $i })
}
foreach ($k in 'files', 'adapters') {
  foreach ($rel in @($old[$k].Keys)) {
    if ($seen["$k|$rel"]) { continue }
    $dest = if ($k -eq 'files') { Join-Path $ai $rel } else { Join-Path $Target $rel }
    $t = HashFile $dest
    $class = if (-not $t) { 'gone' } elseif ($t -eq $old[$k][$rel]) { 'removed' } else { 'kept-modified' }
    [void]$plan.Add([pscustomobject]@{ Kind = $k; Path = $rel; Class = $class; Hash = $old[$k][$rel]; Item = $null })
  }
}

if ($Apply) {
  foreach ($p in @($plan | Where-Object { $_.Class -in 'new', 'update' })) {
    New-Item -ItemType Directory -Force -Path (Split-Path -Parent $p.Item.Dest) | Out-Null
    [IO.File]::WriteAllBytes($p.Item.Dest, $p.Item.Bytes)
  }
  $ver = 'unknown'
  $m = Select-String -LiteralPath (Join-Path $Hub 'AI.md') -Pattern '^version:\s*(\S+)' | Select-Object -First 1
  if ($m) { $ver = $m.Matches[0].Groups[1].Value }
  $commit = 'unknown'
  try { $c = git -C $Hub rev-parse --short HEAD 2>$null; if ($LASTEXITCODE -eq 0 -and $c) { $commit = "$c".Trim() } } catch { }
  $new = [ordered]@{ schema = 1; hub = [ordered]@{ version = $ver; commit = $commit }; files = [ordered]@{}; adapters = [ordered]@{} }
  foreach ($k in 'files', 'adapters') {
    foreach ($p in @($plan | Where-Object { $_.Kind -eq $k } | Sort-Object Path)) {
      if ($p.Class -in 'new', 'update', 'unchanged') { $new[$k][$p.Path] = $p.Hash }
      elseif (($p.Class -in 'kept-modified', 'removed') -and $old[$k][$p.Path]) { $new[$k][$p.Path] = $old[$k][$p.Path] }
    }
  }
  function Canon($m) { ($(foreach ($k in 'files', 'adapters') { foreach ($r in @($m[$k].Keys)) { "$k|$r|$($m[$k][$r])" } }) | Sort-Object) -join "`n" }
  if (-not (Test-Path -LiteralPath $lockPath) -or (Canon $old) -ne (Canon $new)) {
    New-Item -ItemType Directory -Force -Path $ai | Out-Null
    [IO.File]::WriteAllText($lockPath, ($new | ConvertTo-Json -Depth 5), $utf8)
  }
}

# Report: counts, then every path that needs a human decision.
$plan | Group-Object Class | Sort-Object Name | ForEach-Object { '{0,-14} {1}' -f $_.Name, $_.Count }
$plan | Where-Object { $_.Class -in 'collision', 'kept-modified', 'removed' } | Sort-Object Class, Path |
  ForEach-Object { '{0,-14} {1}: {2}' -f $_.Class, $_.Kind, $_.Path }
```

Without PowerShell, a CREATE run with no collisions can use POSIX tools. For each catalog folder, run `cp -Rn "<AI_HUB>/<folder>" "<root>/.ai/"`. Then build `hub-lock.json` from `(cd "<root>/.ai" && find agents skills prompts workflows knowledge templates -type f -exec sha256sum {} +)`. Reruns and adapters need the script.

## Failure Modes

- Copying with a recursive force-copy, which silently overwrites local edits and collisions.
- Reading each hub file and writing it back through the editor, which costs a large share of the context and can alter bytes.
- Writing the lock with a date or the hub commit on every run, so every rerun produces a diff.
- Deleting `removed` files without approval and backup.

## Related

- [../knowledge/ai-workspace-contract.md](../knowledge/ai-workspace-contract.md) — layout, lock format, and classes (rules 5 to 11).
- [tool-adapter-generation.md](./tool-adapter-generation.md) — the adapters this script does not write, and the backup procedure.
- [ai-artifact-discovery.md](./ai-artifact-discovery.md) — supplies the mode and the existing lock.

## Safety

- Follow [knowledge/safety-policy.md](../knowledge/safety-policy.md) and [knowledge/scoped-context-discipline.md](../knowledge/scoped-context-discipline.md). Do not restate their clauses.
- The script reads only the hub and writes only under the target. Never point `-Target` at the hub, at a parent of the target, or at an independent root.
