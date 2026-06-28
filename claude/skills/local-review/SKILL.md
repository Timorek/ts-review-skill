---
name: local-review
description: Multi-agent review of local TypeScript changes without a GitHub pull request. Reviews working-tree, staged, unstaged, last-commit, or arbitrary Git-range changes for correctness, architecture, security, performance, tests, and optional requirement delivery.
when_to_use: Use when the user asks to review recent local TypeScript changes before committing or opening a pull request.
argument-hint: "[working-tree|staged|unstaged|last-commit|range <git-range>] [additional instructions]"
disable-model-invocation: true
model: inherit
effort: high
---

# Local TypeScript Review

Perform a judgment-led, multi-agent review of local TypeScript changes without requiring a GitHub pull request.

The main agent is the orchestrator and final judge. Raw diffs and broad codebase exploration belong in subagent contexts. This skill is review-only: it does not edit, stage, reset, commit, push, or publish anything.

## Invocation

```text
/local-review [mode] [mode argument] [additional instructions]
```

Supported modes:

- `working-tree` — default; review all changes relative to `HEAD`, including staged, unstaged, and untracked files.
- `staged` — review only changes currently in the Git index.
- `unstaged` — review only tracked unstaged changes plus untracked files.
- `last-commit` — review the most recent local commit.
- `range <git-range>` — review an explicit range such as `origin/main...HEAD`, `HEAD~3..HEAD`, or `abc123..def456`.

Examples:

```text
/local-review
/local-review staged
/local-review unstaged focus on authentication and error handling
/local-review last-commit
/local-review range origin/main...HEAD exclude generated clients and snapshots
```

Parse `$ARGUMENTS` as follows:

1. If the first token is a supported mode, consume it. Otherwise use `working-tree` and treat the full input as additional guidance.
2. For `range`, consume the next token as the Git range. If it is absent, use `AskUserQuestion` once to request it.
3. Preserve all remaining text verbatim as additional guidance.
4. Reject unknown mode-like values only when the user clearly attempted to specify a mode; otherwise treat them as guidance.

## Non-negotiable rules

1. Never edit, stage, unstage, reset, restore, stash, clean, commit, or push files.
2. Never discard or overwrite local changes.
3. Review only the selected change set and code materially affected by it.
4. Do not report unrelated pre-existing problems.
5. Do not invent requirements, test results, security impact, or line references.
6. Prefer realistic, reproducible risks over theoretical possibilities.
7. Formatter-only style issues are not findings unless they affect correctness or clarity.
8. A subagent severity is a suggestion; the orchestrator makes the final judgment.
9. Untracked files may contain secrets. Keep raw diff artifacts local and do not echo their full contents into the main conversation.
10. Do not run commands that mutate the repository or install dependencies.

## Step 1 — Validate repository and select change set

Run:

```bash
git rev-parse --show-toplevel
git status --short --branch
```

Stop with a precise explanation when this is not a Git repository.

Resolve:

```bash
WORKTREE=$(git rev-parse --show-toplevel)
cd "$WORKTREE"
BRANCH=$(git branch --show-current)
HEAD_SHA=$(git rev-parse HEAD)
```

Create a session-specific artifact directory:

```bash
ARTIFACT_DIR="${TMPDIR:-/tmp}/claude-local-review-${CLAUDE_SESSION_ID:-$$}"
mkdir -p "$ARTIFACT_DIR"
```

The artifact directory is temporary review data. Do not place it inside the repository.

## Step 2 — Save metadata and generate the diff

Save concise metadata:

```bash
cat > "$ARTIFACT_DIR/metadata.json" <<JSON
{
  "reviewType": "local",
  "mode": "<MODE>",
  "range": "<RANGE_OR_EMPTY>",
  "worktree": "$WORKTREE",
  "branch": "$BRANCH",
  "head": "$HEAD_SHA"
}
JSON
```

Generate the selected diff.

### `working-tree`

Include staged and unstaged tracked changes relative to `HEAD`:

```bash
git diff --binary HEAD -- . > "$ARTIFACT_DIR/diff.txt"
git diff --name-only HEAD -- . > "$ARTIFACT_DIR/changed-files.txt"
```

