---
name: council
description: Get independent design proposals from multiple models and vote anonymously.
disable-model-invocation: true
icon: beaker
color: purple
---

# council

Get multiple perspectives before locking in a design.

**Input:** Everything after `/council` is the design or architecture problem. If empty, use the current topic.

## Config

- Before anything else, read `~/.skills.yaml` and `.skills.yaml` (project root) if they exist. On a shared key, `.skills.yaml` wins.
- **Models:** The Nth sub-agent this skill spawns gets the Nth entry of `models`, in the order the steps below list them. More sub-agents than models: wrap around to the first. No `models`: do not pass a model.

## What to do

1. **Propose independently** — Ask 3 fresh sub-agents, one per model in `models` (ideally different families), for a solution from scratch. If only one model is configured, spawn 3 fresh sub-agents with opposing approaches: **minimal change**, **clean architecture**, and **unconventional alternative**.
2. **Blind vote** — Strip names, label proposals A/B/C, and have them critique and rank each other's ideas.
3. **Synthesize** — Present the winning design (or strongest hybrid), plus the main disagreements and the key trade-off I need to decide.

## Rules

- Pass my original request verbatim to every model or sub-agent.
- Keep proposals anonymous during voting to avoid bias.
- Run 1 round by default—only iterate again if I ask.
- Stay at design altitude—no implementation code.
- Stop after presenting the synthesis and wait for my go-ahead.
