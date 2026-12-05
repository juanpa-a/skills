---
name: best-of-n
description: Run parallel attempts in isolated worktrees and let automated tests pick the winner.
disable-model-invocation: true
icon: rocket
color: orange
---

# best-of-n

Don't guess the best approach. Race multiple attempts and let the tests decide.

**Input:** Everything after `/best-of-n` is the problem, eval command, and optional count (default: 3). If empty, infer from the conversation.

## Config

- Before anything else, read `~/.skills.yaml` and `.skills.yaml` (project root) if they exist. On a shared key, `.skills.yaml` wins.
- **Models:** The Nth sub-agent this skill spawns gets the Nth entry of `models`, in the order the steps below list them. More sub-agents than models: wrap around to the first. No `models`: do not pass a model.

## What to do

1. **Confirm the eval** — Identify the automated test or check that defines a win. If none exists, stop and ask me for one.
2. **Race builders** — Spin up 3 parallel builders (or the requested count), each producing one attempt in its own isolated `git worktree`. Assign each a distinct approach or model so they don't produce cloned code.
3. **Compare & wait** — Run the eval on every attempt and show a short comparison table (pass/fail, diff size, trade-offs). Stop and wait for my pick.
4. **Merge & clean up** — Once I choose, merge the winning worktree and remove the rest.

## Rules

- Pass my original request verbatim to every builder.
- Keep attempts strictly isolated—no shared state between builders.
- Judge by deterministic eval results first, simplicity second.
- Do not merge or delete any worktree until I pick.
