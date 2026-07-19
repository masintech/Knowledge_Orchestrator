# Knowledge Orchestrator

Inspired by [Most Developers Get Agentic RAG Wrong](https://www.youtube.com/watch?v=K6wpRkJrcpM).

A proposal and implementation plan for unifying three isolated Cursor skills into a single, token-efficient, tag-first agentic RAG system.

## Problem

We currently have three separate Cursor skills built around our team's markdown knowledge base (itself synced from Confluence):

1. **Knowledge Query** – searches all markdown files to answer general questions.
2. **Waveform Dump** – a specialised skill that searches waveform-related files and runs a Python script to generate dump commands.
3. **Markdown ↔ Confluence Sync** – converts markdown to Confluence format, uploads pages, and downloads Confluence pages back to markdown.

These skills are isolated from each other:

- No shared tag metadata (Confluence labels aren't used consistently).
- Low token efficiency — each skill retrieves from the *entire* knowledge base.
- No validation or source citation on answers.
- No separation between confirmed facts and inferred/guessed information.

## Solution: Knowledge Orchestrator

The Knowledge Orchestrator is an **agentic harness** that wraps all three skills into one unified, tool-based system:

- A shared **tag-based metadata layer** (YAML frontmatter, sourced from Confluence labels).
- An agent that decides **which tool to call and in what order**, filtering by tag before falling back to full search.
- **Validation and source citation** on every answer.
- A **separate inference section** for any plausible-but-unconfirmed suggestions.

### Architecture

```
User Question
     │
     ▼
Knowledge Orchestrator (agent with tools)
     │
     ├─ Tool: search_by_tag.py   (tag-filtered search, any skill)
     ├─ Tool: search_all.py      (vector search, scoped to tagged files)
     ├─ Tool: get_file_content.py (full file retrieval)
     ├─ Tool: validate.py        (command existence check)
     │
     └─ Integrated Skills:
          ├─ Knowledge Query           (general Q&A)
          ├─ Waveform Dump             (specialised, waveform commands)
          └─ Markdown ↔ Confluence Sync (ingest / publish)
```

### Benefits

| Benefit | Description |
|---|---|
| **Token savings** | Tag-first filtering cuts retrieval cost by 50–70%. |
| **Consistency** | All skills share the same metadata and validation layer. |
| **Auditability** | Every tool call logs tokens and sources. |
| **Extensibility** | New specialised skills (e.g. SPI debug, log analysis) plug in as additional tools. |
| **Zero hallucination** | Answers always cite a real source (Confluence page or PDF). |
| **Fast** | Queries answered in < 2 seconds. |
| **Coding-native** | Output is ready-to-paste commands, not prose. |

### Expected Impact

| Metric | Before (isolated skills) | After (Knowledge Orchestrator) |
|---|---|---|
| Time to find a command | 3 min (manual) or 20s (hallucinated chat) | < 2s |
| Token consumption per query | ~3000 (naive RAG) | ~1000 (orchestrated) |
| Hallucination rate | ~30% (chat) | 0% (source-anchored) |
| Documentation effort per page | 30–60 min manual writing | 5 min (AI generation + review) |

## Implementation Plan

### 1. Add YAML frontmatter to all markdown files

- The Confluence scraper must include a `tags:` field populated from Confluence labels.
- For existing files, a one-off script backfills frontmatter based on folder or filename patterns.

### 2. Build shared tools

Four Python scripts live in `tools/`:

| Script | Purpose |
|---|---|
| `search_by_tag.py` | Scans the knowledge base (default `./knowledge/`), matches YAML `tags:` (case-insensitive) via `--tag`, with optional `--query` content filter. Outputs `FILE:` / `CONTENT:` (first 500 chars). Logs token counts via `tiktoken` (gpt-4). Supports `--maxresults` (default 5). |
| `search_all.py` | Semantic search over markdown using `sentence-transformers/all-MiniLM-L6-v2` + Chroma/FAISS. Takes `--query` (required) and optional `--files` to scope the search. Outputs `FILE:` / `CONTENT:` / `SCORE:`. Logs tokens. Supports `--chroma` for persistence dir. |
| `get_file_content.py` | Returns the full content of a given file (`--kbdir` default `./knowledge/`), prefixed `CONTENT:`, or `ERROR: File not found`. Supports `--validate` to just check existence (`VALID`/`INVALID`). |
| `validate.py` | Checks whether a given command string exists (case-insensitive exact match) anywhere in the knowledge base; prints `VALID:` or otherwise. |

### 3. Update skill prompts

**Knowledge Orchestrator (main agent) rules:**

1. Start with `search_by_tag` if the question mentions a clear label (e.g. waveform, dump, trigger). Ask the user if no label is evident.
2. After tag search, run `search_all` only on the resulting files — never search the whole KB unless the tag search returns zero results.
3. For waveform-specific questions, also consider the waveform dump script as a separate tool.
4. Validate every answer with `validate.py` before responding.
5. Always cite the source.
6. Separate inferences: anything beyond the exact source text goes after a `---` divider, labeled *"Based on limited information, the following suggestion is very likely but not guaranteed."*
7. Keep answers concise and terminal-ready.
8. Log all tool calls (built into the scripts).

**Markdown ↔ Confluence Sync (update only):** when converting markdown → Confluence, read the `tags:` frontmatter field and write it as Confluence labels; when downloading, add Confluence labels back into the frontmatter `tags:` field.

### 4. Run the PoC

Update the three skills' prompts, run the 10-question test set, and collect token logs for comparison.

## Proof of Concept

**Goal:** compare token consumption of the three isolated skills vs. the unified Knowledge Orchestrator.

### Test setup

- **Baseline (isolated):** Knowledge Query searches all ~30 markdown files with no tag filtering; Waveform Dump searches by folder (not tags) and runs its script. (Sync is not measured — focus is on retrieval.)
- **Orchestrator:** `search_by_tag.py` → `search_all.py` (scoped to filtered files) → `validate.py`.
- **Test set:** 10 questions, mixing general and waveform-specific topics, e.g.:
  - "How do I dump a waveform for channel A with a pre-trigger of 200ns?"
  - "What is the command to set the oscilloscope to 1MΩ input impedance?"
  - "Where is the log file for the SPI interface?"

### Success criteria

| Criterion | Target | Measurement |
|---|---|---|
| Token consumption per query | Orchestrator uses ≥50% fewer tokens than isolated skills | Log input+output tokens for all tool calls, isolated vs. orchestrated |
| Accuracy | Orchestrator ≥90% correct | Compare against human-verified answers |
| Source citation | 100% of answers cite a source | Inspect answer output |
| Inference handling | Every inference placed in a separate caveat section | Inspect final answer structure |

### Execution steps

1. Ensure every markdown file has a `tags:` field in its YAML frontmatter.
2. Instrument all scripts with `count_tokens()` via `tiktoken`.
3. Run the 10 questions against the isolated Knowledge Query / Waveform Dump skills; log token counts.
4. Run the same questions against the Knowledge Orchestrator; log token counts.
5. Compare results.

### Expected conclusion

The unified Knowledge Orchestrator is projected to reduce token usage by ~70% (from ~3000 to ~900 tokens/query on average) while improving accuracy from ~85% to ~95%, with zero hallucination and 100% source citation.

## Next Steps

1. Run the PoC and collect real token/accuracy numbers.
2. Update each skill's prompt to use the common tool set.
3. Deploy the Knowledge Orchestrator as a Git-shared Cursor skill.
4. Present the token-savings data to leadership.

## Source Documents

- [`Knowledge Orchestrator – Unifying Our Three Knowledge Skills.md`](./Knowledge%20Orchestrator%20%E2%80%93%20Unifying%20Our%20Three%20Knowledge%20Skills.md) — the original proposal.
- [`Improving the Cursor Skill – Building the Knowledge Orchestrator from Three Skills.md`](./Improving%20the%20Cursor%20Skill%20%E2%80%93%20Building%20the%20Knowledge%20Orchestrator%20from%20Three%20Skills.md) — the implementation plan, including Cursor prompts.
- [`PoC A Knowledge Orchestrator – Token Savings Over Three Isolated Skills.md`](./PoC%20A%20Knowledge%20Orchestrator%20%E2%80%93%20Token%20Savings%20Over%20Three%20Isolated%20Skills.md) — the PoC design and success criteria.
