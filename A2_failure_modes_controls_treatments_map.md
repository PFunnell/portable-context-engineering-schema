# A2 – Failure Modes → Controls → Treatments Map

## Purpose
This artefact provides operational triage: converting observed failure symptoms into concrete,
portable interventions.

It is the first stop when sessions degrade.

---

## Failure modes (canonical)

| ID | Failure mode | Summary |
|----|-------------|---------|
| FM1 | Poisoning | Incorrect or unverified information persists |
| FM2 | Distraction | Irrelevant context crowds out the task |
| FM3 | Confusion | Conflicting instructions or concepts |
| FM4 | Clash | Incompatible goals or authority sources |
| FM5 | Drift | Gradual deviation from original intent |
| FM6 | Bloat | Excessive accumulated summaries/state |
| FM7 | Collapse | Loss of coherence or task viability |

---

## Controls (strategy pillars)

- **Offload** – move material out of active context
- **Reduce** – narrow scope and objectives
- **Retrieve** – selectively reintroduce authoritative material
- **Isolate** – separate roles, phases, or concerns
- **Cache** – stabilise trusted artefacts and prefixes

---

## Treatment matrix

| Failure | Detection cues | Primary controls | Treatments (ordered) | Verification | Escalation |
|--------|----------------|------------------|----------------------|--------------|------------|
| FM1 | confident errors, contradictions | Retrieve, Cache | EVIDENCE_CHECK → OFFLOAD_RAW → REBUILD_SUMMARY | claims trace to sources | RESET_CHAT |
| FM2 | tangents, verbosity | Reduce, Isolate | REDUCE_SCOPE → ISOLATE_ROLES | output aligns to task | RESET_CHAT |
| FM3 | conflicting rules | Isolate, Cache | PIN_PREFIX → ISOLATE_ROLES | single authority applied | RESET_CHAT |
| FM4 | goal ambiguity | Reduce | REDUCE_SCOPE → CLARIFY_GOALS | goals explicit | STOP |
| FM5 | slow misalignment | Offload, Reduce | OFFLOAD_RAW → REBUILD_SUMMARY | summary matches intent | RESET_CHAT |
| FM6 | long summaries | Offload | OFFLOAD_RAW → REBUILD_SUMMARY | size reduced | RESET_CHAT |
| FM7 | incoherence | Offload, Reset | OFFLOAD_RAW → RESET_CHAT | clean restart | STOP |

---

## Treatment vocabulary (portable)

- OFFLOAD_RAW
- REBUILD_SUMMARY
- REDUCE_SCOPE
- RETRIEVE_MINIMAL
- ISOLATE_ROLES
- PIN_PREFIX
- RESET_CHAT
- EVIDENCE_CHECK

---

## Rapid triage procedure

1. Identify dominant failure mode.
2. Apply first-line control and treatment.
3. Verify improvement.
4. Escalate or reset if unresolved.

---

## Canonical references
- UCM: failure mode definitions
- PCES: strategy pillars and anti-patterns
