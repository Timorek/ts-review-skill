---
name: pr-review
description: Multi-agent pull request review for TypeScript repositories. Reviews GitHub PRs for correctness, architecture, security, performance, tests, and ticket delivery; supports review, re-review, self-review, and address-feedback modes.
when_to_use: Use when the user asks to review a TypeScript pull request, verify fixes after review, self-review their PR, or address GitHub review feedback.
argument-hint: "[review|re-review|self-review|address-feedback] <PR-number-or-URL> [additional instructions]"
disable-model-invocation: true
model: inherit
effort: high
---

# PR_review

Perform a judgment-led, multi-agent review of a GitHub pull request in a TypeScript repository.

Raw diffs, long comment threads, test logs, and codebase exploration belong in subagent contexts. The main agent is the orchestrator and final judge. It gathers artifacts, delegates analysis, filters false positives, decides severity, and controls side effects.

## Invocation

User input:

```text
/pr-review [mode] <PR> [additional instructions]
```

Supported modes:

- `review` — default; analyze and optionally post a new review.
- `re-review` — verify previous feedback and detect regressions.
- `self-review` — review the author's PR, fix accepted issues, test, commit, push, and check CI.
- `address-feedback` — evaluate existing reviewer feedback, implement accepted fixes, reply, and request re-review.

Parse `$ARGUMENTS` as follows:

1. If the first token is a supported mode, consume it. Otherwise use `review`.
2. The next token is the PR number, URL, or branch selector accepted by `gh pr`.
3. Everything remaining is additional guidance. Preserve it verbatim.
4. If the PR selector is missing, use `AskUserQuestion` once to request it.
5. Reject unknown modes with the supported-mode list.

## Non-negotiable rules

1. Never discard, reset, stash, overwrite, or commit the user's pre-existing local changes.
2. Do not invent ticket requirements, test results, security impact, or line references.
3. A finding must be caused by or materially exposed by this PR.
4. Prefer concrete, reproducible risks over theoretical possibilities.
5. Do not report formatter-only style issues unless they affect correctness or clarity.
6. Do not promote a concern solely because a subagent called it major.
7. For `review` and `re-review`, do not edit source files.
8. Ask before posting a GitHub review.
9. In modifying modes, respect normal Claude Code permission prompts for edits, commits, pushes, and GitHub writes.
10. Keep raw diff and comment artifacts out of the main context. Pass paths to subagents.

## Step 1 — Validate environment and parse repository

Run:

```bash
git rev-parse --show-toplevel
gh auth status
gh repo view --json nameWithOwner -q .nameWithOwner
```

Stop with a precise explanation when:

- this is not a Git repository,
- `gh` is unavailable or unauthenticated,
- the PR cannot be resolved,
- the repository does not contain meaningful TypeScript or TSX changes after exclusions.

Read the working-tree status:

```bash
git status --porcelain
```

For `self-review` and `address-feedback`, require a clean working tree before checkout. If dirty, do not alter it; tell the user which paths block the workflow.

## Step 2 — Gather PR metadata

Resolve the PR and repository:

```bash
REPO=$(gh repo view --json nameWithOwner -q .nameWithOwner)
gh pr view <PR> --json number,title,body,url,author,headRefName,headRefOid,baseRefName,baseRefOid,isDraft,state,changedFiles,additions,deletions,files,closingIssuesReferences
```

Create a session-specific artifact directory:

```bash
ARTIFACT_DIR="${TMPDIR:-/tmp}/claude-pr-review-<NUMBER>-${CLAUDE_SESSION_ID}"
mkdir -p "$ARTIFACT_DIR"
```

Save metadata without pasting it into the conversation:

```bash
gh pr view <PR> --json number,title,body,url,author,headRefName,headRefOid,baseRefName,baseRefOid,isDraft,state,changedFiles,additions,deletions,files,closingIssuesReferences > "$ARTIFACT_DIR/metadata.json"
printf '%s\n' "$REPO" > "$ARTIFACT_DIR/repository.txt"
```

For `re-review` and `address-feedback`, also save all feedback. Do not read the full files in the main context.

