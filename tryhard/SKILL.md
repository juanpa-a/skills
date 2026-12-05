---
name: tryhard
description: "Full orchestration loop: Council -> Build + Verify -> Review Team."
disable-model-invocation: true
icon: rocket
color: cyan
---

# tryhard

Run the full multi-agent pipeline for high-stakes work.

**Input:** Everything after `/tryhard` is the goal. If empty, infer from the conversation.

## Sibling skills

This skill chains `council`, `lanes`, `prove`, and `review-team`. They cannot be invoked as slash commands from here. For each one, read its file (`../<name>/SKILL.md`, relative to this skill's directory) and follow it in the main thread.

## What to do

1. **Design** — Follow `council` to align on the architecture. Stop and wait for my go-ahead before coding.
2. **Build & Verify** — Implement the approved design (follow `lanes` only if it splits cleanly; otherwise build in the main thread), then follow `prove` until the verifier reports no findings and safety checks pass.
3. **Audit & Iterate** — Follow `review-team` (reviewers + verifier), fix the `high` findings I pick, and re-run `prove` to confirm the fixes. Cap audit iterations at 2 rounds max.

## Rules

- Pass my original request verbatim at every handoff.
- Never skip the gate after Step 1.
- Only use this for complex tasks—if it's simple, tell me and just do it in the main thread.
- Keep status updates between phases to 3–5 short bullets.
