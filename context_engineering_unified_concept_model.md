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
- system instructions    _(Observation)_
- user instructions    _(Observation)_
- conversation history    _(Observation)_
- tool-call outputs    _(Observation)_
- summaries    _(Observation)_
- retrieved documents    _(Observation)_
- environment state    _(Observation)_
- memory files    _(Observation)_
- tool definitions    _(Observation)_
- LM.ext descriptors    _(Observation)_
- prefix tokens (cached instructions)    _(Observation)_
- intermediate reasoning artefacts    _(Observation)_
- files written to disk that are later read    _(Observation)_
- runtime state (task lists, notes, world models)  _(Observation)_

## 1.2 Why context must be engineered
Agents depend on context for:
- situational awareness    _(Observation)_
- reasoning continuity    _(Observation)_
- decision-making    _(Observation)_
- tool selection    _(Observation)_
- planning and refinement    _(Observation)_
- disambiguation    _(Observation)_
- recovering from failures    _(Observation)_

Long contexts do NOT correlate with better outcomes:
- performance degrades    _(Observation)_
- attention saturates    _(Observation)_
- irrelevant content skews behaviour    _(Observation)_
- hallucinations compound    _(Observation)_
- conflicting inputs cause instability    _(Observation)_
- tool confusion increases    _(Observation)_

Key principle:  
**Long context ≠ good context.  
Good context = precise, relevant, minimal, structured.**

## 1.3 Sources of context accumulation
- Raw tool-call outputs    _(Observation)_
- Repetitive chat history    _(Observation)_
- Large retrieved documents    _(Observation)_
- Multi-agent messages    _(Observation)_
- Long research sequences    _(Observation)_
- Deep workflows with branching    _(Observation)_
- Tools with verbose definitions    _(Observation)_
- Auto-logs stored into context    _(Observation)_

---

# 2. Failure Modes
(Expanded from transcript + DBreunig + Anthropic + Cognition)

## 2.1 Context Poisoning
Misleading content enters context and persists:
- hallucinated facts    _(Observation)_
- erroneous tool outputs    _(Observation)_
- incorrect summaries can embed errors deeply    _(Observation)_
- poisoned “goal” or “state” sections derail planning    _(Observation)_

## 2.2 Context Distraction
Context becomes so long that:
- model over-attends to history    _(Observation)_
- under-attends to training priors    _(Observation)_
- repeats actions from history    _(Observation)_
- loses ability to generate novel plans    _(Observation)_
Upper distraction limits:
- large models: ~100k+    _(Observation)_
- smaller models: 8k–32k    _(Observation)_
- think of this as a “cognitive overload ceiling”  _(Observation)_

## 2.3 Context Confusion
Too many:
- irrelevant details    _(Observation)_
- unrelated tools    _(Observation)_
- poorly separated content    _(Observation)_
- duplicate instructions    _(Observation)_

Model becomes:
- unable to pick the right tool    _(Observation)_
- prone to hallucinating irrelevant tools    _(Observation)_
- vulnerable to noisy doc retrieval    _(Observation)_

## 2.4 Context Clash
Conflicting information:
- contradictory tool definitions    _(Observation)_
- overlapping plans    _(Observation)_
- repeated but incompatible goals    _(Observation)_
- multi-agent conflicts    _(Observation)_
- out-of-sync state summaries    _(Observation)_

## 2.5 Context Collapse (Willison)
When long contexts lose coherence:
- early instructions contradict later ones    _(Observation)_
- themes blur    _(Observation)_
- model can’t isolate what matters    _(Observation)_
Occurs especially in research and long reasoning loops.

## 2.6 Context Drift
Gradual misalignment between:
- the agent’s world model    _(Observation)_
- its plan    _(Observation)_
- the true state    _(Observation)_
Occurs over long workflows or in open-ended tasks.

## 2.7 Context Bloat
The accumulation of irrelevant detritus:
- repeated summaries    _(Observation)_
- file names    _(Observation)_
- error logs    _(Observation)_
- notes that should have been externalised    _(Observation)_

