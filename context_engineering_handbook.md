# Context Engineering Handbook

A comprehensive guide to engineering context in LLM-based agent systems.

---

**Status**: Human-readable overview (derived document)
**Authoritative source**: For conceptual authority, see the Unified Concept Model (UCM)
**Last updated**: 2026-01-24

---

## How to Use This Document

This handbook presents context engineering as a cohesive narrative. It is designed for:
- Reading start-to-finish to understand the full discipline
- Onboarding new practitioners
- Sharing with colleagues and stakeholders
- Teaching and training contexts

For retrieval-optimised reference, use the modular corpus files (`01_` through `12_`). For implementation specifics, see the framework guides (`langgraph_context_engineering_guide.md`, `alternative_frameworks_guide.md`).

---

# Part I: Foundations

## 1. Why Context Engineering Matters

Modern AI systems no longer operate as single-shot prompt responders. They work across multiple steps, maintain state, use tools, retrieve information, write and revise plans, and adapt to changing circumstances. As soon as an AI system performs more than one action, the question becomes less about *how to prompt* and more about *what the model sees at each step*. This is the essence of context engineering.

Context, in this setting, means the full set of information available to the model at the moment it generates a response. This includes instructions, conversation history, tool definitions, tool outputs, summaries, metadata, and any external content dynamically retrieved during execution. Because context determines behaviour, the design and curation of this information directly affects the reliability, safety, and performance of agents.

The shift from prompt engineering to context engineering mirrors a familiar transition in computing: moving from micro-level optimisations to system-level design. Early LLM development focused on crafting clever prompts. But as agents began to loop, plan, explore, and use tools, it became clear that *prompt quality alone cannot stabilise behaviour*. Instead, the structure, scope, and precision of the context must be engineered with the same care that goes into designing APIs or data schemas.

Context engineering therefore sits at the foundation of modern AI agent design. It enables systems that are interpretable, debuggable, repeatable, and resistant to error accumulation. It also prevents pathological behaviours such as context poisoning, where an inaccurate detail becomes embedded in the agent's working state, or context distraction, where the model becomes overwhelmed by its own accumulated history.

---

## 2. What Context Is

In an agentic system, *context* refers to all the information available to the model at the moment it generates a response. Unlike a static prompt, context is a living structure that evolves every time the agent acts, retrieves information, or interacts with the environment. Understanding what constitutes context is essential, because the model has no memory outside what is explicitly passed back to it. Every behaviour the agent exhibits—good or bad—emerges from the context it receives.

### Components of Context

**Instructions** include system prompts, role definitions, formatting requirements, constraints, and examples. They shape the agent's behaviour and define what it may or may not do. Well-designed instruction blocks give the model stable grounding across long tasks.

**History** comprises the sequence of messages or tool interactions leading up to the current step. As soon as an agent operates in a loop, this history acts as the primary substrate for planning and reflection. However, history grows quickly and must be managed.

**Tool definitions and outputs** provide the agent with a map of what actions are possible and grounding information from the external world. As tool lists grow, the agent's ability to choose the correct tool decreases.

**External information** includes documents, search results, code files, database query results, or artefacts retrieved during execution. The model does not differentiate source information from instructions unless explicitly guided.

**Working state** includes task lists, plans, memory objects, or intermediate summaries. This serves as a conceptual workspace for the agent, but every element appears in context and contributes to its size.

### The Core Principle

**Long context ≠ good context. Good context = precise, relevant, minimal, structured.**

Context windows have expanded into the hundreds of thousands of tokens, but simply providing *more* context does not yield *better* results. Performance degrades, attention saturates, irrelevant content skews behaviour, hallucinations compound, and tool confusion increases.

---

## 3. How Context Fails

Long context introduces predictable and well-documented failure modes. These arise not from insufficient model capability, but from the inherent way transformer-based models process information. Understanding these failure modes is essential because they determine how agents behave over long tasks.

### Context Poisoning

