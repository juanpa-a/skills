---
name: glossary
description: Lock down domain terms, synonyms, hierarchies, and relationships before modeling.
disable-model-invocation: true
icon: book-open
color: teal
---

# glossary

Stop modeling before we agree on what things actually mean.

**Input:** Everything after `/glossary` is the feature, domain, or spec to define. If empty, infer from the conversation.

## What to do

1. **Expose ambiguity** — Spot overloaded or fuzzy terms ("is a hot dog a sandwich?" traps) and list every synonym that refers to the same concept.
2. **Borrow first** — Check if standard vocabularies (`schema.org`, common industry terms, or existing repo types) already name these concepts cleanly before inventing new ones.
3. **Map the ontology** — Output a tight spec with:
   - **Canonical terms** (1-line definition + banned synonyms).
   - **Hierarchies** (what is a subtype of what).
   - **Relationships** (subject -> relation -> object, plus inverse/cardinality).
   - **Provenance** (which actor/action creates or mutates each key entity).

## Rules

- Keep it concrete and scannable—short bullets or compact tables, no academic jargon.
- Flag every term where two people (or an LLM) could reasonably disagree.
- Do not write schemas, migrations, or code until I give the go-ahead on the terms.
