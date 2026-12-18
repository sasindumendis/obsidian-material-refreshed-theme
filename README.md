# Material Refreshed for Obsidian

A Material Theme for Obsidian built on the **Material Refreshed** palette, with Material Theme's classic syntax colors. It brings the same blue-slate surfaces and accent language to Obsidian's editor, reading view, file explorer, command palette, settings, graph, canvas, and Bases.

![Material Refreshed in Obsidian reading view](screenshot-reading.png)

![Code blocks and tables in Material Refreshed](screenshot-syntax.png)

*Screenshots use Literata at Obsidian's default 16px prose size. `screenshot.png` is the 512×288 store image.*

## Highlights

- **Material Refreshed surfaces** — editor `#263238`, panels and tab bar `#2A373C`, title and status bars `#2D3A3F`, elements `#313E43`, borders `#384549`, text `#EEFFFF`, muted `#97AAB2`, accent `#80CBC4`.
- **Material syntax, everywhere** — keywords `#89DDFF`, storage `#C792EA`, functions `#82AAFF`, types/classes `#FFCB6B`, strings `#C3E88D`, numbers `#F78C6C`, booleans `#FF9CAC`, tags/attributes `#F07178` / `#C792EA`, italic `#657D87` comments. Applied to Live Preview, source mode, and reading-view code blocks.
- **Neutral Markdown text** — headings, bold, italic, and blockquotes keep the normal text color instead of being recolored. Blockquotes stay italic with an accent border; links and tags use the accent; callouts use Material's semantic colors (blue note, cyan tip, green success, amber warning, red danger, purple example, grey quote).
- **Clean IDE-style chrome** — flat tabs, soft-tinted active tab and active file (no accent rails), amber `#FFCC00` caret, teal-tinted selections, amber active search matches, themed menus and quick switcher, teal primary buttons, red destructive buttons, compact toggles, and themed settings.
- **All the Obsidian extras** — properties, embeds, footnotes, highlights, tasks, Graph view, Canvas, Bases, PDF, and mobile fallbacks.
- **Translucency-friendly** — works with Obsidian's Translucency setting on or off. When translucency is on, CSS guards keep the layered Material Refreshed surfaces opaque.
- **Dark in any base mode** — the palette also stays dark if Obsidian's base color scheme is set to "Adapt to system" or "Light".
- **Prose typography** — [Literata](https://fonts.google.com/specimen/Literata) for notes and headings (Georgia fallback), Inter for the interface, and JetBrains Mono for code. The theme sets a 1.65 line height, a 66ch measure, and optical sizing with synthetic bold disabled. No font files are bundled. Obsidian's Appearance font-family and font-size controls take precedence: pick Literata (or leave Text font empty to use the theme stack), and set the prose size you like from the slider.

## Style Settings

Install the [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) plugin to switch the accent from **Settings → Style Settings → Material Refreshed → Accent**.

All 16 Material Theme presets are available: **Teal** (default), Blue, Cyan, Indigo, Purple, Pink, Red, Orange, Yellow, Lime, Green, Sky, Bright Teal, Acid Lime, Graphite, and Tomato.

The accent drives active tabs and files, links, tags, toggles, selection tints, and primary buttons. The caret stays classic Material amber `#FFCC00`.

## Installation

### From GitHub

Clone the repository directly into your vault's themes folder:

```sh
git clone https://github.com/sasindumendis/obsidian-material-refreshed-theme "<vault>/.obsidian/themes/Material Refreshed"
```

Then open **Settings → Appearance → Themes** and select **Material Refreshed**.

### Manual

1. Copy this repository into your vault's themes folder and rename it to `Material Refreshed`:

   ```sh
   cp -R obsidian-material-refreshed-theme "<vault>/.obsidian/themes/Material Refreshed"
   ```

   The folder must contain `manifest.json` and `theme.css` directly.

2. In Obsidian, open **Settings → Appearance → Themes** and select **Material Refreshed**.
3. *(Optional)* Enable the **Style Settings** community plugin to switch the accent.

### Using this checkout directly

The repository root is already an Obsidian theme folder (`manifest.json` + `theme.css`). You can symlink it instead of copying:

```sh
ln -s "$PWD/obsidian-material-refreshed-theme" "<vault>/.obsidian/themes/Material Refreshed"
```

## Theme layout

`theme.css` is a single self-contained file, organised into sections:

1. **Design tokens** — palette, syntax colors, typography stacks, prose rhythm, derived helpers, and accent presets.
2. **Obsidian variable bridge** — maps the tokens onto Obsidian's own CSS variables (`--background-primary`, `--interactive-accent`, `--code-*`, `--callout-*`, `--bases-*`, and so on).
3. **Title bar, tabs, sidebars, view header** — flat tabs, default-height sidebar tab buttons, translucent-surface guards.
4. **Ribbon and status bar**.
5. **File explorer, search, backlinks, outline, tags**.
6. **Menus, command palette, suggestions, modals, notices, tooltips**.
7. **Buttons, inputs, toggles, settings**.
8. **Editor (CodeMirror 6 / Live Preview)** — caret, selections, active line, Markdown formatting, code-block and inline-code syntax, tags, highlights, tables.
9. **Reading view** — links, blockquotes, code blocks (Prism tokens), tables, lists, callouts, embeds, properties, footnotes.
10. **Graph, Canvas, Bases, PDF**.
11. **Polish and mobile**.

Tested against Obsidian **1.15.1** on macOS. Mobile fallback styles are included, but iOS and Android have not yet been tested. The theme has no plugin dependencies; Style Settings is optional and only adds the accent picker.

## Credits and attribution

- **Material Theme** — original palette and syntax colors by Mattia Astorino ([@equinusocio](https://github.com/equinusocio)) and Material Theme contributors, licensed under Apache-2.0.
- **Material Refreshed for Zed** — surface palette, accents, and syntax tuning by Sasindu Mendis, licensed under Apache-2.0.
- **Obsidian** — variable names and selectors reference Obsidian 1.15's default `app.css`. Obsidian is a trademark of Dynalist Inc. This project is an independent implementation and is not affiliated with or endorsed by Obsidian or Material Theme.

See [NOTICE](NOTICE) for the full attribution.

## License

[Apache-2.0](LICENSE)
