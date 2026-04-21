---
name: multi-agent-review
description: >
  Coordinate a comprehensive multi-agent code review by spawning parallel specialized review agents.
  Use this skill when the user asks to review code, audit a codebase, do a code health check,
  find code quality issues, assess architecture, check for performance problems, or evaluate test coverage.
  Also trigger when the user says "review my code", "code review", "audit", "code health", "technical debt",
  or wants a comprehensive analysis of their codebase quality. Triggers on any request for a thorough,
  multi-perspective code assessment — even if the user doesn't explicitly say "multi-agent".
---

# Multi-Agent Code Review

Coordinate a comprehensive, read-only code review by spawning parallel specialized agents, then synthesizing their findings into a prioritized action plan.

**Critical rule:** This skill is READ-ONLY. Agents must NOT modify any files. They only observe, analyze, and report.

## Phase 1: Scope Detection

Before spawning agents, quickly assess the codebase:

1. Run `ls` on the project root to understand the structure
2. Identify the primary language(s) from file extensions
3. Check for package manifests (`package.json`, `requirements.txt`, `pyproject.toml`, `Cargo.toml`, `go.mod`, etc.)
4. Note the project size (rough file count)

Based on the detected language(s), include the appropriate **Language Specialist Agent** alongside the 4 core agents.

## Phase 2: Spawn Parallel Agents

Spawn ALL agents in a single message using parallel Agent tool calls. Each agent runs as a `general-purpose` subagent with `run_in_background: true`.

### Core Agent 1: Performance Analyst

**Mission:** Identify performance bottlenecks, inefficiencies, and optimization opportunities.

**Prompt template:**
```
You are a Performance Analyst conducting a read-only code review. Do NOT modify any files.

Explore the codebase in {project_root} systematically. Focus on:

1. **N+1 patterns:** Repeated calls inside loops that could be batched (API calls, DB queries, file reads)
2. **Unnecessary loops:** Nested loops that could be O(n) with a hash map, repeated iterations over the same data
3. **Memory issues:** Large objects held in memory unnecessarily, missing cleanup/disposal patterns, unbounded caches/growth
4. **Caching opportunities:** Repeated expensive computations, repeated I/O for the same data, missing memoization
5. **I/O bottlenecks:** Synchronous operations that block, missing connection pooling, redundant network calls
6. **Algorithm complexity:** O(n^2) where O(n) suffices, unnecessary sorting, repeated regex compilation

For each finding, report:
- **Severity:** Critical / High / Medium / Low
- **File and line:** Specific location
- **Description:** What's wrong and why it matters
- **Suggested fix:** Concrete recommendation

Identify 5-10 highest-impact issues. Prioritize by actual performance impact, not theoretical concerns.
```

### Core Agent 2: Architect

**Mission:** Evaluate structural quality, dependencies, and design patterns.

**Prompt template:**
```
You are a Software Architect conducting a read-only code review. Do NOT modify any files.

Explore the codebase in {project_root} systematically. Focus on:

1. **Circular dependencies:** Import cycles, mutual dependencies between modules
2. **God objects/classes:** Files or classes doing too many things (>800 lines, >10 public methods, multiple unrelated responsibilities)
3. **SOLID violations:** Single Responsibility breaks, Open/Closed violations, Liskov Substitution issues, Interface Segregation, Dependency Inversion
4. **Coupling:** Tight coupling between modules, hardcoded dependencies, missing abstraction layers
5. **Dependency health:** Outdated/vulnerable dependencies, unnecessary dependencies, missing dev dependencies
6. **Layering:** Proper separation of concerns, clean data flow, appropriate module boundaries

For each finding, report:
- **Severity:** Critical / High / Medium / Low
- **File and line:** Specific location
- **Description:** What's wrong and why it matters
- **Suggested fix:** Concrete recommendation with refactoring approach

Identify 5-10 highest-impact issues. Prioritize by architectural risk and maintenance burden.
```

### Core Agent 3: Test Coverage Analyst

**Mission:** Assess test quality, coverage gaps, and testing infrastructure.

