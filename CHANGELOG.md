# Changelog

## [referentiel-mathematique-v1.0.0] - 2026-08-16

### Added
- **New variant "Referentiel mathematique"**: full math revision wiki for Fédération Wallonie-Bruxelles secondary education, published as a variant on branch `variant/referentiel-mathematique` (tag `referentiel-mathematique-v1.0.0`), forked from the `1.2.0` engine release. *Justification: the FWB math content is a distinct content set from the base engine wiki; variant tags isolate it from `main` so future engine releases never overwrite it.*
- **99 FWB pages published**: 98 lesson/reference pages in `markdown/` plus `README.md` (home page), replacing the base engine documentation set. *Justification: GitHub's markdown renderer cannot resolve wiki-internal `[[id|label]]` links.*
- **Frontmatter stripped** from all pages. *Justification: `created`/`modified`/`id` are wiki-internal metadata with no meaning in a static GitHub repo.*

### Changed
- **`wiki.html` replaced** with the FWB variant export (schema v5). *Justification: the branch must ship the variant's own wiki content.*
- **Doc links converted for GitHub**: `[[id|label]]` → `[label](id.md)` (pages), `[label](markdown/id.md)` (README), `[[home|…]]` → `[label](../README.md)`. *Justification: internal wiki syntax does not resolve on GitHub.*

### Notes
- `referenciel_markdown_bundle.zip` export artifact excluded from publication.
- Same wikiId as base 1.2.0 — change in-app if both wikis will be opened from the same origin/path.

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
