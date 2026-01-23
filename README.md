# Portable Context Engineering Schema

A structured knowledge corpus that establishes shared principles, vocabulary, and practices for managing context in LLM-based systems.

## What Problem Does This Solve?

As LLM agents accumulate context from conversations, tool outputs, retrieved documents, and state, their performance often degrades rather than improves. **Long context ≠ good context.**

Context engineering addresses this by providing:
- A diagnostic vocabulary for identifying when and how context is failing
- Control strategies for intervening before degradation compounds
- Architectural principles that prevent common failure modes
- A shared framework that both humans and LLMs can operate within

## What's In This Repository?

**PCES** (Portable Context Engineering Schema) is the full corpus, comprising:

- **Portable behavioural contract** (`00_`) - A single-file distillation attachable to any chat or RAG system
- **UCM** (Unified Concept Model) - The authoritative conceptual foundation
- **Modular knowledge corpus** - Failure modes, control strategies, patterns, architectures, and playbooks
- **Meta/control layer** (A0-A2) - Runtime orchestration, indexing, and failure triage
- **Implementation mappings** - Framework-specific guides (e.g., LangGraph)

## Two Usage Modes

### Mode 1: Portable Single-File (`00_`)

**For**: Chat interfaces, personal RAG, project-based AI assistants (ChatGPT, Claude Projects, Copilot notebooks, NotebookLM, etc.)

**Setup**: Attach `00_all-projects_portable-context-engineering-schema.md` to your chat session or project instructions.

**What happens**:
- The LLM operates under PCES discipline - treating context as finite, diagnosing degradation explicitly, and externalising state rather than accumulating it
- You gain a shared vocabulary for discussing context problems (poisoning, drift, bloat, confusion, clash, distraction, collapse)
- You can issue explicit commands when you need direct control:
  - `APPLY PCES` - LLM evaluates session health, identifies active failure modes, recommends interventions
  - `PCES: OFFLOAD` - LLM compacts session state into portable markdown artefacts for continuation
- In longer sessions, the LLM may self-surface state refresh or suggest interventions when it recognises degradation

**Best for**: Developers familiar with LLM failure modes who want more predictable, recoverable chat sessions. Also useful for experienced end-users who've witnessed context degradation firsthand.

### Mode 2: Full Corpus

**For**: Building agentic systems, designing frameworks, creating context engineering tooling, deriving domain-specific artefacts.

**Setup**:
1. Unpack the corpus files into your repository or project
2. Add a directive to your orchestrator (e.g., CLAUDE.md for Claude Code, system prompt for custom agents) pointing to `A0_master_instruction_anchor.md`

**What happens**:
- The LLM reads A0 first, which establishes runtime rules including minimal retrieval discipline
- For any query, the LLM uses A1 (the corpus index) to select the minimum viable set of files, justifying each selection
- The corpus informs design decisions, planning, and implementation throughout - not just when explicitly invoked
- You can request specific derived artefacts (domain-specific control maps, framework adaptations, custom failure triage)
- Both you and the LLM share the same conceptual framework, vocabulary, and authority hierarchy

**The minimal retrieval architecture**:
- A0 and A1 are always read first
- Files are never bulk-loaded into context
- Initial selections should not exceed 3 files (excluding A0/A1)
- Authority hierarchy: UCM for concepts → PCES for behavior → A2 for failure triage

## Core Concepts

### Context Failure Modes

| Mode | Description |
|------|-------------|
| **Poisoning** | Incorrect or unverified content persists and influences outputs |
| **Distraction** | Irrelevant material dominates attention; model over-attends to history |
| **Confusion** | Incompatible instructions, category mixing, or poorly separated concerns |
| **Clash** | Unresolved conflicts between goals, authorities, or state representations |
| **Drift** | Gradual deviation from stated intent or constraints |
| **Bloat** | Excessive accumulated context reduces clarity and precision |
| **Collapse** | Coherence loss; safe continuation is not possible |

### Five Control Strategies

| Strategy | Application |
|----------|-------------|
| **Offload** | Move heavy or persistent information out of active context (files, databases, checkpoints) |
| **Reduce** | Narrow scope, summarise, or prune - keeping only minimal relevant context |
| **Retrieve** | Selectively reintroduce relevant material when needed (RAG, agentic search, LM.ext) |
| **Isolate** | Partition responsibilities and context between agents or phases |
| **Cache** | Stabilise repetitive or trusted instructions (system prompts, tool definitions) |

### Key Principles

1. **Context is finite and non-authoritative** - a working surface, not memory
2. **One writer, many readers** - parallelise reading, serialise writing and planning
3. **Externalisation over accumulation** - persist deliberately; avoid layered summaries
4. **Failure-aware operation** - diagnose degradation explicitly, don't compensate implicitly

## Repository Structure

```
# Meta / Control Layer
A0_master_instruction_anchor.md           # Runtime orchestration - load first
A1_corpus_index_and_retrieval_guide.md    # File discovery and selection
A2_failure_modes_controls_treatments_map.md   # Triage and treatment patterns

# Conceptual Authority
context_engineering_unified_concept_model.md  # UCM - authoritative foundation
00_all-projects_portable-context-engineering-schema.md  # Portable single-file behavioural contract

# Modular Knowledge
01_context_fundamentals.md                # What context is and why engineer it
02_failure_modes_in_context_engineering.md   # Detailed failure mode descriptions
03_strategy_pillars.md                    # Offload/Reduce/Retrieve/Isolate/Cache
04_tooling_and_action_spaces.md           # Tool design for agents
05_retrieval_and_memory.md                # RAG vs agentic retrieval; memory types
06_architectural_principles.md            # Design foundations
07_workflows_and_control_patterns.md      # Orchestration patterns
08_single_vs_multi_agent.md               # Agent topology; one-writer rule
09_patterns_and_anti_patterns.md          # Recurring solutions and failure attractors
10_implementation_playbooks.md            # Concrete procedures
11_real_world_systems.md                  # System profiles (Manus, Anthropic, Devin, etc.)

# Implementation Mappings
langgraph_context_engineering_guide.md    # LangGraph-specific translation
```

## Deriving Custom Artefacts

The corpus is designed to be used as-is or adapted for specific needs:

- **Domain-specific control maps** - Extract relevant failure modes and controls for your use case
- **Framework adaptations** - Create mappings for frameworks beyond LangGraph
- **Custom configuration packs** - Derive portable instruction sets for specific tooling (e.g., Claude Code, custom agents)
- **Triage playbooks** - Build targeted intervention procedures for your system's failure patterns

In Mode 1, you direct the LLM explicitly to produce these. In Mode 2, you can request them or the LLM may suggest derivations as part of its engineering process.

## Authority Hierarchy

When conflicts or ambiguities arise:

1. **Conceptual disputes** → UCM (Unified Concept Model)
2. **Behavioral/output discipline** → PCES
3. **Failure handling** → A2 (Failure Modes → Controls → Treatments Map)
4. **File selection** → A1 (Corpus Index)

## Attribution

This corpus synthesises insights from multiple sources including Anthropic, LangChain, Manus, Cognition/Devin, Simon Willison, David Breunig, and others. It's designed as a living knowledge base that evolves with the field.

## Getting Started

**Mode 1**: Copy `00_all-projects_portable-context-engineering-schema.md` into your chat project or custom instructions.

**Mode 2**: Clone this repository, then add a directive to your orchestrator pointing to `A0_master_instruction_anchor.md` as the entry point.

---

This repository is a documentation corpus, not a software library. It contains structured knowledge for consumption by humans and LLMs to improve context engineering practices.

[LICENSE](LICENSE)
