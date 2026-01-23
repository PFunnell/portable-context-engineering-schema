# Context Fundamentals

## Purpose
Define what context is within agentic systems, why it matters, and how it behaves under load.

---

## 1. What “Context” Means in Agent Systems
Context includes all information visible to the model at decision time:
- System instructions  
- User instructions  
- Conversation history  
- Tool-call outputs  
- Summaries and compressed state  
- Retrieved documents  
- Tool definitions  
- LM.ext descriptors  
- File-system content read during execution  
- Prefix tokens (cached prompts)  
- Runtime state (task lists, world models, metadata)

Context ≠ just the chat history. It is the *entire operating environment*.

---

## 2. Why Context Must Be Engineered
Reasons:
- Models degrade with long contexts (“context rot”)  
- Irrelevant content distracts attention  
- Conflicting inputs cause unstable tool use  
- Summaries accumulate errors  
- Long workflows produce unbounded context growth  
- State drift emerges when outputs become inputs  
- Latency + compute costs grow superlinearly with context size

---

## 3. Good vs Bad Context
**Good context**  
- Precise  
- Relevant  
- Minimal  
- Structured  
- Recoverable (refers back to offloaded raw sources)

**Bad context**  
- Large  
- Noisy  
- Unstructured  
- Repetitive  
- Contradictory  
- Entangled history and state

---

## 4. Sources of Context Accumulation
- Raw tool outputs  
- Repeated user messages  
- Overly verbose retrieval  
- Multi-agent message chains  
- File dumps included inline  
- Unpruned summaries  
- Debug logs  
- Rumination loops

---

## 5. Desired Properties of Well-Engineered Context
- Stability of system instructions  
- Deterministic ordering  
- Clear separation between history, state, and data  
- Small surface area of prompts  
- Explicit, not implicit, world models  
- Externalisation of large or long-lived content
---

## Canonical references and relationships

- **Conceptual definitions**: Unified Concept Model (UCM)
- **Behavioural discipline**: Portable Context Engineering Specification (PCES)
- **Runtime orchestration**: A0 – Master Instruction Anchor
- **File discovery**: A1 – Corpus Index and Retrieval Guide
- **Failure triage**: A2 – Failure Modes → Controls → Treatments Map

**Relationship to UCM**: Derivation / Application (non-authoritative)
**Update rule**: If conceptual definitions or invariants change, update UCM first, then revalidate this file.
