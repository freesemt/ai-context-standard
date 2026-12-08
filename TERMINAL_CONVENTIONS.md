# Terminal Conventions (Windows PowerShell)

**Purpose**: Avoid wasted round trips when an AI assistant runs `git` / `gh` and other native commands in a Windows PowerShell terminal  
**Created**: October 21, 2026  
**Version**: 0.2.0 (Draft)  
**Part of**: [AI Context Standard v0.10.3](AI_CONTEXT_STANDARD.md)

**Single source of truth.** Adopting repositories do **not** copy these rules; their `copilot-instructions.md` carries only a pointer (see [Adopting](#adopting-in-a-repository)).

**Read this when**: you are about to commit or push from a terminal, a `git` / `gh` command printed a red `NativeCommandError`, or you are about to write text to a file or an issue through PowerShell (Conventions 5-7).

Origin: AI-friendliness review of a molass-researcher session (2026-10). Related, documented elsewhere in the standard: [`git -C <path>` for multi-repo operations and `gh issue create --body-file`](AI_CONTEXT_STANDARD.md) ("Example: PowerShell Terminal"), and [non-ASCII file hazards (cp932, BOM)](TOOL_ROUTING_RULES.md).

---

## Convention 1 — A red `NativeCommandError` is not a failure

Windows PowerShell 5.1 wraps anything a native command writes to **stderr** as an error record, and the exit code may read 1. Git writes push / fetch / clone *progress* to stderr, and `gh` writes status lines such as `✓ Closed issue ...` there too.

```
git : To https://github.com/owner/repo.git           ← red NativeCommandError text
   8436af1..b50c3fa  main -> main                    ← this line is the result
```

**Rule**: judge success by the command's own result line (`a1b2c3d..e4f5a6b  main -> main`, `✓ Closed issue`) or by `git -C <repo> status -sb` (no `ahead` / `behind`). Do **not** retry because of the red text — a second push or a second `gh issue close` only adds noise.

## Convention 2 — Commit messages and issue bodies go through a file

`git commit -F -` fed from a here-string fails in this environment, and multi-line `-m` quoting is fragile.

**Rule**: write the message to a **fresh** file with the editor's file-creation tool (create tools refuse to overwrite, so use a new name per message), then:

```powershell
git -C C:\path\to\repo commit -F C:\path\to\message.txt
gh -R owner/repo issue create --title "..." --label enhancement --body-file C:\path\to\body.md
```

Keep trailers such as `Co-authored-by:` inside the message file.

## Convention 3 — Silence from `Select-Object -Last N` is expected

`| Select-Object -Last N` (and `| Out-String` on a long pipeline) prints nothing until the process ends. A long test run or build that looks silent is not hung; do not kill it. Use a generous `initial_wait`, or run it asynchronously and read the output when notified.

## Convention 4 — Tool calls in one batch run in parallel

When several tool calls are issued together they run concurrently. A call that **reads** an artifact (a PNG, a JSON file, a file written by a script) must be in a **later** batch than the call that **creates** it, otherwise it reads a stale or missing file.

## Convention 5 — Backticks in double-quoted strings are escape sequences

In a double-quoted PowerShell string a backtick starts an escape: `` `r `` is a carriage return, `` `n `` a line feed, `` `b `` a backspace, `` `t `` a tab. Text written through such a string loses characters **silently**. A Markdown table row written this way turned `` `recommend_decomposition_options()` `` into "CR + ecommend_..." and `` `bend` `` into "BS + end"; the file then held control characters, git treated it as **binary** (whole-file diffs), and it was committed twice before the diff was read.

**Rule**: never write file content, a commit message or an issue body through a double-quoted string that contains backticks. Use a **single-quoted here-string** (`@'` ... `'@`), the editor's create tool, or Python. Before committing text that was produced by a script, check for control characters (regex `[\x00-\x08\x0b\x0c\x0e-\x1f]`) and read `git diff --numstat` (see Convention 7).

## Convention 6 — Non-ASCII text through a PowerShell pipe becomes `?`

`@'...'@ | py -X utf8 -` and `... | gh ... --body-file -` encode the text with the console code page (cp932 on Japanese Windows): `▶`, `—`, `Å`, `Φ`, `×` become `?` **in the written file or the posted issue**, with no error.

**Rule**: keep piped scripts and piped bodies **ASCII**. For non-ASCII text write the script or the body to a UTF-8 file with the editor's create tool and pass the file (`py script.py`, `gh issue create --body-file body.md`). If a piped script must contain a non-ASCII character, write it as an escape (`"\u00d7"`) — the script stays ASCII and the file gets the right character. A replacement helper that requires **exactly one match** turns this silent damage into an error (the old text, which now contains `?`, matches nothing): prefer such a helper to ad-hoc string replacement.

## Convention 7 — Line endings: read the diff stat before you commit

With `core.autocrlf=true`, `git add` of a text file **stored with CRLF** normalises it to LF: a whole-file diff (379 lines for a 2-line change). The opposite also happens: one lone LF in a CRLF file makes git show the whole file as changed (635 lines for a one-line edit).

**Rule**: before committing run `git diff --numstat` (or `--stat`) and compare the changed-line count with what you meant to change; check how a file is stored with `git ls-files --eol <file>` (`i/` = index, `w/` = working tree; `i/crlf` means stored as CRLF) and add such a file with `git -c core.autocrlf=false add <file>`. Write text files with a tool that keeps the file's line ending (the editor tools, or a helper that detects the dominant ending), not with `Set-Content` / `Out-File`, which also add a UTF-8 BOM in Windows PowerShell 5.1.

## Convention 8 — Editor-tool failures to expect

The file-creation tool **fails when the parent folder does not exist**; if the folder is created in the same parallel batch the call fails (Convention 4). It reports only "Required" when its `path` argument is missing, and it refuses an existing path (the old file stays: use the edit tool or a new name). Create folders in their own call, and check that a created file exists before a later call relies on it.

## Convention 9 — A silent no-op is not a success: check the effect

Three commands in one session did nothing and printed nothing useful: `$table[$n]` on an `[ordered]@{}` whose keys are integers **indexes by position**, so the lookup returned `$null` and `gh issue close $n --comment $null` was a no-op; `gh issue close` has **no `--comment-file`** (the call failed quietly with output discarded); and `gh issue comment --body "...\"..."` loses text at an embedded double quote.

**Rule**: after a command with a side effect on another system (`gh issue close / comment`, `git push`), **read the state back** (`gh issue view N --json state,comments`, `git status -sb`) instead of trusting that no error appeared. Use a plain `@{}` hashtable (not `[ordered]`) for integer keys, post a body with `--body-file -` from an ASCII here-string, and close with a separate `gh issue close N`.

---

## Adopting in a repository

Add this to `.github/copilot-instructions.md` (next to the "Notebook workflow" section). Do not paste the conventions themselves:

```markdown
## Terminal conventions (Windows PowerShell)
Read [TERMINAL_CONVENTIONS.md v0.2.0](https://github.com/freesemt/ai-context-standard/blob/main/TERMINAL_CONVENTIONS.md) before committing or pushing from a terminal, and whenever a `git` / `gh` command prints a red `NativeCommandError` (usually not a failure).
```

When this document's version changes, the pointer's version number is the only thing to update in adopting repos.

---

## Version History

**v0.2.0** (December 8, 2026) — Five conventions added (molass-researcher sessions of 2026-12-01 and 2026-12-08; ai-context-standard#4): backticks in double-quoted strings, non-ASCII text through a pipe, line endings and the diff stat, editor-tool failures, and silent no-ops (read the state back).

**v0.1.0** (October 21, 2026) — Initial: four conventions (stderr progress is not failure, message files, buffered output, parallel tool batches).
