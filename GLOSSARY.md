# Glossary

Canonical vocabulary for every skill in this repo. Use the canonical term; never the banned synonyms.

## Canonical terms

### Actors

| Term | Definition | Banned synonyms |
|---|---|---|
| **main thread** | The conversation that orchestrates the skill. A conversation, never a git branch. | single thread, same thread, main agent |
| **sub-agent** | An agent spawned by the main thread. | worker, child agent |
| **fresh** | Property of a sub-agent: it starts with zero prior thread history. | clean, separate, new-context |
| **builder** | A sub-agent that writes the change. | worker, implementer |
| **verifier** | A fresh sub-agent that runs the real system (`httpie`, Chrome DevTools MCP) and checks it against the original request. Live execution only. | live verifier, tester |
| **reviewer** | A fresh sub-agent that reads code or a plan and reports findings without running anything. Always has exactly one lens. | specialist, skeptic, critic |
| **breaker** | A fresh sub-agent that tries to make the change fail: edge cases, bad inputs, races, broken contracts. | attacker, edge-case verifier |

### Work

| Term | Definition | Banned synonyms |
|---|---|---|
| **lens** | The single specialty a reviewer is restricted to (Simplicity, Security, Skeptic, Tidy, ...). | angle, stance, specialty |
| **lane** | An independent slice of work with explicit file boundaries. The work, not the agent doing it. | track, stream |
| **attempt** | One candidate solution to the whole task, produced by one builder in `best-of-n`. | try, candidate, variant |
| **worktree** | An isolated `git worktree` where one builder works on one lane or attempt. | sandbox, checkout |
| **base branch** | The git branch that worktree branches merge back into. | main thread (when meaning git) |

### Inputs and outputs

| Term | Definition | Banned synonyms |
|---|---|---|
| **input** | The text after the slash command. Labeled `**Input:**` in every skill. | target, task, topic, bug, issue, domain, context |
| **original request** | The user message that started the work. Always handed off **verbatim**. Not the same as the input. | original prompt, exact prompt, original instructions, original context, original goal |
| **finding** | One concrete problem reported by a verifier, reviewer, or breaker. Ranked `high` / `med` / `low`. | issue, bug, failure, objection |
| **cut** | One thing `yagni` proposes to delete or simplify. Not a finding: nothing is broken. | — |

### Feature wiki

| Term | Definition | Banned synonyms |
|---|---|---|
| **feature wiki** | The folder `.wiki/<feature-slug>/` that holds one feature's shared memory across sessions. | notes, memory, docs |
| **page** | One markdown file in a feature wiki (`plan.md`, `tasks.md`, `facts.md`, ...). | note, doc |
| **evidence** | A report in `evidence/` holding real captured output plus how it was produced. Never an agent's statement or summary. Immutable. | proof, report, log |
| **fact** | A claim in `facts.md` backed by at least one evidence report. No evidence, no fact. | finding, discovery, gotcha |
| **gap** | An open question, blocker, or claim not yet backed by evidence. Lives in `gaps.md`. | unknown, TODO, hypothesis |
| **decision** | A choice made, with its rationale and rejected alternatives. Lives in `decisions.md`. | — |

### Config

| Term | Definition | Banned synonyms |
|---|---|---|
| **config** | `~/.skills.yaml` (every project) plus `.skills.yaml` (this project, wins per key). Template: `skills.example.yaml`. | settings, options |
| **models** | Ordered list in the config. The Nth sub-agent a skill spawns gets the Nth model; wraps around when sub-agents outnumber models. | model map, roles |
| **wiki root** | `paths.wiki` in the config: a local path or a URL where every feature wiki lives. Default `.wiki/`. | wiki dir, root directory |

### Control

| Term | Definition | Banned synonyms |
|---|---|---|
| **gate** | A point where the skill stops and waits for the user. | checkpoint, approval step |
| **go-ahead** | The user's yes at a gate. | approval, sign-off, my call, until I say so |
| **pick** | The user's choice among options at a gate (an attempt, a fix, which finding numbers). | selection, vote |
| **eval** | The automated, repeatable check that defines winning (`best-of-n`, `hillclimb`). | benchmark, win check |
| **safety check** | An automated check that must keep passing but does not define winning (tests, typecheck). | live check, guard check |

## Hierarchies

- **sub-agent**
  - **builder**
  - **verifier**
  - **reviewer** (one per **lens**)
  - **breaker**
- **gate response**
  - **go-ahead** (yes / no)
  - **pick** (which one)
- **automated check**
  - **eval**
  - **safety check**
- **claim**
  - **fact** (has evidence)
  - **gap** (no evidence yet)
- **evidence**, by what it can prove
  - executed output: proves behavior (what the system does)
  - `file:line` quote pinned to a commit SHA: proves only what the code says

## Relationships

| Subject | Relation | Object | Cardinality |
|---|---|---|---|
| main thread | spawns | sub-agent | 1 -> many |
| main thread | hands off verbatim | original request | to every sub-agent |
| builder | works on | lane or attempt | 1 -> 1 |
| builder | works in | worktree | 1 -> 1 |
| lane | owns | files | no file in two lanes |
| worktree | merges into | base branch | many -> 1, only after a gate |
| reviewer | has | lens | 1 -> 1 |
| verifier / reviewer / breaker | reports | finding | 1 -> many |
| finding | has | severity (`high` / `med` / `low`) | 1 -> 1 |
| eval | ranks | attempt | 1 -> many |
| gate | is cleared by | go-ahead or pick | 1 -> 1 |
| feature wiki | contains | page | 1 -> many |
| fact | is backed by | evidence | 1 -> 1 or more |
| gap | becomes | fact | when evidence is captured |
| new evidence | supersedes | old evidence | old report is kept, fact is re-linked |

## Provenance

| Entity | Created by | Mutated by |
|---|---|---|
| original request | user | nobody (verbatim) |
| input | user | nobody |
| lane map | main thread | user, at the gate |
| attempt | builder | its own builder only |
| worktree | main thread | its builder; removed by main thread after a gate |
| finding | verifier, reviewer, or breaker | main thread (dedupe and rank only) |
| cut | main thread (`yagni`) | user picks which to apply |
| evidence | whoever ran the real system (main thread, verifier, breaker) | nobody (immutable) |
| fact | main thread, only with evidence in hand | main thread, when new evidence supersedes it |
| gap | main thread | main thread; removed when it becomes a fact |
| log entry | main thread | nobody (append-only) |
| fix | main thread, only after the user picks finding numbers | — |
