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

- **Conceptual definitions**: context_engineering_unified_concept_model.md (UCM)
- **Behavioural discipline summary**: 00_all-projects_portable-context-engineering-schema.md
- **Runtime orchestration**: A0_master_instruction_anchor.md
- **File discovery**: A1_corpus_index_and_retrieval_guide.md
- **Failure triage**: A2_failure_modes_controls_treatments_map.md

**Relationship to UCM**: Derivation / Application (non-authoritative)
**Update rule**: If conceptual definitions or invariants change, update UCM first, then revalidate this file.
