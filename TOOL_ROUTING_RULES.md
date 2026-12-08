# Tool Routing Rules for File Operations

**Purpose**: Prevent file corruption and tool misuse through systematic tool selection  
**Created**: June 22, 2026  
**Version**: 0.1.2 (Draft)  
**Part of**: [AI Context Standard v0.10.1](AI_CONTEXT_STANDARD.md)

---

## Core Principle

**Before ANY file write operation, check file type and constraints.**

File corruption from wrong tool choice is:
- Silent (no error at write time)
- Destructive (UTF-8 BOM, JSON escaping failures)
- Recoverable only via git (if committed)

Prevention requires **explicit routing rules**, not memory or judgment under pressure.

---

## The Mandatory Pre-Write Checklist

Before calling ANY file editing tool (`replace_string_in_file`, `edit_notebook_file`, `edit_lines`, PowerShell commands), perform this check:

### Step 1: Identify File Type

```
file_extension = Path(file_path).suffix
```

### Step 2: Look Up Constraint

Use the table below.

### Step 3: Use Specified Tool

Do not use alternatives. Do not fall back to PowerShell.

---

## Tool Routing Table

| File Type | MUST USE | NEVER USE | Reason |
|-----------|----------|-----------|--------|
| `.ipynb` | `edit_notebook_file` (closed)<br>`aicEditNotebookCell` (open) | `replace_string_in_file`<br>PowerShell `Set-Content`<br>`WriteAllText` | JSON escaping mismatch<br>UTF-8 BOM injection |
| `.html` (duplicates) | `aic-edit-lines` (line numbers) | `replace_string_in_file` | "Multiple matches" error |
| `.py` (marimo) | `aic_tools.marimo_session` | Direct file edit during server run | Session cache desync |
| Any (duplicates) | `python -m aic_tools.edit_lines` | `replace_string_in_file` | Unambiguous line-based edit |
| `.md`, `.py`, `.ts` (unique content) | `replace_string_in_file` | PowerShell on Japanese Windows | cp932 garbling of UTF-8 |

---

## Extended Constraints

### Jupyter Notebooks (`.ipynb`)

**Problem**: 
- `.ipynb` files store cell source as JSON strings
- `replace_string_in_file` matches decoded text, but file has JSON escaping (`\"` vs `"`)
- Match always fails
- PowerShell fallback injects UTF-8 BOM → `JSONDecodeError` → VS Code "Failed to save"

**Correct Tools**:
1. **Notebook open in VS Code**: `aicEditNotebookCell(cellNumber=N, source="...")`
   - Writes to live document model
   - Markdown cells re-render automatically
2. **Notebook closed**: `edit_notebook_file(filePath, editType='edit', cellNumber, source)`
3. **Batch operations**: `python -m aic_tools.runcell` for execution + edit

**Reference**: [NOTEBOOK_CONVENTIONS.md](NOTEBOOK_CONVENTIONS.md) Convention 3

---

### HTML / Any File with Duplicate Content

**Problem**:
- `replace_string_in_file` requires unique match
- Files with duplicate sections (copy-paste, templates) cause "Multiple matches found" error
- Retrying with more context often fails (duplicates still exist)

**Correct Tools**:
1. **Line-based edit**: `python -m aic_tools.edit_lines <file> <start> <end> <content_file>`
   - Uses line numbers (1-indexed)
   - Unambiguous even with duplicates
   - Creates `.bak` backup automatically
2. **Deletion**: `python -m aic_tools.edit_lines <file> <start> <end> --delete`

**Install**: `pip install ai-context-tools`

---

### PowerShell on Japanese Windows

**Problem**:
- PowerShell 5.1 defaults to cp932 (Shift-JIS) encoding
- `Get-Content` / `.Replace()` / `Set-Content` on UTF-8 files:
  - Garbles multi-byte characters (–, Δ, Å, →, ×)
  - **Destructively consumes adjacent ASCII bytes** (irreversible without git)
- `Set-Content -Encoding utf8` injects UTF-8 BOM even for pure ASCII
  - `.ipynb` with BOM → `JSONDecodeError` → VS Code save failure

**Correct Tools**:
- `replace_string_in_file` (VS Code tool, UTF-8 safe)
- `edit_notebook_file` (for `.ipynb`)
- `aic-edit-lines` (for any file)
- Python `Path.write_text(..., encoding="utf-8")` (no BOM)

**NEVER**:
- `Get-Content` + `.Replace()` + `Set-Content`
- `[System.IO.File]::WriteAllText()` without explicit UTF-8 no-BOM