```bash
gh api --paginate --slurp "repos/$REPO/pulls/<NUMBER>/reviews" \
  --jq 'add | map({id,state,body,html_url,commit_id,submitted_at,author_association,user:.user.login})' \
  > "$ARTIFACT_DIR/reviews.json"

gh api --paginate --slurp "repos/$REPO/pulls/<NUMBER>/comments" \
  --jq 'add | map({id,pull_request_review_id,body,path,line,start_line,side,diff_hunk,commit_id,created_at,updated_at,author_association,in_reply_to_id,user:.user.login})' \
  > "$ARTIFACT_DIR/inline-comments.json"

gh api --paginate --slurp "repos/$REPO/issues/<NUMBER>/comments" \
  --jq 'add | map({id,body,html_url,created_at,updated_at,author_association,user:.user.login})' \
  > "$ARTIFACT_DIR/conversation-comments.json"
```

## Step 3 — Prepare the PR checkout and diff

### `review` and `re-review`: isolated worktree

Do not switch the user's current branch. Create an isolated worktree:

```bash
WORKTREE="$ARTIFACT_DIR/worktree"
git worktree add --detach "$WORKTREE" HEAD
(
  cd "$WORKTREE"
  gh pr checkout <PR> --detach
  git fetch origin "<BASE_REF>:refs/remotes/origin/<BASE_REF>"
)
```

Determine the merge base and create the diff:

```bash
BASE=$(git -C "$WORKTREE" merge-base "origin/<BASE_REF>" HEAD)
git -C "$WORKTREE" diff "$BASE" -- . > "$ARTIFACT_DIR/diff.txt"
```

### `self-review` and `address-feedback`: editable checkout

Checkout the PR in the user's repository only after confirming the tree is clean:

```bash
gh pr checkout <PR>
git fetch origin "<BASE_REF>:refs/remotes/origin/<BASE_REF>"
BASE=$(git merge-base "origin/<BASE_REF>" HEAD)
git diff "$BASE" -- . > "$ARTIFACT_DIR/diff.txt"
WORKTREE=$(git rev-parse --show-toplevel)
```

### Apply user path guidance

Translate explicit include/exclude instructions into Git pathspecs. Examples:

```bash
# Exclusions
git -C "$WORKTREE" diff "$BASE" -- . \
  ':(exclude)dist/**' \
  ':(exclude)**/*.generated.ts' \
  > "$ARTIFACT_DIR/diff.txt"

# Inclusions only
git -C "$WORKTREE" diff "$BASE" -- src/ packages/api/ \
  > "$ARTIFACT_DIR/diff.txt"

# Combined
git -C "$WORKTREE" diff "$BASE" -- packages/web/ \
  ':(exclude)packages/web/src/generated/**' \
  > "$ARTIFACT_DIR/diff.txt"
```

Do not silently exclude lockfiles, migrations, schemas, generated API clients, snapshots, or configuration. Exclude them only when the user requests it or when clearly unrelated noise is documented in the final review.

Verify the diff:

```bash
wc -l < "$ARTIFACT_DIR/diff.txt"
git -C "$WORKTREE" diff --name-only "$BASE" -- . > "$ARTIFACT_DIR/changed-files.txt"
```

If the diff is empty, stop and explain whether exclusions removed everything or the PR has no changes relative to the merge base.

## Step 4 — Determine project tooling

Have the main agent inspect only small configuration files, not source code or the raw diff:

- `package.json`
- workspace manifests (`pnpm-workspace.yaml`, `turbo.json`, `nx.json`, etc.)
- lockfile names
- relevant `tsconfig*.json`
- test-runner and linter config filenames

Determine:

- package manager: npm, pnpm, Yarn, or Bun,
- monorepo tool and affected package paths,
- frontend/backend/runtime: Node.js, React, Next.js, Vue, Angular, NestJS, browser library, CLI, etc.,
- available scripts for type checking, linting, unit tests, integration tests, E2E, and build.

Save a concise project profile to:

```text
$ARTIFACT_DIR/project-profile.md
```

