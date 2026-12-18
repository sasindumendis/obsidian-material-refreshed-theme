# AGENTS.md

Compact instructions for working in this repository.

## Repository shape

- This is a single Obsidian theme: `manifest.json` + `theme.css` at the repo root, plus `versions.json` for release metadata. There is no `package.json`, build step, test suite, or linter.
- The repo can be symlinked directly into `<vault>/.obsidian/themes/Material Refreshed`; `manifest.json` and `theme.css` must stay at the root.
- `theme.css` is a single ~3,300-line file organized into 11 numbered sections (1 design tokens, 2 Obsidian variable bridge, 3–7 chrome, 8 editor, 9 reading view, 10 graph/Canvas/Bases/PDF, 11 small polish + mobile). Section headers are the only table of contents; keep numbering and banner comments consistent if you add one.
- Screenshots (`screenshot.png`, `screenshot-reading.png`, `screenshot-syntax.png`) are referenced by `README.md`; keep them unless intentionally updating docs.

## Editing `theme.css`

- The Style Settings `/* @settings ... */` block at the top is CSS comment YAML consumed by the Style Settings plugin. Preserve the block comment syntax and all 16 accent preset options (Teal is the default; `allowEmpty: false`).
- Adding/changing an accent preset requires three coordinated edits: the `@settings` option list, a `body.material-accent-<name>` class in section 1, and its `--mt-accent` plus `--mt-accent-h`/`-s`/`-l`. Obsidian derives shade variables from the HSL trio, so setting only `--mt-accent` is not enough.
- Change colors via design tokens in section 1 and the Obsidian variable bridge in section 2 rather than hardcoding hex values in downstream rules. The Material amber caret (`--mt-cursor`) is a deliberate exception.
- Theme must remain dark even when Obsidian's base color scheme is "Adapt to system" or "Light": section 2 deliberately targets both `body.theme-dark` and `body.theme-light` together and sets `color-scheme: dark`. Follow that dual-selector pattern rather than writing `body.theme-dark` only.
- Translucency is kept enabled, not disabled: `body.is-translucent:not(.is-fullscreen)` rules in section 3 still exist to force opaque layered surfaces with `!important`. Preserve them.
- No font files are bundled; typography uses system/Google font stacks with Literata for prose.

## Releases

- Keep `manifest.json` `version` and `versions.json` in sync: `versions.json` maps theme version -> `minAppVersion` (currently `"1.0.0": "1.15.0"`).
- `manifest.json` `minAppVersion` is `"1.15.0"`; the CSS header says tested with Obsidian 1.15.x. Some rules target 1.15-specific selectors (e.g. rounded-tab curve decorations), so check version-sensitive rules when changing chrome.

## Verification

- No automated checks exist. Verify CSS changes by loading the theme in Obsidian (or reviewing selector/variable consistency manually), and check `manifest.json`/`versions.json` remain valid JSON.
- Keep `.gitignore` entries intact; repo-local Obsidian state (`.obsidian/`, `.trash/`) should stay untracked.
