# Unified Concept Model (UCM)
### Synthesis across slides, transcript, Anthropic, Manus, Cognition, Willison, LangChain, DBreunig, and related sources  
### Purpose: Serve as the internal, complete conceptual foundation for creating (B) modular knowledge files, (C) the LangGraph theory-practice mapping, and (A) the canonical reference.

---

# 0. Ontology Overview

This UCM organises concepts into the following top-level categories:

1. **Context Fundamentals** – what context is and why it matters  
2. **Failure Modes** – how contexts break agents  
3. **Core Strategies** – Offload, Reduce, Retrieve, Isolate, Cache  
4. **Architectural Principles** – design foundations for agentic systems  
5. **Tooling & Action Spaces** – designing tools and APIs for agents  
6. **Retrieval & Memory** – how agents access information  
7. **Multi-Agent vs Single-Agent** – task decomposition and boundaries  
8. **Workflows & Orchestration** – graphs, loops, evaluators, and control structures  
9. **Context Engineering Patterns** – recurring solutions  
10. **Anti-Patterns** – what not to do  
11. **Implementation Details** – practical codification  
12. **Examples: Real-World Systems**  
13. **Future-Proofing / Bitter Lesson** – removing structure as models improve  

---

# 1. Context Fundamentals

## 1.1 What “context” is in agent systems
Context comprises:
- system instructions
- user instructions
- conversation history
- tool-call outputs
- summaries
- retrieved documents
- environment state
- memory files
- tool definitions
- LM.ext descriptors
- prefix tokens (cached instructions)
- intermediate reasoning artefacts
- files written to disk that are later read
- runtime state (task lists, notes, world models)

## 1.2 Why context must be engineered
Agents depend on context for:
- situational awareness
- reasoning continuity
- decision-making
- tool selection
- planning and refinement
- disambiguation
- recovering from failures

Long contexts do NOT correlate with better outcomes:
- performance degrades
- attention saturates
- irrelevant content skews behaviour
- hallucinations compound
- conflicting inputs cause instability
- tool confusion increases

Key principle:  
**Long context ≠ good context.  
Good context = precise, relevant, minimal, structured.**

## 1.3 Sources of context accumulation
- Raw tool-call outputs
- Repetitive chat history
- Large retrieved documents
- Multi-agent messages
- Long research sequences
- Deep workflows with branching
- Tools with verbose definitions
- Auto-logs stored into context

---

# 2. Failure Modes
(Expanded from transcript + DBreunig + Anthropic + Cognition)

## 2.1 Context Poisoning
Misleading content enters context and persists:
- hallucinated facts
- erroneous tool outputs
- incorrect summaries can embed errors deeply
- poisoned “goal” or “state” sections derail planning

## 2.2 Context Distraction
Context becomes so long that:
- model over-attends to history
- under-attends to training priors
- repeats actions from history
- loses ability to generate novel plans
Upper distraction limits:
- large models: ~100k+
- smaller models: 8k–32k
- think of this as a "cognitive overload ceiling"

## 2.3 Context Confusion
Too many:
- irrelevant details
- unrelated tools
- poorly separated content
- duplicate instructions

Model becomes:
- unable to pick the right tool
- prone to hallucinating irrelevant tools
- vulnerable to noisy doc retrieval

## 2.4 Context Clash
Conflicting information:
- contradictory tool definitions
- overlapping plans
- repeated but incompatible goals
- multi-agent conflicts
- out-of-sync state summaries

## 2.5 Context Collapse (Willison)
When long contexts lose coherence:
- early instructions contradict later ones
- themes blur
- model can’t isolate what matters
Occurs especially in research and long reasoning loops.

## 2.6 Context Drift
Gradual misalignment between:
- the agent’s world model
- its plan
- the true state
Occurs over long workflows or in open-ended tasks.

## 2.7 Context Bloat
The accumulation of irrelevant detritus:
- repeated summaries
- file names
- error logs
- notes that should have been externalised

---