Append untracked files:

```bash
git ls-files --others --exclude-standard -z > "$ARTIFACT_DIR/untracked.zlist"
while IFS= read -r -d '' file; do
  printf '%s\n' "$file" >> "$ARTIFACT_DIR/changed-files.txt"
  git diff --no-index --binary -- /dev/null "$file" >> "$ARTIFACT_DIR/diff.txt" || test $? -eq 1
done < "$ARTIFACT_DIR/untracked.zlist"
```

### `staged`

```bash
git diff --cached --binary -- . > "$ARTIFACT_DIR/diff.txt"
git diff --cached --name-only -- . > "$ARTIFACT_DIR/changed-files.txt"
```

### `unstaged`

Include tracked unstaged changes:

```bash
git diff --binary -- . > "$ARTIFACT_DIR/diff.txt"
git diff --name-only -- . > "$ARTIFACT_DIR/changed-files.txt"
```

Append untracked files using the same loop as `working-tree`.

### `last-commit`

For a normal repository:

```bash
git diff --binary HEAD^ HEAD -- . > "$ARTIFACT_DIR/diff.txt"
git diff --name-only HEAD^ HEAD -- . > "$ARTIFACT_DIR/changed-files.txt"
```

For an initial commit with no parent:

```bash
EMPTY_TREE=$(git hash-object -t tree /dev/null)
git diff --binary "$EMPTY_TREE" HEAD -- . > "$ARTIFACT_DIR/diff.txt"
git diff --name-only "$EMPTY_TREE" HEAD -- . > "$ARTIFACT_DIR/changed-files.txt"
```

### `range`

Validate the user-provided range without rewriting it:

```bash
git rev-list --max-count=1 "<GIT_RANGE>"
git diff --binary "<GIT_RANGE>" -- . > "$ARTIFACT_DIR/diff.txt"
git diff --name-only "<GIT_RANGE>" -- . > "$ARTIFACT_DIR/changed-files.txt"
```

If the range is invalid, stop and show the exact Git error without guessing a replacement.

### Apply explicit include/exclude guidance

Translate only explicit path instructions into Git pathspecs. Regenerate the tracked portion of the diff with those pathspecs. Apply the same filtering to untracked paths before appending them.

Examples:

```bash
# Exclude paths
git diff HEAD -- . \
  ':(exclude)dist/**' \
  ':(exclude)**/*.generated.ts'

# Include only selected paths
git diff HEAD -- src/ packages/api/
```

Do not silently exclude lockfiles, migrations, schemas, snapshots, generated clients, or configuration files.

Normalize and de-duplicate the changed-file list without changing the repository:

```bash
sort -u "$ARTIFACT_DIR/changed-files.txt" -o "$ARTIFACT_DIR/changed-files.txt"
wc -l "$ARTIFACT_DIR/diff.txt"
wc -l "$ARTIFACT_DIR/changed-files.txt"
```

If the selected change set is empty, stop and state which mode was checked.

If there are no meaningful `.ts`, `.tsx`, `.mts`, or `.cts` changes after explicit exclusions, state that this TypeScript review has nothing relevant to analyze. Configuration, schema, HTML, CSS, and package changes may still be relevant when they directly affect TypeScript behavior; do not reject those automatically.

## Step 3 — Determine project tooling

The main agent may inspect only small configuration files, not the raw source diff:

- `package.json`,
- workspace manifests,
- lockfile names,
- relevant `tsconfig*.json`,
- test-runner, bundler, and linter configuration filenames.

Determine:

- package manager,
- monorepo layout and affected packages,
- runtime/framework,
- available non-mutating scripts for typecheck, lint, tests, and build.

Save a concise profile to:

```text
$ARTIFACT_DIR/project-profile.md
```

Do not install dependencies. Do not assume script names; read `package.json`.

## Step 4 — Save optional requirement context

Create:

```text
$ARTIFACT_DIR/ticket.md
```

If additional instructions contain a ticket description, acceptance criteria, bug report, or intended behavior, save it verbatim there.

Otherwise write:

```text
No external ticket or acceptance criteria were supplied. Review delivery only against the stated user guidance and observable existing contracts.
```

