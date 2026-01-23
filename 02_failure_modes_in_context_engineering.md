# Failure Modes in Context Engineering

## Purpose
Identify and characterise the ways context damages model performance.

---

## 1. Context Poisoning
Misleading information enters and persists:
- hallucinated facts  
- erroneous tool results  
- incorrect summaries  
- bad state rewrites  

Once poisoned, downstream decisions become unreliable.

---

## 2. Context Distraction
Excessive or repetitive context causes:
- loss of focus  
- repetition  
- degraded reasoning  
- dependence on irrelevant patterns  

Observed thresholds:
- LLMs degrade beyond ~100k tokens of mixed content  
- Smaller models degrade earlier (~8–32k)

---

## 3. Context Confusion
Model fails to select correct tools or paths due to:
- too many tools  
- overlapping tool semantics  
- cluttered instructions  
- repeated or conflicting directives  

---

## 4. Context Clash
Contradictory information triggers model instability:
- Conflicting plans  
- Multi-agent outputs that disagree  
- Redundant but incompatible summaries  
- Tool descriptions that overlap in behaviour

---

## 5. Context Collapse (Willison)
Long contexts degrade in coherence:
- initial constraints weaken  
- model attends to late-stage noise  
- planning fails across boundaries  

Common in research workflows and long-running agents.

---

## 6. Context Drift
Gradual divergence between:
- model's world model  
- stored summaries  
- true environment state  

Seen in iterative tool-calling loops.

---

## 7. Context Bloat
Accumulation of irrelevant or low-value content:
- logs  
- large markdown dumps  
- repeated instructions  
- unpruned summaries  

---

## 8. Root Causes Across Systems
- Over-reliance on chat history  
- Missing offload mechanisms  
- Summaries without raw-file fallbacks  
- Multi-agent architectures without coordination rules  
- Bloated tool sets
---

## Canonical references and relationships

- **Conceptual definitions**: Unified Concept Model (UCM)
- **Behavioural discipline**: Portable Context Engineering Specification (PCES)
- **Runtime orchestration**: A0 – Master Instruction Anchor
- **File discovery**: A1 – Corpus Index and Retrieval Guide
- **Failure triage**: A2 – Failure Modes → Controls → Treatments Map

**Relationship to UCM**: Derivation / Application (non-authoritative)
**Update rule**: If conceptual definitions or invariants change, update UCM first, then revalidate this file.
