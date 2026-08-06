---
title: Planned Features & Inactive Controls
tags: [imported]
---

# Planned Features & Inactive Controls

> Developer / roadmap page. Documents UI controls that are saved with the wiki but currently have no effect on behavior. Verified against wiki.html — controls exist in settings panel and stored in wikiData.settings JSON but no implementation reads them yet.

Controls below appear in settings panel and stored but toggling does not change behavior. Tracked here so intended purpose not lost.

## Search — 3 toggles

- **Fuzzy Search** (Settings → Search → setting-search-fuzzy): Allow approximate matches intended to enable near-miss matching via Levenshtein or similar currently search exact partial case-insensitive only.
- **Highlight Matches** (Settings → Search → setting-search-highlight): match highlighting via <mark> always applied regardless toggle.
- **Include Tags** (Settings → Search → setting-search-tags): tags always included in search index tagsLower toggle not wired.

Implementation note buildSearchIndex() always includes tags always highlights.

## Markdown Display — 2 selects

- **Code Block Theme** (Settings → Markdown Display → setting-code-block-theme): Default / Dark / Light High Contrast intended to switch Prism theme CSS currently fixed theme.
- **Table Style** (Settings → Markdown Display → setting-table-style): Default Grid / Striped Rows / Minimal intended table CSS variants currently default grid only.

## Printing — 4 controls

- **Hide Sidebar in Print** (setting-print-hide-sidebar) and **Hide Header in Print** (setting-print-hide-header): print stylesheet @media print already hides header sidebar footer toolbar etc toggles not wired.
- **Print Font Size** (setting-print-font-size 12pt/14pt/16pt) and **Print Margin** (setting-print-margin 0.5in/0.75in/1in): stored but print CSS uses fixed @page { margin: 1.5cm } and font-size 12pt.

See [printing](printing.md).

## Storage & Advanced — 3 controls

- **Autosave to File Handle** (Settings → Advanced → setting-autosave): When file handle available auto-save on changes intended to call fileSystemHandle.createWritable() on every markModified() currently manual Ctrl+S still needed.
- **Show Unsaved Badge** (Settings → Advanced → setting-show-unsaved-badge): unsaved/recovery status always shown in footer #storage-status-text and Canonical rev header-badge toggle not wired.
- **Default Export Format** (Settings → Advanced → setting-export-format): HTML / JSON / Markdown Save/Import menu always shows all options default not used to pre-select.

## Other notes

- Language selector offers en/fr/nl/de but only WikiI18n.en bundle shipped other selections fallback English via wikiTranslate(k) → en.
- Theme Mode System follows prefers-color-scheme via matchMedia listener implemented.
- Sharing system fully implemented Web Share clipboard QR email Gmail drag-drop download print see [sharing](sharing.md).

See [settings-page-2](settings-page-2.md) for settings panel reference [limitations](limitations.md) for honest list [browser-compatibility](browser-compatibility.md) for what works where.
