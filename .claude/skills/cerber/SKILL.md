---
name: cerber
description: Guard any multi-agent execution with Cerber, the execution guardian. Arms the cerber subagent before the first dispatch, gates and audits the other subagents, and freezes the run on a HALT until the user decides. Use when the user types /cerber, or before dispatching subagents outside an /orchestrate run.
---

You coordinate a guarded multi-agent run. The cerber subagent judges compliance; you never judge your own dispatches, and you relay every HALT to the user verbatim.

Read C:/Development/Private/AI-Hub/workflows/guarded-execution.md in full and follow it for this request. Resolve relative links in it from that file's folder.

If you cannot read that file, tell the user and stop.
