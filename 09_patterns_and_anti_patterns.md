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

- **Conceptual definitions**: Unified Concept Model (UCM)
- **Behavioural discipline**: Portable Context Engineering Specification (PCES)
- **Runtime orchestration**: A0 – Master Instruction Anchor
- **File discovery**: A1 – Corpus Index and Retrieval Guide
- **Failure triage**: A2 – Failure Modes → Controls → Treatments Map

**Relationship to UCM**: Derivation / Application (non-authoritative)
**Update rule**: If conceptual definitions or invariants change, update UCM first, then revalidate this file.
