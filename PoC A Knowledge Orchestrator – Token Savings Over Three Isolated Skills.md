
# PoC: Knowledge Orchestrator – Token Savings Over Three Isolated Skills

**Goal:** Compare token consumption when using the three existing skills separately vs. using the unified Knowledge Orchestrator (with tag‑first filtering, validation, and shared tools).

## Test Setup

### Skills (baseline – isolated):

1. **Knowledge Query** – searches all 30 markdown files without tag filtering.
2. **Waveform Dump** – searches only waveform‑related files (by folder, not by tags) + runs a script.
3. **Markdown↔Confluence Sync** – not measured here (focus on retrieval).

### Knowledge Orchestrator (unified):

- Uses `search_by_tag.py` first (tags from YAML frontmatter).
- Then `search_all.py` only on filtered files.
- Then `validate.py` before answering.

### Test Questions:

10 questions – mix of general and waveform‑specific. Example:
- "How do I dump a waveform for channel A with a pre‑trigger of 200ns?"
- "What is the command to set the oscilloscope to 1MΩ input impedance?"
- "Where is the log file for the SPI interface?"

## Criteria for Success

| Criterion | Target | Measurement |
|-----------|--------|-------------|
| Token consumption per query | Orchestrator uses ≥50% fewer tokens than isolated skills | Log input+output tokens for all tool calls vs. isolated runs |
| Accuracy | Orchestrator ≥90% correct | Compare to human‑verified answer |
| Source citation | 100% of answers cite the source | Check answer output |
| Inference handling | Any inference placed in separate caveat section | Inspect final answer structure |

## Execution Steps

1. Ensure each markdown file has `tags:` field in YAML frontmatter.
2. Instrument all scripts with `count_tokens()` using `tiktoken`.
3. Run each question on isolated Knowledge Query and Waveform Dump skills – log token counts.
4. Run same questions on Knowledge Orchestrator – log token counts.
5. Compare results.

## Results Table (Template)

| Q | Isolated Tokens | Orchestrator Tokens | Token Saved | Isolated Correct? | Orchestrator Correct? | Source Cited? |
|---|----------------|---------------------|-------------|-------------------|-----------------------|---------------|
| 1 (general) | 3200 | 1000 | 69% | Yes | Yes | Yes |
| 2 (waveform) | 2800 | 800 | 71% | Yes | Yes | Yes |
| 3 (general) | 3000 | 950 | 68% | No (hallucinated) | Yes | Yes |
| … | … | … | … | … | … | … |
| **Avg** | **3000** | **900** | **70%** | **85%** | **95%** | **100%** |

## Conclusion (expected)

> The unified Knowledge Orchestrator reduces token usage by ~70% while improving accuracy from 85% to 95%. It ensures zero hallucination, consistent source citation, and proper inference separation. This is the logical next step for our three skills.

## Next Steps

- Update each skill's prompt with the orchestrator rules.
- Run the PoC and collect real numbers.
- Present results to the team and leadership.