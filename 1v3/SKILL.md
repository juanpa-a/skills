---
name: 1v3
description: "Build and face 3 fresh sub-agents: a verifier, a breaker, and a Tidy reviewer."
disable-model-invocation: true
icon: shield
color: red
---

# 1v3

Build the change, then put it up against 3 fresh sub-agents covering runtime, failure modes, and code craft.

**Input:** Everything after `/1v3` is the task to build and verify. If empty, verify the current diff.

## Config

- Before anything else, read `~/.skills.yaml` and `.skills.yaml` (project root) if they exist. On a shared key, `.skills.yaml` wins.
- **Models:** The Nth sub-agent this skill spawns gets the Nth entry of `models`, in the order the steps below list them. More sub-agents than models: wrap around to the first. No `models`: do not pass a model.

## What to do

1. **Build** — Implement the task in the main thread (skip if already built).
2. **Spawn 3 sub-agents in parallel** — All fresh:
   - **Verifier:** Exercise the real flow with `httpie` (backend) and **Chrome DevTools MCP** (UI) to confirm requirements pass.
   - **Breaker:** Try to break the logic—hunt for edge cases, bad inputs, auth/security gaps, race conditions, and broken contracts (use code + `httpie` only).
   - **Reviewer (lens: Tidy, using the `tidy` skill):** Audit the diff for code quality—naming, flow, clarity, minimal diff, clean boundaries, and zero over-engineering.
3. **Consolidate** — Merge all 3 reports, drop duplicates, and output a single numbered list of findings ranked by severity (`high` / `med` / `low`).

## Rules

- Pass my original request verbatim to all 3 sub-agents.
- Only the **verifier** touches Chrome DevTools MCP—no browser collisions.
- Keep each sub-agent strictly within its role.
- Report only concrete findings with `file:line` or endpoint/view references and a suggested fix.
- Do not fix findings until I pick which numbers to address.
