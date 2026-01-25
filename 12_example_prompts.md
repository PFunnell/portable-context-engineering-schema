# Example Prompts for Context Engineering

revision_date: 2026-01-24
change: migrated from handbook Section 11; adapted for corpus integration.

## Purpose

Provide practical, tested prompt patterns for applying context engineering principles. These patterns have been validated across multiple frameworks and focus on:
- reliability and low ambiguity
- strong boundary marking
- minimal semantic loss
- structured outputs

These are templates to adapt, not copy-paste solutions.

---

## Canonical anchors
- **Conceptual authority**: context_engineering_unified_concept_model.md (UCM)
- **Behavioural discipline**: 00_all-projects_portable-context-engineering-schema.md
- **Runtime orchestration**: A0_master_instruction_anchor.md
- **Procedural context**: 10_implementation_playbooks.md

---

## 1. Tight Summarisation with Minimal Semantic Loss

Summaries are central to context engineering. This pattern preserves essential meaning while reducing volume through explicit constraints and referential design.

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

**Why it works**:
- Avoids hallucination by anchoring to externalised sources
- Prevents drift by explicitly excluding examples unless necessary
- Provides predictable summary format for future retrieval

---

## 2. Header-Only Retrieval to Reduce Context Load

When using agentic retrieval, agents often only need document structure, not full content. This pattern loads only headers.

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

**Effective for**:
- Codebases
- Research papers
- Long internal documents
- Multi-step workflows where the agent must choose what to load next

---

## 3. Safe Tool Use (Selecting the Correct Tool)

Many tool errors stem from vague instructions. This pattern makes tool selection explicit and structured.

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

**Why it works**:
- Forces deliberation before action
- Reduces misfires
- Creates audit trail for tool decisions

---

## 4. Planner Prompt (Planner-Executor Loop)

A planner should remain concise, referencing prior memory but not rewriting it. This keeps context compact.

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

**Key constraint**: Planner produces structure; executor handles details.

---

## 5. Executor Prompt (Planner-Executor Loop)

Executors perform atomic steps and load information just-in-time.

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

**Why separation matters**: Improves precision and reduces context distraction.

---

## 6. Evaluator Prompt (Evaluator-Optimizer Loop)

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

---

## 7. Optimizer Prompt (Evaluator-Optimizer Loop)

```markdown
## Improve the output.

You MUST:
- Apply evaluator feedback.
- Preserve core meaning.
- Make changes as deltas ONLY (do not rewrite everything).
- Keep differences easy to spot.

Format:
- Markdown diff.
```

**Why diff format**: Prevents drift and unnecessary rewriting.

---

## 8. Structured Output for Code Generation

For code agents, stable structure is essential.

```markdown
## Produce or modify code.

Rules:
- Output ONLY the code.
- No commentary.
- If editing, describe changes above the code block in 2-3 bullet points.
- Use a fenced code block with the correct language tag.

Example:
```python
# code here
```
```

---

## 9. Referential Summaries for Memory Objects

These summaries prevent context poisoning by anchoring to source truth.

```markdown
## Create a referential summary.

Include:
- Purpose of the file or memory object.
- Key facts needed for reasoning.
- Pointers to specific file paths.

Do NOT:
- Copy large sections verbatim.
- Introduce interpretation not in the source.

Format:
- Markdown with "See also:" at the end.
```

---

## 10. Safe Compression of Long Logs

Logs should rarely enter context. When unavoidable, compress aggressively.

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

## 11. Controlled Transcript Conversion (for RAG or Agentic Memory)

Unstructured transcripts destabilise context. This pattern structures them.

```markdown
## Convert transcript into structured memory.

Instructions:
- Extract only decisions, actions, and facts.
- Ignore filler words.
- Exclude speculative statements.
- Convert to a table with columns: Timestamp, Actor, Action, Fact.

Output:
- Markdown table only.
```

---

## Usage Notes

These prompts demonstrate **how structure shapes behaviour**. Key principles:

1. **Explicit constraints** reduce ambiguity
2. **Structured output formats** enable reliable parsing
3. **Referential design** prevents drift from source truth
4. **Boundary markers** (XML-like tags, sections) separate concerns
5. **Action-oriented language** improves execution precision

Adapt these patterns to your task, workflow, and available tools.

---

## Canonical references and relationships

- **Relationship to UCM**: Application (non-authoritative)
- **Relationship to PCES**: Implements PCES principles in concrete form
- **Relationship to 10_implementation_playbooks.md**: Complementary (playbooks = procedures; this file = prompt templates)
- **Update rule**: If UCM patterns or PCES behavioural rules change, review these prompts for alignment.
