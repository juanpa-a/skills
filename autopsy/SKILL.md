---
name: autopsy
description: Freeze edits, trace the real root cause, and stop patching symptoms.
disable-model-invocation: true
icon: activity
color: rose
---

# autopsy

Stop applying patches. Something deeper is broken—find the actual root cause first.

**Input:** Everything after `/autopsy` is what keeps breaking. If empty, inspect the current loop/failure.

## What to do

1. **Freeze edits** — Stop changing code immediately.
2. **Trace the chain** — Follow the data, state, or execution path from symptom back to the real root cause. Cite exact `file:line` evidence.
3. **Explain simply** — Lay out:
   - **What's actually happening** (2–3 sentences).
   - **Why previous fixes missed it** (1–2 bullets).
   - **The real fix** (1–2 options, high level).

## Rules

- Evidence over guesses—verify assumptions in code or logs before claiming a cause.
- Use simple, scannable language.
- Do not write code or edit files until I pick a fix.
