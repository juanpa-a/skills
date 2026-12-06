---
name: 1v1
description: Build and face 1 fresh verifier (httpie + Chrome DevTools MCP).
disable-model-invocation: true
icon: shield
color: green
---

# 1v1

Build the change, then put it up against 1 fresh verifier.

**Input:** Everything after `/1v1` is the task to build and verify. If empty, verify the current diff.

## Config

- Read `~/.skills.yaml` and `.skills.yaml` first. Project file wins per key.
- **Models:** Nth sub-agent gets the Nth `models` entry. Wrap around if short.
- Bad config or model name: tell me and use the session model.

## What to do

1. **Build** — Implement the task in the main thread (skip if already built).
2. **Spawn verifier** — Start 1 fresh verifier: test the real flow with `httpie` (backend) and **Chrome DevTools MCP** (UI) against my original request.
3. **Report back** — Show a short numbered list of findings or confirm it passes.

## Rules

- Pass my original request verbatim, plus any local URLs or auth context needed.
- Never verify your own work in the main thread.
- Feature wiki active: save raw output to its evidence directory and return the paths.
- Report only real findings. Skip nitpicks.
- Do not fix findings until I pick which numbers to address.
