# 📚 Markdown Wiki

> A portable, offline-first, single-file Markdown wiki for your browser. Zero servers, zero databases, zero installation required.

`wiki.html` is a complete knowledge base compiled into one HTML file. The app, styling, syntax highlighting, and your content travel together — open it from `file://` or `http://` and it just works.

## Why this wiki?

> **The HTML file is the wiki.**

Inside `wiki.html` sits a JSON store with all your pages. Your browser keeps an IndexedDB recovery copy as a safety net, but the file is the source of truth — copy it to a USB stick, sync it in Dropbox/Nextcloud, or email it anywhere.

- One file, everything bundled
- Offline-first, no CDN
- Works from `file://` or `http://`
- GitHub-Flavored Markdown, no tracking

## Features at a glance

- **Portable Wiki** — one self-contained file you can copy anywhere.
- **Markdown** — live preview, toolbar, custom parser. See [markdown](markdown/markdown.md).
- **Code & Highlighting** — 30+ languages offline, Prism bundled, copy button. See [code-blocks](markdown/code-blocks.md).
- **Search** — titles, content, tags, ranking, snippets, highlights, `All/Title/Content/Tags` filters, `#tag` and `tag:` syntax, `Ctrl+K`. See [search](markdown/search.md).
- **Tags** — chips, autocomplete, tag cloud with active state. See [tags](markdown/tags.md).
- **Internal Links** — `[[page-id]]` connects pages, reserved IDs handled. See [links](markdown/links.md).
- **Sharing** — Web Share API, clipboard, download, email, Gmail, QR code (≤800 chars), drag-and-drop, print. See [sharing](markdown/sharing.md).
- **Save & Recovery** — the HTML file is truth; IndexedDB (`PersonalWikiRecoveryDB`) is the safety net. See [saving-and-persistence](markdown/saving-and-persistence.md).
- **Optional Encryption** — PBKDF2 600k + AES-GCM; encrypts page text only (titles/tags stay visible). See [encryption](markdown/encryption.md).
- **Theming** — 12 presets across 8 families (Classic, GitHub, Paper, Solarized, Soft Blue, Ayu, Dracula, Nord, Midnight) plus full color/button/layout customization with live preview. See [themes](markdown/themes.md) and [settings-page-2](markdown/settings-page-2.md).
- **Printing** — clean print of the current page, or the whole wiki. See [printing](markdown/printing.md).

## Quick start

1. Open `wiki.html` (double-click).
2. `+ New Page` or `Ctrl+N`.
3. Write Markdown, add tags.
4. Save (`Ctrl+S`).
5. Copy `wiki.html` wherever you need it.

New here? See [getting-started](markdown/getting-started.md). Everyday use? See [user-guide](markdown/user-guide.md).

## How the single file works

```
wiki.html
 ├── App & interface
 ├── Markdown renderer (WikiMarkdown)
 ├── Syntax highlighting (Prism, offline, 30+ langs)
 ├── Sharing system (ShareSystem)
 ├── Theme registry (12 presets)
 └── Your content (JSON inside the file)
```

The HTML file is portable. IndexedDB is just a safety net — it doesn't travel. To back up or move your wiki, copy the HTML file.

## Offline & portability

- Core works offline, no CDN.
- No server needed.
- Update check requires internet (`api.github.com`).
- Direct save best in Chromium (File System Access API); Firefox/Safari use a download fallback.
- Sharing: download + clipboard always offline; Web Share/email/Gmail need the OS.

More: [browser-compatibility](markdown/browser-compatibility.md)

## Security in one paragraph

Optional encryption uses browser Web Crypto — PBKDF2 600k SHA-256 + AES-GCM — and encrypts only page text; titles, tags, and IDs stay readable. The password is never stored, only a verification token. Great for a USB stick, not a replacement for full-disk encryption.

Details: [encryption](markdown/encryption.md) and [security](markdown/security.md)

## Keyboard shortcuts

`Ctrl+K` search · `Ctrl+N` new page · `Ctrl+E` edit · `Ctrl+S` save · `Ctrl+B` bold/sidebar · `Ctrl+P` print. Full table: [keyboard-shortcuts](markdown/keyboard-shortcuts.md)

## Documentation

All docs live in the `markdown/` folder: [getting-started](markdown/getting-started.md), [user-guide](markdown/user-guide.md), [markdown](markdown/markdown.md), [code-blocks](markdown/code-blocks.md), [search](markdown/search.md), [tags](markdown/tags.md), [links](markdown/links.md), [sharing](markdown/sharing.md), [settings-page-2](markdown/settings-page-2.md), [themes](markdown/themes.md), [saving-and-persistence](markdown/saving-and-persistence.md), [import-export](markdown/import-export.md), [encryption](markdown/encryption.md), [printing](markdown/printing.md), [keyboard-shortcuts](markdown/keyboard-shortcuts.md), [architecture](markdown/architecture.md), [security](markdown/security.md), [browser-compatibility](markdown/browser-compatibility.md), [development](markdown/development.md), [todo](markdown/todo.md), [limitations](markdown/limitations.md).

## License

MIT. See `LICENSE` in the repository.

*Version 1.1.0 — schema 4.*
