# A1 – Corpus Index and Retrieval Guide (Expanded)

revision_date: 2026-01-22
change: Expanded index entries for full corpus; selection rules unchanged.

## Purpose
Provide a deterministic, minimal mechanism for discovering and selecting corpus files without loading the full corpus into context.

Designed for:
- LLM chat sessions (manual selection)
- Agentic routing and retrieval (e.g., LangGraph selectors)

This index is intended to be used with:
- **A0 – Master Instruction Anchor** (runtime rules and selection algorithm)
- **A2 – Failure Modes → Controls → Treatments Map** (triage entrypoint)
- **UCM – Unified Concept Model** (conceptual authority)
- **PCES – Portable Context Engineering Schema** (portable behavioural prefix)

---

## Global selection rules (normative)
1. Read **A0** and **A1** only.
2. Classify the request (conceptual / engineering / failure triage / orientation).
3. Select the minimum viable set of files.
4. Initial selection SHOULD NOT exceed **three** files (excluding A0/A1).
5. Load selected files and proceed.
6. If no suitable entry exists: flag a **corpus gap** and stop.

---

## Entry schema (normative)
Each entry includes:

- **id**: stable short identifier
- **file**: filename in corpus
- **title**
- **role_type**: overview | concept_anchor | portable_prefix | module | mapping | playbook | meta
- **relationship_to_ucm**: extract | derivation | application | mapping | n/a
- **when_to_use**: 1–3 bullets
- **keywords**: selection cues (5–15)
- **failure_modes_supported**: list of FM IDs (optional)
- **depends_on**: prerequisite anchors
- **canonical_refs**: pointers to authoritative anchors/sections
- **max_retrieval_size**: small | medium (guidance only)

---

## Core runtime and authority artefacts

### A0
```yaml
id: A0
file: A0_master_instruction_anchor.md
title: Master Instruction Anchor
role_type: meta
relationship_to_ucm: application
when_to_use:
  - Always at runtime; load first.
  - Enforce minimal retrieval and deterministic selection.
keywords: [anchor, orchestration, selection, minimal-context, runtime-rules]
failure_modes_supported: [FM1, FM2, FM3, FM4, FM5, FM6, FM7]
depends_on: [UCM, PCES, A1, A2]
canonical_refs: [UCM, PCES, A2]
max_retrieval_size: small
```

### A1
```yaml
id: A1
file: A1_corpus_index_and_retrieval_guide.md
title: Corpus Index and Retrieval Guide
role_type: meta
relationship_to_ucm: application
when_to_use:
  - Always with A0; used for file selection.
keywords: [index, routing, retrieval, selector]
depends_on: [A0]
canonical_refs: [A0]
max_retrieval_size: medium
```

### A2
```yaml
id: A2
file: A2_failure_modes_controls_treatments_map.md
title: Failure Modes → Controls → Treatments Map
role_type: playbook
relationship_to_ucm: application
when_to_use:
  - Session degraded: drift, bloat, confusion, poisoning, clash, collapse.
  - Need next-step treatment patterns and reset conditions.
keywords: [triage, drift, bloat, poisoning, reset, treatments]
failure_modes_supported: [FM1, FM2, FM3, FM4, FM5, FM6, FM7]
depends_on: [UCM, PCES]
canonical_refs: [UCM:#2, UCM:#3, PCES]
max_retrieval_size: small
```

### UCM
```yaml
id: UCM
file: context_engineering_unified_concept_model.md
title: Unified Concept Model
role_type: concept_anchor
relationship_to_ucm: n/a
when_to_use:
  - Resolve definitions, invariants, conceptual disputes.
  - Validate coherence of the framework.
keywords: [context, state, memory, failure-modes, pillars, principles]
failure_modes_supported: [FM1, FM2, FM3, FM4, FM5, FM6, FM7]
depends_on: []
canonical_refs: []
max_retrieval_size: medium
```

### PCES
```yaml
id: PCES
file: 00_all-projects_portable-context-engineering-schema.md
title: Portable Context Engineering Schema (PCES)
role_type: portable_prefix
relationship_to_ucm: derivation
when_to_use:
  - Need structured offload, rehydration, and disciplined control of drift/bloat.
  - Need stable behavioural prefix for cross-chat continuity.
keywords: [offload, rehydrate, drift, bloat, isolate, cache, contracts]
failure_modes_supported: [FM1, FM2, FM3, FM4, FM5, FM6, FM7]
depends_on: [UCM]
canonical_refs: [UCM:#2, UCM:#3, UCM:#7–#10]
max_retrieval_size: medium
```

