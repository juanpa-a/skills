---
name: guardrails
description: Map an agent loop and design deterministic pre/post guardrails and hooks.
disable-model-invocation: true
icon: shield-check
color: violet
---

# guardrails

Probabilistic reasoning on the inside, deterministic constraints on the outside.

**Input:** Everything after `/guardrails` is the agent, toolset, or workflow to harden. If empty, audit the current agent/hook setup.

## What to do

1. **Map the loop** — Trace the data flow: prompt -> tool selection -> tool input -> tool execution -> tool output -> next step.
2. **Place the gates** — For each risky tool or boundary, define exact deterministic checks at the right hook point:
   - **Pre-tool (`PreToolUse` / `PermissionRequest`):** Validate input shape, types, cardinality, and policy permissions before execution.
   - **Post-tool (`PostToolUse`):** Validate output semantics against domain facts before feeding it back to the LLM.
   - **Provenance:** Log what ran, who triggered it, and what entity changed.
3. **Propose the hook spec** — Output a compact table (`hook event | what it checks | block or warn | implementation`) and stop.

## Rules

- Never rely on prompt instructions alone when a deterministic check can enforce the rule.
- Separate syntax checks (types/schemas) from domain policy checks (is this action actually allowed?).
- Stay at design altitude—do not edit hook scripts or code until I give the go-ahead on the table.
