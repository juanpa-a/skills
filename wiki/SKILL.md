---
name: wiki
description: Onboard onto a feature wiki (or scaffold a new one) and keep it updated during the session.
disable-model-invocation: true
icon: book-open
color: cyan
---

# wiki

Load the shared brain for a large feature so we don't lose context across sessions.

**Input:** Everything after `/wiki` is the feature name or slug. If empty, list existing wikis and ask which one to work on.

## Config

- Before anything else, read `~/.skills.yaml` and `.skills.yaml` (project root) if they exist. On a shared key, `.skills.yaml` wins.
- **Wiki root:** `paths.wiki` (default `.wiki/`), one feature wiki per subfolder or sub-page. Wherever this skill says `.wiki/`, use the wiki root.
- **Evidence:** `paths.evidence` if set; otherwise `evidence/` inside the feature wiki.
- **If a path is a URL** (e.g. a Notion page), keep the same structure as sub-pages through the matching connector. If no connector can reach it, stop and tell me.

## What to do

1. **Pick or scaffold the feature**
   - **If no feature name was given:** Scan `.wiki/`, sort feature folders by most recently modified (`log.md` or latest mtime), show a numbered list with last-updated dates + a `[new]` option, and stop to wait for my pick.
   - **If the feature exists:** Read `index.md` first, then load `plan.md`, `tasks.md`, `facts.md`, `gaps.md`, and the latest entries in `log.md` (plus any linked pages or evidence relevant right now).
   - **If the feature doesn't exist:** Create `.wiki/<feature-slug>/` with these pages:
     - `index.md` — One-line map of every page in this wiki.
     - `plan.md` — Original request (verbatim), scope, and high-level design.
     - `tasks.md` — Sub-tasks checklist (`done` / `in progress` / `next`).
     - `facts.md` — Verified claims only. Every fact links to the evidence that proves it.
     - `evidence/` — One report per proof: real captured output, never the agent's summary.
     - `gaps.md` — Open questions, blockers, and claims not yet backed by evidence.
     - `decisions.md` — Key choices, rationale, and rejected alternatives.
     - `log.md` — Append-only chronological log (`YYYY-MM-DD — what changed`).
2. **Brief me** — Give a crisp onboarding snapshot:
   - **Where we are** (1–2 sentences)
   - **Next up** (top 3 sub-tasks)
   - **Active gaps/blockers** (short bullets)
   - **Key recent facts** (short bullets, with their evidence links)
3. **Stay live** — For the rest of this session, whenever we finish a sub-task, capture evidence, verify a fact, make a decision, or spot a gap, update the relevant page and append a 1-line entry to `log.md` automatically.

## Evidence reports

Each file in `evidence/` is named `YYYY-MM-DD-<slug>.md` and contains:

- **Claim** — The one thing this proves.
- **How it was produced** — The exact command, request, test, or UI steps, plus the commit SHA.
- **Raw output** — Pasted verbatim: command output, test result, HTTP response, console log, or screenshot path.

What counts as evidence:

- **Behavior claims** (what the system does) need executed output.
- **Code claims** (what the code says) can use a `file:line` quote pinned to a commit SHA.
- An agent's statement, summary, or reasoning is never evidence.

## Rules

- No evidence, no fact. A claim without evidence goes to `gaps.md` until it is proven.
- Never edit an evidence report. If it goes stale, add a new one and update the fact that links to it.
- Keep wiki pages distilled and scannable—never dump raw chat transcripts.
- Update or replace stale facts instead of piling up contradictions.
- Link related pages with relative markdown links and keep `index.md` in sync.
- Do not start coding after onboarding until I give the go-ahead on the next step.
