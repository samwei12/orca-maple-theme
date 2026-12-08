# Maple Theme for Orca

A pair of atmospheric, eye-friendly application and terminal themes for [Orca](https://www.onorca.dev), inspired by [obsidian-theme-maple](https://github.com/subframe7536/obsidian-theme-maple) and [vscode-theme-maple](https://github.com/subframe7536/vscode-theme-maple).

![Maple Theme Preview](images/cover.png)

## Included Themes

### Application Themes
- **Maple Light** (`maple-light`): Layered warm parchment surfaces (`#e2dbcc` chrome → `#e9e3d5` sidebar → `#f7f4ec` canvas → `#fbf9f3` editor) paired with Maple sage-green accents (`#4c7241` / `#d4e0ca` active highlight), warm amber emphasis (`#7d4512`), rose inline code (`#a33c3c`), and botanical syntax highlighting.
- **Maple Dark** (`maple-dark`): Layered twilight plum-indigo surfaces (`#141320` chrome → `#1b1a2a` sidebar → `#222132` canvas → `#29273c` cards → `#322e4a` bubbles) paired with luminous lavender-white active text (`#f2effd`), clear indigo-violet active selection (`#3a3459` + `#7c6eb5` border), champagne-amber bold emphasis (`#f3d59c`), rose-coral inline code (`#f2b6b0`), and soft pastel syntax highlighting.

### Terminal Themes
- **Maple Light** (`terminal/maple-light.json`): Matching warm ivory background (`#fbf9f3`) with legible light-mode ANSI 16 colors and sage cursor (`#4c7241`).
- **Maple Dark** (`terminal/maple-dark.json`): Matching twilight indigo background (`#1f1e2e`) with soft pastel ANSI 16 colors and lavender cursor (`#b7a2f0`).

## Usage

After installing the plugin:

1. Open **Settings → Appearance**.
2. Set **Light theme** to **Maple Light** and **Dark theme** to **Maple Dark**.
3. Open **Settings → Terminal** (or Appearance → Terminal theme) and select **Maple Light** / **Maple Dark** for matching terminal ANSI colors.

## Design Notes

- **Zero code execution**: Pure data plugin (`execution: "data"`), no background worker, no permissions required.
- **Layered visual hierarchy**: Multi-tier surface elevation distinguishes tab bar, left workspace sidebar, main chat/editor canvas, right panel, cards, user bubbles, and active selections at a glance, while separating active sidebar titles cleanly from muted metadata and host badges.
- **Verified contrast**: All UI text/surface pairs meet WCAG AA (≥ 4.5:1), Git decorations meet ≥ 3:1 against the sidebar, and every syntax token meets ≥ 3:1 against the editor surface so Orca applies the full palette without dropping tokens.
- **No bundled fonts**: Respects your configured Orca interface, editor, and terminal fonts (pairs well with [Maple Mono](https://github.com/subframe7536/maple-font)).

## Local Validation

```sh
orca plugin validate . --json
orca plugin inspect . --json
```

## Attribution

Inspired by the Maple theme family created by [subframe7536](https://github.com/subframe7536):
- [obsidian-theme-maple](https://github.com/subframe7536/obsidian-theme-maple) (UI surface depth, warm parchment + sage light palette, and twilight indigo dark palette)
- [vscode-theme-maple](https://github.com/subframe7536/vscode-theme-maple) (syntax highlighting and ANSI color philosophy)

This is an unofficial community port tailored for Orca's semantic token system. Licensed under [MIT](LICENSE).
