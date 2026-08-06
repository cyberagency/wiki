---
title: Saving & Persistence
tags: [docs]
---

# Saving and Persistence

Copy wiki.html file its canonical.

1. Canonical HTML contains script id wiki-data JSON pages settings wikiId revision schemaVersion 4.
2. Isolation: timestamped saves get new wikiId so per-file recovery keys origin+pathname+::+wikiId never collide.
3. Direct save Chromium File System Access API.
4. Download fallback Firefox Safari.
5. Recovery: DB PersonalWikiRecoveryDB key per-file, legacy keys read for migration, non-encrypted shows modal, encrypted stores pending and shows after unlock bug fixed, on save deletes current key plus legacy.
6. Scroll fix openPage forces scrollTo 0.
