# Retrieval & Memory

## Purpose
Explain how agents acquire information over time, and how memory interacts with context.

---

# 1. Retrieval Approaches

## Indexed Retrieval
- embeddings  
- hybrid search  
- reranking  
- chunking strategies  
- post-retrieval summarisation  

## Agentic Retrieval (LM.ext)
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

- **Conceptual definitions**: Unified Concept Model (UCM)
- **Behavioural discipline**: Portable Context Engineering Specification (PCES)
- **Runtime orchestration**: A0 – Master Instruction Anchor
- **File discovery**: A1 – Corpus Index and Retrieval Guide
- **Failure triage**: A2 – Failure Modes → Controls → Treatments Map

**Relationship to UCM**: Derivation / Application (non-authoritative)
**Update rule**: If conceptual definitions or invariants change, update UCM first, then revalidate this file.