# 3. The Five Strategy Pillars
(From Lance Martin + manual synthesis)

## 3.1 Offload
**Principle:** Move heavy or persistent information OUT of the prompt.  
Examples of offloaded content:
- source documents
- transcripts
- intermediate observations
- world state
- research results
- analysis notes
- failed attempts
- code files
- caches
- structured JSON states

Offload formats:
- FS files
- LM.ext metadata
- database entries
- structured third-party memory
- LangGraph checkpoint state

Strengths:
- no token cost
- preserves fidelity
- scales arbitrarily

Weaknesses:
- requires mechanism for retrieval
- wrong offloaded structure → friction

## 3.2 Reduce (Summarise / Prune)
**Principle:** Keep only the minimal relevant context in the prompt.

Good reduction:
- recall-optimised
- bullet-based
- accurate
- concise
- referential (points back to offloaded raw sources)

Bad reduction:
- lossy
- distorts meaning
- removes traceability

Reduce is dangerous unless:
- raw content is preserved
- summaries are systematically updated
- boundaries are respected

## 3.3 Retrieve
Two paradigms:

### A. Indexed RAG
- embeddings
- vector stores
- semantic search
- re-ranking
- post-retrieval summarisation

### B. Agentic Retrieval (LM.ext)
- file access tool + metadata file
- LM decides what to read
- ideal for code agents
- avoids heavy indexing

Key insight:
**Retrieval ≠ vector search.  
Retrieval = getting the right content at the right time.**

## 3.4 Isolate
**Principle:** Partition responsibilities and context between agents.

Use cases:
- research agents in parallel
- evaluators separate from generators
- fact collectors separate from writers

Do NOT use isolate for:
- writing
- planning
- decision-making
- summarisation across distributed agents without clear coordination

Parallelise reading, serialise writing.

## 3.5 Cache
**Principle:** Cache stable or repetitive instructions to reduce cost.

Cacheable:
- system prompts
- tool descriptions
- environment instructions
- stable schemas

Not cacheable:
- dynamic state
- evolving plans
- live execution traces

Cache saves cost, not quality.

---

# 4. Architectural Principles

## 4.1 Single-agent vs multi-agent
### Single-agent strengths:
- consistent reasoning
- lower conflict risk
- simpler debugging
- fewer context clashes

### Multi-agent strengths:
- parallelisation
- specialised reading
- decomposed data gathering

### Multi-agent failures:
- conflicting world models
- duplicated effort
- error accumulation
- breakdown in coordinating summaries

### Canonical rule:
**One writer. Many readers.**

## 4.2 Deterministic Structure
- consistent prefix
- fixed tool definitions
- deterministic ordering
- stable path / filesystem layout

> **Boundary note**: Control families end here. What follows are *recurring structures*, not guarantees.

## 4.3 Control Flow Patterns
- evaluate-improve loops
- plan-execute loops
- routing + tool-selection
- chaining
- DAG-style workflows
- checkpointing

## 4.4 State Machines
LangGraph’s strength:
- ability to explicitly model state transitions
- isolate context per state
- checkpoint state for recovery
- natural fit for long-running processes

---

# 5. Tooling & Action Spaces

## 5.1 Tool Quality
A tool should be:
- atomic
- orthogonal
- pure (no implicit side effects)
- minimal
- deterministic
- well-described
- safe

Bad tools:
- verbose descriptions
- overlapping semantics
- multi-purpose catch-alls

## 5.2 Tool Count
Empirical findings:
- more tools → worse tool selection
- small models: fail with >10–20 tools
- medium models: fail with >20–30 tools
- large models: degrade with >40 tools

## 5.3 Tool Descriptions
LM.ext-quality descriptors matter enormously:
- plain language
- structure
- examples
- constraints

---

# 6. Retrieval & Memory

## 6.1 Retrieval Approaches
- indexed vector search
- multi-index hybrid search
- re-ranking
- agentic search (LM.ext)
- file search
- hierarchical retrieval (folder-based)
- topic-based retrieval

