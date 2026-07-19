
# Improvement Plan: Building the Knowledge Orchestrator from  Three Skills

## Current Skills and What They Need

| Skill                        | Current Behaviour                      | What to Add for Orchestrator                                                                                    |
| ---------------------------- | -------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Knowledge Query**          | Searches all markdown                  | Add tag‑first filtering; use shared tools instead of direct file scan.                                          |
| **Waveform Dump**            | Searches waveform folder + runs script | Convert the folder‑based search to tag‑based (add `waveform` tag to files); keep the script as a separate tool. |
| **Markdown↔Confluence Sync** | Uploads/downloads markdown             | Add YAML frontmatter with tags during upload; update scraper to include tags during download.                   |

## Implementation Steps

### Step 1: Add YAML Frontmatter to All Existing Markdown Files

- The Confluence scraper must include `tags:` from Confluence labels.
- For existing files, write a small script to add frontmatter based on folder or filename patterns.

**Frontmatter schema:**
```yaml
---
tags: [waveform, trigger]
---
```
Files with no frontmatter or an empty `tags:` field are untagged — every tool must skip them gracefully rather than erroring.

**Prompt 0: Create `backfill_tags.py`**
```

Write a Python script called backfill_tags.py that scans a configurable knowledge base directory (default ./knowledge/) for .md files with no YAML frontmatter or no tags field. For each such file, infer one or more tags from its folder name and filename (e.g. a file under waveform/ or with "waveform" in its name gets the waveform tag). By default, only print a preview as FILE: <path> PROPOSED_TAGS: <tags> without writing anything. Only write frontmatter to files when run with --apply. Never overwrite an existing tags: field.

```

### Step 2: Create the Shared Tools (Python Scripts)

Create these scripts in a `tools/` folder. Use the prompts below in Cursor's agent mode.

---

## Prompts to Paste into Cursor

### Prompt 1: Create `search_by_tag.py`
```

Write a Python script called search_by_tag.py that scans a configurable knowledge base directory (default ./knowledge/). It reads YAML frontmatter from each .md file, checks if the tags field (a list) contains the given tag (case‑insensitive). Skip files with no frontmatter or no tags field. Accept --tag (required) and --query (optional, filters content). Output lines prefixed with FILE: and CONTENT: (first 500 characters); if no files match, print NO_MATCHES and nothing else. Log token counts to stderr as TOKENS: <n> using tiktoken (model gpt-4), keeping stdout limited to FILE:/CONTENT:/NO_MATCHES lines. Accept --maxresults (default 5). Use yaml and tiktoken libraries.

```

### Prompt 2: Create `search_all.py`
```

Write a Python script called search_all.py that uses sentence-transformers/all-MiniLM-L6-v2 and Chroma (or FAISS in‑memory) to perform semantic search over all markdown files in a given directory (default ./knowledge/). Accept a --query (required) and an optional --files parameter (comma‑separated list of file paths) to restrict the search. Output lines FILE:, CONTENT: (first 500 chars), SCORE:; if no results clear a relevance threshold, print NO_MATCHES and nothing else. Log token counts to stderr as TOKENS: <n> using tiktoken, keeping stdout limited to FILE:/CONTENT:/SCORE:/NO_MATCHES lines. Use --chroma flag to specify Chroma persistence directory.

```

### Prompt 3: Create `get_file_content.py`
```

Write a Python script that accepts a filename (relative path) and a --kbdir (default ./knowledge/). If the file exists, print its entire content with each line prefixed CONTENT:. If not, print ERROR: File not found. Accept a --validate flag that only checks existence and prints VALID or INVALID.

```

### Prompt 4: Create `validate.py`
```

Write a Python script that checks if a given command string (passed as argument) exists in any markdown file in the knowledge base (default ./knowledge/, override with --kbdir), case‑insensitive exact match after normalizing whitespace. If found, print VALID: <file>:<line>. If not found, print INVALID. Log token counts to stderr as TOKENS: <n> using tiktoken, keeping stdout limited to the VALID:/INVALID line.

```

### Prompt 5: Wrap the existing waveform dump script as a tool
```

Wrap our existing waveform dump script as waveform_dump.py in tools/, exposing the same arguments it already takes internally, so the orchestrator can call it like the other tools. On success, output lines prefixed CONTENT: with the generated dump command(s). On failure, print ERROR: <reason>. Log token counts to stderr as TOKENS: <n>, keeping stdout limited to CONTENT:/ERROR: lines.

```

---

### Step 3: Update Each Skill's Prompt

#### A. Main Knowledge Orchestrator Skill Prompt

Copy this into your Cursor skill's prompt template:


You are the **Knowledge Orchestrator** – a unified agent that uses a knowledge base of markdown files. You have these tools:

- `search_by_tag.py --tag <label> [--query "optional text"]` – finds files with that tag. Output: FILE:, CONTENT:, or NO_MATCHES.
- `search_all.py --query "natural language" [--files "file1.md,file2.md"]` – vector search over given files (or all if omitted). Output: FILE:, CONTENT:, SCORE:, or NO_MATCHES.
- `get_file_content.py <filename>` – returns full content with CONTENT: prefix, or ERROR: File not found.
- `validate.py <text>` – checks if command exists; outputs VALID: <file>:<line> or INVALID.
- `waveform_dump.py <args>` – generates waveform dump commands; outputs CONTENT: or ERROR:.

**Rules:**

1. Start with `search_by_tag` if the question mentions a label (e.g., waveform, dump, trigger). If no label is clear, ask the user.
2. After tag search, call `search_all` only on the resulting files. Never search the whole KB unless tag search returned NO_MATCHES.
3. For waveform‑specific questions, call `waveform_dump.py` directly instead of (or in addition to) `search_all`.
4. Validate every answer with `validate.py` before responding.
5. Cite the source: append `(Source: <filename>)` to every answer.
6. Separate inferences: if you suggest something beyond the exact found text, put it after --- with: _Based on limited information, the following suggestion is very likely but not guaranteed:_
7. Keep answers concise – ready for terminal use.
8. Log all tool calls (built into scripts).



#### B. Markdown↔Confluence Sync Skill Prompt (update only)

Add this instruction to the existing prompt:
```

When converting markdown to Confluence, read the YAML frontmatter `tags:` field and insert them as Confluence labels. When downloading from Confluence, add those labels to the frontmatter tags.

```

---

### Step 4: Run the PoC

1. Update the three skills' prompts with the orchestrator rules.
2. Run the 10‑question test.
3. Collect token logs and compare.

## Expected Outcome

- Your three skills now share a common tag‑based retrieval layer.
- Token usage drops by ~70%.
- Answers are consistently sourced and validated.
- New specialised skills can be added as simply another tool in the orchestrator.