Context poisoning occurs when an inaccurate detail enters the context and becomes treated as fact in subsequent steps. Because the model has no external grounding, any incorrect information placed in context becomes authoritative until removed or corrected. Examples include hallucinated file paths, misinterpreted tool outputs, erroneous summaries, or incorrect intermediate conclusions. Poisoning compounds over time, with errors becoming deeply embedded.

### Context Distraction

Context distraction arises from the model's limited attention budget. As context grows, the model over-focuses on irrelevant material. Large models begin to show distraction effects well below their maximum context limits. The result is repeating earlier actions, reusing outdated plans, or anchoring on early examples instead of generating new reasoning.

### Context Confusion

Context confusion occurs when the context contains too many competing signals—oversized tool lists, verbose retrieval results, mixed formatting styles, or unstructured logs. A model confronted with dozens of tools or large bodies of text struggles to identify what matters. Confusion leads to incorrect tool use, irrelevant outputs, and growing instability.

### Context Clash

Context clash happens when the context contains internally contradictory information—conflicting summaries, outdated metadata, plans that refer to obsolete state, or tool definitions that overlap in meaning. The agent may oscillate between incompatible interpretations, stall, or repeatedly attempt unproductive actions.

### Context Drift

Context drift describes the gradual divergence between the agent's internal understanding and the actual state of the task or environment. Drift often appears in long-running workflows where summaries accumulate minor inaccuracies. Even small factual errors introduced repeatedly eventually distort planning.

### Context Bloat

Context bloat refers to the accumulation of irrelevant or redundant information—verbose logs, intermediate calculations, repeated instructions, or raw tool outputs that should have been summarised. Bloat increases costs and reduces clarity, amplifying the other failure modes.

### Context Collapse

Context collapse occurs when coherence is lost entirely—early instructions contradict later ones, themes blur, and the model cannot isolate what matters. At this point, safe continuation is not possible without intervention.

---

# Part II: Core Strategies

The failure modes arise because an agent's context naturally grows during execution. Without deliberate intervention, this growth becomes unbounded and entropic. To counteract this, five foundational strategies shape, constrain, and manage context: **Offload, Reduce, Retrieve, Isolate, and Cache**.

## 4. Offload

Offloading moves information *out of the prompt* and into external structures—files, databases, vector stores, or memory objects. Since transformers process context token by token, embedding raw documents, logs, or data directly in the prompt is inefficient and risky.

**What to offload:**
- Source documents and transcripts
- Intermediate observations and analysis notes
- World state and research results
- Failed attempts and error logs
- Code files and structured data

**Where to offload:**
- Filesystem files
- Database entries
- Vector stores with metadata
- Checkpoint state (e.g., LangGraph)
- Structured memory objects

**Strengths:** No token cost, preserves fidelity, scales arbitrarily.

**Weaknesses:** Requires a mechanism for retrieval; wrong structure creates friction.

Offloading is the primary defence against both context bloat and poisoning.

---

## 5. Reduce

Reduction means summarising or condensing information before placing it in context. The goal is to preserve essential meaning with minimal tokens.

**Good reduction:**
- Recall-optimised and accurate
- Bullet-based and concise
- Referential—points back to offloaded raw sources ("See file X for full details")
- Captures only high-signal aspects

**Bad reduction:**
- Lossy—distorts meaning
- Removes traceability
- Replaces rather than supplements raw data

Reduction is dangerous unless raw content is preserved and summaries are systematically updated. Strong reduction techniques improve accuracy, speed, and cost-efficiency.

---

## 6. Retrieve

Retrieval loads information *just-in-time* when the agent needs it. It prevents clutter by allowing the agent to bring in only relevant portions of code, documents, or data.

### Indexed Retrieval (RAG)

Uses vector embeddings, metadata filters, BM25, or hybrid search to identify relevant documents. Strengths are scalability and speed. Depends on good document chunking and may return irrelevant text without strong summarisation.