---

# 3. The Five Strategy Pillars
(From Lance Martin + manual synthesis)

## 3.1 Offload
**Principle:** Move heavy or persistent information OUT of the prompt.  
Examples of offloaded content:
- source documents    _(Observation)_
- transcripts    _(Observation)_
- intermediate observations    _(Observation)_
- world state    _(Observation)_
- research results    _(Observation)_
- analysis notes    _(Observation)_
- failed attempts    _(Observation)_
- code files    _(Observation)_
- caches    _(Observation)_
- structured JSON states    _(Observation)_

Offload formats:
- FS files    _(Observation)_
- LM.ext metadata    _(Observation)_
- database entries    _(Observation)_
- structured third-party memory    _(Observation)_
- LangGraph checkpoint state    _(Observation)_

Strengths:
- no token cost    _(Observation)_
- preserves fidelity    _(Observation)_
- scales arbitrarily    _(Observation)_

Weaknesses:
- requires mechanism for retrieval    _(Observation)_
- wrong offloaded structure → friction    _(Observation)_

## 3.2 Reduce (Summarise / Prune)
**Principle:** Keep only the minimal relevant context in the prompt.

Good reduction:
- recall-optimised    _(Observation)_
- bullet-based    _(Observation)_
- accurate    _(Observation)_
- concise    _(Observation)_
- referential (points back to offloaded raw sources)    _(Observation)_

Bad reduction:
- lossy    _(Observation)_
- distorts meaning    _(Observation)_
- removes traceability    _(Observation)_

Reduce is dangerous unless:
- raw content is preserved    _(Observation)_
- summaries are systematically updated    _(Observation)_
- boundaries are respected    _(Observation)_

## 3.3 Retrieve
Two paradigms:

### A. Indexed RAG
- embeddings    _(Observation)_
- vector stores    _(Observation)_
- semantic search    _(Observation)_
- re-ranking    _(Observation)_
- post-retrieval summarisation    _(Observation)_

### B. Agentic Retrieval (LM.ext)
- file access tool + metadata file    _(Observation)_
- LM decides what to read    _(Observation)_
- ideal for code agents    _(Observation)_
- avoids heavy indexing    _(Observation)_

Key insight:
**Retrieval ≠ vector search.  
Retrieval = getting the right content at the right time.**

## 3.4 Isolate
**Principle:** Partition responsibilities and context between agents.

Use cases:
- research agents in parallel    _(Observation)_
- evaluators separate from generators    _(Observation)_
- fact collectors separate from writers    _(Observation)_

Do NOT use isolate for:
- writing    _(Observation)_
- planning    _(Observation)_
- decision-making    _(Observation)_
- summarisation across distributed agents without clear coordination    _(Observation)_

Parallelise reading, serialise writing.

## 3.5 Cache
**Principle:** Cache stable or repetitive instructions to reduce cost.

Cacheable:
- system prompts    _(Observation)_
- tool descriptions    _(Observation)_
- environment instructions    _(Observation)_
- stable schemas    _(Observation)_

Not cacheable:
- dynamic state    _(Observation)_
- evolving plans    _(Observation)_
- live execution traces    _(Observation)_

Cache saves cost, not quality.

---

# 4. Architectural Principles

## 4.1 Single-agent vs multi-agent
### Single-agent strengths:
- consistent reasoning    _(Observation)_
- lower conflict risk    _(Observation)_
- simpler debugging    _(Observation)_
- fewer context clashes    _(Observation)_

### Multi-agent strengths:
- parallelisation    _(Observation)_
- specialised reading    _(Observation)_
- decomposed data gathering    _(Observation)_

### Multi-agent failures:
- conflicting world models    _(Observation)_
- duplicated effort    _(Observation)_
- error accumulation    _(Observation)_
- breakdown in coordinating summaries    _(Observation)_

