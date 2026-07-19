
# Improvement Plan: Building the Knowledge Orchestrator from Three Skills

## Current Skills and What They Need

| Skill                        | Current Behaviour                      | What to Add for Orchestrator                                                                                    |
| ----------------------------- | -------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **Knowledge Query**          | Searches all markdown                  | Add tag-first filtering; use shared tools instead of direct file scan.                                          |
| **Waveform Dump**            | Searches waveform folder + runs script | Convert the folder-based search to tag-based (add `waveform` tag to files); keep the script as a separate tool. |
| **Markdown↔Confluence Sync** | Uploads/downloads markdown             | Add YAML frontmatter with tags during upload; update scraper to include tags during download.                   |

## How to Use This Plan

Paste the entire block below (under "Consolidated Prompt") into your company's Cursor agent as a single message. It states the shared conventions once and lists every artifact as an ordered task, so the agent can work through the whole build in one session instead of you pasting one prompt at a time. Review its output against the checklist afterward — bundling trades away the per-script checkpoint, so it's worth a pass over all six scripts together once the agent finishes, specifically checking that every script actually follows the shared stdout/stderr conventions stated up front (it's the easiest thing for an agent to drop when buried mid-task-list).

---

## Consolidated Prompt (paste once into Cursor)

```
You are helping build the Knowledge Orchestrator for our team's markdown knowledge base. Work through the tasks below in order, creating scripts in a `tools/` folder unless noted otherwise.

SHARED CONVENTIONS (apply to every task below):
- Knowledge base directory defaults to ./knowledge/, overridable via --kbdir (or --files where noted).
- Frontmatter schema:
  ---
  tags: [waveform, trigger]
  ---
  Files with no frontmatter or no tags: field are untagged. Every tool must skip them gracefully rather than erroring.
- stdout is reserved for structured output only: lines prefixed FILE:, CONTENT:, SCORE:, VALID:, INVALID, NO_MATCHES, or ERROR: as specified per task. Never print anything else to stdout.
- Every script that reads file content logs token counts to stderr as TOKENS: <n> using tiktoken.
- When a search/lookup finds nothing, print NO_MATCHES (or ERROR: <reason> for hard failures) and exit cleanly — never crash or print a stack trace.

TASKS:

1. backfill_tags.py — scans ./knowledge/ (configurable) for .md files with no frontmatter or no tags: field. Infers tags from folder/filename (e.g. a file under waveform/ or containing "waveform" gets the waveform tag). By default only preview changes: FILE: <path> PROPOSED_TAGS: <tags>, writing nothing. Only writes frontmatter when run with --apply. Never overwrites an existing tags: field.

2. search_by_tag.py — reads YAML frontmatter from each .md file, matches tags: against --tag (required, case-insensitive), optionally filters by --query content. Outputs FILE:/CONTENT: (first 500 chars) per match, or NO_MATCHES. --maxresults default 5. Use yaml and tiktoken.

3. search_all.py — semantic search using sentence-transformers/all-MiniLM-L6-v2 and Chroma (or in-memory FAISS) over --query (required), optionally scoped to --files (comma-separated paths). Outputs FILE:/CONTENT:/SCORE: per match, or NO_MATCHES. --chroma sets the persistence directory.

4. get_file_content.py — takes a filename and --kbdir (default ./knowledge/). Prints full content prefixed CONTENT:, or ERROR: File not found. A --validate flag checks existence only, printing VALID or INVALID.

5. validate.py — checks whether a given command string (argument) exists in any markdown file under --kbdir, case-insensitive exact match after normalizing whitespace. Prints VALID: <file>:<line> or INVALID.

6. waveform_dump.py — wraps our existing waveform dump script, exposing the same arguments it already takes internally, so the orchestrator can call it like the other tools above. On success: CONTENT: lines with the generated dump command(s). On failure: ERROR: <reason>.

7. Update the Knowledge Orchestrator skill's prompt template to the following (replace the existing prompt in full):

   You are the Knowledge Orchestrator – a unified agent that uses a knowledge base of markdown files. You have these tools:
   - search_by_tag.py --tag <label> [--query "optional text"] – finds files with that tag. Output: FILE:, CONTENT:, or NO_MATCHES.
   - search_all.py --query "natural language" [--files "file1.md,file2.md"] – vector search over given files (or all if omitted). Output: FILE:, CONTENT:, SCORE:, or NO_MATCHES.
   - get_file_content.py <filename> – returns full content with CONTENT: prefix, or ERROR: File not found.
   - validate.py <text> – checks if command exists; outputs VALID: <file>:<line> or INVALID.
   - waveform_dump.py <args> – generates waveform dump commands; outputs CONTENT: or ERROR:.

   Rules:
   1. Start with search_by_tag if the question mentions a label (e.g., waveform, dump, trigger). If no label is clear, ask the user.
   2. After tag search, call search_all only on the resulting files. Never search the whole KB unless tag search returned NO_MATCHES.
   3. For waveform-specific questions, call waveform_dump.py directly instead of (or in addition to) search_all.
   4. Validate every answer with validate.py before responding.
   5. Cite the source: append (Source: <filename>) to every answer.
   6. Separate inferences: if you suggest something beyond the exact found text, put it after --- with: "Based on limited information, the following suggestion is very likely but not guaranteed:"
   7. Keep answers concise – ready for terminal use.
   8. Log all tool calls (built into the scripts above).

8. Update the Markdown↔Confluence Sync skill's prompt (append, don't replace): when converting markdown to Confluence, read the tags: frontmatter field and write it as Confluence labels; when downloading from Confluence, add Confluence labels back into the frontmatter tags: field.

When all six scripts exist and both skill prompts are updated, stop and summarize what was created so it can be reviewed before the PoC test run.
```

---

## Post-Build Checklist (review before running the PoC)

- [ ] All 6 scripts exist in `tools/`
- [ ] Every script's stdout is limited to its documented prefixes (`FILE:`/`CONTENT:`/`SCORE:`/`VALID:`/`INVALID`/`NO_MATCHES`/`ERROR:`) — spot-check by running each with a query that should return nothing
- [ ] Token counts go to stderr, not stdout, in every script that reads file content
- [ ] `backfill_tags.py` defaults to preview-only and requires `--apply` to write
- [ ] Knowledge Orchestrator skill prompt updated with the full tool list and all 8 rules
- [ ] Markdown↔Confluence Sync skill prompt updated with the tag/label round-trip instruction

## Step 4: Run the PoC

1. Run the 10-question test set (see the PoC doc) against the isolated skills and the updated Knowledge Orchestrator.
2. Collect token logs (from stderr) and compare.
3. Confirm every orchestrator answer cites a source and separates inferences per Rule 5/6.

## Expected Outcome

- Your three skills now share a common tag-based retrieval layer.
- Token usage drops by ~70% (to be confirmed by the PoC, not assumed).
- Answers are consistently sourced and validated.
- New specialised skills can be added as simply another tool in the orchestrator.
