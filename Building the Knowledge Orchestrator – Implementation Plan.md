# Implementation: Building the Knowledge Orchestrator

A brief account of what got built, for anyone reconstructing this system or building the next one on the same pattern.

## The shared contract

Every tool in the system honors the same conventions, so any one of them can be swapped, extended, or called by a new skill without surprises:

- **Tags live in frontmatter.** `tags: [waveform, trigger]` at the top of a markdown file. Untagged files are skipped gracefully, never treated as an error.
- **stdout is structured, never prose.** Lines are prefixed `FILE:`, `CONTENT:`, `SCORE:`, `VALID:`, `INVALID`, `NO_MATCHES`, or `ERROR:` — nothing else goes to stdout.
- **Token counts go to stderr**, logged on every call that reads file content — so cost is auditable without polluting the output a caller parses.
- **Failure is quiet, not fatal.** A search that finds nothing prints `NO_MATCHES` and exits cleanly; a hard failure prints `ERROR: <reason>`. No stack traces reach the caller.

## The tools

| Tool | Job |
|---|---|
| `backfill_tags.py` | One-off pass that infers tags for untagged files from folder/filename, previews by default, only writes with `--apply`, and never touches a file that already has tags. |
| `search_by_tag.py` | Matches frontmatter `tags:` against a requested label, optionally filtered further by query text. The first stage of every lookup. |
| `search_bm25.py` | Ranks by exact term overlap within the tag-filtered set — or the whole corpus, if tag search came back empty. The second stage. |
| `get_file_content.py` | Returns a file's full content, or checks its existence with `--validate`. |
| `validate.py` | Confirms a command string actually appears in the knowledge base before it's shown to anyone. |
| `waveform_dump.py` | Wraps the existing waveform dump logic behind the same tool contract as everything else. |

## The Orchestrator's rules

1. Start with `search_by_tag` when the question names a label; ask rather than guess when it doesn't.
2. Run `search_bm25` scoped to whatever `search_by_tag` returned — fall back to the full corpus only on `NO_MATCHES`.
3. For waveform questions, prefer `waveform_dump.py` directly.
4. Validate before answering, always.
5. Cite the source on every answer.
6. Keep inference visibly separate from sourced fact.
7. Keep answers short and terminal-ready.

## The two skills that remained

- **Waveform Dump** — unchanged in purpose, rebuilt on tags instead of folder paths.
- **Markdown ↔ Confluence Sync** — extended so `tags:` frontmatter and Confluence labels round-trip in both directions, upload and download.

Both call the same tools above rather than maintaining their own retrieval logic.