### Canonical rule:
**One writer. Many readers.**

## 4.2 Deterministic Structure
- consistent prefix    _(Observation)_
- fixed tool definitions    _(Observation)_
- deterministic ordering    _(Observation)_
- stable path / filesystem layout    _(Observation)_

> **Boundary note**: Control families end here. What follows are *recurring structures*, not guarantees.

## 4.3 Control Flow Patterns
- evaluate-improve loops    _(Observation)_
- plan-execute loops    _(Observation)_
- routing + tool-selection    _(Observation)_
- chaining    _(Observation)_
- DAG-style workflows    _(Observation)_
- checkpointing    _(Observation)_

## 4.4 State Machines
LangGraph’s strength:
- ability to explicitly model state transitions    _(Observation)_
- isolate context per state    _(Observation)_
- checkpoint state for recovery    _(Observation)_
- natural fit for long-running processes    _(Observation)_

---

# 5. Tooling & Action Spaces

## 5.1 Tool Quality
A tool should be:
- atomic    _(Observation)_
- orthogonal    _(Observation)_
- pure (no implicit side effects)    _(Observation)_
- minimal    _(Observation)_
- deterministic    _(Observation)_
- well-described    _(Observation)_
- safe    _(Observation)_

Bad tools:
- verbose descriptions    _(Observation)_
- overlapping semantics    _(Observation)_
- multi-purpose catch-alls    _(Observation)_

## 5.2 Tool Count
Empirical findings:
- more tools → worse tool selection    _(Observation)_
- small models: fail with >10–20 tools    _(Observation)_
- medium models: fail with >20–30 tools    _(Observation)_
- large models: degrade with >40 tools    _(Observation)_

## 5.3 Tool Descriptions
LM.ext-quality descriptors matter enormously:
- plain language    _(Observation)_
- structure    _(Observation)_
- examples    _(Observation)_
- constraints    _(Observation)_

---

# 6. Retrieval & Memory

## 6.1 Retrieval Approaches
- indexed vector search    _(Observation)_
- multi-index hybrid search    _(Observation)_
- re-ranking    _(Observation)_
- agentic search (LM.ext)    _(Observation)_
- file search    _(Observation)_
- hierarchical retrieval (folder-based)    _(Observation)_
- topic-based retrieval    _(Observation)_

## 6.2 Memory Types
(Emerged from transcript)

- ephemeral (temp context)    _(Observation)_
- episodic (session history)    _(Observation)_
- semantic (facts, rules, preferences)    _(Observation)_
- procedural (workflows)    _(Observation)_
- background (project info, tools, environment)    _(Observation)_

Memory retrieval is just a special case of retrieval.

## 6.3 Memory Risks
- stale memory injection    _(Observation)_
- privacy leaks    _(Observation)_
- drifting preferences    _(Observation)_
- conflicting stored data    _(Observation)_

---

# 7. Workflows & Orchestration

## 7.1 Workflow Families
- deep research    _(Observation)_
- code generation + review    _(Observation)_
- planning + execution loops    _(Observation)_
- evaluators    _(Observation)_
- chain-of-thought pipelines (externalised)    _(Observation)_
- critic + generator systems    _(Observation)_
- agent + orchestrator patterns    _(Observation)_

## 7.2 Graph-based orchestration (LangGraph)
Key features:
- state isolation    _(Observation)_
- checkpoints    _(Observation)_
- deterministic transitions    _(Observation)_
- combined parallel + serial execution    _(Observation)_
- natural alignment with Reduce/Offload/Isolate    _(Observation)_

## 7.3 Workflow Smells
- summary accumulation    _(Observation)_
- redundant steps    _(Observation)_
- cross-agent conflicting summaries    _(Observation)_
- unclear tool boundaries    _(Observation)_

---

# 8. Patterns

## 8.1 JIT Context (Just-In-Time)
Bring only what is needed *right now*.

## 8.2 Persistent Scratchpad
Write intermediate notes to a stable file, then read when needed.

