# Real-World Systems: Patterns & Lessons

## Manus
- strong offload
- discourages reduce
- minimal tools
- uses caching
- structured workflow

## Anthropic (Production & Research Agents)
- multi-agent reading
- single-agent writing
- emphasises correctness
- strong summarisation discipline
- uses MCP servers for structured tools

## Cognition / Devin
- avoids multi-agent entirely
- strong boundaries
- fine-tuned summarisation
- minimal tool set

## LangChain Deep Research
- multi-step
- externalised notes
- summaries + raw
- parallel collectors

## Willison
- async research
- file-backed memory
- minimal in-context footprint

## DBreunig
- canonical articulation of failure modes
- poisoning, confusion, distraction, clash
---

## Canonical references and relationships

- **Conceptual definitions**: context_engineering_unified_concept_model.md (UCM)
- **Behavioural discipline summary**: 00_all-projects_portable-context-engineering-schema.md
- **Runtime orchestration**: A0_master_instruction_anchor.md
- **File discovery**: A1_corpus_index_and_retrieval_guide.md
- **Failure triage**: A2_failure_modes_controls_treatments_map.md

**Relationship to UCM**: Derivation / Application (non-authoritative)
**Update rule**: If conceptual definitions or invariants change, update UCM first, then revalidate this file.
