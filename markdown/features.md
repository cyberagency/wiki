# Features Overview

Exhaustive list — each feature has a dedicated page with step-by-step.

## Core

- **Single-file**: everything in one HTML, no build step
- **Offline-first**: CSP `default-src 'self' blob: data:` — works offline, airplane mode
- **No backend**: data in `<script id="wiki-data" type="application/json">`
- **Recovery**: IndexedDB `PersonalWikiRecoveryDB` → store `wiki_recovery`, key `_recoveryKey = origin+pathname+search::wikiId`, modal if `snapshot.revision > file.revision`

## Editing

- **Markdown**: CommonMark + GFM, live preview, toolbar (bold, italic, heading, link, code, quote, list, table)
- **WYSIWYG**: `editor-wysiwyg` with floating toolbar
- **Mermaid**: `mermaid@10` via CDN, lazy loaded via `DependencyLoader.load('mermaid')`, graceful offline fallback — see [Mermaid](mermaid.md)
- **LaTeX**: KaTeX `katex@0.16`, inline `$...$` and block `$$...$$` — see [LaTeX](latex-math.md)
- **Prism**: syntax highlighting `prismjs`, theme `default`
- **Embed**: YouTube, Vimeo, Spotify, SoundCloud, Google Maps (allowlist in Settings)

## Organization

- **Tags**: `tags[]` per page, filter in sidebar, autocomplete, see [Tags](tags.md)
- **Search**: fuzzy, highlight, tags included, `search-input`, see [Search](search.md)
- **Graph**: `btn-graph` → force-directed canvas, nodes = pages, edges = `[[id]]` links
- **Story River**: `navigationMode` both/single/river, `StoryRiver.openIds[]`
- **Sidebar**: collapsible, width configurable, visibility toggle

## History & Versions

- **VersionHistory**: separate IndexedDB, `saveRevision(page, {reason})`, `clearRevisions()`, `deleteAllForWiki()`
- **Diff**: `history-diff-mode` side-by-side / inline
- **Restore**: `btn-restore-version` → restores snapshot
- **Limit**: `setting-history-limit` 1-100, see [History](history-versions.md)

## Security

- **Encryption**: `WikiCrypto`, AES-GCM, PBKDF2 iterations configurable (600k default), hash SHA-256/512, see [Encryption](encryption.md)
- **DEK wrapping**: random DEK wrapped by KEK derived from password, version 2 with full/readonly roles
- **Lock screen**: `encryption-lock-screen`, `isWikiLocked()`, `enterLockedState()`
- **CSP**: `object-src 'none'`, `frame-src` restricted

## Import / Export

- **Save Canonical**: `generateCanonicalHTMLString()` → clones `documentElement`, resets bound flags, serializes `wikiData` with `<` → `\u003C`, download/blob
- **Readonly Export**: `exportReadOnlyHTML()` → `IS_READONLY_EXPORT=true`, `saveToRecoveryDB=noop`, QR option
- **JSON Backup**: `exportJSONBackup()` → `wiki-backup-ISO.json`
- **MD Bundle**: `exportMarkdownBundle()` → one md per page or zip
- **Import**: `handleFileImports()` → `.html` wiki, `.json`, `.md` with frontmatter `--- title: tags: ---` + H1 fallback, see [Import/Export](import-export.md)

## Appearance

- **Themes**: `data-theme` system/light/dark, presets `github-light`, CSS vars `--bg`, `--fg`, `--accent`, etc., see [Customization](themes.md)
- **Layout**: `--content-w`, `--sidebar-w`, `--header-h`, `--radius`, `--content-pad-y`
- **Typography**: `title-font`, `page-font`, `editor-font`, `base-font-size`
- **Colors**: 20+ vars `colorAccent`, `sidebarBg`, `btnPrimaryBg`, etc.
- **Buttons**: size small/medium/large, radius, border width

## Productivity

- **AI Assistant**: `AIAssistant` → builds prompt Header+Content+Footer, copies to clipboard, opens `meta.ai` / custom URL, see [AI](ai-assistant.md)
- **Shortcuts**: configurable in Settings → Shortcuts, see [Shortcuts](shortcuts.md)
- **Share**: `ShareSystem` → copy text/md/html/link, download txt/md/html/wiki, email, print, QR canvas
- **Print**: `handlePrintPage()` with hide sidebar/header options
- **QR**: `qrcode` lib, `share-qrcode-canvas`

## System

- **Settings**: 100+ fields, `readSettingsForm()`, `populateSettingsForm()`, `applyWikiSettings(previewOnly)`, `migrateSettings()`
- **i18n**: `WikiI18n` en/fr/nl/de
- **Storage status**: footer `Canonical rev`, `Recovery rev`, `Storage: Saved / Unsaved`
- **File System Access**: `saveAsFileHandle()` if supported

See dedicated pages for step-by-step.
