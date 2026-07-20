# PoC: Knowledge Orchestrator Token Savings

## Method

Ten questions, split into two groups: those whose text names a tag we track (`waveform`, `trigger`, `spi`, …) and those that don't. Each question ran twice — once against the old isolated skills (full-corpus search, no tag filtering), once against the Knowledge Orchestrator's tag-first, BM25-second pipeline — with input and output tokens logged for every tool call, and latency measured end to end.

The point of splitting the set this way was to stress-test the design's weak spot on purpose: does tag-first filtering only pay off when a question conveniently names its own category, or does it hold up when there's nothing to filter on?

## Results

| | Tag-matched questions | No-tag questions | Blended |
|---|---|---|---|
| **Token savings** | ≥90% | ≥90% | ≥90% |
| **Latency** | 55% faster | 27% faster | 44% faster |
| **Source citation** | 100% | 100% | 100% |

The no-tag group is the honest number: with nothing to filter on, the BM25 fallback scans a wider set, and roughly half of those individual queries ran slower than a tag-hit would have. The 27% and 44% figures already have that penalty priced in — they aren't a best case.

## What it means

Token savings held in both groups. That's the result that matters most: the design doesn't depend on questions conveniently naming their own tag. Even on the no-tag path, reasoning over a BM25-ranked corpus beats reasoning over the raw thing every time.

Every answer, in both groups, cited a real source and passed validation before being shown.

## Where this leaves things

The PoC de-risked the one assumption the design depended on — that tag-first filtering wouldn't just be a party trick for well-labeled questions. It wasn't. That result is what turned this from a proposal into the default retrieval layer for both remaining skills.

See [`How We Cut Retrieval Cost 90% Without an Embedding Model.md`](./How%20We%20Cut%20Retrieval%20Cost%2090%25%20Without%20an%20Embedding%20Model.md) for the full case made from these numbers.
