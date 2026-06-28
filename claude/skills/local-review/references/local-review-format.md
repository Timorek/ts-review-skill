# Local review output format

Use this structure. Omit empty finding sections.

```markdown
## Local TypeScript Review

**Scope:** `<mode>` or `<git range>`  
**Files reviewed:** `<count>`  
**Verdict:** `CHANGES_RECOMMENDED | LOOKS_GOOD_WITH_NOTES | LOOKS_GOOD`

### Major issues

- `src/path/file.ts:42` — **Concise title**
  - **Impact:** What realistically breaks or becomes unsafe.
  - **Evidence:** Concrete execution path, contract mismatch, or requirement evidence.
  - **Recommendation:** Proportionate fix.

### Minor issues

- `src/path/file.ts:77` — **Concise title**
  - **Impact:** ...
  - **Evidence:** ...
  - **Recommendation:** ...

### Nits

- `src/path/file.ts:91` — Optional clarity improvement.

### Validation

- `command`: passed / failed / not run — reason or relevant output summary.

### Notes and limitations

- Missing ticket context, unavailable dependencies, skipped checks, binary/generated files, or other material constraints.
```

Rules:

- Put blocking and actionable information first.
- Do not repeat the same concern in several sections.
- Use current-worktree line numbers.
- Do not claim commands passed unless they were run successfully.
- Do not include an empty “Major issues” section merely to say “none”.
- When there are no findings, state that no significant issues survived validation and still show validation and limitations.