### Agentic Retrieval

The model navigates a filesystem or database using tools, requesting exactly what it needs—filenames, directory listings, specific sections, or line ranges. Especially effective for coding agents because it allows incremental exploration rather than wholesale ingestion.

**Key insight:** Retrieval ≠ vector search. Retrieval = getting the right content at the right time.

---

## 7. Isolate

Isolation structures systems so that different concerns do not overlap in the same context. This applies to:
- **Agent roles:** "planner" separate from "executor"
- **State categories:** "intent" separate from "history"
- **Workflow phases:** clear transitions between evaluation and action

Isolation reduces context clash and confusion by keeping unrelated information apart. It makes complex behaviour more interpretable and prevents competing world models from interacting unpredictably.

**Critical rule:** Parallelise reading, serialise writing. Many agents may gather or analyse information, but only a single agent should synthesise or commit changes.

---

## 8. Cache

Caching ensures that stable components—system instructions, tool definitions, schemas, fixed examples—remain consistent across turns and are not repeatedly reprocessed.

Modern transformer inference engines provide KV-cache (key–value attention cache), which stores internal representations of previously processed tokens. Cached tokens are significantly cheaper and faster than newly processed ones. Stable prefixes maximise cache reuse.

**Cacheable:** System prompts, tool descriptions, environment instructions, stable schemas.

**Not cacheable:** Dynamic state, evolving plans, live execution traces.

Caching saves cost, not quality—but when combined with offloading and reduction, it provides substantial performance benefits.

---

# Part III: Architecture and Design

## 9. Architectural Principles

Context engineering does not sit apart from system architecture; it *is* system architecture. The structure of an agent—its control flow, tool interfaces, memory mechanisms, and retrieval layers—determines the shape and evolution of its context over time.

### Single-Agent vs Multi-Agent

**Single-agent strengths:** Consistent reasoning, lower conflict risk, simpler debugging, fewer context clashes.

**Multi-agent strengths:** Parallelisation, specialised reading, decomposed data gathering.

**Multi-agent risks:** Conflicting world models, duplicated effort, error accumulation, breakdown in coordinating summaries.

**Canonical rule: One writer, many readers.** Multiple agents may gather or analyse information, but only a single agent should synthesise or commit changes. Multi-agent writing and planning are anti-patterns.

### Deterministic Structure

Models perform best when provided with fixed section ordering, stable prefixes, consistent formatting, and unambiguous instruction boundaries. Determinism improves interpretability, makes failures easier to diagnose, and enhances KV-cache reusability.

### State Machines

State machines define discrete states ("planning", "executing", "evaluating") and transitions between them. They make agent behaviour interpretable, testable, and recoverable from errors. Context can be shaped differently in each state—the model sees only information needed for that state's responsibilities.

### Anchoring in External Sources of Truth

A well-designed agent does not depend entirely on context for memory or long-term reasoning. Architectural components—knowledge bases, filesystems, structured memory stores—act as stable references. Instructions, plans, and outputs point back to these sources rather than relying on unbounded context accumulation.

---

## 10. Designing Tools and Action Spaces

Tools are the interface between an agent and the outside world. The design of tools—and the size, clarity, and structure of the action space—has a profound impact on reliability.

### Tool Quality Principles

A tool should be:
- **Atomic:** Single, well-defined operation
- **Orthogonal:** No overlap with other tools
- **Pure:** No implicit side effects
- **Minimal:** Only necessary parameters
- **Deterministic:** Predictable behaviour
- **Well-described:** Clear purpose and constraints
- **Safe:** Bounded impact

### Tool Count Matters

Across model families, tool performance declines as the number of tools increases:
- Small models: degrade with >10–20 tools
- Medium models: degrade with >20–30 tools
- Large models: degrade with >40 tools

Tools should be grouped logically, exposed selectively via routing or state, or composed through hierarchical workflows.

### Structured Outputs

