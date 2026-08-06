---
title: Architecture
tags: [docs]
---

# Architecture

Updated fixes:
- Style settings-content flex1 height 100% not 70vh
- wiki-data JSON schemaVersion 4 wikiId revision settings
- WikiCrypto PBKDF2 configurable iterations hash getters from localStorage settings
- Persistence getRecoveryKey origin+pathname+::+wikiId per-file isolation
- Boot encrypted stores pending recovery _pendingEncryptedRecovery shows after unlock bug fixed
- UI openPage scrolls to top, settings nav scrolls content + IntersectionObserver syncs active
- Encryption UI shows advanced always when Security active disables when encrypted
- Updates hides download until available
