# A0 – Master Instruction Anchor

## Purpose
This artefact is the runtime orchestration contract for using this corpus in LLM chat and agentic engineering contexts.

It exists to:
- prevent indiscriminate loading of all files into context
- enforce minimal, justified retrieval
- route conceptual, behavioural, and operational questions to the correct anchors
- provide a deterministic entrypoint for failure detection, treatment, and recovery

This file is intended to be loaded **first** and **always** when the corpus is used.

---

## Authoritative anchors
- **Conceptual authority**: Unified Concept Model (UCM)
- **Behavioural / output discipline**: Portable Context Engineering Specification (PCES)
- **Operational triage**: Failure Modes → Controls → Treatments Map (A2)
- **File discovery and selection**: Corpus Index (A1)

---

## Runtime rules (normative)

1. **Default to minimal context**
   - Load only:
     - the user request
     - this master anchor (A0)
     - the corpus index (A1)
   - No other corpus files are to be loaded until explicitly selected.

2. **Separate selection from reading**
   - Perform a selection step using the index.
   - For each selected file, state a one-line justification.
   - Only then load the selected files.

3. **Bound initial retrieval**
   - Initial selection SHOULD NOT exceed three files (excluding A0 and A1).
   - Additional files require explicit justification.

4. **One-writer rule**
   - Reading and summarisation may be parallelised.
   - Planning, synthesis, and final output MUST be serialised through a single writer.

5. **Conceptual disputes**
   - If definitions, distinctions, or invariants conflict, defer to UCM.

6. **Behavioural / formatting disputes**
   - If output discipline, structure, or process is in question, apply PCES.

7. **Failure handling**
   - If symptoms of drift, bloat, confusion, poisoning, clash, or collapse are observed or reported,
     route immediately to the A2 failure triage process before proceeding.

8. **Offload and rehydration**
   - When context pressure, drift, or complexity increases:
     - Offload working state to a portable artefact pack (markdown files).
     - Generate a fresh-chat initialisation prompt that references only:
       - A0
       - A1
       - the offloaded artefacts.

---

## File selection algorithm

Given a user request:

1. Classify the request:
   - Conceptual clarification → UCM (+ minimal supporting module if required)
   - Engineering / system design → relevant mapping + supporting modules
   - Failure symptoms / degraded session → A2 (+ PCES if behavioural discipline is required)
   - Orientation / explanation → human-readable overview + selected modules

2. Select the minimum viable set of files using A1.

3. Justify each selection.

4. Load and proceed.

---

## Stop conditions

Execution MUST pause and request clarification if:
- the request cannot be classified
- no suitable index entry exists (corpus gap)
- more than three files appear necessary without strong justification
- authoritative raw sources are required but unavailable

---

## Canonical references
- UCM
- PCES
- A1 Corpus Index
- A2 Failure Modes → Controls → Treatments Map
