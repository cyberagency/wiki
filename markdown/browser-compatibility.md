---
title: Browser Compatibility
tags: [docs]
---

# Browser Compatibility

## APIs used

- File System Access API showSaveFilePicker createWritable direct save via fileSystemHandle
- IndexedDB PersonalWikiRecoveryDB wiki_recovery recovery via saveToRecoveryDB()
- LocalStorage wiki-sidebar-collapsed UI state sidebar toggle
- Web Crypto crypto.subtle AES-GCM + PBKDF2 600k encryption via WikiCrypto
- Clipboard navigator.clipboard.writeText + textarea fallback copy code button and ShareSystem copy
- Blob + URL.createObjectURL download fallback and sharing downloads
- DOMParser HTML import
- Fetch GitHub update check api.github.com
- Web Share API navigator.share + navigator.canShare files sharing via ShareSystem
- Drag & Drop draggable attribute ShareSystem drag link
- QR Code generation ensureQRCodeLib() + canvas sharing QR
- matchMedia('(prefers-color-scheme: dark)') theme mode System auto

## Chromium — Chrome Edge Brave Opera latest — Recommended

- Direct save Yes via file handle session only fileSystemAccess true
- Download fallback Yes Blob URL
- Recovery IndexedDB per file path works
- Clipboard Native clipboardWrite true
- Encryption Works needs Secure Context https or localhost file:// usually works in Chrome
- Sharing Web Share text yes files yes if canShare clipboard yes QR yes drag-drop yes mailto/Gmail yes print yes

## Firefox

- Direct save No → download fallback download true
- Recovery IndexedDB per profile works
- Clipboard Native with textarea fallback
- Encryption Needs Secure Context may need https:// or http://localhost file:// often blocked for crypto.subtle
- Sharing Web Share often no desktop clipboard yes QR yes download yes mailto/Gmail yes drag-drop yes print yes

## Safari macOS/iOS

- Direct save No → download fallback
- Recovery per file URL may be cleared in private mode
- Clipboard fallback may require user gesture
- Encryption Needs Secure Context file:// may fail
- Sharing Web Share yes on iOS/macOS text files limited clipboard yes QR yes download yes mailto/Gmail yes drag-drop limited print yes

## file:// vs http://

file:// works for viewing/editing but some browsers restrict IndexedDB clipboard Web Crypto Web Share. If encryption or clipboard or sharing fails serve:

```
python -m http.server 8000
```

Then open http://localhost:8000/wiki.html Secure Context all APIs work.

## Offline

Core wiki works offline no CDN. Only update check needs network shows unavailable offline. Sharing download clipboard QR drag-drop work offline Web Share email Gmail need OS but not network for local share target email compose needs mail client.

No server required but Chromium + localhost gives best experience.

See [saving-and-persistence](saving-and-persistence.md), [sharing](sharing.md), [security](security.md)
