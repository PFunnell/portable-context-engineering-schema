# Architectural Principles for Agentic Systems

## Purpose
Define the macro-level designs that underpin reliable long-running systems.

---

# 1. Single-Agent vs Multi-Agent

## Single-agent strengths
- consistent reasoning
- predictable output
- simpler debugging
- fewer conflicts

## Multi-agent strengths
- parallel reading
- specialised tasks
- decomposed workloads

## Multi-agent risks
- conflicting decisions
- inconsistent state
- summary drift
- huge context accumulation

**Rule:** Parallelise reading, serialise writing.

---

# 2. Deterministic Structure

- consistent prefix
- fixed tool definitions
- deterministic ordering
- predictable I/O paths
- consistent naming

---

# 3. Control Flow Patterns

- plan → act → reflect loops
- evaluator → generator cycles
- revised plan loops
- DAG workflows
- failure recovery paths
- fallback tools

---

# 4. State Machines

LangGraph advantages:
- explicit states
- clear transitions
- isolated state context
- parallelisable branches
- checkpoint support
---

## Canonical references and relationships

- **Conceptual definitions**: context_engineering_unified_concept_model.md (UCM)
- **Behavioural discipline summary**: 00_all-projects_portable-context-engineering-schema.md
- **Runtime orchestration**: A0_master_instruction_anchor.md
- **File discovery**: A1_corpus_index_and_retrieval_guide.md
- **Failure triage**: A2_failure_modes_controls_treatments_map.md

**Relationship to UCM**: Derivation / Application (non-authoritative)
**Update rule**: If conceptual definitions or invariants change, update UCM first, then revalidate this file.