## 8.3 Structured Summaries
Use a stable schema:
- purpose    _(Observation)_
- facts    _(Observation)_
- evidence    _(Observation)_
- decisions    _(Observation)_
- actions taken    _(Observation)_
- open questions    _(Observation)_
- references    _(Observation)_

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

- stuffing all tools into context    _(Observation)_
- stuffing all history into context    _(Observation)_
- using summarisation without offload    _(Observation)_
- multi-agent writing    _(Observation)_
- multi-agent planning    _(Observation)_
- unclear tool definitions    _(Observation)_
- infinite loops with unbounded context growth    _(Observation)_
- ill-defined evaluator roles    _(Observation)_
- “layered abstractions” that hide model behaviour    _(Observation)_

---

# 10. Implementation Details

## 10.1 Summarisation Quality
Use:
- bullet lists    _(Observation)_
- neutral tone    _(Observation)_
- exhaustive recall    _(Observation)_
- link back to raw data    _(Observation)_

## 10.2 Prefix Management
- serialise prefix deterministically    _(Observation)_
- pin stable instructions    _(Observation)_
- version prompts    _(Observation)_

## 10.3 Compression Techniques
- reduce verbosity    _(Observation)_
- canonicalise references    _(Observation)_
- remove fluff    _(Observation)_
- use inline identifiers to reduce repetition    _(Observation)_

## 10.4 Checkpoints
- store execution history externally    _(Observation)_
- allow rollback    _(Observation)_
- isolate failed states    _(Observation)_

---

# 11. Real-World System Profiles

## 11.1 Manus
- Offload: strong    _(Observation)_
- Reduce: discouraged    _(Observation)_
- Retrieve: minimal    _(Observation)_
- Isolate: minimal    _(Observation)_
- Cache: used heavily    _(Observation)_
- Tools: minimal    _(Observation)_
- Workflow: structured    _(Observation)_

## 11.2 Anthropic (Researcher / Production Agents)
- Multi-agent for research    _(Observation)_
- Single-agent for writing    _(Observation)_
- Strong summarisation discipline    _(Observation)_
- Strong state separation    _(Observation)_
- MCP: structured interfaces    _(Observation)_
- Emphasis on correctness    _(Observation)_

## 11.3 Cognition / Devin
- Avoid multi-agent    _(Observation)_
- Use fine-tuned summarisation    _(Observation)_
- Very strong boundaries    _(Observation)_
- minimal tools    _(Observation)_

## 11.4 Deep Research (LangGraph)
- Multi-step    _(Observation)_
- Offload summaries + raw    _(Observation)_
- Retrieval + reduce + isolate    _(Observation)_

## 11.5 DBreunig patterns  
- context poisoning    _(Observation)_
- context confusion    _(Observation)_
- context distraction    _(Observation)_
- context clash    _(Observation)_
- practical examples    _(Observation)_
- guidance for repair    _(Observation)_

## 11.6 Willison
- Context collapse    _(Observation)_
- file-based memory    _(Observation)_
- agentic reading workflows    _(Observation)_
- async execution    _(Observation)_
- minimal context approaches    _(Observation)_

---

# 12. Future-Proofing / Bitter Lesson

## Principles:
- Remove structure as models improve    _(Observation)_
- Do not overfit to current limitations    _(Observation)_
- Replace multi-step workflows with simpler agents as capability increases    _(Observation)_
- Prefer low-level primitives over high-level abstractions    _(Observation)_
- Expect current architectures to become obsolete    _(Observation)_
- Build systems that degrade gracefully    _(Observation)_
- Externalise state to support model replacement    _(Observation)_

---
# END OF UCM

---

## Implicit primitives

The following primitives are assumed throughout this model but are not deeply defined:

- **Task**: a bounded unit of intent or objective

- **Authority**: the mechanism by which conflicts are resolved

- **Raw source**: unprocessed material prior to summarisation or caching
