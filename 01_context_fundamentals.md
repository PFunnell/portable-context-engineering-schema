# Context Fundamentals

## Purpose
Define what context is within agentic systems, why it matters, and how it behaves under load.

---

## 1. What “Context” Means in Agent Systems
Context includes all information in the token window on each inference turn:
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
- Model output quality degrades with long contexts (“context rot”)
- Irrelevant context distracts or confuses
- Conflicting inputs cause instability
- Inaccurate or incomplete summaries aggregate error potential  
- Long workflows produce unbounded context growth
- State drift emerges when outputs become inputs
- Latency + compute costs grow superlinearly with context size

---

## 3. Good vs Bad Context
**Good context**  
- Precise
- Concise
- Cogent
- Relevant
- Minimal
- Structured
- Recoverable (with reference to offloaded sources)

**Bad context**  
- Large
- Noisy
- Unstructured
- Repetitive
- Contradictory
- Entangled history and state

---

## 4. Sources of Context Accumulation
- Extended chat chains
- Raw tool outputs
- Repeated user messages
- Appended files
- Overly verbose retrieval
- Multi-agent message chains
- File content pasted inline
- Unpruned summaries
- Debug logs
- Rumination loops

---

## 5. Desired Outcomes of Well-Engineered Context
- Stability of system instructions
- Deterministic ordering
- Clear separation between history, state, and data
- Small surface area of prompts
- Explicit, not implicit, world models
- Externalisation of large or long-lived content
---

## Canonical references and relationships

- **Conceptual definitions**: context_engineering_unified_concept_model.md (UCM)
- **Behavioural discipline summary**: 00_all-projects_portable-context-engineering-schema.md
- **Runtime orchestration**: A0_master_instruction_anchor.md
- **File discovery**: A1_corpus_index_and_retrieval_guide.md
- **Failure triage**: A2_failure_modes_controls_treatments_map.md

**Relationship of this file to UCM**: Derivation / Application (non-authoritative)
**Update rule**: If conceptual definitions or invariants change, update UCM first, then revalidate this file.
