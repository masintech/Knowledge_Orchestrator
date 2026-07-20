# How We Cut Retrieval Cost 90% Without an Embedding Model

*Tags first, BM25 second — and it got faster, not slower, the more we used it.*

We started with three Cursor skills. Knowledge Query didn't survive contact with the Orchestrator: once tag-first, BM25-ranked retrieval became the core of the system, a skill whose entire job was searching everything was pure duplication. We cut it.

What's left is leaner. Waveform Dump searches by folder instead of by meaning. Markdown↔Confluence Sync moves content back and forth without ever tagging it consistently. Both still pay the tax Knowledge Query used to pay: full-corpus search, no shared metadata, no way to tell a sourced answer from a guess.

The Knowledge Orchestrator removes that tax. Both skills, plus general Q&A itself, now share one retrieval layer: **tags first, BM25 second.**

## The design

Tags do the cheap, structural narrowing — if a question names a label we already track (`waveform`, `trigger`, `spi`), we filter to that slice of the knowledge base before anything else happens. BM25 does the precise part: ranking by exact term overlap inside that slice, which matters more than semantic "closeness" when the answer is a command string, a register name, or a unit like `200ns` or `1MΩ`. No embedding model, no vector index to keep in sync with Confluence syncs, no external API key — just two deterministic, auditable layers stacked on top of each other.

## What the PoC showed

We tested this against two groups of questions: ones where the query text contains a tracked tag keyword, and ones where it doesn't. **Token usage dropped by at least 90% in both groups** — this isn't a trick that only works when the question conveniently names its own category; the tag-first filter earns its keep even when we can't lean on it directly, because the fallback BM25 pass still only has to reason over a narrowed, ranked set instead of the entire markdown corpus.

Latency tells a more textured story. Questions that hit a tag ran **55% faster on average**. Questions with no tag match still ran **27% faster on average**, even though roughly half of those individual queries took longer than tag-filtered search would have — the BM25 fallback is scanning a wider net, and that cost is already priced into the 27%. Blended across both groups, the system ran **44% faster overall.**

## Why this matters beyond the numbers

Every isolated skill we run today burns tokens proportional to the size of the whole knowledge base, on every single query. That cost scales linearly with how much documentation we add — which means the more we invest in writing things down, the more expensive it gets to ask about them. The Orchestrator inverts that: the better our tagging discipline gets, the *cheaper* and *faster* retrieval becomes, and even without perfect tagging, BM25 fallback still beats brute-force search. It's a system that gets better the more we use it, not one that degrades under its own documentation.

It also closes gaps the current skills were never built to close: every answer cites a real source, every command gets validated against the actual knowledge base before it's shown to an engineer, and any inference beyond the literal source text is visibly flagged instead of blended in. That's the difference between a tool people double-check and a tool people trust.

## Five reasons this is bigger than a retrieval upgrade

1. **Easier knowledge sharing.** Tags are shared metadata, not per-skill folder conventions — a document tagged once is findable by every skill and every future tool, and the same tags round-trip as Confluence labels, so the knowledge base stays coherent whether someone's browsing Confluence or asking the Orchestrator.
2. **Easier for agentic AI to work with our knowledge.** Structured tags, deterministic ranking, and mandatory source citation are exactly the interface an agent needs — a system it can reason over reliably, instead of unstructured prose it has to guess at. Any new specialised skill plugs in as one more tool against the same layer, rather than reinventing its own search.
3. **Faster debugging.** An engineer mid-debug doesn't want to grep through Confluence or recall a command from memory — they want the exact, validated command for the situation in front of them. Tag-filtered, source-cited answers turn a multi-minute manual search into a lookup that fits inside a debugging session instead of interrupting it.
4. **Easier authorship.** The same infrastructure runs in reverse: an engineer can hand the Orchestrator rough notes from a debugging session or a test run, and ask it to draft a properly-tagged article for Confluence. Lowering the cost of writing things down is what keeps the knowledge base — and the system's own value — growing.
5. **Cheaper than the company LLM.** Tag-filtering and BM25 ranking answer most questions before a large model ever needs to see the full context — cheap and fast for routine lookups, and it leaves the company LLM's context budget for the reasoning work only it can do.

## What's already in motion

The corpus itself is growing. We're converting our PDF user guides into markdown with MarkIt so they can be tagged and indexed the same way the rest of the knowledge base is — and because the Orchestrator's cost doesn't scale with corpus size the way brute-force search does, adding a full team's worth of user guides makes the system more valuable without making it slower or more expensive to query. That's the opposite of how the old three-skill setup would have handled the same growth.

## The ask

The numbers are already in front of the team: at least 90% fewer tokens per query, 44% faster overall, no group left worse off. What's left is a prompt-and-script change, not a re-architecture — making this the default retrieval layer for both remaining skills instead of a proof of concept we keep re-justifying.
