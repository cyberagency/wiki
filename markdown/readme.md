---
title: 📚 Markdown Wiki
tags: [docs]
---

# 📚 Markdown Wiki

A portable, offline-first Markdown knowledge base that lives in a single HTML file.

Open `wiki.html` in your browser and you have a full wiki — no server, no install, no build. Copy the file to a USB stick, Dropbox, or email and take it anywhere.

## Why this wiki?

> **The HTML file is the wiki.**

Inside `wiki.html` there's JSON with all your pages. The app, styling, highlighting, and content travel together. Your browser keeps a temporary recovery copy if you crash, but the file is what you backup and move.

- One file, everything bundled
- Offline-first, no CDN
- Works from `file://` or `http://`
- Markdown, no tracking

## Features at a glance

**Portable Wiki** — one file you can copy anywhere.

**Markdown** — live preview and toolbar. See [markdown](markdown.md)

**Code & Highlighting** — 30+ languages offline, copy button hover desktop always visible mobile. See [code-blocks](code-blocks.md)

**Search that actually helps** — titles, content, tags, ranking, snippets, highlights, filters All/Title/Content/Tags, `#tag` and `tag:` support, keyboard nav Ctrl+K / / / Arrows / Enter / Esc. See [search](search.md)

**Tags** — chips, autocomplete max 15 starts-with first then contains, cloud. See [tags](tags.md)

**Internal Links** — `[[page-id]]` to connect pages, reserved IDs auto-suffixed. See [links](links.md)

**Sharing** — Web Share API text+files via canShare, clipboard writeText+fallback, download Blob, email mailto, Gmail compose, QR code up to 800 chars canvas, drag-drop draggable, print. All NFC normalized UTF-8 safe offline. See [sharing](sharing.md)

**Save & Recovery** — HTML file is truth, browser is safety net IndexedDB PersonalWikiRecoveryDB. See [saving-and-persistence](saving-and-persistence.md)

**Optional Encryption** — password encrypts page text only, titles/tags stay visible PBKDF2 600k + AES-GCM. See [encryption](encryption.md)

**Customization** — 12 theme presets Classic Light/Dark, GitHub Light/Dark, Paper, Solarized Light/Dark, Soft Blue, Ayu Light, Dracula, Nord, Midnight, layout, colors, fonts, startup page. See [settings-page-2](settings-page-2.md) and [themes](themes.md)

**Printing** — clean print current page only @page 1.5cm 12pt. See [printing](printing.md)

## Quick start

1. Open wiki.html (double-click)
2. + New Page or Ctrl+N
3. Write Markdown, add tags
4. Save (Ctrl+S)
5. Copy wiki.html wherever you need it

New here? See [getting-started](getting-started.md)
Everyday use? See [user-guide](user-guide.md)

## How the single file works

```
wiki.html
 ├── App & interface
 ├── Markdown renderer WikiMarkdown @@CODEBLOCK_n@@
 ├── Syntax highlighting Prism offline 30+ langs
 ├── Sharing system ShareSystem detectCapabilities
 ├── Settings & theme registry THEME_REGISTRY 12 presets
 └── Your content JSON inside file
```

The HTML file is portable. IndexedDB is just a safety net — it doesn't travel. If you want to move or backup, copy the HTML file.

Details: [saving-and-persistence](saving-and-persistence.md)

## Offline & portability

- Core works offline, no CDN
- No server needed
- Update check needs internet api.github.com
- Direct save best in Chromium (File System Access API), Firefox/Safari download fallback
- Sharing: download+clipboard always offline, Web Share/email/Gmail need OS

More: [browser-compatibility](browser-compatibility.md)

## Security in one paragraph

Optional encryption uses browser Web Crypto PBKDF2 600k SHA-256 + AES-GCM 12B IV 16B salt and only encrypts text inside pages — titles, tags, IDs stay readable. Password never stored verification token only. Good for USB stick, not replacement for full-disk encryption.

Details: [encryption](encryption.md) and [security](security.md)

## Documentation

- [getting-started](getting-started.md) — First steps
- [user-guide](user-guide.md) — Everyday workflows
- [markdown](markdown.md) — What Markdown works and doesn't (HR --- and === both)
- [code-blocks](code-blocks.md) — Languages, highlighting, copy button
- [search](search.md) — Search syntax, filters, shortcuts, ranking
- [tags](tags.md) — Creating and filtering with tags
- [links](links.md) — Connecting pages with `[[id]]`, reserved IDs
- [sharing](sharing.md) — Sharing, clipboard, QR, email, download, Web Share, drag-drop
- [settings-page-2](settings-page-2.md) — Themes, layout, typography, 99 controls
- [themes](themes.md) — Theme modes, colors, buttons, 12 presets families
- [saving-and-persistence](saving-and-persistence.md) — How saving and recovery work
- [import-export](import-export.md) — Backups, HTML/JSON/MD, reserved handling
- [encryption](encryption.md) — Passwords, locking, what is encrypted
- [printing](printing.md) — Printing pages, inactive settings
- [keyboard-shortcuts](keyboard-shortcuts.md) — All shortcuts
- [architecture](architecture.md) — How the app is built, ShareSystem, theme registry
- [security](security.md) — Threat model and boundaries
- [browser-compatibility](browser-compatibility.md) — What works where, file:// vs http
- [development](development.md) — Working on the single file
- [todo](todo.md) — Planned features & inactive controls (11 toggles)
- [limitations](limitations.md) — Honest list including sharing limits

*Version 1.1.0 — schema 4, revision bumped, 12 presets, ShareSystem, verified against code.*
