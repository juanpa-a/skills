---
name: repro
description: Stop guessing fixes and build a minimal failing reproduction first.
disable-model-invocation: true
icon: bug
color: orange
---

# repro

Stop guessing fixes. Prove the bug exists with the smallest failing reproduction first.

**Input:** Everything after `/repro` is the bug to reproduce. If empty, infer it from the conversation.

## What to do

1. **Freeze prod code** — Do not edit production code yet.
2. **Build a minimal repro** — Create the smallest reliable way to trigger the failure:
   - **Logic/Unit:** A failing test.
   - **Backend:** A single `httpie` (`http`) command showing the broken response.
   - **UI:** Exact reproduction steps verified with **Chrome DevTools MCP**.
3. **Confirm failure** — Run it, show the exact failing output, and stop.

## Rules

- Do not attempt a fix until I give the go-ahead on the reproduction.
- Keep the repro minimal—strip unrelated setup and noise.
- If you can't reproduce it, say so and list what you checked.
