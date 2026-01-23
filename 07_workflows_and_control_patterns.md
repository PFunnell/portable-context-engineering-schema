# Workflows & Control Patterns

## Purpose
Define the common orchestration structures used across agentic systems.

---

# 1. Workflow Families

- Deep research workflows  
- Coding workflows  
- Multi-step reasoning pipelines  
- Evaluator/generator systems  
- Tool-call loops  
- Compiling and regeneration workflows  
- Retrieval → reduce → write cycles  

---

# 2. Graph-Oriented Control (LangGraph)

Key features:
- state isolation  
- deterministic transitions  
- composability  
- parallel/serial hybrid flows  
- checkpointing  

---

# 3. Workflow Smells

- redundant summarisation  
- repeated evaluator loops with no progress  
- too many tool hops  
- multi-agent writing  
- circular state dependencies
---

## Canonical references and relationships

- **Conceptual definitions**: Unified Concept Model (UCM)
- **Behavioural discipline**: Portable Context Engineering Specification (PCES)
- **Runtime orchestration**: A0 – Master Instruction Anchor
- **File discovery**: A1 – Corpus Index and Retrieval Guide
- **Failure triage**: A2 – Failure Modes → Controls → Treatments Map

**Relationship to UCM**: Derivation / Application (non-authoritative)
**Update rule**: If conceptual definitions or invariants change, update UCM first, then revalidate this file.
