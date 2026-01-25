# Retrieval & Memory

## Purpose
Explain how agents acquire information over time, and how memory relates to context.

---

# 1. Retrieval Approaches

## Indexed Retrieval
- embeddings
- hybrid search
- reranking
- chunking strategies
- post-retrieval summarisation

## Agentic Retrieval
- metadata file describing resources
- model decides what to open
- ideal for code generation and tool-heavy workflows

**Principle:** Retrieval = getting the right information, not necessarily vector search.

---

# 2. Memory Types

### Ephemeral
- temporary, per-step
### Episodic
- session history
### Semantic
- facts, preferences
### Procedural
- workflows, SOPs
### Background
- environment state

---

# 3. Memory Risks

- stale memory injection
- privacy leakage
- unintentional preference changes
- divergence between stored state and true state

---

# 4. Best Practices

- treat memory as structured storage, not history
- use manual writes where possible
- version memory schemas
- validate memories before use
---

## Canonical references and relationships

- **Conceptual definitions**: context_engineering_unified_concept_model.md (UCM)
- **Behavioural discipline summary**: 00_all-projects_portable-context-engineering-schema.md
- **Runtime orchestration**: A0_master_instruction_anchor.md
- **File discovery**: A1_corpus_index_and_retrieval_guide.md
- **Failure triage**: A2_failure_modes_controls_treatments_map.md

**Relationship to UCM**: Derivation / Application (non-authoritative)
**Update rule**: If conceptual definitions or invariants change, update UCM first, then revalidate this file.
