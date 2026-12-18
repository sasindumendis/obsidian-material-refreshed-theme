# Material Refreshed for Obsidian

An Obsidian theme optimized for Literata, with Material colors.

![Material Refreshed in Obsidian reading view](screenshot-reading.png)

![Code blocks and tables in Material Refreshed](screenshot-syntax.png)

*Screenshots use Literata font at Obsidian's default 16px text size.*

## Gotchas

- When Translucency setting is on, CSS guards keep the layered Material Refreshed surfaces opaque.
- The palette also stays dark even if Obsidian's base color scheme is set to "Adapt to system" or "Light".
- Text styling is optimized for [Literata](https://fonts.google.com/specimen/Literata) font for notes and headings (Georgia fallback), Inter for the interface, and JetBrains Mono for code. But no font files are bundled. Obsidian's Appearance font settings take precedence.

## Install

Download `manifest.json` and `theme.css` from the [latest GitHub release](https://github.com/sasindumendis/obsidian-material-refreshed-theme/releases/latest) into `<vault>/.obsidian/themes/Material Refreshed/`.

Or clone the repository directly into your vault's themes folder:

```sh
git clone https://github.com/sasindumendis/obsidian-material-refreshed-theme "<vault>/.obsidian/themes/Material Refreshed"
```

Or copy this repository into your vault's themes folder and rename it to `Material Refreshed`:

  ```sh
  cp -R obsidian-material-refreshed-theme "<vault>/.obsidian/themes/Material Refreshed"
  ```

The repository root is already an Obsidian theme folder (`manifest.json` + `theme.css`). You can also symlink it instead of copying:

  ```sh
  ln -s "$PWD/obsidian-material-refreshed-theme" "<vault>/.obsidian/themes/Material Refreshed"
  ```

In Obsidian, open **Settings → Appearance → Themes** and select **Material Refreshed**.

*(Optional)* Enable the **Style Settings** community plugin to switch the accent.

### Style Settings

Install the [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) plugin to switch the accent from **Settings → Style Settings → Material Refreshed → Accent**.

All 16 Material Theme presets are available: **Teal** (default), Blue, Cyan, Indigo, Purple, Pink, Red, Orange, Yellow, Lime, Green, Sky, Bright Teal, Acid Lime, Graphite, and Tomato.

The accent drives active tabs and files, links, tags, toggles, selection tints, and primary buttons. The caret stays classic Material amber.

## Credits

Inspired by the classic Material Theme color palette. This is an independent implementation.

See [NOTICE](NOTICE) for the full attribution.

## License

[MIT](LICENSE)
