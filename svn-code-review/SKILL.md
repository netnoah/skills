---
name: svn-code-review
description: Use when the user asks to review uncommitted code changes or specific SVN revision ranges in an SVN-managed project. Triggers on phrases like "review my changes", "code review", "审查代码", "review svn diff", "检查改动". Do NOT trigger for git-based projects or general code questions.
---

# SVN Code Review

Review uncommitted code changes or specific revision ranges in SVN-managed projects. Produces a severity-graded report (Critical / Important / Minor) with actionable fix suggestions.

**IMPORTANT:** This skill only works in SVN working copies. If the project uses git, use `superpowers:requesting-code-review` instead.

## Phase 1: Environment Detection

Before any review, verify SVN is available and the current directory is a working copy.

1. Run `svn --version` to confirm SVN CLI is available. If not found, report: "SVN CLI not found. Install TortoiseSVN or SVN command-line tools."
2. Check for `.svn/` directory in the current directory or any parent directory. If not found, report: "Not in an SVN working copy. Navigate to an SVN-managed directory."
3. Run `svn info` to verify connectivity. If it fails, report: "SVN connectivity issue. Check network or authentication."
4. Parse `svn status` output. If any file has status `C` (conflicted), warn: "Conflicted files detected. Resolve conflicts before review." and skip those files.

## Phase 2: Get Change List

Determine which files to review based on the review mode.

**If `-h` is specified:** Show the usage help below and stop. Do NOT proceed with any review phases.

```
Usage: /svn-code-review [options]

Options:
  -r N:M          Review changes between revision N and M
  --include PAT   Comma-separated glob patterns (replaces default extensions)
  --exclude PAT   Comma-separated glob patterns (removes from active list)
  --focus DIM     Comma-separated review dimensions: correctness, security,
                  performance, readability, conventions
  -h              Show this help message

Examples:
  /svn-code-review                              Review all uncommitted changes
  /svn-code-review -r 97200:97250               Review a revision range
  /svn-code-review --focus security             Security-focused review
  /svn-code-review --include "*.lua"            Review Lua files only
  /svn-code-review --exclude "*_test.lua"       Exclude test files
```

**Parse parameters from user input:**
- `-r N:M` → revision range mode
- `--include "pattern1,pattern2"` → comma-separated glob patterns that **replace** the entire default extension list
- `--exclude "pattern1,pattern2"` → comma-separated glob patterns **removed from** the active list (default or `--include`)
- `--focus "dim1,dim2"` → review only specified dimensions (valid: `correctness`, `security`, `performance`, `readability`, `conventions`)

**Default mode (uncommitted changes):**
1. Run `svn status` to get all changed files
2. For each entry, parse the status code and file path. Note: `svn status` output has two columns — first column is content status, second column is property status:
   - `M` in first column (content modified): Include — has diff
   - `A` in first column (added): Include — new file, read full content
   - `?` (untracked): Include only if it is a regular file (verify with `test -f`, not a directory), has a code extension, and read first 500 lines max
   - `D` (deleted): Skip
   - `C` (conflicted): Skip (warned in Phase 1)
   - `M` in second column only (e.g., ` M`, property-only change, no content change): Skip
3. Filter by code file extensions (unless overridden by `--include`/`--exclude`)

**Revision range mode:**
1. Run `svn diff -r N:M --summarize` to get changed files
2. Apply same filtering rules

**Code file extensions (default):**
`.cs`, `.lua`, `.js`, `.c`, `.cpp`, `.h`, `.hpp`, `.java`, `.py`, `.ts`, `.tsx`, `.go`, `.rs`, `.rb`, `.php`, `.swift`, `.kt`, `.sh`

**If no files match after filtering:** Report "No code changes found to review." and stop.

## Phase 3: Get Diff Content

Collect the actual changes for review.

1. Run `svn diff` (default mode) or `svn diff -r N:M` (revision range mode)
2. For new files (status `A` or `?`), read the full file content (max 500 lines for untracked files)
3. For each modified file, also read the full file content as additional context for the reviewer
4. Detect and skip binary files:
   - If diff output contains `Cannot display` or `Binary files`, skip that file
   - Optionally check `svn pg svn:mime-type <file>` for non-text MIME types
5. **Large diff handling:**
   - Count total diff lines
   - If > 3000 lines: split by file groups, each batch ≤ 1500 lines
   - A single file exceeding 1500 lines gets its own batch (no further splitting)
   - Review batches sequentially, combine into single report

## Phase 4: Review

Dispatch a review agent with the collected diff and file content.

Use the Agent tool with the following prompt. The text in angle brackets below are descriptive markers indicating where to insert collected content — they are not template variables:

<review-prompt>
You are a code reviewer. Review the following SVN changes for production readiness.

**Review Dimensions** (review all unless `--focus` is specified):
- Correctness: Logic errors, null pointers, boundary conditions, off-by-one errors
- Security: Injection, sensitive data exposure, hardcoded secrets
- Performance: Unnecessary loops, memory leaks, N+1 queries
- Readability: Naming, function length, code duplication, unclear logic
- Project conventions: Adherence to CLAUDE.md rules and project patterns

**Changes to review:**
[INSERT THE COLLECTED SVN DIFF OUTPUT HERE]

**Full file context:**
[INSERT THE FULL CONTENT OF CHANGED FILES HERE]

**Instructions:**
- For each issue found, provide: file path, line number, severity (Critical/Important/Minor), description, and a concrete fix suggestion
- Critical = will cause bugs or security vulnerabilities
- Important = should be fixed before commit, affects maintainability or performance
- Minor = nice to have improvements
- If the code looks good, say so — don't invent issues
- Focus on real problems, not style nits
- Consider the project context: this is a Unity + Lua game project
</review-prompt>

If diff is batched, run the review agent once per batch, then synthesize all findings into a single combined report (each batch reviews different files, so no deduplication needed).

## Phase 5: Output

Present the review results in this format:

```markdown
## SVN Code Review Report

**Review Mode**: Uncommitted changes | Revision range rN:rM
**Changed Files**: N files (+X, -Y lines)
**Review Date**: YYYY-MM-DD

### Critical (N)
- **file.ext:line** — Issue description
  Fix: Suggested fix

### Important (N)
- **file.ext:line** — Issue description
  Fix: Suggested fix

### Minor (N)
- **file.ext:line** — Issue description
  Fix: Suggested fix

### Summary
Overall: Looks Good | Has Concerns | Has Blockers
Key concerns: [summary of main issues]
```

**Overall verdict levels:**
- **Looks Good**: No Critical or Important issues
- **Has Concerns**: Important issues found, should address before commit
- **Has Blockers**: Critical issues found, must fix before commit

## Usage Examples

**Review all uncommitted changes:**
```
/svn-code-review
```

**Review a specific revision range:**
```
/svn-code-review -r 97200:97250
```

**Focus on security issues only:**
```
/svn-code-review --focus security
```

**Exclude test files and focus on performance:**
```
/svn-code-review --exclude "*_test.lua,*_test.cs" --focus performance
```

**Review Lua files only:**
```
/svn-code-review --include "*.lua"
```

## Red Flags

| Thought | Reality |
|---------|---------|
| "I'll just read the files manually" | The skill automates diff collection and provides structured review |
| "SVN diff output is the same as git diff" | SVN diff format differs; use svn-specific commands |
| "I can review without checking the working copy first" | Must verify SVN environment before running any review commands |
| "Untracked files don't matter" | New code files should be reviewed before adding to version control |
| "This skill works for git repos too" | No — use superpowers:requesting-code-review for git projects |
