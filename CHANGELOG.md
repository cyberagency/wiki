# Changelog

## [1.1.0] - 2026-08-06

### Added
- **Theming overhaul**: 12 built-in presets across 8 families (Classic, GitHub, Paper, Solarized, Soft Blue, Ayu, Dracula, Nord, Midnight) with System/Light/Dark mode. *Justification: unified the previously hardcoded palettes into a maintainable registry.*
- **Full design-system customization**: base palette, brand & state colors, shape & scale (radius, button size, UI scale), interface colors, and complete button styling (primary/secondary/danger) with live preview.
- **ShareSystem**: Web Share API (text + files), clipboard with fallback, Blob download, `mailto:`/Gmail compose, QR code (≤800 chars), drag-and-drop, and print sharing of Markdown/HTML/wiki/link.
- **Optional content encryption**: PBKDF2 (600k, SHA-256) + AES-GCM, page-text only, verification token, lock screen.
- **Search improvements**: ranking, snippets, highlight, All/Title/Content/Tags filters, `#tag` and `tag:` syntax.
- **Tag cloud** with active state and tag autocomplete.
- **Data schema v4** and footer revision counter (`Canonical rev: #N`).

### Changed
- Syntax highlighting expanded to 30+ languages offline (Prism bundled).
- GFM-style rendering refinements for headings, lists, tables, task lists, and code blocks.

### Notes
- `themes.json` (external themes) is optional; the app degrades gracefully without it.
- Only English UI is shipped; language selector offers en/fr/nl/de with English fallback.

## [1.0.0] - 2026-08-03

### Added
- Initial release: single-file, offline-first Markdown wiki with search, tags, internal links, dual-layer persistence (canonical HTML + IndexedDB recovery), import/export, and GitHub update checker.
