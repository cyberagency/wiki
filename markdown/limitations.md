---
title: Limitations
tags: [docs]
---

# Limitations

Honest list verified against code wiki.html.

## Markdown

Custom parser WikiMarkdown.parse() not full GFM:

- No external links [text](url) — shows literally no handler toolbar Link button inserts it anyway
- No images ![alt](url) — not rendered
- No strikethrough ~~text~~
- No footnotes reference links autolinks raw HTML escaped <→\u003C
- HR supports both --- and ===

## Inactive settings (see [todo](todo.md))

Several settings toggles saved but no effect:

- Fuzzy Search, Highlight Matches, Include Tags (search highlighting always on tags always included)
- Autosave to File Handle, Show Unsaved Badge, Default Export Format
- Code Block Theme, Table Style
- Printing Hide Sidebar/Header, Print Font Size, Print Margin fixed 1.5cm 12pt

## Sharing limitations

- Web Share API needs Secure Context HTTPS/localhost and OS support availability detected navigator.share and navigator.canShare. Files share only if canShare({files})
- Clipboard needs navigator.clipboard.writeText or textarea fallback may fail file://
- mailto: cannot attach files browser security entire wiki share downloads file then opens mailto instruction to attach manually
- Gmail opens https://mail.google.com/mail/?view=cm... needs logged-in Google
- QR code max ~800 chars for reliable scanning longer pages show modal alternatives Copy Download Device Share
- Drag & Drop needs draggable support not mobile
- All sharing exports decrypted content when unlocked lock first if sensitive

## Organization

- No backlinks list no graph visualization no orphan detection no relationship analytics only `[[page-id]]` navigation

## Collaboration & sync

- Single-user no conflict resolution
- No server sync last write wins if two tabs recovery dialog may appear via IndexedDB
- Sync via Dropbox/Nextcloud by syncing HTML file itself not IndexedDB

## Storage

- Recovery via IndexedDB PersonalWikiRecoveryDB per browser/profile/file path cleared if clear site data not portable not shared across devices
- Direct save via File System Access API showSaveFilePicker only Chromium handle only in memory not after reload
- LocalStorage only wiki-sidebar-collapsed
- Canonical save escapes <→\u003C to prevent </script> breaking

## Encryption

- Content-only titles tags IDs dates remain plaintext
- Password unrecoverable no backdoor verification token only
- When unlocked content in memory readable by extensions/devtools
- Needs Secure Context file:// may fail use localhost
- Sharing shares plaintext when unlocked

## Performance

- Search index rebuilt on every save buildSearchIndex O(n) scan fine for hundreds may lag thousands in-memory no worker
- Markdown bundle export loops pages triggers multiple downloads browser may block needs Allow multiple downloads permission
- Theme registry 12 presets runtime applies via CSS vars fast

## Other

- Printing only active page not whole wiki fixed stylesheet
- Only English UI bundle language selector offers en/fr/nl/de but fallback English via WikiI18n en wikiTranslate
- No file attachments only Markdown text
- Task checkbox toggle updates file but no real-time cross-tab sync
- Update check fetches api.github.com/repos/{owner}/{repo}/releases/latest needs internet shows unavailable offline

If these are deal-breakers this wiki is not for you. If you want one portable file that works offline with sharing and encryption and you can hack it fits.