Do not assume script names such as `test`, `lint`, or `typecheck`; read `package.json` first.

## Step 5 — Fetch ticket context

Use this precedence:

1. `closingIssuesReferences` from PR metadata.
2. Explicit GitHub Issue links or references in the PR title/body.
3. External ticket IDs such as `ABC-123` through an available Jira/Linear MCP or authenticated CLI.
4. PR title/body as provisional scope when no ticket source is available.

For GitHub Issues:

```bash
gh issue view <ISSUE> --json number,title,body,url,labels,assignees,state
```

Save the full ticket verbatim to:

```text
$ARTIFACT_DIR/ticket.md
```

If the ticket cannot be fetched, write a short limitation note to that file. Never infer absent acceptance criteria.

## Step 6 — Gather historical and architectural context

Spawn `ts-context-researcher` and wait for it to complete before starting reviewers.

Its task prompt must include:

- absolute worktree path,
- diff path,
- changed-files path,
- metadata path,
- ticket path,
- project-profile path,
- additional user instructions.

Ask it to identify relevant architecture, conventions, earlier implementations, git history, constraints, and deliberate trade-offs. Save or retain its concise result as historical context. Do not ask it for final review findings.

## Step 7A — Spawn review agents in parallel

Skip to Step 7B only for `address-feedback`.

Send one Agent-tool message that starts all six agents in parallel:

1. `ts-correctness-reviewer`
2. `ts-architecture-reviewer`
3. `ts-security-reviewer`
4. `ts-performance-reviewer`
5. `ts-test-reviewer`
6. `ticket-delivery-reviewer`

Every prompt must include:

- `WORKTREE` absolute path,
- `$ARTIFACT_DIR/diff.txt`,
- `$ARTIFACT_DIR/changed-files.txt`,
- `$ARTIFACT_DIR/metadata.json`,
- `$ARTIFACT_DIR/ticket.md`,
- `$ARTIFACT_DIR/project-profile.md`,
- historical context from Step 6,
- additional user instructions.

For `re-review`, also pass:

- `$ARTIFACT_DIR/reviews.json`,
- `$ARTIFACT_DIR/inline-comments.json`,
- `$ARTIFACT_DIR/conversation-comments.json`.

Add this instruction in `re-review` mode:

> Primary objective: verify each previously actionable request against the current code. Secondary objective: identify regressions or new issues introduced by the fixes. Distinguish resolved, partially resolved, unresolved, obsolete, and declined-by-design feedback.

Tell all agents:

- review only; do not edit,
- inspect surrounding code when needed,
- report only findings with evidence,
- prefer changed lines or directly affected code,
- include exact `path:line`, impact, evidence, recommendation, severity, and confidence,
- return `NO_FINDINGS` when nothing survives their own validation.

Wait for all six results before merging.

## Step 7B — Spawn feedback research agents in parallel

Use only for `address-feedback`.

Start these two agents in one Agent-tool message:

1. `ts-feedback-auditor`
2. `ts-pattern-finder`

Pass the worktree, diff, metadata, ticket, project profile, historical context, all three feedback files, and user instructions.

The feedback auditor must map every actionable reviewer comment to one of:

- `resolved`
- `partially-resolved`
- `unresolved`
- `obsolete`
- `decline-with-rationale`
- `needs-author-clarification`

The pattern finder must identify the safest codebase-native implementation for unresolved accepted comments, with file references and tests to run.

Wait for both before merging.

## Step 8 — Judge and merge results

Subagents are evidence gatherers, not authorities. Apply independent judgment to every concern.

Evaluate:

- **Causality:** did this PR introduce or expose the problem?
- **Probability:** can it occur in realistic usage?
- **Impact:** correctness, security, data integrity, API compatibility, availability, performance, or maintainability.
- **Evidence:** is there a concrete path through the changed code?
- **Scope:** can it be fixed without unrelated redesign?
- **Intent:** is it a documented trade-off or established project convention?
- **Cost-benefit:** would the proposed fix create more complexity than value?
- **Testability:** can the concern be demonstrated or protected by a test?

Classify each candidate:

