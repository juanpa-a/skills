---
name: 1v1
description: Build and face 1 fresh verifier (httpie + Chrome DevTools MCP).
disable-model-invocation: true
icon: swords
color: green
---

# 1v1

Build the change, then put it up against 1 fresh verifier.

**Input:** Everything after `/1v1` is the task to build and verify. If empty, verify the current diff.

## Config

!`cat ~/.skills.yaml .skills.yaml 2>/dev/null || true`

- If both files print above, `.skills.yaml` (project) wins per key.
- **Models:** The Nth sub-agent this skill spawns gets the Nth entry of `models`, in the order the steps below list them. More sub-agents than models: wrap around to the first. No `models`: do not pass a model.

## What to do

1. **Build** — Implement the task in the main thread (skip if already built).
2. **Spawn verifier** — Start 1 fresh verifier running `/verify`: test the real flow with `httpie` (backend) and **Chrome DevTools MCP** (UI) against my original request.
3. **Report back** — Show a short numbered list of findings or confirm it passes.

## Rules

- Pass my original request verbatim, plus any local URLs or auth context needed.
- Never verify your own work in the main thread.
- Report only real findings. Skip nitpicks.
- Do not fix findings until I pick which numbers to address.
