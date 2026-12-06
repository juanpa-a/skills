---
name: dump
description: Manually distill and save recent evidence, facts, decisions, gaps, and task updates into the active feature wiki.
disable-model-invocation: true
icon: terminal
color: blue
---

# dump

Capture what we just learned into the active feature wiki before it gets buried in the main thread.

**Input:** Everything after `/dump` is the specific insight, decision, or update to record. If empty, scan the recent conversation since the last `log.md` entry and extract everything worth keeping.

## Config

- Read `~/.skills.yaml` and `.skills.yaml` first. Project file wins per key.
- **Wiki root:** `paths.wiki` (default `.wiki/`). Use it wherever this skill says `.wiki/`.
- **Evidence:** `<paths.evidence>/<feature>/` if set, else `evidence/` in the feature wiki. Local only.
- URL wiki root (e.g. Notion): same structure as sub-pages. No connector: stop and tell me.

## What to do

1. **Locate the active wiki** — Use the feature wiki loaded in this session (if none is loaded, check `.wiki/` for the most recently updated one and wait for my go-ahead).
2. **Route & distill** — Update the right pages cleanly:
   - Sub-task progress -> `tasks.md`
   - Real captured output (command output, test result, HTTP response, console log, screenshot) -> new report in `evidence/`
   - Claims proven by evidence -> `facts.md`, each linking to its evidence
   - Open questions, risks, and claims with no evidence yet -> `gaps.md`
   - Architectural/product choices -> `decisions.md`
   - Scope or design shifts -> `plan.md`
   - Deep-dive topics that outgrow a section -> new `<topic>.md` linked from `index.md`
3. **Log it** — Append a short dated entry to `log.md` summarizing what was added or changed.
4. **Confirm briefly** — Reply with 1 bullet per updated page showing what was saved.

## Rules

- No evidence, no fact. If the raw output is no longer in the conversation, re-run it or file the claim in `gaps.md`.
- Evidence is pasted verbatim. Everything else is synthesized, not copy-pasted from the conversation.
- Never edit an existing evidence report—add a new one.
- Reconcile conflicts—if new evidence invalidates an old fact, update the fact.
- Preserve my exact requirements and constraints verbatim when recording scope/plan changes.
- Only edit the feature wiki and its evidence—do not touch source code.