- `accept-fix`
- `accept-different-approach`
- `decline`

Then normalize severity:

- **major** — realistic bug, security flaw, data loss/corruption, broken authorization, meaningful API break, crash, or severe regression. Blocking.
- **minor** — localized defect risk, incomplete requirement, important missing test, avoidable performance issue, or maintainability problem likely to cause future errors. Usually blocking only when strong or repeated.
- **nit** — optional clarity or consistency improvement. Never blocking alone.

Drop:

- duplicates,
- low-confidence speculation,
- unrelated pre-existing issues,
- formatter/linter trivia already enforced automatically,
- suggestions that contradict documented architecture without clear benefit.

Verdict:

- `REQUEST_CHANGES` — at least one accepted major, or multiple strong accepted minors that make merge unsafe.
- `COMMENT` — accepted non-blocking minor/nit feedback only.
- `APPROVE` — no significant accepted concerns.

For `re-review`, explicitly summarize previous feedback as resolved, unresolved, or obsolete.

## Step 9 — Build the review body

Read [references/review-format.md](references/review-format.md) and follow its template exactly. Omit empty issue sections, never invent validation results, and save the final body to:

```text
$ARTIFACT_DIR/review.md
```

## Step 10 — Present or apply

### `review` and `re-review`

Present the merged review in the conversation. Then use `AskUserQuestion`:

```text
Post this review to the pull request?
- Post as written
- Edit before posting
- Cancel
```

If editing is requested, revise and ask again.

Post only after confirmation:

```bash
# APPROVE
gh pr review <PR> --approve --body-file "$ARTIFACT_DIR/review.md"

# COMMENT
gh pr review <PR> --comment --body-file "$ARTIFACT_DIR/review.md"

# REQUEST_CHANGES
gh pr review <PR> --request-changes --body-file "$ARTIFACT_DIR/review.md"
```

After all agents are done and the review body is saved, remove only the isolated worktree created by this workflow:

```bash
git worktree remove --force "$WORKTREE"
```

Do not delete the artifact directory until the posting decision is complete.

### `self-review`

Act on accepted findings:

1. Fix all accepted major and minor concerns.
2. Apply nits only when low-risk and in touched code.
3. Add or update focused tests for behavior changes.
4. Run the narrowest relevant checks first.
5. Run broader typecheck/lint/tests/build only when available and proportionate.
6. Review `git diff` for accidental changes.
7. Do not update snapshots blindly; inspect semantic changes.
8. Commit with a descriptive message.
9. Push the PR branch.
10. Watch CI:

```bash
gh pr checks <PR> --watch --interval 10
```

If CI fails, inspect the failing check, fix code caused by this branch, rerun local validation, commit, push, and watch again. Do not hide unrelated infrastructure failures; report them precisely.

When CI is green:

- add the current user as assignee when appropriate,
- add reviewers only when specified by the user or already requested by project convention,
- mark a draft PR ready:

```bash
gh pr edit <PR> --add-assignee @me
gh pr ready <PR>
```

### `address-feedback`

For each comment:

- accepted and fixed: reply `Fixed in <commit SHA>.`
- accepted with a different approach: explain the approach and include the commit SHA.
- declined: explain the concrete architectural, scope, or correctness rationale.
- needs clarification: ask one focused question instead of guessing.

Inline reply:

```bash
gh api "repos/$REPO/pulls/<NUMBER>/comments/<COMMENT_ID>/replies" \
  -f body='<reply>'
```

Conversation reply:

```bash
gh api "repos/$REPO/issues/<NUMBER>/comments" \
  -f body='<reply>'
```

After fixes:

1. Run relevant checks.
2. Commit and push.
3. Reply to every actionable comment.
4. Re-request original reviewers:

```bash
gh pr edit <PR> --add-reviewer <LOGIN>
```

5. Watch CI with `gh pr checks <PR> --watch --interval 10`.

## Completion report

End with:

- mode and PR,
- verdict or fixes applied,
- commands actually run and their status,
- commit SHA when code was changed,
- GitHub actions taken,
- unresolved limitations or failed CI checks,
- artifact location when useful.
