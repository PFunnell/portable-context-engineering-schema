# LangGraph Context Engineering Guide (Tightened)

revision_date: 2026-01-23
change: tightened for portability; removed domain-specific exemplars; enriched with routing/selection contract aligned to A0/A1/A2 and UCM.

## Purpose
Map the Context Engineering corpus (UCM + PCES + modules) into concrete LangGraph design choices:
- state design
- routing and selective retrieval
- control flow patterns
- failure handling and recovery loops
- packaging for auditability and reproducibility

This file is **framework-specific** (LangGraph), but **domain-agnostic**.

---

## Canonical anchors
- **Conceptual authority**: UCM (Unified Concept Model)
- **Behavioural discipline**: PCES (Portable Context Engineering Specification)
- **Runtime orchestration**: A0 Master Instruction Anchor
- **File discovery**: A1 Corpus Index and Retrieval Guide
- **Failure triage**: A2 Failure Modes → Controls → Treatments Map

---

## Design constraints (non-negotiable)
1. **Minimal retrieval by default**
   - Selection precedes reading.
   - Bound initial loads (e.g., ≤3 artefacts excluding A0/A1).
2. **One-writer rule**
   - Parallelise reading; serialise planning and writing.
3. **Explicit state**
   - Anything needed later must live in state (or offloaded artefacts), not “remembered”.
4. **Evidence over inference**
   - If a claim matters, bind it to an artefact segment or citation anchor in the state.

---

## Recommended state schema (portable baseline)
Use a state that separates *inputs*, *working state*, *artefacts*, and *diagnostics*.

```yaml
run:
  run_id: string
  run_date: string
  objective: string
  stop_conditions: [string]

request:
  user_prompt: string
  task_class: one_of[conceptual, engineering, failure_triage, orientation]
  constraints: [string]

retrieval:
  selected_file_ids: [string]        # from A1
  selection_rationale: [string]      # one line per file
  loaded_sources: [string]           # filenames/URIs actually loaded
  excerpts:                           # optional: bounded extracts
    - source: string
      locator: string
      text: string

working:
  plan: [string]
  decisions: [string]                # key choices and why
  assumptions: [string]              # explicitly labelled assumptions (ideally empty)
  open_questions: [string]

diagnostics:
  active_failure_modes: [string]      # FM ids from A2
  treatments_applied: [string]        # treatment vocabulary
  verification_checks: [string]

outputs:
  deliverables:
    - name: string
      type: one_of[md, yaml, json, other]
      summary: string
      path: string
```

Notes:
- Keep `excerpts` bounded; prefer artefact offload for large material.
- Treat `decisions` as audit log.
- Treat `diagnostics` as first-class: it prevents silent drift.

---

## Graph topology (recommended)
A minimal, robust topology that aligns with A0/A1/A2:

1. **classify_request**
2. **select_resources**
3. **load_resources**
4. **synthesise_plan**
5. **execute**
6. **validate**
7. **deliver**
8. **triage_and_recover** (conditional)

### Node responsibilities

#### 1) classify_request
- Input: `request.user_prompt`
- Output:
  - `request.task_class`
  - `request.constraints`
  - `run.stop_conditions`

Hard rule: never load corpus files here beyond A0/A1 (and optionally PCES if used as prefix).

#### 2) select_resources
- Input: `request.task_class`, A1 index
- Output:
  - `retrieval.selected_file_ids`
  - `retrieval.selection_rationale`

Selection contract:
- Select the smallest viable set.
- Start with ≤3 files (excluding A0/A1).
- If more are needed, add one at a time with explicit justification.

#### 3) load_resources
- Input: `retrieval.selected_file_ids`
- Output:
  - `retrieval.loaded_sources`
  - optional bounded `retrieval.excerpts`

Avoid “dumping” whole documents into state unless the doc is short.
Prefer excerpting by locator or offloading full documents to artefacts with stable paths.

#### 4) synthesise_plan
- Input: loaded excerpts / summaries
- Output:
  - `working.plan`
  - `working.open_questions`

Rule: separate plan from execution; do not write deliverables here.

#### 5) execute
- Input: `working.plan`
- Output: draft deliverables in `outputs.deliverables` (as paths), plus `working.decisions`

#### 6) validate
- Input: deliverables + sources
- Output:
  - `diagnostics.verification_checks`
  - `diagnostics.active_failure_modes` (if detected)
  - pass/fail signal

Validation checks (examples):
- Deliverable references only selected sources.
- Key claims map to excerpts or artefacts.
- No category confusion (principles/pillars/patterns).

#### 7) deliver
- Output final artefacts (e.g., zip).
- Include any rehydration prompt if this run created an offload pack.

#### 8) triage_and_recover (conditional)
Triggered if validation fails or failure symptoms detected.

- Apply A2 mapping:
  - classify failure mode
  - apply treatment (OFFLOAD_RAW / REBUILD_SUMMARY / RESET_CHAT etc.)
- Loop back to:
  - select_resources (if retrieval issue)
  - synthesise_plan (if drift/confusion)
  - deliver (if reset required)

---

## Failure handling: concrete LangGraph patterns

### Pattern: Evaluation loop (guarded)
- `execute -> validate -> (triage_and_recover | deliver)`
Use when:
- outputs must be consistent and reproducible
Avoid when:
- task is trivial (overhead dominates)

### Pattern: Offload-and-reset
- `execute(offload) -> deliver(rehydration prompt) -> stop`
Use when:
- bloat/collapse risk rises
- input corpus size is large
- multi-step work requires stable state across sessions

### Pattern: Split read vs write
- `load_resources` may run in parallel.
- `synthesise_plan` and `execute` are single-thread “writer” nodes.

---

## Tooling interfaces (MCP / tools)
Prefer tool contracts that are:
- narrow
- typed
- stable
- auditable

For any tool call, capture in state:
- tool name + version
- inputs
- outputs (or pointer to stored output)
- any failures / retries

---

## Minimal router logic (pseudo)
```text
if task_class == failure_triage:
    select [A2, PCES] + minimal supporting module
elif task_class == conceptual:
    select [UCM] + (optional: FUNDAMENTALS)
elif task_class == engineering:
    select [LANGGRAPH_GUIDE] + 1–2 modules (WORKFLOWS, TOOLING, RETRIEVAL_MEMORY)
elif task_class == orientation:
    select [OVERVIEW] + (optional: UCM)
```
Note: the router itself MUST reference A1 entries, not hard-coded filenames.

---

## Canonical references and relationships
- **Relationship to UCM**: Mapping (framework-specific)
- **Update rule**: if UCM changes conceptual boundaries, update this mapping and re-run validation checks.
