# remember-fix

A [Claude Code](https://claude.com/claude-code) skill that turns your last fix into a durable rule, so future Claude Code sessions never repeat the same mistake.

## Why

You burned an hour fighting Claude over `mdc-button` vs `mat-button`. You finally got the right answer. A week later, in a new session, Claude does it again.

`remember-fix` closes that loop. After a tricky fix lands, invoke the skill — it auto-detects the wrong-vs-right pattern from your session edits and `git diff`, asks you to verify, and appends a `MUST` / `MUST NOT` bullet to the appropriate `.claude/rules/*.md` file. Path-scoped rules in that folder are loaded automatically by Claude Code on subsequent runs in the project (or globally if you save it to `~/.claude/rules/`).

## What it does

1. **Detects** the most recent fix from session edits and `git diff` — no scrolling back, no copy-paste.
2. **Summarizes** the wrong pattern, the right pattern, the affected file types, and a one-sentence reason.
3. **Asks** you to verify (single confirmation) and to choose **project** vs **global** scope.
4. **Picks** the best-matching existing rule file (e.g. `.scss` fixes go to `styling.md`, `.spec.ts` fixes to `testing.md`) — or proposes a new file with the right `paths:` glob.
5. **Appends** a canonical bullet pair:
   ```markdown
   - MUST: <right pattern> for <scope>
   - MUST NOT: <wrong pattern> — reason: <why>
   ```
6. **Stops there.** No commit, no push — your normal git workflow stays in charge.

## Install

Clone the repo into your Claude Code skills directory:

```bash
# macOS / Linux
git clone https://github.com/<your-user>/claude-skill-remember-fix ~/.claude/skills/remember-fix

# Windows (PowerShell)
git clone https://github.com/<your-user>/claude-skill-remember-fix $HOME\.claude\skills\remember-fix
```

Restart Claude Code. The skill will appear as `remember-fix` in the available skills list.

## Usage

After Claude finishes a fix you want to remember, just say one of:

- `/remember-fix`
- `remember this fix`
- `save as rule`
- `turn this into a rule`
- `don't make this mistake again`

The skill takes over from there.

## Example

You just changed `mdc-button` to `mat-button` across several `.scss` files. You run:

```
/remember-fix
```

Claude responds:

```
Detected fix:
  Problem:       Material 3 styles target the wrong CSS class prefix
  Wrong pattern: .mdc-button { ... }
  Right pattern: .mat-button { ... }
  Scope:         *.scss
  Reason:        Angular Material exposes mat-* classes; mdc-* is internal and unstable

Proposed rule:
  - MUST: use the .mat-* class prefix when overriding Angular Material component styles
  - MUST NOT: target .mdc-* classes — internal MDC selectors are not part of the public API
```

You confirm `Yes` and choose `Project rules`. The skill appends the two bullets to `./.claude/rules/styling.md` under the existing `# CSS & Styling` section. Done.

## Where rules live

| Scope | Location | Loaded by |
|---|---|---|
| Project | `<repo>/.claude/rules/*.md` | Claude Code, when working in that repo |
| Global | `~/.claude/rules/*.md` | Claude Code, in every project |

Rule files use path-scoped frontmatter, e.g.:

```yaml
---
paths:
  - 'src/**/*.scss'
---
```

`remember-fix` preserves the existing frontmatter when appending, and creates a sensible `paths:` glob when starting a new file.

## Design rules the skill enforces

- Never invents fixes — only captures what is actually present in the current session edits or `git diff`.
- Never commits, stages, or pushes.
- Always asks before writing.
- Skips duplicates — if an equivalent bullet already exists in the matched section, the skill tells you and stops.
- Skill UI is English; rule bullets adopt the language of the existing target file (so a German `styling.md` stays German).

## Contributing

Issues and PRs welcome. Keep the skill single-file (`SKILL.md`) and dependency-free.

## License

MIT — see [LICENSE](LICENSE).
