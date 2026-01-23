# Implementation Playbooks (Enriched)

revision_date: 2026-01-23
change: expanded playbooks into repeatable procedures with preconditions, inputs, outputs, validation, and failure handling; aligned to A0/A1/A2/UCM/PCES.

## Purpose
Provide concrete, repeatable procedures for implementing context engineering controls in:
- LLM chat workflows
- agentic systems (including LangGraph graphs)

These playbooks are **tool-agnostic** unless explicitly marked otherwise.

---

## Canonical anchors
- Conceptual authority: UCM
- Behavioural discipline: PCES
- Runtime orchestration: A0
- File discovery: A1
- Failure triage: A2

---

## Playbook format (normative)
Each playbook MUST include:
- Preconditions
- Inputs
- Procedure
- Outputs
- Validation checks
- Failure handling (A2 mapping)
- Stop conditions

---

## PB1 — Minimal Retrieval Run

### Preconditions
- A0 and A1 are available.
- Task can be classified (conceptual / engineering / failure triage / orientation).

### Inputs
- User prompt
- A1 index

### Procedure
1. Load A0 + A1 only.
2. Classify request.
3. Select ≤3 files (excluding A0/A1) using A1 entries.
4. Justify each selection in one line.
5. Load only selected files.

### Outputs
- `selected_file_ids`
- `selection_rationale`
- `loaded_sources`

### Validation checks
- No file loaded without justification.
- Selection count bounded (≤3) unless explicitly escalated.

### Failure handling
- If classification uncertain → FM3 Confusion → REDUCE_SCOPE / CLARIFY_GOALS.
- If too many files appear needed → FM6 Bloat risk → OFFLOAD_RAW or narrow scope.

### Stop conditions
- No suitable A1 entry exists → stop; declare corpus gap.

---

## PB2 — Structured Offload Packet

### Preconditions
- Session complexity rising OR drift/bloat symptoms present OR work must persist across chats.

### Inputs
- Raw sources (notes, excerpts, documents)
- Current decisions and plan

### Procedure
1. Identify what must persist:
   - raw material
   - decisions
   - constraints
   - partial outputs
2. Create a bounded set of markdown files:
   - `00_run_manifest.md` (objective, constraints, stop conditions)
   - `01_sources.md` (pointers, excerpts, provenance)
   - `02_decisions.md` (decisions + rationale)
   - `03_working_plan.md`
   - `04_draft_outputs.md` (optional)
3. Avoid incremental summary accretion; prefer regeneration from raw sources.
4. Produce a rehydration init prompt that references:
   - A0 + A1 + the offload pack.

### Outputs
- Offload pack (zip or file set)
- Rehydration init prompt

### Validation checks
- Offload pack contains all required state to continue.
- No sensitive/irrelevant material included.

### Failure handling
- FM1 Poisoning risk → EVIDENCE_CHECK; include provenance and excerpts.
- FM6 Bloat → OFFLOAD_RAW then RESET_CHAT.

### Stop conditions
- No authoritative raw source exists for key claims → stop and request sources.

---

## PB3 — Summary Rebuild (Replace, Don’t Append)

### Preconditions
- Existing summary suspected of drift, bloat, or contamination.

### Inputs
- Authoritative raw sources (or offload pack)

### Procedure
1. Discard previous summary from working context.
2. Rebuild a fresh summary from raw sources only.
3. Mark assumptions explicitly (ideally none).
4. Replace the prior summary artefact (do not append).

### Outputs
- New summary artefact
- Delta note (what changed and why)

### Validation checks
- Every key statement maps to a source excerpt or artefact pointer.

### Failure handling
- If contradictions remain → FM3 Confusion → PIN_PREFIX / isolate authorities.
- If coherence cannot be restored → FM7 Collapse → RESET_CHAT.

---

## PB4 — Failure Triage and Recovery

### Preconditions
- Failure symptoms observed (by user or system).

### Inputs
- Symptom description
- Current outputs and sources (if any)

### Procedure
1. Identify dominant failure mode (FM1–FM7) using A2.
2. Apply first-line treatment.
3. Verify improvement.
4. Escalate to RESET_CHAT if unresolved.

### Outputs
- `active_failure_modes`
- `treatments_applied`
- `verification_checks`

### Validation checks
- The treatment chosen matches the failure mode.
- Verification indicates improvement (or explicit stop).

### Stop conditions
- Poisoning suspected without sources → stop; request sources/offload.

---

## PB5 — Agent Graph Design (Tool-Agnostic)

### Preconditions
- Need to build an agentic system with bounded context and reproducible behaviour.

### Inputs
- Objective
- Available tools and data sources
- Constraints (risk, auditability, performance)

### Procedure
1. Define explicit state schema.
2. Define selection-before-reading retrieval policy.
3. Separate read phase from write phase.
4. Implement evaluator/validator loop.
5. Implement offload-and-reset pathway.
6. Add telemetry: decisions + provenance.

### Outputs
- State schema
- Control flow description
- Validation checklist

### Validation checks
- System can recover from drift/bloat via offload/reset.
- Tools are narrow and auditable.
- Retrieval bounded by policy.

---

## Canonical references and relationships
- Relationship to UCM: Application
- Update rule: if A2 treatments or PCES offload rules change, revalidate PB2–PB4.
