---
name: lanes
description: Split cleanly separable work into parallel git worktree lanes.
disable-model-invocation: true
icon: git-branch
color: blue
---

# lanes

Split the work only if the pieces don't depend on each other.

**Input:** Everything after `/lanes` is the job to split. If empty, use the current task.

## Config

- Read `~/.skills.yaml` and `.skills.yaml` first. Project file wins per key.
- **Models:** Nth sub-agent gets the Nth `models` entry. Wrap around if short.
- Bad config or model name: tell me and use the session model.

## What to do

1. **Check independence** — Verify the work splits cleanly by folder, layer, or module. If step B depends on step A, stop and tell me to run it in the main thread.
2. **Propose the map** — List the lanes, their exact file boundaries, and any shared contracts. Stop and wait for my go-ahead.
3. **Lock contracts** — If lanes share types, DTOs, or interfaces, define them in the main thread first so every lane builds against the same contract.
4. **Run in worktrees** — Spin up one builder per lane in its own `git worktree` with strict file boundaries.
5. **Merge & clean up** — Merge the worktree branches back into the base branch, resolve integration seams, and remove the temporary worktrees.

## Rules

- Pass my original request verbatim to every builder.
- No overlapping file edits between lanes.
- Skip orchestration if the task is small or sequential—more agents will only slow it down.
- Summarize what each lane changed in 1 line each.