JSON schemas or typed dictionaries enable the agent to make decisions based on predictable keys and values. When errors occur, tools should return structured error messages rather than verbose logs.

---

## 11. Retrieval, Memory, and Externalisation

### Memory vs Context

- **Context** is transient and limited to the current step
- **Memory** is persistent and stored outside the prompt
- **Context** shapes immediate behaviour
- **Memory** preserves long-term information

Memory should store source truth; context should store only the current decision-relevant subset.

### Memory Types

- **Ephemeral:** Temporary context within a step
- **Episodic:** Session history
- **Semantic:** Facts, rules, preferences
- **Procedural:** Workflows and procedures
- **Background:** Project info, tools, environment

### Externalisation

Externalisation stores intermediate or long-term artefacts *outside* the context—transcripts, plans, extracted facts, raw tool outputs, snapshots, multi-step reasoning products. Files provide durable, inspectable, low-cost storage with metadata support.

Without externalisation, agents accumulate large volumes of intermediate text inside context, causing rapid performance degradation.

### Summaries as Memory Interfaces

Summaries bridge raw memory and context. Effective summaries:
- Capture only what matters (precision)
- Point to external files (grounding)
- Update consistently across steps (stability)

Summaries should be referential—"See file `analysis_raw_003.md` for details"—so the agent never treats a summary as a substitute for source truth.

---

## 12. Workflow and Control Patterns

Agentic behaviour emerges from *workflow patterns*—the structural scaffolding that determines how an agent moves, decides, uses tools, retrieves information, and responds to errors.

### Prompt Chaining

A sequence of LLM calls where the output of one step becomes structured input for the next. Each step performs a smaller, more manageable subtask. Reduces context load by isolating reasoning segments.

### Routing

Classifies incoming requests and directs them to specialised workflows. Improves robustness by ensuring each workflow receives only appropriate tasks. Aligns with isolation: only relevant tools and context are exposed in each path.

### Parallelisation

Multiple LLM calls run simultaneously—either sectioning (independent components) or voting (same problem, multiple approaches). Shifts computational load away from long context into distributed reasoning.

### Orchestrator–Worker

An orchestrator agent plans and assigns tasks to worker agents. Workers perform concrete actions; the orchestrator synthesises and evaluates. Combines isolation (workers remain specialised), retrieval (workers fetch what they need), and summarisation (orchestrator maintains high-level context).

### Planner–Executor Loops

The planner proposes a plan, the executor carries it out step-by-step, and results feed back into planning. Prevents context drift because the planner never assumes perfect execution and revises dynamically.

### Evaluator–Optimizer Loops

A generator produces output; an evaluator critiques it and suggests changes. The loop repeats until quality threshold is met. Improves robustness by reducing hallucination and refining outputs with explicit feedback.

---

## 13. Formatting and Structure

Formatting is as important to agent reliability as tool design or workflow architecture. Models interpret structure, spacing, and boundaries as cues about intent and semantics.

### Why Formatting Matters

LLMs operate over token sequences, not abstract intention. Formatting creates the token-level structure that helps the model separate instructions from data, metadata from content, and summaries from source truth. Consistency is critical—even small deviations can reduce KV-cache reuse or distort how the model weights different segments.

### Markdown for Structure

Markdown is widely used because it is human-readable, easy for models to interpret, hierarchical through headers, compatible with file-based storage, and stable during retrieval. Effective for instructions, summaries, tool descriptions, memory artefacts, plans, and long-form outputs.

### JSON for Schemas

JSON provides deterministic structure for tool outputs, parameter schemas, evaluator checklists, agent state objects, and structured responses. Stable under transformation—retrieval, externalisation, and re-parsing will not alter meaning.

### XML-Like Tags for Boundaries

Tags like `<instructions>`, `<state>`, `<tools>`, and `<next_action>` create explicit boundaries around context segments. Help the model apply different reasoning modes to each block.

### Stable Prefixes

