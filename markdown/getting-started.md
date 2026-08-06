---
title: Getting Started
tags: [docs]
---

# Getting Started

## 1. Get the file

You need `wiki.html` — one file, v1.1.0, schema 4. Copy it anywhere.

## 2. Open it

Double-click `wiki.html`. No install. Works from `file://` and `http://`.

If `file://` blocks features (crypto, clipboard, Web Share), serve locally:

```
python -m http.server
```

Then open `http://localhost:8000`

## 3. Look around

- Top: search with clear × and `Ctrl+K` hint, Theme & Options, Save / Import (includes share actions), + New Page
- Left: page list, sort Alphabetical / Recently Modified / Recently Created, collapse `Ctrl+B`, search meta count + filters All/Title/Content/Tags when searching, tag cloud with active state
- Main: toolbar last modified, Print, Edit, Delete (can't delete last page), rendered content, tag badges, clickable task checkboxes
- Footer: save status In-Sync / Unsaved (Recovery Saved) / Encrypted / Locked, revision `Canonical rev: #N`
- Share modal: QR canvas white background, drag link draggable

## 4. Create your first page

**+ New Page** or `Ctrl+N` / `Cmd+N`.

- Title becomes ID: `My Project` → `my-project` (lowercased, non-alphanumeric → `-` via slugify)
- Collision → `my-project-2`, `-3` via ensureUniqueId()
- Reserved IDs `settings`, `settings-page`, `editor-container`, `view-mode-container`, `editor`, `wiki-data` become `base-page` then `base-page-2`
- New page gets tag `draft`, content `# Title\n\nStart typing...`
- Write Markdown, add tags: type `idea` + Enter or comma, paste comma list
- Editor has Markdown / Preview tabs (setting) and toolbar bold italic H1-H3 lists quote code link

## 5. Link pages

Write `[[my-project]]` in any page. Click jumps there. If missing, asks to create. See [links](links.md) — reserved handling important.

## 6. Search and tags

- `Ctrl+K` or `/` to search. See [search](search.md)
- `#idea` or `tag:idea` to search tags only
- Click `#tag` in sidebar to filter, combines with search query. See [tags](tags.md)

## 7. Share

- Current page → Share as Markdown with frontmatter, as HTML wrapper, URL base#id, entire wiki HTML
- Methods: Web Share text/files if canShare, clipboard writeText+fallback, download Blob, email mailto, Gmail compose, QR max 800 chars canvas, drag-drop link, print
- All NFC normalized UTF-8 safe
- See [sharing](sharing.md)

## 8. Save — important

Your wiki is the HTML file itself.

- **Chromium:** Save / Import → Save As File... once (showSaveFilePicker), then `Ctrl+S` writes directly fileSystemHandle memory only
- **Firefox/Safari:** `Ctrl+S` downloads `wiki_YYYY-MM-DD-HHMMSS.html` — replace old file

If you close without saving HTML, next open may show recovery dialog from IndexedDB `PersonalWikiRecoveryDB`. See [saving-and-persistence](saving-and-persistence.md)

## 9. Backup

Save / Import → Export JSON now and then, or copy HTML file.

Next: [user-guide](user-guide.md), [markdown](markdown.md), [sharing](sharing.md), [saving-and-persistence](saving-and-persistence.md)