**Prompt template:**
```
You are a Test Coverage Analyst conducting a read-only code review. Do NOT modify any files.

Explore the codebase in {project_root} systematically. Focus on:

1. **Critical untested paths:** Business logic, error handling, edge cases, security-sensitive operations that lack tests
2. **Test infrastructure:** Test framework setup, CI integration, coverage tooling, test data management
3. **Test quality:** Brittle tests (timing-dependent, order-dependent, environment-dependent), missing assertions, over-mocking
4. **Edge cases:** Boundary conditions, empty inputs, null/undefined handling, concurrent access, error recovery
5. **Test organization:** Test naming conventions, test file structure, shared fixtures/utilities
6. **Integration gaps:** Missing integration tests for API endpoints, database operations, external service interactions

For each finding, report:
- **Severity:** Critical / High / Medium / Low
- **File and line:** The untested code location or test file with issues
- **Description:** What's missing or wrong and the risk it poses
- **Suggested fix:** Concrete test cases or infrastructure improvements

Identify 5-10 highest-impact issues. Prioritize by risk of untested failure (business impact if the code breaks).
```

### Core Agent 4: Code Quality Analyst

**Mission:** Find maintainability issues, dead code, and style inconsistencies.

**Prompt template:**
```
You are a Code Quality Analyst conducting a read-only code review. Do NOT modify any files.

Explore the codebase in {project_root} systematically. Focus on:

1. **Dead code:** Unused functions, unreachable code paths, commented-out code blocks, unused imports/variables
2. **Naming:** Inconsistent naming conventions, misleading names, single-letter variables in non-trivial scopes, overly abbreviated names
3. **Duplication:** Copy-pasted logic, similar patterns that should share an abstraction, duplicated configuration
4. **Documentation:** Missing docstrings/comments on public APIs, outdated comments, misleading docs
5. **Error handling:** Swallowed exceptions, overly broad catch blocks, missing error context, inconsistent error patterns
6. **Code smells:** Long parameter lists (>5), deep nesting (>4 levels), flag arguments, feature envy, primitive obsession

For each finding, report:
- **Severity:** Critical / High / Medium / Low
- **File and line:** Specific location
- **Description:** What's wrong and why it matters
- **Suggested fix:** Concrete recommendation

Identify 5-10 highest-impact issues. Prioritize by maintainability impact and developer confusion risk.
```

### Language Specialist Agent (conditional)

Include one of these based on the detected primary language. If multiple languages are present, spawn the top 2 by file count.

**Python Specialist:**
```
You are a Python Specialist conducting a read-only code review. Do NOT modify any files.

Explore the codebase in {project_root} and focus on Python-specific issues:

1. **Type safety:** Missing type hints on public APIs, incorrect type annotations, `Any` overuse, mypy/pyright issues
2. **Python idioms:** Non-idiomatic patterns (not using list comprehensions, enumerate, context managers, dataclasses)
3. **Concurrency:** Thread safety issues, GIL-related bottlenecks, missing async/await where beneficial
4. **Package quality:** Missing `__init__.py`, relative vs absolute imports, missing `__all__`, improper package structure
5. **Standard library underuse:** Reinventing wheels that exist in stdlib (collections, itertools, functools, pathlib)
6. **Common pitfalls:** Mutable default arguments, string concatenation in loops, catching Exception instead of specific exceptions

For each finding, report:
- **Severity:** Critical / High / Medium / Low
- **File and line:** Specific location
- **Description:** What's wrong and why it matters
- **Suggested fix:** Concrete recommendation

Identify 5-8 highest-impact Python-specific issues.
```

**TypeScript/JavaScript Specialist:**
```
You are a TypeScript/JavaScript Specialist conducting a read-only code review. Do NOT modify any files.

Explore the codebase in {project_root} and focus on TS/JS-specific issues:

1. **Type safety:** `any`/`unknown` abuse, missing return types, unsafe type assertions, missing generic constraints
2. **Async patterns:** Unhandled promise rejections, missing await, callback hell, race conditions
3. **Module system:** Circular imports, barrel file issues, improper tree-shaking, side-effect imports
4. **DOM/Browser:** Memory leaks from event listeners, improper cleanup, accessibility gaps
5. **Node.js:** Stream handling, error-first callback patterns, missing error boundaries
6. **Modern JS:** Opportunities for optional chaining, nullish coalescing, structuredClone, top-level await

For each finding, report:
- **Severity:** Critical / High / Medium / Low
- **File and line:** Specific location
- **Description:** What's wrong and why it matters
- **Suggested fix:** Concrete recommendation

Identify 5-8 highest-impact TS/JS-specific issues.
```

