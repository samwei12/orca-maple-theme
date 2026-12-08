# Maple Theme for Orca

A pair of calm, eye-friendly application and terminal themes for [Orca](https://www.onorca.dev), inspired by [obsidian-theme-maple](https://github.com/subframe7536/obsidian-theme-maple) and [vscode-theme-maple](https://github.com/subframe7536/vscode-theme-maple).

![Maple Theme Preview](images/cover.png)

## Included Themes

### Application Themes
- **Maple Light** (`maple-light`): Soft warm off-white surfaces (`#f8f7f4` / `#fbfaf8` / `#ece9e2`) paired with warm slate ink (`#2f3846`), roasted maple accents (`#7a5c3a`), and natural botanical syntax highlighting.
- **Maple Dark** (`maple-dark`): Low-saturation purple-tinted charcoal surfaces (`#1b1a1e` / `#1f1d23` / `#161519`) paired with lavender-mist ink (`#d8d5e2`), pastel violet accents (`#a998d6`), and airy low-saturation pastel syntax highlighting.

### Terminal Themes
- **Maple Light** (`terminal/maple-light.json`): Matching warm paper background (`#fbfaf8`) with legible light-mode ANSI 16 colors.
- **Maple Dark** (`terminal/maple-dark.json`): Matching purple-tinted charcoal background (`#1b1a1e`) with soft pastel ANSI 16 colors.

## Usage

After installing the plugin:

1. Open **Settings → Appearance**.
2. Set **Light theme** to **Maple Light** and **Dark theme** to **Maple Dark**.
3. Open **Settings → Terminal** (or Appearance → Terminal theme) and select **Maple Light** / **Maple Dark** for matching terminal ANSI colors.

## Design Notes

- **Zero code execution**: Pure data plugin (`execution: "data"`), no background worker, no permissions required.
- **Verified contrast**: All UI text/surface pairs meet WCAG AA (≥ 4.5:1), Git decorations meet ≥ 3:1 against the sidebar, and every syntax token meets ≥ 3:1 against the editor surface so Orca applies the full palette without dropping tokens.
- **No bundled fonts**: Respects your configured Orca interface, editor, and terminal fonts (pairs well with [Maple Mono](https://github.com/subframe7536/maple-font)).

## Local Validation

```sh
orca plugin validate . --json
orca plugin inspect . --json
```

## Attribution

Inspired by the Maple theme family created by [subframe7536](https://github.com/subframe7536):
- [obsidian-theme-maple](https://github.com/subframe7536/obsidian-theme-maple) (UI surface derivation and warm light / purple-tinted dark palette)
- [vscode-theme-maple](https://github.com/subframe7536/vscode-theme-maple) (syntax highlighting and ANSI color philosophy)

This is an unofficial community port tailored for Orca's semantic token system. Licensed under [MIT](LICENSE).
