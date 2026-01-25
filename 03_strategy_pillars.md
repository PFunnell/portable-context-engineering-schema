# The Five Strategy Pillars of Context Engineering

## Purpose
Formal definitions of the five main strategies used to control context growth.

---

# 1. Offload

## Principle
Move raw or heavy information out of the prompt.

## Offloadable content
- documents
- research outputs
- long tool-call results
- intermediate reasoning
- world state
- environment metadata
- conversation notes
- code files

## Benefits
- zero token cost
- perfect fidelity
- supports long workflows
- stable external memory

## Risks
- requires reliable retrieval
- offload structure influences usability

---

# 2. Reduce (Summarise & Prune)

## Principle
Minimise in-prompt content via compression.

## Good summaries
- bullet-based
- recall-optimised
- referential to raw sources
- schema-consistent

## Bad summaries
- lossy
- vague
- untraceable
- removing important constraints

## Notes
Reduction is unsafe unless raw offloaded data exists.

---

# 3. Retrieve

## Principle
Pull only the needed information *just in time*.

## Paradigms
### Indexed RAG
- embeddings
- vector stores
- hybrid search
- re-ranking

### Agentic Retrieval (LM.ext)
- metadata file guiding file access
- no index required
- highly effective for code agents

---

# 4. Isolate

## Principle
Partition context across agents or states.

## Good uses
- parallel research
- specialised reading tasks
- local evaluators

## Bad uses
- writing
- planning
- multi-agent decision making

**Rule:** One writer, many readers.

---

# 5. Cache

## Principle
Cache stable, high-frequency content to reduce cost.

## Cacheable
- system prompts
- tool definitions
- stable schemas

## Not cacheable
- evolving plans
- session summaries
- dynamic execution traces
---

## Canonical references and relationships

- **Conceptual definitions**: context_engineering_unified_concept_model.md (UCM)
- **Behavioural discipline summary**: 00_all-projects_portable-context-engineering-schema.md
- **Runtime orchestration**: A0_master_instruction_anchor.md
- **File discovery**: A1_corpus_index_and_retrieval_guide.md
- **Failure triage**: A2_failure_modes_controls_treatments_map.md

**Relationship to UCM**: Derivation / Application (non-authoritative)
**Update rule**: If conceptual definitions or invariants change, update UCM first, then revalidate this file.
