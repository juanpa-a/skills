---
name: shipit
description: Check PR size, split into atomic commits, and draft a scannable PR description.
disable-model-invocation: true
icon: rocket
color: blue
---

# shipit

Package the work cleanly so it's effortless to review.

**Input:** Everything after `/shipit` is extra context, ticket link, or target branch. If empty, inspect the current branch diff.

## What to do

1. **Size check** — Inspect the full diff. If the PR is huge and can be cleanly separated into independent or stacked pieces:
   - Stop before committing or opening anything.
   - Ask if I want to split it into `N` smaller PRs and propose the exact breakdown (what goes in each PR and in what order).
   - Wait for my pick: split or ship as one.
2. **Atomic commits** — Group the changes into logical, step-by-step atomic commits (one clear purpose per commit, clean messages).
3. **PR description** — Draft a short, scannable PR description with only the necessary context:
   - **What** — 1–3 bullets on what changed.
   - **Why** — 1–2 sentences on the problem/context.
   - **How to test** — Exact commands, endpoints, or UI steps.

## Rules

- Never dump everything into one giant commit if it breaks cleanly into atomic steps.
- Never force-push or create/merge the PR without my go-ahead.
- Keep the PR description tight and scannable—zero corporate fluff.
