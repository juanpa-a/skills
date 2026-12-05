---
name: invariants
description: Audit code or tools for valid payloads that still violate domain rules.
disable-model-invocation: true
icon: shield
color: yellow
---

# invariants

A valid type or JSON payload can still break the domain. Find the missing logical constraints.

**Input:** Everything after `/invariants` is the API, state machine, or tool to audit. If empty, inspect the current diff.

## What to do

1. **Audit all 4 layers** — Check where rules are missing or left implicit:
   - **Syntax:** Types, formats, regexes, enums.
   - **Shape:** Required relationships, min/max counts, mutually exclusive fields.
   - **Truth:** Claims that must be verified against current DB/system state, not trusted from input.
   - **Policy:** Business rules on who can do what, when, and under what state transition.
2. **List the gaps** — Output a numbered list of concrete ways a valid-looking input can violate the domain, with `file:line` references and the smallest deterministic check to close each gap.

## Rules

- Focus on real domain-breaking states—skip generic lint or style nits.
- Prefer enforcing invariants at boundaries (schemas, DB constraints, guards) over scattered `if` checks.
- Do not edit files until I pick which numbers to enforce.
