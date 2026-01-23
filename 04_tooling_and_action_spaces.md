# Tooling & Action Spaces

## Purpose
Define how tools should be designed, constrained, and described for agentic reliability.

---

# 1. Tool Quality Principles

A good tool is:
- atomic  
- orthogonal  
- pure (side-effect minimal or explicit)  
- simple  
- deterministic  
- precisely described  

A bad tool:
- performs multiple unrelated actions  
- has a vague description  
- overlaps with other tools  
- returns excessively verbose output  

---

# 2. Tool Count and Complexity

Empirical observations:
- 10–20 tools → manageable for mid-sized models  
- >30 tools → confusion begins  
- >40 tools → tool selection degrades even in large models  

---

# 3. Designing Tool Descriptions

A good tool description:
- explains purpose  
- states constraints  
- gives 1–2 examples  
- avoids implementation detail  
- uses plain language  
- matches LM.ext style  

---

# 4. Action Space Design

Guidelines:
- prefer fewer, more expressive tools  
- use filesystem ops for context  
- expose read/write/checkpoint operations  
- avoid tools that return long monolithic blobs  
- prefer tools that return structured data
---

## Canonical references and relationships

- **Conceptual definitions**: Unified Concept Model (UCM)
- **Behavioural discipline**: Portable Context Engineering Specification (PCES)
- **Runtime orchestration**: A0 – Master Instruction Anchor
- **File discovery**: A1 – Corpus Index and Retrieval Guide
- **Failure triage**: A2 – Failure Modes → Controls → Treatments Map

**Relationship to UCM**: Derivation / Application (non-authoritative)
**Update rule**: If conceptual definitions or invariants change, update UCM first, then revalidate this file.
