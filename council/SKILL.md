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

- Read `~/.skills.yaml` and `.skills.yaml` first. Project file wins per key.
- **Models:** Nth sub-agent gets the Nth `models` entry. Wrap around if short.
- Bad config or model name: tell me and use the session model.

## What to do

1. **Propose independently** — Ask 3 fresh sub-agents (ideally different model families) for a solution from scratch. With fewer than 3 models, give them opposing approaches: **minimal change**, **clean architecture**, and **unconventional alternative**.
2. **Blind vote** — Strip names, label proposals A/B/C, and have them critique and rank each other's ideas.
3. **Synthesize** — Present the winning design (or strongest hybrid), plus the main disagreements and the key trade-off I need to decide.

## Rules

- Pass my original request verbatim to every model or sub-agent.
- Keep proposals anonymous during voting to avoid bias.
- Run 1 round by default—only iterate again if I ask.
- Stay at design altitude—no implementation code.
- Stop after presenting the synthesis and wait for my go-ahead.
