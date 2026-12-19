---
name: agents
description: Deprecated compatibility shim redirecting to interhelm:aleph-diagnostics (agents mode) — live tmux agent activity dashboard.
---

# intermux:agents (Compatibility Shim)

> **Deprecated:** `intermux:agents` has been consolidated into **`interhelm:aleph-diagnostics`** (`agents` mode). Load and follow `interhelm:aleph-diagnostics` instead. The `intermux` MCP server (`list_agents`, `agent_health`) remains active in this plugin.

## Minimal Inline Fallback

Call `list_agents` and `agent_health` from the `intermux` MCP server, display a session table (status, CWD, branch, last activity, beads), and highlight `stuck` (>5m), `crashed`, or same-directory conflicts.
