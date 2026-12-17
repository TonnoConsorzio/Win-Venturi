# Domain Docs

How the engineering skills should consume this repo's domain documentation when exploring the codebase.

## Before exploring, read these

- **`GLOSSARY.md`** at the repository root for domain terms.
- **`docs/adr/`** for architectural decisions relevant to the area being changed.
- **`ARCHITECTURE.md`** for the existing architecture overview and **`docs/BUILDING.md`** for build and test conventions.

If the glossary or ADR files do not exist, proceed silently. Do not flag their absence or create placeholders. The `/domain-modeling` skill, also used by `/grill-with-docs` and `/improve-codebase-architecture`, creates them lazily when terms or decisions are resolved.

## File structure

This repository uses a **single-context** layout. Its Rust crates are components of one video editor and share the root domain documentation.

```text
/
|-- GLOSSARY.md
|-- docs/
|   `-- adr/
`-- crates/
```

Keep shared terms in the root glossary and architectural decisions in `docs/adr/`. No `GLOSSARY-MAP.md` or per-crate glossary is configured.

## Use the glossary's vocabulary

When naming a domain concept in an issue, proposal, hypothesis, or test, use the term defined in `GLOSSARY.md`. Avoid synonyms the glossary explicitly rejects.

If a needed concept is absent, check whether the project already uses a different term. Note real gaps for `/domain-modeling`.

## Flag ADR conflicts

If a proposal contradicts an existing ADR, identify that ADR and explain why the decision may need to be reopened. Do not silently override it.
