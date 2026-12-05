---
name: tryhard
description: "Full orchestration loop: Council -> Build + Verify -> Review Team."
disable-model-invocation: true
icon: flame
color: cyan
---

# tryhard

Run the full multi-agent pipeline for high-stakes work.

**Input:** Everything after `/tryhard` is the goal. If empty, infer from the conversation.

## What to do

1. **Design** — Run `/council` to align on the architecture. Stop and wait for my go-ahead before coding.
2. **Build & Verify** — Implement the approved design (use `/lanes` only if it splits cleanly; otherwise build in the main thread), then run `/verify` until the verifier reports no findings and safety checks pass.
3. **Audit & Iterate** — Run `/review-team` (reviewers + verifier), fix the `high` findings I pick, and re-run `/verify` to confirm the fixes. Cap audit iterations at 2 rounds max.

## Rules

- Pass my original request verbatim at every handoff.
- Never skip the gate after Step 1.
- Only use this for complex tasks—if it's simple, tell me and just do it in the main thread.
- Keep status updates between phases to 3–5 short bullets.
