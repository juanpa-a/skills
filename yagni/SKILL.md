---
name: yagni
description: Audit a plan or diff to cut speculative abstractions and unnecessary scope.
disable-model-invocation: true
icon: scissors
color: pink
---

# yagni

Cut anything we don't actually need right now.

**Input:** Everything after `/yagni` is the plan, design, or diff to trim. If empty, audit the current plan or diff.

## What to do

1. **Scan for bloat** — Hunt for speculative abstractions, premature generalizations, unused config/flags, extra layers, and "just in case" code.
2. **Propose cuts** — Output a short numbered list of what to delete or simplify, and why it isn't needed today.
3. **Wait** — Stop and let me pick which cuts to apply.

## Rules

- Bias heavily toward deletion and direct, boring code.
- Only keep what directly serves the current requirement.
- Do not edit files until I tell you which numbers to cut.
