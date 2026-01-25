# Patterns and Anti-Patterns in Context Engineering

## Purpose
Provide reusable and repeatable solutions and warnings.

---

# 1. Patterns

## JIT Context
Load only what is needed at the moment.

## Persistent Scratchpad
Write intermediate notes to disk and read when needed.

## Structured Summaries
Use fixed schemas to reduce drift.

## File-System as Context
Use files for world state, notes, and grounding.

## Minimal Tooling
Limit tool count for clarity.

## Prefix Stability
Keep system instructions unchanged.

## Explicit State
Store state externally, not in chat history.

---

# 2. Anti-Patterns

- stuffing all history into context
- stuffing all tools into the prompt
- relying only on summarisation
- allowing subagents to write
- long concatenated retrieval dumps
- non-deterministic tool definitions
---

## Canonical references and relationships

- **Conceptual definitions**: context_engineering_unified_concept_model.md (UCM)
- **Behavioural discipline summary**: 00_all-projects_portable-context-engineering-schema.md
- **Runtime orchestration**: A0_master_instruction_anchor.md
- **File discovery**: A1_corpus_index_and_retrieval_guide.md
- **Failure triage**: A2_failure_modes_controls_treatments_map.md

**Relationship to UCM**: Derivation / Application (non-authoritative)
**Update rule**: If conceptual definitions or invariants change, update UCM first, then revalidate this file.
