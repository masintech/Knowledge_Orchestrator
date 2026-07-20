# Knowledge Orchestrator

Inspired by [Most Developers Get Agentic RAG Wrong](https://www.youtube.com/watch?v=K6wpRkJrcpM).

An archived design record: how our team turned a scattered markdown knowledge base and a handful of one-off Cursor skills into a single shared retrieval layer — tags first, BM25 second, every answer sourced and validated.

## Not just RAG

Retrieval-augmented generation usually means one thing: embed everything, search by vector similarity, hope the answer is in the top-k chunks. The Knowledge Orchestrator is a different shape of system:

- **Retrieval is deterministic, not probabilistic.** Tags narrow the search space structurally; BM25 ranks by exact term overlap inside that slice. No embedding model, no vector index, nothing to keep in sync — and no guessing why a result did or didn't surface.
- **It closes the loop, not just the query.** The same tag layer that powers search also round-trips as Confluence labels, so writing, tagging, syncing, and querying all reinforce one shared metadata layer instead of drifting apart.
- **It knows what it doesn't know.** Every answer is validated against the corpus and cites its source; anything beyond the literal source text is flagged as inference, never blended in.
- **It gets cheaper as it grows.** Cost scales with tag discipline, not corpus size — the opposite of brute-force search, where every new page you write makes every future query more expensive.

That combination — structured metadata, deterministic ranking, validation, and a authoring loop that feeds back into the same system — is what makes this an orchestration layer, not a chatbot bolted onto a search index.

## Read in this order

| Doc | What it answers |
|---|---|
| [`How We Cut Retrieval Cost 90% Without an Embedding Model.md`](./How%20We%20Cut%20Retrieval%20Cost%2090%25%20Without%20an%20Embedding%20Model.md) | Why this matters, told with the real results — start here. |
| [`Knowledge Orchestrator – Proposal.md`](./Knowledge%20Orchestrator%20%E2%80%93%20Proposal.md) | The original problem and the design that solved it. |
| [`Building the Knowledge Orchestrator – Implementation Plan.md`](./Building%20the%20Knowledge%20Orchestrator%20%E2%80%93%20Implementation%20Plan.md) | The shared tools and conventions that make the design real. |
| [`PoC – Knowledge Orchestrator Token Savings.md`](./PoC%20%E2%80%93%20Knowledge%20Orchestrator%20Token%20Savings.md) | How it was measured, and what the numbers were. |

## Origin note

This started as three isolated Cursor skills — general Q&A, a waveform-specific tool, and a Confluence sync. General Q&A didn't survive: once tag-first retrieval became the core of the system, a skill that just searched everything was pure duplication. What's documented here is what came after.
