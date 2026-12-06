---
name: review-team
description: Run parallel single-lens reviewers plus a verifier.
disable-model-invocation: true
icon: shield
color: red
---

# review-team

One generalist reviewer misses things. Split the review by lens and pair it with a verifier.

**Input:** Everything after `/review-team` is what to review (plus optional custom lenses). If empty, review the current diff.

## Config

- Read `~/.skills.yaml` and `.skills.yaml` first. Project file wins per key.
- **Models:** Nth sub-agent gets the Nth `models` entry. Wrap around if short.
- Bad config or model name: tell me and use the session model.

## What to do

1. **Spawn reviewers** — Start 4 parallel fresh reviewers, one per lens: **Simplicity**, **Edge Cases**, **Security**, and **UX/API Ergonomics** (swap lenses if the task calls for it).
2. **Spawn verifier** — In parallel, start 1 fresh verifier that tests the real flow with `httpie` (backend) and **Chrome DevTools MCP** (UI) against the same input.
3. **Consolidate** — Merge all findings (reviewers + verifier), drop duplicates, and output a single numbered list ranked by severity (`high` / `med` / `low`) with `file:line` or endpoint/view references and a suggested fix.

## Rules

- Pass my original request verbatim to every sub-agent.
- Keep each reviewer strictly within its lens—no general commentary.
- Feature wiki active: save raw output to its evidence directory and return the paths.
- Report only real findings. Skip praise, filler, and style nitpicks.
- Do not edit files until I pick which numbers to fix.
