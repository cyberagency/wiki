# Encryption & Security

> 100% client-side encryption, zero server.

## Concepts

- **encrypt_markdown**: boolean in `settings`
- **DEK**: Data Encryption Key random 256-bit generated via `generateDEKRaw()`
- **KEK**: Key Encryption Key derived from password via PBKDF2 (`iterations` 600k default, `hash` SHA-256/512)
- **Wrapping**: DEK wrapped by KEK → `wrappedDEK_full` + `wrappedDEK_readonly` (if second password)
- **Verification**: `verification = encryptWithKey(dekKey, "VERIFICATION_TEXT")`
- **Version**: `encryption.version = 2`, `saltFull`, `saltReadonly`, `iterations`, `hash`

## Roles

- **full**: can do everything, decrypts, edits, changes passwords
- **readonly**: can read if md not encrypted? If `encrypt_markdown` true, readonly also has DEK via `wrappedDEK_readonly`
- **locked**: `isWikiLocked()` → `encryptionKey=null`, `encryptionUnlocked=false`, `enterLockedState()` shows lock screen

## Step-by-Step: Enable

1. Settings → Security → `Enable password protection` → check
2. `ShowEnableWarning()` → explains
3. `showCreatePasswordModal()` → enter full password (min 12 chars), optional readonly (different, min 12)
4. `performEnableEncryptionV2(full, readonly)` → generates DEK, derives KEK full (+ readonly if present), wraps, creates verification, stores in `wikiData.encryption`, `encryptionKey=dekKey`, `encryptionUnlocked=true`, `encIterations`, `encHash`
5. `getPersistableWikiData()` → encrypts each `page.content` via `encryptWithKey(encKey, plain)` if `encrypt_markdown` true
6. `saveToRecoveryDB(persistable)` → saves encrypted
7. `wikiData.revision++`, `updateStorageStatus()`, badge `Unsaved`
8. **Save canonical file** (`Save Canonical HTML`) → otherwise encryption only in memory + IndexedDB

## Step-by-Step: Unlock

1. Open encrypted file → `enterLockedState()` → lock screen
2. Enter password → `setupEncryptionLockScreen()` → derives KEK with stored salt, unwraps DEK, decrypts verification, if OK → `decryptAllPagesInMemory()` → `plain = decryptWithKey(key, encContent)`
3. `exitLockedState()` → shows content

## Step-by-Step: Change Password

- `btn-change-password` → `showChangePasswordModal()` → `changePasswordV2(old, new, type)`

## Encrypted vs Plain Export

- `exportReadOnlyHTML()`: if encrypted, asks `confirm('OK = Export as ENCRYPTED read-only... Cancel = PLAINTEXT...')`
- Encrypted readonly: keeps `encryption` object, `IS_READONLY_EXPORT=true`, `saveToRecoveryDB=noop`
- Plaintext readonly: `generateReadOnlyHTMLString({plaintext:true})` → decrypts all before export

## CSP & Security

- `Content-Security-Policy`: `default-src 'self' blob: data:`, `script-src 'self' 'unsafe-inline' blob: https://cdn.jsdelivr.net https://cdnjs.cloudflare.com`, `object-src 'none'`, `frame-src` restricted YouTube/Vimeo/Spotify/etc.
- `unsafe-inline` required for single-file
- No `eval` except for permission wrapping (with try/catch)

## Best Practices

- Save password outside browser
- Export JSON backup encrypted regularly
- `encIterations` 600k = good balance security/perf, 1M+ more secure but slower
