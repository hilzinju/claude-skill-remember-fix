---
name: remember-fix
description: Capture the fix you just landed and convert it into a persistent project or global rule so future Claude Code sessions never repeat the same mistake. Trigger when the user says "remember this fix", "save as rule", "/remember-fix", "don't make this mistake again", "turn this into a rule", or after a tricky bug just got resolved. Auto-detects the wrong-vs-right pattern from session edits and `git diff`, asks the user to verify, then appends a MUST / MUST NOT bullet to the best-matching `.claude/rules/*.md` file (project or global).
---

# remember-fix

Convert the most recent fix in this session into a durable rule.

## When to use

- Right after a fix lands that the user explicitly wants to remember.
- User says: "remember this fix", "save as rule", "turn this into a rule", "don't repeat this mistake", "/remember-fix".
- A class of mistake just got corrected (selector, API misuse, anti-pattern, deprecated syntax, wrong import path, missing ARIA, etc.).

Do NOT use for:

- Generic refactors with no clear wrong-vs-right pattern.
- One-off business-logic bug fixes that won't recur.
- Style preferences without a concrete failure mode.

## Workflow

### 1. Detect the fix automatically

Gather signal from the current session and working tree:

- Scan recent `Edit` / `Write` tool calls in this session — the `old_string` / `new_string` pairs are the wrong / right patterns.
- Run `git diff HEAD` and `git diff --staged` to see uncommitted hunks.
- If nothing uncommitted, run `git log -1 --stat` and `git log -1 -p` to inspect the last commit.
- Identify:
  - **Wrong pattern** — the code that was replaced (a selector, function call, import, attribute, etc.).
  - **Right pattern** — the code it was replaced with.
  - **Scope** — file extensions / globs touched (e.g. `*.scss`, `*.spec.ts`, `*.component.ts`).
  - **Reason** — one short sentence on why the wrong pattern fails (read commit message / diff context / your own session reasoning).

If no fix is detectable, abort with: `No recent fix detected. Make an edit first, then re-run /remember-fix.`

### 2. Summarize for the user

Print a single block, exactly this shape:

```
Detected fix:
  Problem:       <one sentence>
  Wrong pattern: <code or selector>
  Right pattern: <code or selector>
  Scope:         <glob list>
  Reason:        <one sentence>

Proposed rule:
  - MUST: <right pattern> for <scope>
  - MUST NOT: <wrong pattern> — <reason>
```

### 3. Verify with the user

Use `AskUserQuestion` with two questions in one call:

1. **"Is this captured fix correct?"** — options: `Yes`, `Edit details`, `Cancel`.
2. **"Where should the rule live?"** — options: `Project rules (./.claude/rules/)`, `Global rules (~/.claude/rules/)`.

If `Edit details`: ask the user inline what to change, then re-show the block and re-confirm.
If `Cancel`: stop without writing anything.

### 4. Pick the target file

In the chosen rules directory:

- List existing `*.md` files.
- Match by extension and topic keywords:
  - `*.scss`, `*.css`, color, theme, token → `styling.md`
  - `*.spec.ts`, `*.test.ts`, vitest, jest, mock → `testing.md`
  - `*.component.ts`, signal, standalone, OnPush, template → `angular-components.md`
  - `*.service.ts`, http, interceptor, guard → look for `services.md` / `api.md`
  - i18n JSON, translate, locale → `i18n.md`
  - Otherwise: derive a topic name from the wrong pattern (e.g. `mdc-selectors` → `material-selectors.md`).
- If a matching file exists, read its first 30 lines to detect:
  - Frontmatter `paths:` glob (preserve compatibility).
  - Language used (German vs English) — generated bullets must match that language so the file stays consistent.
- If no file matches, propose creating a new one with frontmatter:
  ```yaml
  ---
  paths:
    - '<glob from step 1>'
  ---
  ```

### 5. Render the rule entry

Canonical bullet format:

```
- MUST: <right pattern> for <scope>
- MUST NOT: <wrong pattern> — reason: <one short sentence>
```

Optional third bullet for exceptions if the user mentioned any.

Place under the best-matching `# Section` heading. If none fits, append a new section:

```
# <Topic Title>

- MUST: ...
- MUST NOT: ...
```

### 6. Final confirmation

Show the exact diff that will be applied (or full new file content if creating). Use `AskUserQuestion` with one question: `"Apply this change?"` → `Yes` / `No`.

### 7. Write the file

- Append → `Edit` tool with `old_string` = the last bullet of the matched section, `new_string` = same bullet plus the new bullets.
- New file → `Write` tool.

### 8. Report

Print:

```
Saved to: <relative path>
Added:
  - MUST: ...
  - MUST NOT: ...
```

Do not commit or push — leave that to the user's normal git workflow.

## Hard rules for this skill

- MUST: skill UI / messages stay in English; rule bullets adopt the language of the existing target file (default English for new files).
- MUST: every rule entry includes both a positive (`MUST`) and a negative (`MUST NOT`) bullet so future Claude has both anchors.
- MUST: include a one-sentence reason on the `MUST NOT` bullet so the rule survives future edge cases.
- MUST: ask before writing — never modify a rule file without explicit user confirmation in step 6.
- MUST NOT: invent fixes the user never made. Only capture what's actually in the session edits or `git diff`.
- MUST NOT: append duplicate bullets — read the target section first and skip if an equivalent rule already exists, telling the user.
- MUST NOT: commit, stage, or push files. Writing the rule is the last action.
