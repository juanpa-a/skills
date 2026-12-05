---
name: tidy
description: Reviews and refactors code for readability and maintainability. Use when asked to tidy code, make it cleaner or easier to read, reduce nesting, improve names, remove cleverness, simplify flow, or review code health.
---

# Tidy

## Standard

Optimize for the next maintainer's time to understand and change code correctly. Preserve behavior. Favor low friction under change over theoretical elegance.

## Process

1. Read surrounding code and tests.
2. Identify behavior that must not change.
3. Make the smallest useful readability improvement.
4. Verify with existing or focused tests.
5. Avoid style-only churn outside the requested scope.

## Heuristics

### Names

- Reveal purpose, domain role, unit, and state.
- Avoid single-letter names, unexplained abbreviations, and generic buckets like `utils`, `helper`, `manager`, `data`, `result`. Dissolve `utils` into their domain types, collection types, or focused modules.
- Do not encode types in variable names (no Hungarian notation) or type names (avoid `I` prefixes unless required by ecosystem convention).
- Avoid `Base` or `Abstract` prefixes on parent classes; if naming the parent is hard, keep the parent general and make the child name more specific (`Truck` / `TrailerTruck`).
- Encode units in variable names (`delaySeconds`), or better, replace raw primitives with dedicated types (`Duration`, `TimeSpan`).
- Keep tiny-scope names short; make wider-scope names more explicit.
- Boolean names should read as predicates: `isExpired`, `hasAccess`, `canRetry`.

### Flow

- Cap nesting at 3 levels; treat deeper nesting, giant expressions, and boolean puzzles as refactor triggers.
- Keep the happy path visible and left-aligned by inverting conditions into guard clauses and early returns (unhappy paths first, no unnecessary `else`).
- Extract loop bodies, state branches, and complex error handling into focused functions so the main function reads as a high-level outline.
- Prefer declarative data pipelines (`map`, `filter`, `sort`, `slice`) over imperative loops with mutable accumulators when transforming collections.
- Prefer obvious branches over clever boolean algebra.

### Shape

- Keep each function or block about one coherent task.
- Extract only when the new name reduces reader effort.
- Avoid shallow helpers that force navigation without hiding complexity.
- Keep related code together when splitting would hide critical details.

### Comments & Docs

- Treat inline comments as a last resort—comments rot without compiler or test enforcement.
- Replace explanatory comments with clearer code: named constants for magic numbers, extracted variables or functions for complex conditions, and expressive types (`Optional`, ownership types) instead of prose contracts.
- Keep inline comments only for non-obvious performance workarounds or links to specific algorithms/mathematical sources.
- Invest in documentation (kept close to code) for _how to use_ public APIs, high-level architecture, interface contracts, thread safety, valid states, and error conditions.
- If review discussion explains the code, first try to put that clarity into names, structure, types, or tests.

### Abstraction & Inheritance

- Every abstraction adds coupling; only abstract when its value outweighs the coupling cost.
- Do not abstract solely to remove trivial repetition—prefer plain duplication over false coupling.
- Abstract when you have 3+ real variants, or when you must separate _deciding_ which implementation to use from _executing_ it.
- When migrating away from legacy behavior, isolate the new implementation in a separate class/file instead of interleaving config flags, so legacy code can be deleted cleanly.
- Prefer composition with minimal interfaces over inheritance.
- If inheritance is unavoidable, design explicitly for it: expose a clear `protected` override API, avoid direct `protected` fields, and mark everything else `private`, `final`, or `sealed`.

### APIs, State & Dependencies

- Avoid flag arguments and bags of optional config that make one function handle multiple jobs.
- Replace branching multi-provider logic with dependency injection behind small interfaces, where each implementation requires only its own constructor parameters.
- Separate dependency construction (factories/composition root) from usage.
- Shrink variable scope, minimize mutable state, and prefer write-once locals.
- Make invalid states unrepresentable when cheap.
- Inject external effects and policy for testability; avoid interface/container ceremony for simple local code.

### Performance

- Do not sacrifice readability for unmeasured micro-optimizations (e.g., avoiding function extraction, `++i` vs `i++`, or speculative data-structure swaps).
- Optimize only when a real bottleneck exists: measure first, profile for hotspots, prioritize high-leverage data structure or algorithm changes, and touch low-level memory/cache details last.

### Tests

- Tests are code. Keep them readable.
- Treat testing friction (needing to test private methods or mutate internal state) as a design signal to extract and inject a dependency.
- Name tests by behavior.
- Use minimal inputs that expose the important difference.
- Ensure failure messages identify the broken behavior.

## Output

- Review mode: findings first with location, reader cost or bug risk, and fix direction. Mark taste-only points optional.
- Edit mode: report files changed, main readability improvements, and verification.
