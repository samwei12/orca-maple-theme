# Maple Theme for Orca

A pair of atmospheric, eye-friendly application and terminal themes for [Orca](https://www.onorca.dev) with the official [Maple Mono](https://github.com/subframe7536/maple-font) WOFF2 font bundled, inspired by [obsidian-theme-maple](https://github.com/subframe7536/obsidian-theme-maple) and [vscode-theme-maple](https://github.com/subframe7536/vscode-theme-maple).

![Maple Theme Preview](images/cover.png)

## Included Contributions

### Application Themes
- **Maple Light** (`maple-light`): Layered warm parchment surfaces (`#e2dbcc` chrome → `#e9e3d5` sidebar → `#f7f4ec` canvas → `#fbf9f3` editor) paired with Maple sage-green accents (`#4c7241` / `#d4e0ca` active highlight), warm amber emphasis (`#7d4512`), rose inline code (`#a33c3c`), and botanical syntax highlighting.
- **Maple Dark** (`maple-dark`): Layered twilight plum-indigo surfaces (`#141320` chrome → `#1b1a2a` sidebar → `#222132` canvas → `#29273c` cards → `#322e4a` bubbles) paired with luminous lavender-white active text (`#f2effd`), clear indigo-violet active selection (`#3a3459` + `#7c6eb5` border), champagne-amber bold emphasis (`#f3d59c`), rose-coral inline code (`#f2b6b0`), and soft pastel syntax highlighting.

### Terminal Themes
- **Maple Light** (`terminal/maple-light.json`): Matching warm ivory background (`#fbf9f3`) with legible light-mode ANSI 16 colors and sage cursor (`#4c7241`).
- **Maple Dark** (`terminal/maple-dark.json`): Matching twilight indigo background (`#1f1e2e`) with soft pastel ANSI 16 colors and lavender cursor (`#b7a2f0`).

### Bundled Font
- **Maple Mono** (`v7.9`, Latin WOFF2 with ligatures & cursive italics): 8 static faces (`400`, `500`, `600`, `700` × `normal` and `italic`, ~635 KiB total).
  - CJK characters automatically fall back to your system font (e.g. PingFang SC on macOS). The CN-bundled edition (`MapleMono-CN`) exceeds Orca's 2 MB per-file and 8 MB total plugin font limits, so the official Latin WOFF2 build is bundled instead.

## Usage

After installing the plugin:

1. **Application Theme**: Open **Settings → Appearance**, set **Light theme** to **Maple Light** and **Dark theme** to **Maple Dark**.
2. **Terminal Theme**: Open **Settings → Terminal** (or Appearance → Terminal theme) and select **Maple Light** / **Maple Dark**.
3. **Maple Mono Font** (applied only once selected):
   - **Terminal**: **Settings → Terminal → Font family** → pick `Maple Mono (local.maple-theme)` (or `Maple Mono (samwei12.maple-theme)` for GitHub/marketplace installs); enable **Font ligatures** if desired.
   - **Editor**: **Settings → Editor → Editor font family** → pick `Maple Mono (...)` (or leave empty to inherit the terminal font).
   - **Interface (optional)**: **Settings → Appearance → IDE font** → pick `Maple Mono (...)`.

## Design Notes

- **Zero code execution**: Pure data plugin (`execution: "data"`), no background worker, no permissions required.
- **Layered visual hierarchy**: Multi-tier surface elevation distinguishes tab bar, left workspace sidebar, main chat/editor canvas, right panel, cards, user bubbles, and active selections at a glance, while separating active sidebar titles cleanly from muted metadata and host badges.
- **Verified contrast**: All UI text/surface pairs meet WCAG AA (≥ 4.5:1), Git decorations meet ≥ 3:1 against the sidebar, and every syntax token meets ≥ 3:1 against the editor surface so Orca applies the full palette without dropping tokens.

## Local Validation

```sh
orca plugin validate . --json
orca plugin inspect . --json
```

## Attribution & Licensing

- Theme files, manifest, and artwork are licensed under [MIT](LICENSE).
- Bundled `Maple Mono` (`v7.9`) WOFF2 font files are unmodified official releases from [subframe7536/maple-font](https://github.com/subframe7536/maple-font), licensed under [SIL Open Font License 1.1](fonts/OFL-1.1.txt).
- Color palette inspired by [obsidian-theme-maple](https://github.com/subframe7536/obsidian-theme-maple) and [vscode-theme-maple](https://github.com/subframe7536/vscode-theme-maple) by [subframe7536](https://github.com/subframe7536).
