# Alternative Frameworks Guide

revision_date: 2026-01-24
change: created from handbook cross-framework content; condensed for portability.

## Purpose

Provide implementation notes for applying context engineering principles in frameworks **other than LangGraph**. This guide covers:
- Microsoft Autogen
- CrewAI
- Amazon Bedrock Agents
- Haystack Agents
- HuggingFace Transformers Agents

For LangGraph-specific guidance, see `langgraph_context_engineering_guide.md`.

---

## Canonical anchors
- **Conceptual authority**: UCM (Unified Concept Model)
- **Behavioural discipline**: PCES (Portable Context Engineering Schema)
- **LangGraph mapping**: langgraph_context_engineering_guide.md

---

## Universal Principles (All Frameworks)

Regardless of framework, these principles apply:

1. **One writer, many readers** - parallelise reading; serialise writing and planning
2. **Minimal retrieval** - selection precedes reading; bound initial loads
3. **Explicit state** - anything needed later lives in state or offloaded artefacts
4. **Tool atomicity** - one job per tool; no overlapping semantics
5. **Structured outputs** - JSON or typed returns for reliability
6. **Stable prefixes** - keep system prompts and tool definitions unchanged across steps

---

## Microsoft Autogen

### Overview
Autogen centres on **multi-agent collaboration** where agents exchange messages and delegate tasks. It uses dynamic tool passing between agents.

### Key Patterns

**Message-passing architecture**:
- Agents communicate via structured messages
- Role headers and code blocks matter for interpretation
- JSON schemas improve reliability

**Tool retrieval**:
- Tools can be passed dynamically between agents
- Requires careful boundary design to prevent confusion

**Multi-agent coordination**:
- Strong support for orchestrator/worker pairs
- Router agents delegate to specialist agents
- Risk: competing assumptions between agents

### Context Engineering Considerations

| Strategy | Autogen Application |
|----------|---------------------|
| Offload | Use shared data objects and external memory stores |
| Reduce | Summarise before passing between agents |
| Retrieve | Tool retrieval pattern; dynamic tool exposure |
| Isolate | Separate agent responsibilities clearly |
| Cache | Stable message formats; consistent role definitions |

### Risks
- Multi-agent writing without coordination → clash
- Overlapping tool definitions across agents → confusion
- Message accumulation without pruning → bloat

---

## CrewAI

### Overview
CrewAI emphasises **role-based design** and team metaphors. Agents operate within defined "job descriptions" through skills and tasks.

### Key Patterns

**Role-based actors**:
- Each agent has explicit responsibilities
- "Managers" assign tasks to "contributors"
- Natural fit for domain-specific workflows where expertise separation is clear

**Skills as tools**:
- Tools encoded through "skills" within role-based agents
- Benefit from atomic skill design

**Task graphs**:
- Tasks linked as artefacts
- Agents store work outputs retrievable by successors

### Context Engineering Considerations

| Strategy | CrewAI Application |
|----------|---------------------|
| Offload | Task-linked artefacts; role memory |
| Reduce | Markdown with role-specific instruction blocks |
| Retrieve | Successors retrieve predecessor outputs |
| Isolate | Role boundaries enforce isolation |
| Cache | Stable role definitions and skill specs |

### Risks
- Role overlap → confusion about responsibility
- Accumulated role memory → drift
- Multi-writer patterns if roles not clearly separated

---

## Amazon Bedrock Agents

### Overview
Bedrock Agents use **declarative workflow definitions** with built-in retrieval and planning modules. Designed for enterprise predictability.

### Key Patterns

**Declarative definitions**:
- YAML-like structure for tool and workflow specification
- Aligns well with consistent formatting
- Structured outputs as first-class feature

**Managed workflows**:
- Sequential action control
- Built-in planning modules

**Retrieval modules**:
- Combines indexing with skill-specific memory components

### Context Engineering Considerations