Do not fetch or infer a remote ticket unless the user explicitly supplied a reference and the required integration is already available.

## Step 5 — Gather codebase context

Spawn `ts-context-researcher` and wait for completion.

Pass:

- `WORKTREE`,
- diff path,
- changed-files path,
- metadata path,
- ticket path,
- project-profile path,
- additional user instructions.

Tell it this is a local change set rather than a PR. Ask for architecture, local conventions, relevant prior implementations, history, constraints, integration points, and suitable validation commands. It must not edit or produce final findings.

## Step 6 — Spawn review agents in parallel

Start these five agents in a single parallel Agent-tool message:

1. `ts-correctness-reviewer`
2. `ts-architecture-reviewer`
3. `ts-security-reviewer`
4. `ts-performance-reviewer`
5. `ts-test-reviewer`

Also start `ticket-delivery-reviewer` when meaningful requirements or acceptance criteria were supplied in `ticket.md`.

Every prompt must include:

- absolute `WORKTREE`,
- `$ARTIFACT_DIR/diff.txt`,
- `$ARTIFACT_DIR/changed-files.txt`,
- `$ARTIFACT_DIR/metadata.json`,
- `$ARTIFACT_DIR/ticket.md`,
- `$ARTIFACT_DIR/project-profile.md`,
- historical context from Step 5,
- additional user instructions,
- selected local-review mode and range.

Tell all agents:

- this is a local TypeScript change set, not necessarily a PR,
- review only; never edit,
- inspect surrounding code only when needed,
- report only findings caused by or materially exposed by the selected diff,
- use exact current-worktree `path:line` references,
- include impact, evidence, recommendation, severity, and confidence,
- return `NO_FINDINGS` when nothing survives validation.

Wait for all agents before merging.

## Step 7 — Judge and merge results

Subagents are evidence gatherers, not authorities. Independently evaluate each candidate for:

- causality,
- realistic probability,
- impact,
- concrete evidence,
- scope,
- documented intent,
- cost-benefit,
- testability.

Classify candidates as:

- `accept`,
- `accept-with-lower-severity`,
- `decline`.

Normalize severity:

- **major** — realistic correctness/security/data-loss/API-break/crash regression; should be fixed before commit or PR.
- **minor** — localized defect risk, important missing test, meaningful performance issue, or maintainability problem likely to create errors.
- **nit** — optional clarity or consistency improvement; never blocking alone.

Drop duplicates, low-confidence speculation, unrelated legacy issues, and formatter trivia.

Verdict:

- `CHANGES_RECOMMENDED` — at least one accepted major or multiple strong minors.
- `LOOKS_GOOD_WITH_NOTES` — only non-blocking minor/nit feedback.
- `LOOKS_GOOD` — no significant accepted concerns.

This verdict is local guidance only. Do not create a GitHub review.

## Step 8 — Optional non-mutating validation

Run checks only when all of the following are true:

- the script exists in project configuration,
- dependencies are already installed,
- the command does not modify files or update snapshots,
- the check is proportionate to the affected package and change set.

Prefer targeted checks first. Examples may include typecheck, lint with autofix disabled, focused tests, or a build that does not emit tracked artifacts.

Never run:

- package installation,
- lint `--fix`,
- snapshot update flags,
- database migrations,
- code generation,
- formatters that write files,
- commands known to mutate fixtures or tracked outputs.

Record commands actually run, exit status, and limitations. A failed check is not automatically a review finding; determine whether it is caused by the selected changes.

## Step 9 — Present the local review

Read [references/local-review-format.md](references/local-review-format.md) and follow its structure.

Save the final report to:

```text
$ARTIFACT_DIR/local-review.md
```

Present the report in the conversation. Include:

- selected mode/range,
- changed-file count,
- verdict,
- findings grouped by severity,
- exact `path:line` references,
- validation commands and results,
- assumptions and limitations.

Do not ask to publish, commit, stage, or push anything.

## Completion report

End with:

- local-review mode and range,
- verdict,
- counts by severity,
- checks actually run and their status,
- artifact path when useful,
- confirmation that the repository was not modified by the workflow.