---

## Human orientation

### HANDBOOK
```yaml
id: HANDBOOK
file: context_engineering_handbook.md
title: Context Engineering Handbook
role_type: overview
relationship_to_ucm: derivation
when_to_use:
  - Reading the full discipline start-to-finish.
  - Onboarding new practitioners.
  - Sharing with colleagues or stakeholders.
  - Teaching and training contexts.
keywords: [handbook, guide, narrative, overview, onboarding, teaching]
depends_on: [UCM]
canonical_refs: [UCM, PCES]
max_retrieval_size: large
notes: Derived document; UCM is authoritative for conceptual disputes.
```

---

## Modular concept and practice files (retrieval-friendly)

### FUNDAMENTALS
```yaml
id: FUNDAMENTALS
file: 01_context_fundamentals.md
title: Context Fundamentals
role_type: module
relationship_to_ucm: derivation
when_to_use:
  - Need a compact explanation of context sources and why engineering is required.
keywords: [context, accumulation, sources, attention-window, engineering]
depends_on: [UCM]
canonical_refs: [UCM:#1, UCM:#0]
max_retrieval_size: small
```

### FAILURE_MODES
```yaml
id: FAILURE_MODES
file: 02_failure_modes_in_context_engineering.md
title: Failure Modes in Context Engineering
role_type: module
relationship_to_ucm: derivation
when_to_use:
  - Need descriptions of failure modes (without immediate treatments).
  - Preparing or reviewing diagnostics language.
keywords: [poisoning, distraction, confusion, clash, drift, bloat, collapse]
failure_modes_supported: [FM1, FM2, FM3, FM4, FM5, FM6, FM7]
depends_on: [UCM]
canonical_refs: [UCM:#2, A2]
max_retrieval_size: small
```

### PILLARS
```yaml
id: PILLARS
file: 03_strategy_pillars.md
title: The Five Strategy Pillars
role_type: module
relationship_to_ucm: extract
when_to_use:
  - Need intervention taxonomy (Offload/Reduce/Retrieve/Isolate/Cache).
keywords: [offload, reduce, retrieve, isolate, cache]
depends_on: [UCM]
canonical_refs: [UCM:#3, PCES]
max_retrieval_size: small
```

### TOOLING
```yaml
id: TOOLING
file: 04_tooling_and_action_spaces.md
title: Tooling and Action Spaces
role_type: module
relationship_to_ucm: derivation
when_to_use:
  - Designing tool contracts and action spaces for agents.
  - Reviewing tool count/description risks and mitigations.
keywords: [tools, action-space, contracts, tool-quality, tool-count]
depends_on: [UCM]
canonical_refs: [UCM:#5]
max_retrieval_size: small
```

### RETRIEVAL_MEMORY
```yaml
id: RETRIEVAL_MEMORY
file: 05_retrieval_and_memory.md
title: Retrieval and Memory
role_type: module
relationship_to_ucm: derivation
when_to_use:
  - Designing retrieval strategies and memory boundaries.
  - Distinguishing RAG vs agentic retrieval vs memory types.
keywords: [retrieval, RAG, memory, LM.ext, indexing, salience]
depends_on: [UCM]
canonical_refs: [UCM:#6, UCM:#3.3]
max_retrieval_size: small
```

### ARCH_PRINCIPLES
```yaml
id: ARCH_PRINCIPLES
file: 06_architectural_principles.md
title: Architectural Principles
role_type: module
relationship_to_ucm: derivation
when_to_use:
  - Establishing design principles for reliable agent systems.
keywords: [principles, determinism, structure, state-machines, control-flow]
depends_on: [UCM]
canonical_refs: [UCM:#4]
max_retrieval_size: small
```

### WORKFLOWS
```yaml
id: WORKFLOWS
file: 07_workflows_and_control_patterns.md
title: Workflows and Control Patterns
role_type: module
relationship_to_ucm: derivation
when_to_use:
  - Selecting orchestration patterns (plan/act/reflect, gather/write separation).
keywords: [workflow, orchestration, control-patterns, evaluator, checkpoints]
depends_on: [UCM]
canonical_refs: [UCM:#7]
max_retrieval_size: small
```

