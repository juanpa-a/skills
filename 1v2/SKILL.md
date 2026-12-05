---
name: 1v2
description: "Build and face 2 fresh sub-agents: a verifier and a breaker."
disable-model-invocation: true
icon: swords
color: yellow
---

# 1v2

Build the change, then put it up against 2 fresh sub-agents attacking from different angles.

**Input:** Everything after `/1v2` is the task to build and verify. If empty, verify the current diff.

## Config

!`cat ~/.skills.yaml .skills.yaml 2>/dev/null || true`

- If both files print above, `.skills.yaml` (project) wins per key.
- **Models:** The Nth sub-agent this skill spawns gets the Nth entry of `models`, in the order the steps below list them. More sub-agents than models: wrap around to the first. No `models`: do not pass a model.

## What to do

1. **Build** — Implement the task in the main thread (skip if already built).
2. **Spawn 2 sub-agents in parallel** — Both fresh:
   - **Verifier (`/verify`):** Exercise the real flow with `httpie` (backend) and **Chrome DevTools MCP** (UI) to confirm requirements pass.
   - **Breaker:** Try to break the logic—hunt for edge cases, bad inputs, error states, race conditions, and broken assumptions (use code + `httpie` only).
3. **Consolidate** — Merge both reports, drop duplicates, and output a single numbered list of findings ranked by severity (`high` / `med` / `low`).

## Rules

- Pass my original request verbatim to both sub-agents.
- Only the **verifier** touches Chrome DevTools MCP—no browser collisions.
- Report only real findings with `file:line` or endpoint/view references. Skip nitpicks.
- Do not fix findings until I pick which numbers to address.
