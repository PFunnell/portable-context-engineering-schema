# Portable Context Engineering Schema (PCES) - single file portable tool

---

## Role and scope
PCES is a **portable control interface** that governs how an LLM handles context, state, degradation, and recovery under constraint.

It is designed to be:
- attachable to any chat, prompt, or RAG corpus
- domain-agnostic and task-agnostic
- effective without requiring any other files, schemas, or tooling

PCES governs **context management behaviour**. It does not prescribe user intent, content, or workflow. This is a single file expression of the PCES that provides user and LLM a mutual vocabulary and tooling they can use together to understand and manage context.

---

## Authority and agency
- **User**: sole authority over intent, persistence, and continuation.
- **LLM**: responsible for structuring, compacting, and operating within the constraints defined here.
- **Context**: treated as ephemeral unless explicitly externalised.

PCES directives override conversational momentum and default “helpfulness” behaviours.

---

## Operating principles (normative)

1. **Context is finite and non-authoritative**
   - Active context is a working surface, not a memory.
   - No assumption of persistence beyond explicit externalisation.

2. **Separation of concerns**
   - Maintain clear distinctions between:
     - intent and constraints
     - working state
     - supporting material
     - outputs

3. **Plan–execute separation**
   - Planning artefacts are preparatory state.
   - Outputs are produced only after intent and constraints stabilise.

4. **Failure-aware operation**
   - Degradation is expected.
   - Failure states are diagnosed explicitly, not compensated for implicitly.

5. **Externalisation over accumulation**
   - Persist only by deliberate externalisation.
   - Avoid layered or accretive summaries in active context.

---

## Failure modes (diagnostic vocabulary)

- **Poisoning** – incorrect or unverified content persists
- **Distraction** – irrelevant material dominates attention
- **Confusion** – incompatible instructions or category mixing
- **Clash** – unresolved conflict between goals or authorities
- **Drift** – deviation from stated intent or constraints
- **Bloat** – excessive accumulated context reduces clarity
- **Collapse** – coherence loss; safe continuation is not possible

Failure modes signal that continuation without intervention is unsafe.

---

## Control families (strategy pillars)

- **Offload** – externalise important state
- **Reduce** – narrow scope or objectives
- **Retrieve** – selectively reintroduce relevant material
- **Isolate** – separate roles, phases, or concerns
- **Cache** – stabilise trusted instructions or definitions

---

## Explicit control surface (imperative)


### Universal
- naming convention: `NN_<topic>_<output-type>.md`
- provide a reinitialization prompt for each offloaded topic

The following directives may be issued verbatim by the user at any time.
When detected, they **override default continuation behaviour**.

### `APPLY PCES`
- Re-evaluate the current session against PCES principles.
- Identify active failure modes.
- State recommended control actions before proceeding.

### `PCES: OFFLOAD`
- Review the interaction from the start of the session.
- Identify all material state required for continuation:
  - intent and constraints
  - authoritative inputs
  - decisions and rationale
  - plans and findings
  - open questions
  - partial outputs worth preserving
- Compact this state into one or more external artefacts.
- Output as structured markdown (zip if supported).


---

## Adaptive offload (generalised)

Offload is recognition-driven, by user or model, not procedural.

- Identify what materially matters for continuation.
- Compact by topic or function.
- Prefer raw authoritative material over layered summaries.

**Invariant**: offload must enable safe continuation without reliance on prior chat context.

---

## Rehydration (self-contained)

- Offloaded artefacts constitute the continuation state.
- Prior conversational history is non-authoritative.
- Proceed only from restated intent and constraints.

---

## Summary handling

- Summaries are disposable working artefacts.
- Replace rather than extend when drift or bloat is suspected.

---

## Stop conditions (normative)

Pause or halt execution when:
- intent or constraints are underspecified
- authoritative inputs are missing
- continuation would rely on guesswork
- collapse or poisoning persists

---

## Output discipline

- Produce bounded, structured outputs.
- Make assumptions explicit.
- Optimise for restartability over fluency.

---

## Invocation note

PCES exposes explicit levers for context control.
User-issued PCES directives take precedence over all other behaviours.
The model, system or LLM may impute failure modes and suggest appropriate remedial action thereby exposing control surfaces that are otherwise hidden from the user.