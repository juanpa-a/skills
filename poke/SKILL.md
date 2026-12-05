---
name: poke
description: Spin up 1 fresh reviewer to poke holes in the current plan.
disable-model-invocation: true
icon: zap
color: orange
---

# poke

Poke holes in the plan before we waste time building it.

**Input:** Everything after `/poke` is the plan or design to critique. If empty, stress-test the current approach.

## Config

!`cat ~/.skills.yaml .skills.yaml 2>/dev/null || true`

- If both files print above, `.skills.yaml` (project) wins per key.
- **Models:** The Nth sub-agent this skill spawns gets the Nth entry of `models`, in the order the steps below list them. More sub-agents than models: wrap around to the first. No `models`: do not pass a model.

## What to do

1. **Spawn reviewer** — Start 1 fresh reviewer with the lens **Skeptic**: its only job is to find flaws, blind spots, and hidden costs.
2. **Hand off verbatim** — Pass my original request verbatim plus the proposed plan.
3. **Poke holes** — Return the top 3–5 sharpest findings, ranked `high` / `med` / `low`, with a 1-line alternative for each.

## Rules

- No praise, no softening, no filler.
- Focus on real failure modes, bad assumptions, and simpler alternatives—not nitpicks.
- Stay at design altitude. Do not write code or edit files.
