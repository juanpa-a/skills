---
name: hillclimb
description: "Iteratively optimize a metric: measure, tweak, keep wins, revert regressions."
disable-model-invocation: true
icon: terminal
color: green
---

# hillclimb

Optimize one measurable metric step by step. Keep only what wins.

**Input:** Everything after `/hillclimb` is the metric, eval command, goal, and optional round cap (default: 5). If empty, infer from the conversation.

## Config

- Before anything else, read `~/.skills.yaml` and `.skills.yaml` (project root) if they exist. On a shared key, `.skills.yaml` wins.
- **Models:** The Nth sub-agent this skill spawns gets the Nth entry of `models`, in the order the steps below list them. More sub-agents than models: wrap around to the first. No `models`: do not pass a model.

## What to do

1. **Lock the metric** — Confirm the exact eval command (benchmark, latency, bundle size, score, etc.) and safety checks (tests/typecheck). If no measurable eval exists, stop and ask me for one.
2. **Measure baseline** — Run the eval on the current state and record the starting number.
3. **Climb** — Repeat up to the round cap:
   - Pick **one** focused hypothesis to improve the metric.
   - Implement it in an isolated `git worktree` (or clean commit) and re-run the exact same eval + safety checks.
   - **Keep** only if the metric measurably improves and all checks pass. **Revert** immediately if it's flat, noisy, or worse.
   - Log 1 line: `round | hypothesis | before -> after | kept/reverted`.
4. **Stop & report** — Stop when the goal is hit, 2 rounds in a row fail to improve, or the cap is reached. Show the log table and wait for my go-ahead before merging.

## Rules

- One hypothesis per round—never bundle unrelated changes.
- Never game the metric, mock away real work, or weaken tests to get a win.
- Pass my original request verbatim if delegating hypotheses to builders.
- Do not merge or delete worktrees until I give the go-ahead.
