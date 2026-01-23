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

- **Conceptual definitions**: Unified Concept Model (UCM)
- **Behavioural discipline**: Portable Context Engineering Specification (PCES)
- **Runtime orchestration**: A0 – Master Instruction Anchor
- **File discovery**: A1 – Corpus Index and Retrieval Guide
- **Failure triage**: A2 – Failure Modes → Controls → Treatments Map

**Relationship to UCM**: Derivation / Application (non-authoritative)
**Update rule**: If conceptual definitions or invariants change, update UCM first, then revalidate this file.
