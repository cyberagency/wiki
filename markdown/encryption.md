---
title: Encryption
tags: [docs]
---

# Encryption

Optional off by default. Enable in Settings Security.

What is encrypted: Only page.content via AES-GCM. Not encrypted: titles tags IDs dates settings wikiId revision.

Parameters: In Security Encryption Parameters you can pre-configure BEFORE enabling: PBKDF2 Iterations 100k/300k/600k/1M, Algorithm fixed AES-GCM only AEAD, Hash SHA-256/512.

When encrypted parameters locked disabled with warning to decrypt first.

Enabling: configure first, check Enable, create password, must Save Options then Save Wiki, warning appears until saved.

Unlocking bug fixed: refresh of encrypted wiki with unsaved changes previously lost data because recovery checked before lock. Now pending recovery stored as _pendingEncryptedRecovery and shown AFTER unlock as modal to choose file vs recovery.


Header lock icon: actively encrypted shows green lock next to title, pending save shows open lock muted, not encrypted shows none. Warning message about not yet saved included.
