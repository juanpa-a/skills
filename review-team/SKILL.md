---
name: review-team
description: Run parallel single-lens reviewers plus a /verify verifier.
disable-model-invocation: true
icon: shield
color: red
---

# review-team

One generalist reviewer misses things. Split the review by lens and pair it with a verifier.

**Input:** Everything after `/review-team` is what to review (plus optional custom lenses). If empty, review the current diff.

## Config

!`cat ~/.skills.yaml .skills.yaml 2>/dev/null || true`

- If both files print above, `.skills.yaml` (project) wins per key.
- **Models:** The Nth sub-agent this skill spawns gets the Nth entry of `models`, in the order the steps below list them. More sub-agents than models: wrap around to the first. No `models`: do not pass a model.

## What to do

1. **Spawn reviewers** — Start 4 parallel fresh reviewers, one per lens: **Simplicity**, **Edge Cases**, **Security**, and **UX/API Ergonomics** (swap lenses if the task calls for it).
2. **Spawn verifier** — In parallel, start 1 fresh verifier running `/verify` (`httpie` + Chrome DevTools MCP) against the same target.
3. **Consolidate** — Merge all findings (reviewers + verifier), drop duplicates, and output a single numbered list ranked by severity (`high` / `med` / `low`) with `file:line` or endpoint/view references and a suggested fix.

## Rules

- Pass my original request verbatim to every sub-agent.
- Keep each reviewer strictly within its lens—no general commentary.
- Report only real findings. Skip praise, filler, and style nitpicks.
- Do not edit files until I pick which numbers to fix.