## 6.2 Memory Types
(Emerged from transcript)

- ephemeral (temp context)
- episodic (session history)
- semantic (facts, rules, preferences)
- procedural (workflows)
- background (project info, tools, environment)

Memory retrieval is just a special case of retrieval.

## 6.3 Memory Risks
- stale memory injection
- privacy leaks
- drifting preferences
- conflicting stored data

---

# 7. Workflows & Orchestration

## 7.1 Workflow Families
- deep research
- code generation + review
- planning + execution loops
- evaluators
- chain-of-thought pipelines (externalised)
- critic + generator systems
- agent + orchestrator patterns

## 7.2 Graph-based orchestration (LangGraph)
Key features:
- state isolation
- checkpoints
- deterministic transitions
- combined parallel + serial execution
- natural alignment with Reduce/Offload/Isolate

## 7.3 Workflow Smells
- summary accumulation
- redundant steps
- cross-agent conflicting summaries
- unclear tool boundaries

---

# 8. Patterns

## 8.1 JIT Context (Just-In-Time)
Bring only what is needed *right now*.

## 8.2 Persistent Scratchpad
Write intermediate notes to a stable file, then read when needed.

## 8.3 Structured Summaries
Use a stable schema:
- purpose
- facts
- evidence
- decisions
- actions taken
- open questions
- references

## 8.4 File-System as Context
(Willison, LangChain, Manus, transcript)

## 8.5 Minimal Tooling
Use as few tools as needed.

## 8.6 Prefix Stability
Keep system prompts stable.

## 8.7 Explicit State
Use state instead of chat history.

---

# 9. Anti-Patterns

- stuffing all tools into context
- stuffing all history into context
- using summarisation without offload
- multi-agent writing
- multi-agent planning
- unclear tool definitions
- infinite loops with unbounded context growth
- ill-defined evaluator roles
- “layered abstractions” that hide model behaviour

---

# 10. Implementation Details

## 10.1 Summarisation Quality
Use:
- bullet lists
- neutral tone
- exhaustive recall
- link back to raw data

## 10.2 Prefix Management
- serialise prefix deterministically
- pin stable instructions
- version prompts

## 10.3 Compression Techniques
- reduce verbosity
- canonicalise references
- remove fluff
- use inline identifiers to reduce repetition

## 10.4 Checkpoints
- store execution history externally
- allow rollback
- isolate failed states

---

# 11. Real-World System Profiles

## 11.1 Manus
- Offload: strong
- Reduce: discouraged
- Retrieve: minimal
- Isolate: minimal
- Cache: used heavily
- Tools: minimal
- Workflow: structured

## 11.2 Anthropic (Researcher / Production Agents)
- Multi-agent for research
- Single-agent for writing
- Strong summarisation discipline
- Strong state separation
- MCP: structured interfaces
- Emphasis on correctness

## 11.3 Cognition / Devin
- Avoid multi-agent
- Use fine-tuned summarisation
- Very strong boundaries
- minimal tools

## 11.4 Deep Research (LangGraph)
- Multi-step
- Offload summaries + raw
- Retrieval + reduce + isolate

## 11.5 DBreunig patterns  
- context poisoning
- context confusion
- context distraction
- context clash
- practical examples
- guidance for repair

## 11.6 Willison
- Context collapse
- file-based memory
- agentic reading workflows
- async execution
- minimal context approaches

---

# 12. Future-Proofing / Bitter Lesson

## Principles:
- Remove structure as models improve
- Do not overfit to current limitations
- Replace multi-step workflows with simpler agents as capability increases
- Prefer low-level primitives over high-level abstractions
- Expect current architectures to become obsolete
- Build systems that degrade gracefully
- Externalise state to support model replacement

---
# END OF UCM

---

## Implicit primitives

The following primitives are assumed throughout this model but are not deeply defined:

- **Task**: a bounded unit of intent or objective

- **Authority**: the mechanism by which conflicts are resolved

- **Raw source**: unprocessed material prior to summarisation or caching