**Recovery from BOM**: `git checkout <file>`, then:
```python
p = Path("file.ipynb")
p.write_text(p.read_text(encoding="utf-8-sig"), encoding="utf-8")
```

---

## Edit-Tool Pitfalls and the Pre-Commit Diff Review

Found in long Windows sessions with an AI assistant (molass-researcher, molass-gui; ai-context-standard#1 and #2). The edit tool reports success whether or not the edit did what you meant, so the **diff is the only evidence**.

### Read the removed lines before every commit

An edit replaces a block by another block. When the replaced block overlaps a neighbouring statement and the new block does not repeat it, the neighbour disappears, and the edit still reports success. In molass-gui three edits meant to *add* a button silently removed `def _show_continuity(self):`, a `self._status_var = ...` assignment and three lines of a dialog module; the tests did not click the buttons, so both bugs reached the user and cost two rounds of reports.

**Rule**: before every commit read the **removed** lines, not only the added ones:

```powershell
git diff --numstat                      # deletions should match the intention (0 for a pure insertion)
git diff FILE | Select-String '^-[^-]'  # the removed lines of one file
```

An edit that was meant to add code should remove nothing. For a documentation edit that replaces a paragraph, every removed line should be one you meant to replace.

**For code that tests do not exercise** (GUI views, command-line wrappers) add a structural test that fails on this class of mistake. Example (molass-gui, `tests/test_view_commands.py`): parse each view with `ast` and check that every `command=self._x` and every `self._x(...)` call names a method defined in the class, and that every `self._attr` that is read is assigned somewhere.

### Edit-tool slips that cost retries

1. **`old_str` that ends on the first line of the next paragraph swallows it.** If `old_str` covers the end of a list item, a blank line and the first line of the following paragraph, and `new_str` does not repeat that line, the line is deleted (a CHANGELOG bullet header and a README heading were lost this way and noticed only later). End `old_str` on the last line that actually changes, or repeat the following line in `new_str`, and check the diff as above.
2. **The tool needs the exact text, including line breaks in the middle of a sentence.** Sources wrapped at about 150 characters broke several matches ("No match found"). View the lines first and copy the break.
3. **A `create` that reports failure may have created the file** (for example "missing path"). The retry then fails with "already exists" and the file on disk is the draft you meant to replace. After any reported failure of `create`, check with `Test-Path` or `view`; delete a file your own session wrote before re-creating it.
4. **An editor can lock a file for hours** (Windows error 1224, "operation cannot be performed on a file with a user-mapped section open"): open diff or preview tabs map the file, and the edit tool cannot write it until the tab is closed or VS Code is restarted. Retry occasionally, keep the text of the entry in a second place so nothing is lost, and ask the user to close the diff tab.

### A "stale" read right after an edit is usually a race of your own making

Tool calls in one batch run **concurrently**, not in list order. In every case investigated, the "stale grep / view after an edit" came from reading, in the same batch, something another call of that batch writes (the `edit`, or the script that wrote the file); the identical read in the **next** batch returned the new text. After `git mv` the same race produced "search paths skipped: file does not exist".

**Rule**: never read, in a batch, something another call of that batch writes; if a read contradicts what was just written, repeat it in a new batch (or with `Select-String`) **before concluding anything** — and never repeat the edit on the strength of the stale read.

### Progress of long commands and helpers

- `... | Select-Object -Last N` (and `| Out-String`) on a long or asynchronous command buffers **all** output until the process ends, so a running job looks silent; this is not a hang (see TERMINAL_CONVENTIONS Convention 3). For a job whose progress matters use `python -u` and a progress line on stdout, or write progress to a file and read the file.
- A helper that writes **side files** must be watched where it writes: a sharded runner once wrote its progress files into the folder of the library module, not the caller's, and a healthy run was killed because the caller's folder looked empty. Prefer helpers that use a work folder next to the calling script and print their progress (molass-researcher `shared/shards.py`).

### Renaming a concept: five kinds of places

A renamed concept (a function, a result key, a claim) has to be searched in **code, documentation, frozen data (JSON keys), notebooks and status records**, in every repository of the workspace. Frozen results must not be edited: decode old keys with a helper instead (molass-researcher `shared/result_keys.py`, `Recipe.from_legacy`). A small audit that lists the occurrences by repository and file kind, marking frozen data "do not edit", would help; none exists yet (candidate for `ai-context-tools`).

---

## Decision Flow

```
┌─────────────────────────────────┐
│ Before ANY file write operation │
└────────────┬────────────────────┘
             │
             ▼
      ┌──────────────┐
      │ File type?   │
      └──┬───┬───┬───┘
         │   │   │
    .ipynb │   │ other
         │   │   │
         │   │   └──────► replace_string_in_file
         │   │            (if unique content)
         │   │
         │   └─ .html / duplicates ──► aic-edit-lines
         │
         └─ Notebook open? ─┬─ Yes ──► aicEditNotebookCell
                            │
                            └─ No ───► edit_notebook_file
```

---

## Implementation Guidance

### For AI Assistants

**Commit to this workflow**:

1. When user requests file edit, FIRST extract file path
2. Check file extension
3. Look up constraint in Tool Routing Table
4. If constraint exists, use specified tool
5. If uncertain, search: `tool_search("edit <file_type> file")`
6. Document tool choice: "Using X because file is Y"

**When primary tool fails**:

1. DO NOT fall back to PowerShell
2. DO search for specialized tool: `tool_search("edit notebook")`, `tool_search("line edit")`
3. DO check this document
4. If no specialized tool found, ASK USER for guidance

**Self-check questions**:
- Did I check the file extension?
- Did I verify this tool is safe for this file type?
- Is there a constraint I'm ignoring?
- Am I choosing convenience over correctness?

---

### For Humans

**When setting up a new project**:

1. Reference this document in `.github/copilot-instructions.md`:
   ```markdown
   Read [TOOL_ROUTING_RULES.md](https://github.com/freesemt/ai-context-standard/blob/main/TOOL_ROUTING_RULES.md)
   before any file write operation.
   ```

2. Add project-specific constraints if needed:
   ```markdown
   | `.toml` (pyproject.toml) | `replace_string_in_file` | Manual edit during build | TOML parser may be running |
   ```

3. Store in user memory if AI frequently works on specific file types in your workspace

---

## Deferred Tool Loading (VS Code Agent Mode)

In VS Code Agent mode, many tools are **deferred** — they are not loaded into the agent's active tool set until explicitly requested via `tool_search`. Calling a deferred tool without first loading it causes a **silent hang** with no error message.

**Deferred tools that require `tool_search` first**:
- `aicEditNotebookCell`, `edit_notebook_file`, `aicReadLiveCellOutput`
- `aicRunCellAsync`, `aicListNotebookCells`, `aicKernelEval`
- `copilot_getNotebookSummary`, `run_notebook_cell`
- `github-pull-request_*`, `mcp_gitkraken_cli_*`

**Rule**: Before calling ANY tool with `aic`, `edit_notebook`, `copilot_get`, `run_notebook`, or `github-pull-request` in its name, call `tool_search` first:

```python
tool_search("read notebook cell output")   # → loads aicReadLiveCellOutput
tool_search("edit notebook cell")          # → loads aicEditNotebookCell
tool_search("list notebook cells")         # → loads aicListNotebookCells
```

**Symptom of violation**: The agent's response is sent but nothing happens. The chat appears to hang. The user must retry.

**Fallback when unsure**: Provide the code/content directly in the chat response instead of calling the tool. This avoids the dependency entirely.

---

## Updates

**Version 0.1.2** (December 8, 2026):
- Added "Edit-Tool Pitfalls and the Pre-Commit Diff Review": read the removed lines of the diff before every commit and a structural (AST) test for untested code (ai-context-standard#1); edit-tool slips, the same-batch race behind "stale" reads, progress of long commands and side files, renaming across places (ai-context-standard#2).

**Version 0.1.1** (July 14, 2026):
- Added "Deferred Tool Loading" section: rule for calling `tool_search` before deferred tools to prevent silent hangs

**Version 0.1.0** (June 22, 2026):
- Initial release
- Core routing table: `.ipynb`, `.html` duplicates, PowerShell hazards
- Added `aic-edit-lines` as canonical solution for duplicate-content problem
- Decision flow diagram

**Maintenance**: This document should be updated when:
- New file type constraints discovered through incidents
- New safe tools added to ecosystem (ai-context-tools, ai-context-vscode)
- Tool APIs change (VS Code, extensions)

---

## References

- [NOTEBOOK_CONVENTIONS.md](NOTEBOOK_CONVENTIONS.md) — Jupyter notebook workflow conventions
- [ai-context-tools](https://github.com/freesemt/ai-context-tools) — Python CLI utilities including `edit_lines`
- [ai-context-vscode](https://github.com/freesemt/ai-context-vscode) — VS Code extension providing `aicEditNotebookCell`, `aicReadLiveCellOutput`

---

**License**: MIT License — Part of the AI Context Standard ecosystem
