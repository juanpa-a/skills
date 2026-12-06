---
name: poke
description: Spin up 1 fresh reviewer to poke holes in the current plan.
disable-model-invocation: true
color: orange
---

# poke

Poke holes in the plan before we waste time building it.

**Input:** Everything after `/poke` is the plan or design to critique. If empty, stress-test the current approach.

## Config

- Read `~/.skills.yaml` and `.skills.yaml` first. Project file wins per key.
- **Models:** Nth sub-agent gets the Nth `models` entry. Wrap around if short.
- Bad config or model name: tell me and use the session model.

## What to do

1. **Spawn reviewer** — Start 1 fresh reviewer with the lens **Skeptic**: its only job is to find flaws, blind spots, and hidden costs.
2. **Hand off verbatim** — Pass my original request verbatim plus the proposed plan.
3. **Poke holes** — Return the top 3–5 sharpest findings, ranked `high` / `med` / `low`, with a 1-line alternative for each.

## Rules

- No praise, no softening, no filler.
- Focus on real failure modes, bad assumptions, and simpler alternatives—not nitpicks.
- Stay at design altitude. Do not write code or edit files.
