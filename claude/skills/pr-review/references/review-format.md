# Review output format

## Step 9 — Build the review body

Use this format:

```markdown
## PR Review Summary

**PR:** #123 — Title
**Ticket:** ABC-123 — Title, or `Not available`
**Verdict:** REQUEST_CHANGES

### What changed
One concise paragraph.

### Major issues
- `src/path/file.ts:42` — **Short title**
  - **Impact:** concrete consequence.
  - **Evidence:** why the path is reachable.
  - **Recommendation:** actionable fix, with a short snippet only when useful.

### Minor issues
- ...

### Suggestions
- ...

### Ticket delivery
| Requirement | Status | Evidence |
|---|---|---|
| Requirement text | ✅ / ⚠️ / ❌ | `path:line` |

### Previous feedback
Include only in re-review mode.

### Validation
- Type check: not run / passed / failed
- Tests: not run / command and result
- Lint: not run / passed / failed

### Notes
Any ticket, environment, exclusion, or confidence limitations.
```

Omit empty issue sections. Do not claim a command passed unless its exit status was successful.

Save the body to:

```text
$ARTIFACT_DIR/review.md
```
