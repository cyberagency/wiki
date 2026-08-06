---
title: Development
tags: [docs]
---

# Development

No build step. Edit wiki.html directly. Single file contains all.

## Version

Version information lives in few places:

- WikiI18n.en.version 'Markdown Wiki v' + '1.1.0' shown in footer
- wikiData.settings.currentVersion '1.1.0' displayed in Settings → Advanced and footer via updateVersionDisplays()
- "schemaVersion": 4 in #wiki-data JSON bump when data shape changes
- Canonical rev: #N revision counter in footer #autosave-status bumped on every markModified()
- BUILTIN_THEME_PRESETS 12 presets ShareSystem capability detection

To bump version update currentVersion default and i18n version string keep schemaVersion in sync when data shape changes update readme docs.

## Where things live

- #wiki-data JSON canonical pages 23 including sharing settings 99 controls
- <style> CSS variables --bg --fg etc layout Prism theme search UI print @media print tags copy button QR modal drag-drop
- Prism.js bundled Prism.languages + alias map
- WikiMarkdown custom parser parse(md) uses @@CODEBLOCK_n@@ placeholders parseLists()
- WikiI18n en object + wikiTranslate(k) fallback
- WikiCrypto PBKDF2 600k SHA-256 + AES-GCM 12B IV 16B salt verification token
- ShareSystem IIFE capability detection + content generators Markdown/HTML/Wiki/Link + Actions share download copy email QR drag-drop print
- BUILTIN_THEME_PRESETS + THEME_REGISTRY + getResolvedTheme() + applyThemePresetRuntime() 12 presets family resolution
- App IIFE state wikiData activePageId activeTagFilter unsavedChanges fileSystemHandle session only encryptionKey searchIndex UI search persistence import/export events modals

## Modifying Markdown

Edit WikiMarkdown.parse() order code blocks placeholder tables inline code headings H1-H6 blockquote HR --- and === lists via parseLists() internal links `[[id]]` regex bold/italic paragraphs split by blank line. Add regex before paragraph split. Keep placeholder protection.

## Adding Prism languages

Prism inlined. Add grammar to Prism.languages and alias if needed in alias map near top. Existing alias map includes c++→cpp js→javascript etc. Ensure class language-xxx preserved for highlighting.

## Themes

Edit BUILTIN_THEME_PRESETS array 12 objects id name family mode description colors 40+ keys. Add new preset copy existing change id/family/mode/colors. Register via THEME_REGISTRY. Resolution via resolveThemeId(family mode). Add to settings select setting-theme-preset optgroups.

## Sharing

Edit ShareSystem IIFE detectCapabilities() content generators getPageAsMarkdown/HTML/Wiki getPageInternalLink Actions object. QR via ensureQRCodeLib() + generateQRCodeToCanvas(). Modals openShareResult(). All UTF-8 NFC normalized.

## Translations

Add to WikiI18n:

```
WikiI18n.fr = { newPage: "+ Nouvelle Page", ... }
```

wikiTranslate() falls back to en. applyWikiLanguage() looks for [data-i18n]. Language dropdown offers en/fr/nl/de but only English bundle shipped other selections fallback English. See [todo](todo.md).

## Persistence flow

markModified(page) → bump revision set dates unsavedChanges true getPersistableWikiData() encrypts if needed per page IV saveToRecoveryDB() IndexedDB PersonalWikiRecoveryDB updateStorageStatus() buildSearchIndex().

Canonical save generateCanonicalHTMLString() clones DOM cleans modals serializes JSON with <→\u003C via serializeWikiDataForHTML() injects into #wiki-data.

## Search index

buildSearchIndex() maps pages to titleLower tagsLower plain via stripMarkdownToPlain() strips fences links. Called on boot and after markModified. Scoring in search function title exact/startsWith/contains tags content phrase all-terms + proximity.

## Inactive settings

Several settings toggles stored but not yet wired see [todo](todo.md): Fuzzy Search Highlight Matches Include Tags Code Block Theme Table Style Print options Autosave to File Handle Show Unsaved Badge Default Export Format.

## Testing manually

- Open file:// and http://localhost:8000
- Console wikiData.pages.length searchIndex WikiCrypto ShareSystem THEME_REGISTRY
- Test save Chromium Save As + Ctrl+S Firefox download
- Test recovery edit don't save HTML close tab reopen → conflict modal
- Test encryption enable save HTML reload → lock screen
- Test import HTML JSON MD check reserved IDs → settings-page-2
- Test sharing clipboard download email Gmail QR ≤800 and >800 drag-drop Web Share if supported print
- Test themes switch 12 presets + System mode + OS dark/light toggle
- No automated tests manual only

See [architecture](architecture.md) for high-level.
