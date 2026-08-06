---
title: Sharing
tags: [docs]
---

# Sharing

The wiki includes a full offline-first sharing system ShareSystem — Web Share API, clipboard, download, email, Gmail, QR code, drag-and-drop, print. All content NFC-normalized for UTF-8 safety.

## Main Button Configuration

You can configure what the main Share button does in **Settings → General → Main Share Button Action**.

- `None (open menu)` — button shows **Share** and opens the menu (default)
- Any other action — button label changes to that action (e.g. **Print**) and clicking it executes directly. The action assigned to the main button is hidden from the dropdown menu to avoid duplicates. The arrow on the right always opens the full menu.

Available main actions: Print Page, Print Wiki, Copy as Text / Markdown / HTML, Copy Link, Download as Text / Markdown / HTML / Wiki File, Share via Device, QR Code, Email Page.

## Capabilities detection

On load ShareSystem.detectCapabilities() checks:

- webShare !!navigator.share
- webShareFiles navigator.canShare({files: [dummy File]})
- clipboardWrite navigator.clipboard.writeText clipboardRead readText
- download always true Blob URL always works offline
- mailto true gmail true
- qr true
- dragDrop draggable in document.createElement('a')
- print !!window.print
- fileSystemAccess showSaveFilePicker in window

UI adapts — unavailable methods hidden or disabled.

## What can be shared

Current page in 4 distinct formats (no duplicates):

- **Plain Text** — visible rendered text like selecting the page and Ctrl+C (innerText of markdown-body). Used for Share via Device, Copy as Text, Download as Text (.txt)
- **Markdown with Frontmatter** — `--- title, tags, id ---` + raw markdown content. Used for Copy/Download/Share as Markdown (.md)
- **HTML** — full HTML wrapper with rendered markdown inside. Used for Copy/Download/Share as HTML (.html)
- **Link** — internal URL `base#id`. Used for Copy Link / QR Code

Entire wiki:

- **Wiki HTML** — canonical file via generateCanonicalHTMLString(). Used for Download Wiki File, Share Wiki File, Email Wiki
- **Print Wiki** — prints pages in sidebar order, respects active tag filter (if a tag is selected in sidebar, only pages with that tag are printed) in sidebar order in a new window, then calls window.print()

## Menu Structure (new)

The share menu is split to avoid duplicate functions:

### Share (system actions, no clipboard)
- Share via Device (Web Share API only, hidden if not supported)
- Copy Link
- QR Code (encodes page URL)
- Email Page (mailto plain text)
- Open in Gmail (Gmail compose)
- Print Page (window.print)

### Copy (clipboard only)
- Copy as Text — plain text like manual selection
- Copy as Markdown — with frontmatter
- Copy as HTML — full HTML wrapper

### Download (file blobs)
- Download as Text (.txt)
- Download as Markdown (.md with frontmatter)
- Download as HTML (.html)

### Entire Wiki (separated)
- Print Wiki — all pages in sidebar order (filtered by active tag if any)
- Download Wiki File — canonical wiki.html
- Share Wiki File — Web Share with file if supported, fallback download
- Email Wiki — download + mailto with instructions

Each format appears only once per transport, and the action assigned to the main button is hidden from the menu to keep the list clean.

## Printing

- **Print Page** calls window.print() directly (no recursion). If printing fails, check browser pop-up blocker and ensure you are not in a file:// context that blocks print in some browsers.
- **Print Wiki** opens a new window with all pages rendered in sidebar order, then calls print after load. Allow pop-ups for this wiki file.


### Tag filter for Print Wiki

If no tag is selected, Print Wiki prints all pages in the order defined in the sidebar (the order you see in the nav list, which respects the current sort setting). If you activate/filter the sidebar by clicking a tag badge, Print Wiki will only include pages that have that tag, still in sidebar order. Clear the tag filter to print everything again.


### Differences: Email Page vs Open in Gmail

- **Email Page (default client)** — uses `mailto:` link, opens your OS default mail client (Outlook, Thunderbird, Apple Mail) in a new window/tab. Does NOT require Gmail. Plain text body limited to ~1500 chars due to URL length limits.
- **Open in Gmail (web)** — opens `https://mail.google.com/mail/?view=cm...` in a **new window** (`_blank`), requires you to be logged into Gmail. Better for long content and Gmail users.

Both now always open in a new window, never in the same window (fixed).

### Differences: Share Wiki File vs Email Wiki

- **Share Wiki File (system)** — tries Web Share API with file attachment (`navigator.share({files: [...]})`). On mobile, shows system share sheet (WhatsApp, Drive, etc). Falls back to download if files not supported.
- **Email Wiki (attach file)** — downloads `wiki.html` first, then opens `mailto:` in new window with instructions to manually attach the downloaded file. Needed because `mailto:` cannot attach files automatically (browser security).

### QR Code

QR now encodes only the page URL (`origin + pathname + #id`), not full content, so it is always <150 chars and never too large. If for some reason the URL exceeds 1500 chars (very long ID), the QR menu item is automatically hidden/disabled to avoid generating an unreadable QR.
