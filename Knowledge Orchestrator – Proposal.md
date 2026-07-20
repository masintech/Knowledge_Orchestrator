# Proposal: Knowledge Orchestrator

## The problem

Our team's knowledge lived as markdown, synced from Confluence, and three separate Cursor skills sat on top of it: one for general questions, one for waveform-specific dump commands, one for pushing content back and forth to Confluence. Each searched the knowledge base its own way. None of them shared metadata, none validated their answers, and none distinguished a sourced fact from a plausible guess.

The cost of that isolation was structural, not cosmetic: every query paid for the size of the *entire* corpus, so the more we documented, the more expensive it became to ask about any of it.

## The idea

Give every skill the same two-stage retrieval layer instead of letting each one search alone:

1. **Tags first.** YAML frontmatter, sourced from Confluence labels, narrows the search to a relevant slice of the knowledge base before anything else runs.
2. **BM25 second.** Within that slice, rank by exact term overlap — the right tool when the answer is a command string, a register name, or a unit like `200ns`, not a fuzzy paraphrase.

No embedding model, no vector index to keep synced with Confluence, no external API key. Two deterministic, inspectable steps.

On top of that: every answer is validated against the corpus before it's shown, every answer cites its source, and anything beyond the literal source text is set apart as an explicit inference rather than folded into the answer.

## What it replaced

General Q&A used to be its own skill. It didn't survive the redesign — once tag-first retrieval became the shared core, a skill whose entire job was "search everything" was pure duplication, so it was retired in favor of routing general questions through the Orchestrator core directly. What remains as distinct skills are the ones with real specialised behavior:

- **Waveform Dump** — generates dump commands from waveform-tagged documentation.
- **Markdown ↔ Confluence Sync** — keeps markdown and Confluence in sync, tags included.

Both now sit on the same retrieval layer instead of maintaining their own.

## Why this is bigger than retrieval

The tag layer isn't just a search filter — it's shared vocabulary. The same tags a document carries for search purposes are the labels that round-trip to Confluence, which means tagging a page once makes it findable by every skill and every future tool, not just whichever skill happened to index it. New specialised capability — SPI debugging, log analysis, whatever comes next — plugs in as one more tool against this shared layer instead of reinventing its own search from scratch.

## Next

See [`Building the Knowledge Orchestrator – Implementation Plan.md`](./Building%20the%20Knowledge%20Orchestrator%20%E2%80%93%20Implementation%20Plan.md) for how this was built, and [`PoC – Knowledge Orchestrator Token Savings.md`](./PoC%20%E2%80%93%20Knowledge%20Orchestrator%20Token%20Savings.md) for how it was measured.
