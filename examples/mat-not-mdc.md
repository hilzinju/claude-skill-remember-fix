# Example: Material `mat-*` instead of `mdc-*`

A worked example of a `remember-fix` invocation, end to end.

## Session before invocation

Earlier in the session, Claude made several edits like:

```diff
- .mdc-button {
-   background: var(--accent);
- }
+ .mat-mdc-button {
+   background: var(--accent);
+ }
```

across `src/app/shared/components/*.scss`. The user confirmed this was the right approach because targeting raw `.mdc-*` classes is fragile — those are internal Material MDC selectors that change between Angular versions.

## Invocation

```
> /remember-fix
```

## Skill output (step 2 — summary)

```
Detected fix:
  Problem:       Component styles target Angular Material's internal MDC classes
  Wrong pattern: .mdc-button, .mdc-text-field, .mdc-form-field { ... }
  Right pattern: .mat-mdc-button, .mat-mdc-text-field, .mat-mdc-form-field { ... }
  Scope:         src/**/*.scss
  Reason:        mdc-* classes are internal MDC primitives and change between Angular Material releases; mat-* are the public, stable wrappers

Proposed rule:
  - MUST: target the .mat-* (or .mat-mdc-*) class prefix when overriding Angular Material component styles
  - MUST NOT: target raw .mdc-* classes — they are MDC-internal and not part of Angular Material's public API, so they break across version upgrades
```

## Skill output (step 3 — verify)

User answers:

- "Is this captured fix correct?" → **Yes**
- "Where should the rule live?" → **Project rules**

## Step 4 — file selection

Skill scans `<repo>/.claude/rules/`, finds:

- `styling.md` — frontmatter `paths: ['src/**/*.scss']`, language: German
- `testing.md`
- `angular-components.md`

Topic match → `styling.md`. Language detected: German. Bullets are translated to German to match the file's existing language.

## Step 6 — final diff

```diff
@@ section: # CSS & Styling Regeln @@
   - MUST NOT: `body.light-mode &` in Component SCSS (View Encapsulation bricht das)
   - MUST NOT: Hardcodierte Farbwerte (`#hex`, `rgb()`) — immer Custom Properties
   - MUST NOT: `!important` ohne dokumentierten Grund
   - MUST NOT: `ngStyle` oder inline styles
+  - MUST: `.mat-*` (oder `.mat-mdc-*`) Klassen-Präfix beim Überschreiben von Angular-Material-Komponenten-Styles
+  - MUST NOT: rohe `.mdc-*` Klassen targetieren — sind MDC-intern, nicht Teil der Public API von Angular Material und brechen bei Versions-Upgrades
```

## Step 8 — final report

```
Saved to: .claude/rules/styling.md
Added:
  - MUST: .mat-* (oder .mat-mdc-*) Klassen-Präfix beim Überschreiben von Angular-Material-Komponenten-Styles
  - MUST NOT: rohe .mdc-* Klassen targetieren — sind MDC-intern, nicht Teil der Public API von Angular Material und brechen bei Versions-Upgrades
```

Next session in this repo, Claude loads `styling.md` automatically (because the path glob matches the `.scss` files Claude opens) and the rule prevents the regression.
