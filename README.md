# skills

Short, opinionated slash commands for coding agents. Most of them orchestrate fresh sub-agents so the agent that wrote the code is never the one that checks it.

The skills that review, plan, or orchestrate stop at a gate and wait for you before they edit, merge, or fix anything.

## Skills

### Verify the work

| Skill | What it does |
|---|---|
| `/prove` | One fresh verifier tests the real system with `httpie` and Chrome DevTools MCP. |
| `/1v1` | Build, then face one verifier. |
| `/1v2` | Build, then face a verifier and a breaker. |
| `/1v3` | Build, then face a verifier, a breaker, and a Tidy reviewer. |
| `/review-team` | Four single-lens reviewers plus a verifier, merged into one ranked list of findings. |

### Design before building

| Skill | What it does |
|---|---|
| `/council` | Three independent design proposals, a blind vote, and a synthesis. |
| `/poke` | One Skeptic reviewer pokes holes in the current plan. |
| `/yagni` | Proposes cuts: speculative abstractions and scope you don't need today. |
| `/glossary` | Locks down domain terms, hierarchies, and relationships before modeling. |
| `/guardrails` | Maps an agent loop and designs deterministic pre/post hooks. |
| `/invariants` | Finds valid-looking inputs that still break domain rules. |

### Build in parallel

| Skill | What it does |
|---|---|
| `/lanes` | Splits independent work into lanes, one builder per `git worktree`. |
| `/best-of-n` | Races several attempts in worktrees and lets an eval rank them. |
| `/hillclimb` | Improves one metric a hypothesis at a time; keeps wins, reverts the rest. |
| `/tryhard` | The full pipeline: council, build, verify, review-team. |

### Debug

| Skill | What it does |
|---|---|
| `/repro` | Builds the smallest failing reproduction before any fix. |
| `/autopsy` | Freezes edits and traces the real root cause with `file:line` evidence. |

### Remember across sessions

| Skill | What it does |
|---|---|
| `/wiki` | Loads or scaffolds a feature wiki: plan, tasks, facts, evidence, gaps, decisions, log. |
| `/dump` | Saves what the session just learned into the active feature wiki. |

A fact needs evidence. Evidence is real captured output (a command result, a test run, an HTTP response), never the agent's summary. A claim without evidence goes to `gaps.md`. When a feature wiki is active, verifiers and breakers save their raw output to its evidence directory and return file paths, not summaries.

### Everyday

| Skill | What it does |
|---|---|
| `/tidy` | Reviews and refactors code for readability. |
| `/shipit` | Checks PR size, splits into atomic commits, drafts the PR description. |
| `/draft` | Writes a short, casual, all-lowercase message ready to paste. |
| `/wtf` | Re-explains the last response in plain language. |

## Install

Clone the repo and symlink each skill into your agent's skills folder. Edits in the clone apply immediately.

```bash
git clone https://github.com/juanpa-a/skills.git ~/code/skills
```

```bash
for d in ~/code/skills/*/; do [ -f "$d/SKILL.md" ] && ln -s "${d%/}" ~/.claude/skills/; done
```

- **Claude Code** reads `~/.claude/skills/`.
- **Cursor** reads `~/.cursor/skills/` and `~/.agents/skills/`, and also loads `~/.claude/skills/`, so the command above covers both.

Start a new session after installing.

## Config

Optional. Copy [skills.example.yaml](skills.example.yaml) to either location:

| File | Applies to |
|---|---|
| `~/.skills.yaml` | Every project. |
| `.skills.yaml` (project root) | That project. Wins per leaf key (`paths.wiki` alone, not all of `paths`). |

```yaml
models:
  - opus
  - sonnet
  - haiku

paths:
  wiki: .wiki
  # evidence: ~/evidence
```

### `models`

An ordered list. The Nth sub-agent a skill spawns gets the Nth model.

- One sub-agent uses the first model. Two use the first and second. Three use all three.
- With a single entry, every sub-agent uses it.
- When a skill spawns more sub-agents than there are models, it wraps around to the first.
- Without `models`, sub-agents use the session's model.

In Claude Code a sub-agent's model must be one of the aliases `opus`, `sonnet`, `haiku`, or `fable`. Full model IDs and models from other providers are not accepted there. In Cursor, use the model names its sub-agents accept. A rejected name falls back to the session model with a warning.

`/tryhard` chains other skills, and the model order restarts in each one.

### `paths`

- `wiki` is where feature wikis live. Default: `.wiki/`.
- `evidence` is optional. By default evidence lives inside each feature wiki. When set, each feature gets its own subfolder. It must be a local path, so reports stay immutable.
- `wiki` can be a local path or a URL, such as a Notion page. With a URL, `/wiki` and `/dump` keep the same structure as sub-pages through the matching connector, and stop if no connector can reach it.

If you keep wikis in the repo you are working on and don't want them in your PRs, add `.wiki/` to `.git/info/exclude`.

## Requirements

- [`httpie`](https://httpie.io) for the backend checks in `/prove`, `/1v1`, `/1v2`, `/1v3`, `/review-team`, and `/repro`.
- [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) for the UI checks in the same skills.
- `git` with worktree support for `/lanes`, `/best-of-n`, and `/hillclimb`.

## Vocabulary

Every skill uses the terms in [GLOSSARY.md](GLOSSARY.md): what a verifier, reviewer, breaker, builder, lane, attempt, finding, fact, and gate are, and which synonyms are banned. Read it before writing or editing a skill. It is for authors: skills do not load it at runtime.

## Compatibility notes

- Every skill except `tidy` sets `disable-model-invocation: true`, so it only runs when you type its slash command. Skills that build on others (`/1v1`, `/review-team`, `/tryhard`) carry their own instructions or read the sibling skill's file instead of invoking it.
- `icon` and `color` are Cursor fields and only style the Custom Mode badge. Claude Code ignores them. Values are limited to what Cursor documents: the colors `default`, `green`, `cyan`, `blue`, `purple`, `magenta`, `orange`, `yellow`, `red`, `brand`, and the icons `code`, `terminal`, `bug`, `git-branch`, `book-open`, `beaker`, `shield`, `rocket`.
- Two names avoid clashes with Claude Code's own commands: `shipit` (Claude Code reserves `/ship`) and `prove` (Claude Code ships its own `/verify`).
