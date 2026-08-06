---
title: User Guide
tags: [docs]
---

# User Guide

## Interface

**Header:** title, search with clear × and `Ctrl+K` hint, Theme & Options (settings-page-2), Save / Import (includes share actions download/copy/email/QR), + New Page.

**Sidebar:** sort dropdown Alphabetical / Recently Modified / Recently Created, collapse button `Ctrl+B` saves to localStorage wiki-sidebar-collapsed, search meta count and filters All/Title/Content/Tags when searching, page list active highlighted, tag cloud active state.

**Main toolbar:** last modified, Print, Edit, Delete (can't delete last page disabled).

**Content:** rendered Markdown via WikiMarkdown.parse, tag badges, clickable task checkboxes toggleTaskListItem updates file, internal wiki links internal-link.

**Editor:** title field, tag chips with autocomplete dropdown max 15 starts-with first then contains, if ≤20 total shows up to 10 even when empty, toolbar bold italic H1-H3 bullet numbered quote code link, Markdown / Preview tabs controlled by editorTabs setting, Save / Cancel.

**Footer:** save status Canonical In-Sync / Unsaved + Recovery Saved / Encrypted / Locked, revision.

**Sharing modal:** result box share-result-title/content, QR container qrcode-canvas max-width 100% white background border radius, drag container with link draggable true.

## Pages

- **Create:** + New Page or `Ctrl+N` — ID slugified title, collision -2, reserved base-page then -2, new content, tag draft
- **Edit:** Edit Page or `Ctrl+E`, editor tabs setting
- **Delete:** Delete → confirm if Confirm Delete setting on; cannot delete last page
- **Navigate:** sidebar openPage, `[[link]]` click hash, hash #page-id, startup page setting, task checkbox toggles markModified

## Writing

See [markdown](markdown.md) and [code-blocks](code-blocks.md) — custom parser placeholder @@CODEBLOCK_n@@, headings H1-H6, bold italic inline code, code blocks language hint alias map, tables |, blockquote >, HR --- and === both, lists nested 2 spaces, task lists - [ ] / - [x] clickable, internal links `[[page-id]]`, paragraphs blank line.

Toolbar select then button, Ctrl+B / Ctrl+I inside editor bold/italic selection saved.

Preview live rendering Prism.highlightAllUnder.

## Organizing

- Tags: [tags](tags.md) chip input autocomplete cloud
- Links: [links](links.md) `[[page-id]]` reserved handling
- Search: [search](search.md) instant filters ranking

## Appearance

Themes 12 presets across 8 families classic github paper solarized soft-blue ayu dracula nord midnight Mode System auto follows prefers-color-scheme, Light, Dark. Base Palette, Brand & State, Shape & Scale Radius 0-20px Button Size Small/Medium/Large UI Scale 90%/100%/105%/115%, Interface Colors, Buttons Full Customization Primary/Secondary/Danger Bg/Hover/Fg/Border Radius 4/6/8/Pill Border Width 1/0/2. Live preview. See [themes](themes.md) and [settings-page-2](settings-page-2.md).

## Sharing

Current page as Markdown frontmatter, as HTML wrapper, URL base#id, entire wiki HTML. Methods Web Share text and files if navigator.canShare, clipboard writeText fallback textarea, download Blob URL, mailto, Gmail compose, QR up to 800 chars, drag-drop, print. UTF-8 NFC normalized. See [sharing](sharing.md).

## Saving, Import, Printing

- Saving: [saving-and-persistence](saving-and-persistence.md) canonical HTML < → \u003C escaping, recovery IndexedDB
- Backups: [import-export](import-export.md) HTML, JSON, MD bundle frontmatter
- Printing: [printing](printing.md) current page only fixed stylesheet 1.5cm 12pt
- Settings: [settings-page-2](settings-page-2.md) 99 controls live preview
- Shortcuts: [keyboard-shortcuts](keyboard-shortcuts.md)


### Printing the whole wiki

Use **Entire Wiki → Print Wiki** to print all sections/pages in the order defined in the sidebar. If you filter the sidebar by a tag (click a tag), only pages with that tag will be printed. The print preview window shows how many pages will be printed and which filter is active.