| Strategy | Bedrock Application |
|----------|---------------------|
| Offload | Built-in state persistence; retrieval modules |
| Reduce | Managed summarisation in workflows |
| Retrieve | Retrieval modules with indexing |
| Isolate | Declarative workflow boundaries |
| Cache | Fixed tool schemas; stable definitions |

### Risks
- Over-reliance on built-in retrieval without scope control → distraction
- Verbose declarative configs entering context → bloat

---

## Haystack Agents

### Overview
Haystack is **retrieval-first**, ideal for knowledge-intensive LLM systems relying on document stores, indexes, and search pipelines.

### Key Patterns

**Document stores**:
- First-class component for persistent knowledge
- Retrievers and readers as modular pipeline stages

**Pipeline composition**:
- Tool outputs feed into retrieval or analysis steps
- Natural fit for indexed retrieval paradigm

**Markdown-rich documents**:
- Retriever-friendly structure important
- Headers and metadata improve retrieval precision

### Context Engineering Considerations

| Strategy | Haystack Application |
|----------|---------------------|
| Offload | Document stores; persistent indexes |
| Reduce | Summarisation before prompt injection |
| Retrieve | Native strength - embeddings, BM25, hybrid search |
| Isolate | Pipeline stages separate concerns |
| Cache | Stable retrievers; fixed index schemas |

### Risks
- Over-retrieval flooding context → distraction
- Poor chunking → irrelevant results
- Missing summarisation layer → bloat

---

## HuggingFace Transformers Agents

### Overview
Lightweight Python-based agent mechanisms wrapping external APIs and functions. Built for fast prototyping and research.

### Key Patterns

**Python tool wrappers**:
- External APIs and functions exposed as tools
- Clarity and atomicity crucial for avoiding misselection

**Docstrings as descriptions**:
- Tool descriptions derived from function docstrings
- Quality of docstrings directly affects tool selection accuracy

**Simple compositions**:
- Minimal orchestration overhead
- Good for demos and research scenarios

### Context Engineering Considerations

| Strategy | HuggingFace Application |
|----------|-------------------------|
| Offload | External files; Python object persistence |
| Reduce | Manual summarisation in tool returns |
| Retrieve | Code readers and file tools |
| Isolate | Function boundaries |
| Cache | Stable tool definitions via consistent docstrings |

### Risks
- Verbose docstrings → confusion
- Many tools without clear separation → misselection
- No built-in state management → drift in long sessions

---

## Framework Comparison Matrix

| Aspect | Autogen | CrewAI | Bedrock | Haystack | HuggingFace |
|--------|---------|--------|---------|----------|-------------|
| Primary paradigm | Multi-agent messaging | Role-based teams | Declarative workflows | Retrieval pipelines | Python wrappers |
| State management | Shared objects | Task artefacts | Built-in persistence | Document stores | Manual |
| Tool exposure | Dynamic passing | Skills per role | Declarative schemas | Pipeline components | Docstrings |
| Isolation mechanism | Agent boundaries | Role boundaries | Workflow stages | Pipeline stages | Function scope |
| Best for | Distributed collaboration | Domain expertise separation | Enterprise predictability | Knowledge-intensive tasks | Prototyping |
| Main risk | Agent conflict | Role overlap | Config bloat | Over-retrieval | Tool misselection |

---

## When to Use Each Framework

| Scenario | Recommended Framework |
|----------|----------------------|
| Complex multi-step workflows with checkpointing | LangGraph |
| Distributed research with multiple specialists | Autogen |
| Domain-specific workflows with clear expertise boundaries | CrewAI |
| Enterprise systems requiring predictability and compliance | Bedrock |
| Knowledge-intensive search and retrieval tasks | Haystack |
| Rapid prototyping and research experiments | HuggingFace |

---

## Canonical references and relationships

- **Relationship to UCM**: Mapping (framework-specific application)
- **Relationship to langgraph_context_engineering_guide.md**: Parallel (alternative frameworks)
- **Update rule**: If UCM principles change, review framework mappings for alignment.
