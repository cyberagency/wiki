# Changelog

## [1.3.1] - 2026-08-16

### Added
- **Favorites**: star pages from the header/sidebar and sort the sidebar by `Favorites` via a new `FavoritesManager`; the option auto-appears/disappears based on starred pages. *Justification: quick access to the most-used pages without tags or search.*
- **Publish Online**: publish the current page or the entire wiki to a GitHub repository through the API (repo/branch/token, public URL, preview, encrypted/unsaved warnings). *Justification: one-click static hosting of the wiki without leaving the app.*
- **Import Old Wiki — Full Restore**: import pages including tags, custom fields, and settings from a previous wiki file (`.html`/`.json`). *Justification: previously tags/custom fields were dropped on old-wiki import.*
- **`Soft Blue` theme preset** shipped as the new default with a refreshed palette (accent `#3b82f6`, light background `#f8fbff`). *Justification: default appearance update accompanying the v1.3.1 visual refresh.*
- **i18n strings** for the new features (Favorites, Soft Blue, Publish Online) across en/fr/nl/de. *Justification: keep the 4-locale UI complete.*

### Changed
- **`wiki.html` updated to v1.3.1** (schema 5, revision 23): new Favorites + Publish Online + Old Wiki Import features, updated settings (`themePreset: soft-blue`, `defaultTagFilter: Documentation`, `customFieldDefs`), and a final `safe-final` wrapper. *Justification: publish the latest canonical wiki as v1.3.1.*
- **Doc links re-exported for GitHub**: wiki `[[id|label]]` links rewritten to relative Markdown links (`markdown/*.md`, `../README.md`), unchanged in content from v1.2.0. *Justification: internal wiki syntax does not resolve on GitHub; page content itself is unchanged.*
- **README footer bumped** to `*Version 1.3.1 — schema 5.*`. *Justification: reflect the released version in the documentation entry point.*

## [1.2.0] - 2026-08-12

### Added
- **New documentation set**: 19 wiki pages covering every engine feature (getting started, features, markdown, mermaid, LaTeX, tags, search, graph & navigation, history, encryption, import/export, themes, AI assistant, shortcuts, offline/recovery, architecture, use cases, FAQ), published as `README.md` + `markdown/`. *Justification: replaces the v1.1.0 docs with the current exhaustive Guide set exported from the wiki.*
- **`themes.json` shipped**: 100 external theme presets (light/dark, 8 families) served from repo root at `./themes.json`. *Justification: the wiki fetches external themes over http/https when present, expanding the built-in registry.*

### Changed
- **Data schema v5**: `wiki.html` updated to schema 5. *Justification: publish the latest wiki content as v1.2.0.*
- **Doc links converted for GitHub**: wiki `[[id|label]]` links rewritten to relative Markdown links (`markdown/*.md`, `../README.md`). *Justification: internal wiki syntax does not resolve on GitHub.*
- **`markdown/` folder normalized to kebab-case filenames**. *Decision: cleaner GitHub URLs, matching the v1.1.0 release convention.*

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