The stable prefix—unchanged across steps—dramatically reduces inference cost through KV-cache. Usually contains high-level instructions, role constraints, tool definitions, structural guidelines, and stable examples. Everything else appears below in explicitly delimited sections.

---

# Part IV: Patterns and Practice

## 14. Effective Patterns

### JIT Context (Just-In-Time)

Bring only what is needed *right now*. Load information at the moment it becomes relevant, not in anticipation.

### Persistent Scratchpad

Write intermediate notes to a stable file, then read when needed. Keeps working memory external and inspectable.

### Structured Summaries

Use a stable schema for all summaries:
- Purpose
- Key facts
- Evidence
- Decisions
- Actions taken
- Open questions
- References

### File-System as Context

Use files as the main long-term memory. The filesystem provides natural organisation, metadata, and inspection affordances.

### Minimal Tooling

Fewer, clearer tools over many overlapping ones. Quality over quantity.

### Prefix Stability

Keep system prompts and tool specifications unchanged across execution steps.

### Explicit State

Store state externally in structured form, not implicitly in chat history.

---

## 15. Anti-Patterns to Avoid

**Context stuffing:** Dumping entire documents or corpora into prompts instead of externalising and retrieving.

**Summary chains:** Repeated summarisation without raw-data fallback, causing semantic drift.

**Tool explosion:** Exposing dozens of overlapping tools to a single node.

**Multi-agent writing:** Multiple writers producing a single artefact without coordination.

**Multi-agent planning:** Distributed planning without clear authority hierarchy.

**Mixing instructions with history:** Instructions interwoven with conversation, making constraints indistinguishable from data.

**Unbounded growth:** Allowing history, logs, or summaries to grow without pruning.

**Storing internal monologue:** Exposing chain-of-thought in working context, causing cyclical reasoning.

**Altering prefixes mid-run:** Changing core instructions or tool schemas during execution, disrupting cache and coherence.

**Relying on raw long context:** Using massive context windows without retrieval, structure, or summarisation.

---

## 16. Example Prompts

These prompt patterns demonstrate how structure shapes behaviour. Adapt them to your task and framework.

### Tight Summarisation

```markdown
## Summarise the following content.

Goals:
- Minimise semantic loss.
- Capture only high-signal information.
- Do not restate examples unless essential.
- Include references to externalised source files.

Format:
- Use Markdown.
- Create 3 sections: Purpose, Key Facts, References.
- Keep under 180 words.

Content:
<raw_text>
...
</raw_text>
```

### Header-Only Retrieval

```markdown
## Retrieve file structure only.

Task:
- Load section headings and top-level structure.
- Do NOT include body content.
- Identify which sections are potentially relevant to the current task.
- Provide a short note under each section summarising relevance.

Format:
- Markdown list of headings with one-sentence notes.
```

### Safe Tool Selection

```markdown
## Decide whether to use a tool.

You MUST:
1. Think step-by-step.
2. Choose the correct tool or state "no tool needed".
3. Provide a justification before calling the tool.

Format:
{
  "tool": "<name or none>",
  "reason": "<one sentence>"
}
```

### Planner Prompt

```markdown
## Produce a plan.

Context summary:
<context_summary>

Task:
- Break the task into 3-7 steps.
- Reference external files instead of copying content.
- Keep steps short and action-oriented.
- Do NOT include execution details or tool parameters.

Output format:
- Markdown numbered list.
```

### Executor Prompt

```markdown
## Execute the following plan step.

Plan step:
<plan_step>

Rules:
- Load only the files or sections needed for this step.
- Use tools when necessary.
- After execution, summarise results in 2-3 sentences.
- Externalise any long outputs to files.

Output:
- Short summary.
- Tool call (if applicable).
```

### Evaluator Prompt

```markdown
## Evaluate the output.

Task:
- Identify factual errors.
- Identify missing steps.
- Identify weak reasoning.
- Provide a list of actionable improvements (max 5).

Format:
- Markdown list.
```

