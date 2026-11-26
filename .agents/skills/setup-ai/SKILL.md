---
name: setup-ai
description: Set up or refresh AI-agnostic infrastructure in the open folder - a .ai/ folder copied from AI-Hub, a root AGENTS.md with the Principal Software Engineer perspective, and thin tool adapters - merging any existing Cursor, Claude, Codex, or Copilot instructions. Use only when the user types /setup-ai or $setup-ai.
disable-model-invocation: true
---

Act as a Principal Software Engineer and AI expert.

Read C:/Development/Private/AI-Hub/prompts/ai-workspace-setup.md in full and run the prompt block in it against the folder open in this workspace, with AI_HUB set to C:/Development/Private/AI-Hub. Resolve relative links in it from that file's folder.

If you cannot read that file, tell the user and stop.
