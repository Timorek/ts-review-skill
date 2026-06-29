# PR_review for Claude Code

A multi-agent review toolkit for TypeScript repositories.

The package provides two Claude Code skills:

- `/pr-review` — reviews a GitHub pull request and can optionally post the result, fix the PR, or address existing review feedback.
- `/local-review` — reviews local TypeScript changes without requiring a pull request or GitHub CLI.

Both skills delegate specialized analysis to parallel subagents and keep the main Claude agent focused on evidence, prioritization, deduplication, and final judgment.

## Key features

- Multi-agent TypeScript review
- Runtime correctness and type-safety analysis
- Architecture and framework-convention analysis
- Application-security review
- Performance and reliability review
- Test-quality and coverage review
- Ticket and acceptance-criteria verification
- Previous-feedback auditing for re-reviews
- Safe local review before committing
- Optional focused validation using existing project scripts
- Support for npm, pnpm, Yarn, Bun, and TypeScript monorepos
- Path exclusions, directory filters, and custom focus instructions
- Exact `path:line` references in findings
- Judgment-based filtering of false positives and duplicate findings

## Why the command is `/pr-review`

Claude Code skill names use lowercase letters, numbers, and hyphens. The package may be called **PR_review**, but the technical skill name is `pr-review` and the command is:

```text
/pr-review
```

The companion local skill is:

```text
/local-review
```

## Package contents

```text
PR_review/
├── README.md
└── .claude/
    ├── agents/
    │   ├── ticket-delivery-reviewer.md
    │   ├── ts-architecture-reviewer.md
    │   ├── ts-context-researcher.md
    │   ├── ts-correctness-reviewer.md
    │   ├── ts-feedback-auditor.md
    │   ├── ts-pattern-finder.md
    │   ├── ts-performance-reviewer.md
    │   ├── ts-security-reviewer.md
    │   └── ts-test-reviewer.md
    └── skills/
        ├── pr-review/
        │   ├── SKILL.md
        │   └── references/
        │       └── review-format.md
        └── local-review/
            ├── SKILL.md
            └── references/
                └── local-review-format.md
```

## Requirements

### Required for both skills

- Claude Code
- Git
- A repository containing TypeScript or TSX changes

### Additional requirements for `/pr-review`

- GitHub CLI: `gh`
- An authenticated GitHub CLI session:

```bash
gh auth login
```

- Access to the target pull request and repository

### Optional integrations

The PR workflow can use additional ticket context when available:

- GitHub Issues linked to the pull request
- Jira through an available MCP integration or authenticated CLI
- Linear through an available MCP integration or authenticated CLI

If no complete ticket is available, the review uses the PR description and supplied instructions as provisional scope and clearly reports the limitation.

## Installation

### Install in one repository

Copy the `.claude` directory into the root of the repository:

```text
your-repository/
├── .claude/
│   ├── agents/
│   └── skills/
├── package.json
└── ...
```

Restart Claude Code after adding or changing agent files so the agents are reloaded.

### Install globally

Copy the directories to your Claude Code configuration:

```text
~/.claude/agents/
~/.claude/skills/pr-review/
~/.claude/skills/local-review/
```

On Windows, `~/.claude` is usually:

```text
%USERPROFILE%\.claude
```

## Quick start

Review a pull request:

```text
/pr-review 123
```

Review the latest local working-tree changes:

```text
/local-review
```

Review only staged changes:

```text
/local-review staged
```

Review the last commit:

```text
/local-review last-commit
```

## `/pr-review`

### Syntax

```text
/pr-review [review|re-review|self-review|address-feedback] <PR-number-or-URL> [additional instructions]
```

When no mode is provided, `review` is used.

### Examples

```text
/pr-review 123
/pr-review review 123
/pr-review https://github.com/acme/app/pull/123
/pr-review re-review 123
/pr-review self-review 123
/pr-review address-feedback 123
/pr-review 123 focus on authentication and API compatibility
/pr-review 123 exclude dist, generated clients, and snapshot files
/pr-review self-review 123 do not update snapshots automatically
```

## PR review modes

### `review`

Performs a read-only review of a GitHub pull request.

The workflow:

1. Resolves PR metadata and repository information.
2. Creates an isolated Git worktree so the current branch is not switched.
3. Saves the PR diff and changed-file list to a temporary artifact directory.
4. Detects the package manager, framework, monorepo layout, and available scripts.
5. Fetches linked ticket or issue context when available.
6. Runs the context researcher.
7. Runs six review agents in parallel.
8. Deduplicates and validates their findings.
9. Produces a unified review with a verdict.
10. Asks before posting anything to GitHub.

Possible GitHub review verdicts:

- `REQUEST_CHANGES`
- `COMMENT`
- `APPROVE`

The skill does not post a review until the user confirms it.

### `re-review`

Re-checks a PR after previous feedback.

In addition to the normal review process, it downloads:

- previous review verdicts and review bodies,
- inline review comments,
- conversation-level PR comments.

The reviewers prioritize:

1. Verifying whether previous requests were addressed.
2. Detecting regressions introduced by the fixes.
3. Reporting previous comments as resolved, unresolved, or obsolete.

Example:

```text
/pr-review re-review 123 verify every previously requested change
```

### `self-review`

Reviews the author's PR, applies accepted fixes, validates them, commits, pushes, and watches CI.

The workflow may:

- modify source code,
- add or update focused tests,
- run relevant type checks, lint checks, tests, and builds,
- create a commit,
- push the PR branch,
- monitor GitHub checks,
- assign the current user when appropriate,
- mark a draft PR as ready after CI succeeds.

Example:

```text
/pr-review self-review 123 focus on runtime errors and missing tests
```

This mode requires a clean working tree before the PR branch is checked out. It never discards or stashes existing local changes.

### `address-feedback`

Analyzes existing reviewer feedback and implements accepted fixes.

The workflow:

1. Downloads all actionable review comments.
2. Audits each comment against the current code.
3. Classifies comments as resolved, partially resolved, unresolved, obsolete, declined with rationale, or requiring clarification.
4. Finds codebase-native implementation patterns.
5. Applies accepted fixes.
6. Runs relevant checks.
7. Commits and pushes the changes.
8. Replies to actionable comments.
9. Requests re-review from the original reviewers.
10. Watches CI.

Example:

```text
/pr-review address-feedback 123 preserve the existing public API
```

## `/local-review`

The local review skill analyzes local TypeScript changes without requiring a GitHub pull request.

It is intentionally read-only. It does not:

- edit files,
- run formatters that write files,
- stage or unstage files,
- reset or restore files,
- stash changes,
- create commits,
- push branches,
- publish anything to GitHub.

### Syntax

```text
/local-review [working-tree|staged|unstaged|last-commit|range <git-range>] [additional instructions]
```

When no mode is supplied, `working-tree` is used.

### `working-tree`

Reviews all current local changes relative to `HEAD`:

- staged changes,
- unstaged changes,
- untracked files.

```text
/local-review
/local-review working-tree
```

### `staged`

Reviews only changes already added with `git add`.

Equivalent diff source:

```bash
git diff --cached
```

```text
/local-review staged
```

A newly created file is included in this mode after it has been staged.

### `unstaged`

Reviews:

- tracked but unstaged changes,
- untracked files.

It does not include changes that exist only in the Git index.

```text
/local-review unstaged
```

### `last-commit`

Reviews only the most recent local commit.

Equivalent comparison in a normal repository:

```bash
git diff HEAD^ HEAD
```

```text
/local-review last-commit
```

Uncommitted staged, unstaged, and untracked changes are not included.

### `range`

Reviews an explicit Git revision range.

```text
/local-review range origin/main...HEAD
/local-review range HEAD~3..HEAD
/local-review range abc123..def456
```

The supplied Git range is validated and used without silently replacing it.

## Local review verdicts

The local skill returns one of three verdicts:

- `CHANGES_RECOMMENDED` — at least one accepted major issue or several strong minor issues.
- `LOOKS_GOOD_WITH_NOTES` — only non-blocking minor issues or nits remain.
- `LOOKS_GOOD` — no significant concern survives validation.

These are local recommendations only. No GitHub review is created.

## Agents

### `ts-context-researcher`

Runs before the specialist reviewers.

It researches:

- affected architecture and components,
- repository conventions,
- similar existing implementations,
- relevant Git history and blame information,
- deliberate trade-offs,
- integration points and hidden coupling,
- appropriate validation commands.

It provides context but does not assign severity or produce final findings.

### `ts-correctness-reviewer`

Reviews runtime behavior and TypeScript correctness, including:

- incorrect type narrowing and unsafe casts,
- `any`, `unknown`, optional-value, and union mistakes,
- async/await bugs and floating promises,
- race conditions and cleanup errors,
- swallowed or incorrectly propagated errors,
- serialization and API-contract mismatches,
- date, timezone, pagination, ordering, and precision bugs,
- React stale closures and hook consistency,
- Node.js streams, events, filesystem, and process behavior.

### `ts-architecture-reviewer`

Reviews architectural consistency and maintainability, including:

- package and module boundaries,
- dependency direction and circular dependencies,
- misplaced domain logic,
- unstable public exports,
- duplicated or premature abstractions,
- React state ownership and hook boundaries,
- Next.js server/client separation,
- NestJS module and provider boundaries,
- monorepo ownership and cross-package imports,
- backward compatibility and migration sequencing.

It adapts to the repository instead of imposing a generic architecture.

### `ts-security-reviewer`

Reviews realistic security risks, including:

- missing authentication or authorization,
- IDOR/BOLA and cross-tenant access,
- SQL, NoSQL, command, and template injection,
- XSS and unsafe DOM sinks,
- SSRF and unsafe outbound requests,
- path traversal and unsafe file handling,
- prototype pollution,
- unsafe deserialization and dynamic execution,
- CSRF, CORS, cookie, session, token, and OAuth mistakes,
- secrets or sensitive data in logs, errors, and client bundles,
- dependency changes with a concrete known vulnerability.

It traces existing controls before declaring a vulnerability.

### `ts-performance-reviewer`

Reviews performance and reliability under realistic workloads, including:

- accidental quadratic work,
- N+1 database or network operations,
- expensive work in loops or render paths,
- unsafe serial or unbounded concurrent operations,
- missing cancellation, timeout, backpressure, or resource limits,
- memory leaks from listeners, timers, caches, streams, or closures,
- React re-render loops and expensive client-side work,
- bundle-size and startup regressions,
- loading entire datasets instead of paging or streaming,
- blocking synchronous work on request paths.

It avoids reporting insignificant micro-optimizations.

### `ts-test-reviewer`

Reviews test quality and meaningful coverage, including:

- changed behavior without protection,
- missing negative, authorization, boundary, and regression cases,
- assertions that cannot fail for the intended reason,
- implementation-coupled tests,
- excessive mocking,
- flaky time, random, order, network, or shared-state dependencies,
- leaked mocks, timers, listeners, environment variables, or database state,
- misleading snapshot updates,
- incorrect async test handling,
- missing compile-time tests for public TypeScript APIs.

It detects the actual test runner and repository conventions before judging tests.

### `ticket-delivery-reviewer`

Verifies whether the implementation delivers the available requirements.

It:

- reads the ticket or requirement context verbatim,
- enumerates tasks and acceptance criteria,
- maps each requirement to code evidence,
- marks each item as delivered, partial, missing, or unverifiable,
- checks replacement and removal requirements semantically,
- detects scope drift and missing supporting work.

When no full ticket exists, it limits conclusions to the supplied PR description or user guidance.

### `ts-feedback-auditor`

Used mainly by `address-feedback` and feedback-oriented workflows.

It audits every actionable reviewer comment and classifies it as:

- `resolved`
- `partially-resolved`
- `unresolved`
- `obsolete`
- `decline-with-rationale`
- `needs-author-clarification`

It preserves comment IDs so the main workflow can reply through the GitHub API.

### `ts-pattern-finder`

Finds the safest codebase-native way to resolve accepted review feedback.

It traces:

- related interfaces and types,
- callers and consumers,
- equivalent implementations,
- relevant tests,
- configuration and migration requirements,
- generated-code or snapshot implications,
- compatibility risks.

It recommends the smallest appropriate fix rather than a generic redesign.

## How findings are evaluated

Subagents are evidence gatherers, not final authorities.

The main Claude agent evaluates every candidate using:

- **Causality** — Was the problem introduced or materially exposed by the selected changes?
- **Probability** — Can it realistically happen?
- **Impact** — Does it affect correctness, security, data integrity, compatibility, availability, performance, or maintainability?
- **Evidence** — Is there a concrete execution path or requirement mismatch?
- **Scope** — Can it be fixed without unrelated redesign?
- **Intent** — Is it a documented trade-off or project convention?
- **Cost-benefit** — Is the fix proportionate?
- **Testability** — Can the concern be demonstrated or protected by a test?

The orchestrator removes:

- duplicate findings,
- low-confidence speculation,
- unrelated legacy issues,
- formatter-only trivia,
- generic best-practice advice without evidence.

## Severity levels

### `major`

A realistic blocking issue such as:

- runtime failure,
- security vulnerability,
- authorization bypass,
- data loss or corruption,
- significant API break,
- severe regression.

### `minor`

A localized but meaningful issue such as:

- incomplete required behavior,
- important missing regression coverage,
- meaningful performance or reliability risk,
- maintainability problem likely to cause future defects.

### `nit`

An optional clarity or consistency improvement. A nit is never blocking by itself.

## Finding format

Specialist agents return evidence in a consistent form:

```text
[major|minor|nit] [high|medium confidence] path/to/file.ts:42 — Title
Impact: ...
Evidence: ...
Recommendation: ...
```

Final output is deduplicated and grouped by severity.

## Validation behavior

The skills inspect project configuration before selecting commands. They do not assume scripts such as `test`, `lint`, or `typecheck` exist.

The local review may run a validation command only when:

- the script exists,
- dependencies are already installed,
- the command is non-mutating,
- the command is proportionate to the change set.

The local skill never runs:

- package installation,
- lint autofix,
- snapshot updates,
- database migrations,
- code generation,
- writing formatters,
- commands known to modify fixtures or tracked output.

A command is reported as passed only when it was actually run and returned a successful exit status.

## Custom instructions

Everything after the command arguments is passed to the workflow as additional guidance.

### Focus areas

```text
/pr-review 123 focus on authentication, tenant isolation, and API compatibility
/local-review staged focus on async error handling
```

### Exclusions

```text
/pr-review 123 exclude dist, generated clients, and snapshot files
/local-review unstaged exclude generated code and fixtures
```

### Directory-specific review

```text
/local-review range origin/main...HEAD review only packages/api and packages/shared
```

Only explicit path instructions are converted into Git path filters. The skills do not silently exclude lockfiles, schemas, migrations, configuration, snapshots, or generated files when those files may affect behavior.

## Safety guarantees

- Existing local changes are never discarded, reset, restored, stashed, or overwritten.
- Read-only PR modes use an isolated worktree.
- Code-modifying PR modes require a clean working tree.
- `/local-review` never changes the repository.
- Raw diffs and comment artifacts are stored in a temporary directory outside the repository.
- Untracked files are treated as potentially sensitive and are not echoed in full into the main conversation.
- GitHub writes require the normal Claude Code permissions and, for normal reviews, explicit user confirmation.
- The workflow does not claim tests or checks passed unless they were run successfully.

## Typical workflows

### Before committing

```text
/local-review staged
```

### Review all unfinished local work

```text
/local-review
```

### Review the last commit

```text
/local-review last-commit
```

### Review the branch before opening a PR

```text
/local-review range origin/main...HEAD
```

### Review an existing PR without modifying it

```text
/pr-review 123
```

### Verify fixes after reviewer comments

```text
/pr-review re-review 123
```

### Automatically review and repair your own PR

```text
/pr-review self-review 123
```

### Implement and answer existing feedback

```text
/pr-review address-feedback 123
```

## Troubleshooting

### The skill is not visible

- Confirm that the directory is named exactly `.claude/skills/pr-review` or `.claude/skills/local-review`.
- Confirm that each skill contains `SKILL.md`.
- Restart Claude Code after adding agents.

### The agents are not loaded

Confirm that the files are in:

```text
.claude/agents/
```

Then restart the Claude Code session.

### `gh` is not authenticated

Run:

```bash
gh auth login
```

Then verify:

```bash
gh auth status
```

### The local review reports no changes

Check the selected scope:

```bash
git status --short
git diff
git diff --cached
git log -1 --stat
```

For example, staged changes require:

```text
/local-review staged
```

while the most recent commit requires:

```text
/local-review last-commit
```

### A range is rejected

Validate it directly with Git:

```bash
git rev-list --max-count=1 origin/main...HEAD
```

The skill reports the exact Git error and does not guess a replacement range.

## Notes

This toolkit is designed for TypeScript, TSX, MTS, and CTS code. Related configuration, schemas, templates, styles, package manifests, and generated artifacts may also be reviewed when they directly affect TypeScript behavior.

The final review is intentionally judgment-led: agents search broadly, while the main Claude agent decides which findings are realistic, actionable, correctly scoped, and worth reporting.