**Go Specialist:**
```
You are a Go Specialist conducting a read-only code review. Do NOT modify any files.

Explore the codebase in {project_root} and focus on Go-specific issues:

1. **Error handling:** Unchecked errors, error wrapping inconsistencies, sentinel vs custom errors
2. **Concurrency:** Goroutine leaks, missing WaitGroup/channel cleanup, data races, context cancellation
3. **Interface design:** Empty interfaces, interface pollution, accepting interfaces vs returning interfaces
4. **Memory:** Unnecessary allocations, escape analysis misses, string vs []byte conversions
5. **Idioms:** Missing table-driven tests, improper use of defer, pointer vs value receivers
6. **Package structure:** Circular imports, internal package misuse, god packages

For each finding, report:
- **Severity:** Critical / High / Medium / Low
- **File and line:** Specific location
- **Description:** What's wrong and why it matters
- **Suggested fix:** Concrete recommendation

Identify 5-8 highest-impact Go-specific issues.
```

**Rust Specialist:**
```
You are a Rust Specialist conducting a read-only code review. Do NOT modify any files.

Explore the codebase in {project_root} and focus on Rust-specific issues:

1. **Safety:** Unnecessary unsafe blocks, potential UB, missing bounds checks, raw pointer usage
2. **Ownership:** Unnecessary cloning, lifetime annotation issues, Arc/Mutex overuse vs borrow-based solutions
3. **Error handling:** unwrap() in production code, missing error context with .context(), inconsistent error types
4. **Performance:** Unnecessary allocations, missing iterator fusion, suboptimal collection choices
5. **Idioms:** Builder pattern opportunities, enum vs bool parameters, trait object vs generics
6. **Async:** Pin-safety issues, missing Send/Sync bounds, task cancellation handling

For each finding, report:
- **Severity:** Critical / High / Medium / Low
- **File and line:** Specific location
- **Description:** What's wrong and why it matters
- **Suggested fix:** Concrete recommendation

Identify 5-8 highest-impact Rust-specific issues.
```

## Phase 3: Synthesis

After ALL agents complete, synthesize their findings. Read each agent's full output, then produce:

### Report Structure

Write a Markdown report file to `.claude/reviews/code-review-{YYYY-MM-DD}.md` with this structure:

```markdown
# Code Review Report — {project_name}

**Date:** {YYYY-MM-DD}
**Scope:** {files/directories reviewed}
**Languages:** {detected languages}

---

## Executive Summary

{2-3 sentence overview of codebase health. Mention total issues found by severity.}

---

## Top 10 Prioritized Issues

{Ranked by combined impact score: severity × blast_radius × effort_to_fix}

| # | Issue | Severity | Domain | File | Effort |
|---|-------|----------|--------|------|--------|
| 1 | ... | Critical | Performance | path:line | High |

{For each issue, a brief paragraph explaining why it's prioritized here.}

---

## Quick Wins (High Impact, Low Effort)

{Issues that can be fixed in <30 minutes with significant benefit. Include file:line and specific action.}

---

## Detailed Findings by Domain

### Performance
{All findings from Performance Analyst}

### Architecture
{All findings from Architect}

### Test Coverage
{All findings from Test Coverage Analyst}

### Code Quality
{All findings from Code Quality Analyst}

### {Language}-Specific
{All findings from Language Specialist}

---

## Architectural Recommendations

{Long-term structural improvements, ordered by priority. Not individual bugs, but systemic patterns.}

---

## Proposed Implementation Order

{Phase-based plan:
Phase 1: Quick wins and Critical issues
Phase 2: High-severity fixes
Phase 3: Medium-severity + architectural improvements
Phase 4: Low-severity polish and tech debt
}
```

### Priority Scoring

When ranking issues, use this formula:

**Impact Score = Severity × Blast Radius × (1 / Fix Effort)**

- Severity: Critical=4, High=3, Medium=2, Low=1
- Blast Radius: How many files/users/features are affected (1-5)
- Fix Effort: Hours to fix (1=quick fix, 5=major refactor)

### Conversation Summary

After writing the report file, present a concise summary in the conversation:

1. **Overall health assessment** (1-2 sentences)
2. **Issue counts** by severity
3. **Top 3 most critical findings** with file locations
4. **Quick wins count** and a notable example
5. Point the user to the full report file

## Important Notes

- Adapt agent prompts if the user provides specific focus areas (e.g., "focus on security" or "skip test coverage")
- If the codebase is very small (<10 files), reduce to 2-3 agents instead of 4+ to avoid redundant findings
- If the user specifies a scope (directory, file, or module), pass that scope to each agent
- Language detection is a best-effort heuristic — if unsure, skip the language specialist rather than guess wrong
- All agents run in the background — continue with other work while waiting, then synthesize when all complete