### SINGLE_MULTI
```yaml
id: SINGLE_MULTI
file: 08_single_vs_multi_agent.md
title: Single-Agent vs Multi-Agent
role_type: module
relationship_to_ucm: extract
when_to_use:
  - Choosing single vs multi-agent topology; enforcing one-writer rule.
keywords: [single-agent, multi-agent, coordination, one-writer, parallel-read]
depends_on: [UCM]
canonical_refs: [UCM:#4.1]
max_retrieval_size: small
```

### PATTERNS_ANTI
```yaml
id: PATTERNS_ANTI
file: 09_patterns_and_anti_patterns.md
title: Patterns and Anti-Patterns
role_type: module
relationship_to_ucm: derivation
when_to_use:
  - Selecting known-good patterns; avoiding recurring failure attractors.
keywords: [patterns, anti-patterns, JIT-context, prefix-stability, scratchpad]
depends_on: [UCM]
canonical_refs: [UCM:#8, UCM:#9]
max_retrieval_size: small
```

### PLAYBOOKS
```yaml
id: PLAYBOOKS
file: 10_implementation_playbooks.md
title: Implementation Playbooks
role_type: playbook
relationship_to_ucm: application
when_to_use:
  - Need concrete procedures for implementing controls and workflows.
keywords: [playbook, procedures, validation, checkpoints, recovery]
depends_on: [UCM, PCES, A2]
canonical_refs: [UCM:#10, PCES, A2]
max_retrieval_size: small
```

### REAL_WORLD
```yaml
id: REAL_WORLD
file: 11_real_world_systems.md
title: Real-World System Profiles
role_type: module
relationship_to_ucm: application
when_to_use:
  - Benchmarking design patterns against known systems.
  - Stress-testing conceptual model against practice.
keywords: [systems, manus, anthropic, devin, willison, profiles]
depends_on: [UCM]
canonical_refs: [UCM:#11]
max_retrieval_size: small
```

### EXAMPLE_PROMPTS
```yaml
id: EXAMPLE_PROMPTS
file: 12_example_prompts.md
title: Example Prompts for Context Engineering
role_type: module
relationship_to_ucm: application
when_to_use:
  - Need concrete, tested prompt templates for summarisation, retrieval, tool use.
  - Implementing planner-executor or evaluator-optimizer loops.
  - Converting transcripts or compressing logs safely.
keywords: [prompts, templates, summarisation, planner, executor, evaluator, tool-use]
depends_on: [UCM, PCES]
canonical_refs: [UCM:#8, PCES, PLAYBOOKS]
max_retrieval_size: small
```

---

## Implementation mapping

### LANGGRAPH_GUIDE
```yaml
id: LANGGRAPH_GUIDE
file: langgraph_context_engineering_guide.md
title: LangGraph Context Engineering Guide
role_type: mapping
relationship_to_ucm: mapping
when_to_use:
  - Translating conceptual controls into LangGraph nodes, state, and control flow.
  - Designing routers/selectors and guardrails in graphs.
keywords: [langgraph, nodes, state, routing, selectors, checkpointers]
depends_on: [UCM, PCES, A0, A1, A2]
canonical_refs: [UCM:#7.2, UCM:#4, UCM:#10]
max_retrieval_size: medium
```

### ALT_FRAMEWORKS
```yaml
id: ALT_FRAMEWORKS
file: alternative_frameworks_guide.md
title: Alternative Frameworks Guide
role_type: mapping
relationship_to_ucm: mapping
when_to_use:
  - Implementing context engineering in Autogen, CrewAI, Bedrock, Haystack, or HuggingFace.
  - Comparing framework capabilities and tradeoffs.
  - Choosing a framework for a new project.
keywords: [autogen, crewai, bedrock, haystack, huggingface, frameworks, comparison]
depends_on: [UCM, PCES, LANGGRAPH_GUIDE]
canonical_refs: [UCM:#4, UCM:#7]
max_retrieval_size: medium
```

---

## Failure mode IDs (for reference)
- FM1 Poisoning
- FM2 Distraction
- FM3 Confusion
- FM4 Clash
- FM5 Drift
- FM6 Bloat
- FM7 Collapse

---

## Notes on precision and drift control (non-normative)
- `relationship_to_ucm` is intended to make duplication safe by declaring intent:
  - **extract**: close paraphrase or condensed restatement of UCM concepts
  - **derivation**: operational implications from UCM concepts
  - **application**: context-specific procedures, checklists, or examples
  - **mapping**: framework-level mapping (e.g., to LangGraph)
- If an entry is marked `extract`, ensure it is revalidated after any UCM change to the referenced sections.
