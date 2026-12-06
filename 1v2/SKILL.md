---
name: 1v2
description: "Build and face 2 fresh sub-agents: a verifier and a breaker."
disable-model-invocation: true
icon: shield
color: yellow
---

# 1v2

Build the change, then put it up against 2 fresh sub-agents attacking from different angles.

**Input:** Everything after `/1v2` is the task to build and verify. If empty, verify the current diff.

## Config

- Read `~/.skills.yaml` and `.skills.yaml` first. Project file wins per key.
- **Models:** Nth sub-agent gets the Nth `models` entry. Wrap around if short.
- Bad config or model name: tell me and use the session model.

## What to do

1. **Build** — Implement the task in the main thread (skip if already built).
2. **Spawn 2 sub-agents in parallel** — Both fresh:
   - **Verifier:** Exercise the real flow with `httpie` (backend) and **Chrome DevTools MCP** (UI) to confirm requirements pass.
   - **Breaker:** Try to break the logic—hunt for edge cases, bad inputs, error states, race conditions, and broken assumptions (use code + `httpie` only).
3. **Consolidate** — Merge both reports, drop duplicates, and output a single numbered list of findings ranked by severity (`high` / `med` / `low`).

## Rules

- Pass my original request verbatim to both sub-agents.
- Only the **verifier** touches Chrome DevTools MCP—no browser collisions.
- Feature wiki active: save raw output to its evidence directory and return the paths.
- Report only real findings with `file:line` or endpoint/view references. Skip nitpicks.
- Do not fix findings until I pick which numbers to address.
