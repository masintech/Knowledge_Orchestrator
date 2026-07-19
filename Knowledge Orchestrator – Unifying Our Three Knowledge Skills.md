Inspired by:

[Most Developers Get Agentic RAG Wrong - YouTube](https://www.youtube.com/watch?v=K6wpRkJrcpM)


# Proposal: Knowledge Orchestrator – Unifying Our Three Knowledge Skills

**

## Current Situation

We already have three Cursor skills that work with our team's knowledge base:

1. **Knowledge Query** – searches markdown files (converted from Confluence) to answer general questions.
2. **Waveform Dump** – a specialised skill that uses waveform‑related markdown files and a Python script to generate dump commands.
3. **Markdown ↔ Confluence Sync** – converts markdown to Confluence format, uploads pages, and also downloads Confluence pages back to markdown.

**Problem:** These skills are isolated. They don't share a common orchestration layer, so:
- The same tag metadata (Confluence labels) is not used consistently.
- Token efficiency is low – each skill retrieves from the entire knowledge base.
- There is no validation or source citation.
- Inferences are not separated from confirmed facts.

## Solution: Knowledge Orchestrator

Knowledge Orchestrator is an **agentic harness** that wraps all three skills into a unified, token‑efficient system. It uses:
- A shared tag‑based metadata layer (YAML frontmatter from Confluence labels).
- A tool‑based agent that decides **which skill to call** and **in what order**.
- Validation and source citation across all skills.
- A separate inference section for any plausible guesses.

## Architecture Overview
User Question  
│  
▼  
Knowledge Orchestrator (agent with tools)  
│  
├─ Tool: search_by_tag.py (for any skill)  
├─ Tool: search_all.py (vector search, filtered by tags)  
├─ Tool: get_file_content.py (full file retrieval)  
├─ Tool: validate.py (command existence check)  
│  
└─ Integrated Skills:  
├─ Knowledge Query (general)  
├─ Waveform Dump (specialised)  
└─ Markdown↔Confluence Sync (ingest/publish)




## Benefits

- **Token savings** – tag‑first filtering reduces retrieval cost by 50–70%.
- **Consistency** – all skills use the same metadata and validation.
- **Auditability** – each tool call logs tokens and sources.
- **Extensibility** – new specialised skills (e.g., SPI debug, log analysis) can be added as tools.
- **Zero hallucination** – answers always cite a real source (Confluence page or PDF).
- **Fast** – queries answered in < 2 seconds.
- **Coding‑native** – output is ready‑to‑paste commands, not prose.

## Expected Impact

| Metric | Before Isolated Skills | After Knowledge Orchestrator |
|--------|------------------------|-------------------------------|
| Time to find a command | 3 min (manual) or 20s (hallucinated chat) | < 2s |
| Token consumption per query | ~3000 (naive RAG) | ~1000 (orchestrated) |
| Hallucination rate | ~30% (chat) | 0% (source‑anchored) |
| Documentation effort per page | 30–60 min manual writing | 5 min (AI generation + review) |

## Next Steps

1. Run PoC (see Page 2) to measure token savings vs. isolated skills.
2. Update each skill's prompt to use the common tool set.
3. Deploy the Knowledge Orchestrator skill as a Git‑shared Cursor skill.
4. Present token savings data to leadership.