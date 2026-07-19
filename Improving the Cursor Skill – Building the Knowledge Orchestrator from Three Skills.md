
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

### Step 2: Create the Shared Tools (Python Scripts)

Create these scripts in a `tools/` folder. Use the prompts below in Cursor's agent mode.

---

## Prompts to Paste into Cursor

### Prompt 1: Create `search_by_tag.py`
```

Write a Python script called search_by_tag.py that scans a configurable knowledge base directory (default ./knowledge/). It reads YAML frontmatter from each .md file, checks if the tags field (a list) contains the given tag (case‑insensitive). Accept --tag (required) and --query (optional, filters content). Output lines prefixed with FILE: and CONTENT: (first 500 characters). Log token counts using tiktoken (model gpt-4). Accept --maxresults (default 5). Use yaml and tiktoken libraries.

```

### Prompt 2: Create `search_all.py`
```

Write a Python script called search_all.py that uses sentence-transformers/all-MiniLM-L6-v2 and Chroma (or FAISS in‑memory) to perform semantic search over all markdown files in a given directory (default ./knowledge/). Accept a --query (required) and an optional --files parameter (comma‑separated list of file paths) to restrict the search. Output lines FILE:, CONTENT: (first 500 chars), SCORE:. Log token counts using tiktoken. Use --chroma flag to specify Chroma persistence directory.

```

### Prompt 3: Create `get_file_content.py`
```

Write a Python script that accepts a filename (relative path) and a --kbdir (default ./knowledge/). If the file exists, print its entire content with each line prefixed CONTENT:. If not, print ERROR: File not found. Accept a --validate flag that only checks existence and prints VALID or INVALID.

```

### Prompt 4: Create `validate.py`
```

Write a Python script that checks if a given command string (passed as argument) exists in any markdown file in the knowledge base (case‑insensitive exact match). If found, print VALID:

```

---

### Step 3: Update Each Skill's Prompt

#### A. Main Knowledge Orchestrator Skill Prompt

Copy this into your Cursor skill's prompt template:


You are the **Knowledge Orchestrator** – a unified agent that uses a knowledge base of markdown files. You have these tools:

- `search_by_tag.py --tag <label> [--query "optional text"]` – finds files with that tag. Output: FILE:, CONTENT:.
- `search_all.py --query "natural language" [--files "file1.md,file2.md"]` – vector search over given files (or all if omitted). Output: FILE:, CONTENT:, SCORE:.
- `get_file_content.py <filename>` – returns full content with CONTENT: prefix.
- `validate.py <text>` – checks if command exists; outputs VALID: or INVALID.

**Rules:**

1. Start with `search_by_tag` if the question mentions a label (e.g., waveform, dump, trigger). If no label is clear, ask the user.
2. After tag search, call `search_all` only on the resulting files. Never search the whole KB unless tag search returned zero.
3. For waveform‑specific questions, also consider the waveform dump script tool (if you add it as separate tool).
4. Validate every answer with `validate.py` before responding.
5. Cite the source: append (Source:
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