### Log Compression

```markdown
## Compress logs.

Task:
- Remove stack traces.
- Keep only actionable error states.
- Convert verbose messages into a structured list of events.

Format:
{
  "events": [ ... ],
  "errors": [ ... ],
  "notes": "One-sentence summary"
}
```

---

# Part V: Synthesis

## 17. The Unified Mental Model

Context engineering is best understood as the discipline that controls what the model sees, when it sees it, and how that information is structured.

**The unifying principle:** An agent behaves only according to the context it receives at each step. Every capability, mistake, insight, or hallucination originates from the contents, structure, and boundaries of that context. Good systems engineer those boundaries; weak systems leave them to chance.

### How the Strategies Interlock

- **Offload** ensures context never becomes a dumping ground
- **Reduce** keeps summaries compact and actionable
- **Retrieve** brings in only what's needed for the current step
- **Isolate** keeps responsibilities and context segments separated
- **Cache** stabilises the prefix and reduces compute cost

Together, these strategies constrain context so the model's attention is focused, efficient, and interpretable.

### The Practical Heuristic

A simple but powerful question ties everything together:

**"Does the model need to see this right now? If not, remove it, reduce it, or externalise it."**

This single question prevents most failure modes and leads naturally to good context engineering practice.

---

## 18. Getting Started

### For a New Project

1. **Choose your entry point:** Portable single-file (`00_`) for chat interfaces, or full corpus integration for agentic systems
2. **Read the relevant mapping guide:** `langgraph_context_engineering_guide.md` or `alternative_frameworks_guide.md`
3. **Select 2-3 modules** for your specific needs using the corpus index (A1)
4. **Consult the UCM** when conceptual questions arise
5. **Keep state, retrieval, and workflows aligned** with corpus principles

### For Troubleshooting

1. **Identify symptoms:** Which failure mode(s) are you observing?
2. **Apply the relevant strategy:** Offload for bloat, Reduce for distraction, Isolate for clash
3. **Use the failure triage map (A2)** for structured diagnosis
4. **Consider a reset** if collapse symptoms appear

### For Deeper Learning

- **Modular corpus** (`01_` through `12_`): Topic-specific deep dives
- **UCM**: Authoritative conceptual foundation
- **Framework guides**: Implementation specifics
- **References in README**: Primary sources and further reading

---

## Appendix: Key Terms

| Term | Definition |
|------|------------|
| **Context** | All information available to the model at inference time |
| **Poisoning** | Incorrect content persisting and influencing outputs |
| **Distraction** | Irrelevant material dominating attention |
| **Confusion** | Incompatible instructions or poorly separated concerns |
| **Clash** | Unresolved conflicts between goals or state representations |
| **Drift** | Gradual deviation from stated intent |
| **Bloat** | Excessive accumulated context reducing clarity |
| **Collapse** | Coherence loss; safe continuation not possible |
| **Offload** | Move information out of active context |
| **Reduce** | Summarise or prune to minimal relevant context |
| **Retrieve** | Selectively reintroduce relevant material when needed |
| **Isolate** | Partition responsibilities and context between agents or phases |
| **Cache** | Stabilise repetitive or trusted instructions |
| **One-writer rule** | Parallelise reading; serialise writing and planning |
| **JIT Context** | Load information just-in-time when needed |
| **Agentic retrieval** | Model-driven navigation of files or databases |

---

## Document Information

This handbook is a derived document providing a human-readable narrative overview of context engineering. For authoritative definitions, consult the Unified Concept Model (UCM). For implementation specifics, consult the framework guides and modular corpus files.

The handbook synthesises insights from Anthropic, LangChain, Simon Willison, Lance Martin, Manus, Cognition/Devin, and other sources. See README.md for full references.

To generate a PDF version:
```bash
pandoc context_engineering_handbook.md -o context_engineering_handbook.pdf --toc
```

---

*End of handbook*
