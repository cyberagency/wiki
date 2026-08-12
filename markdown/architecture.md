# Architecture — How Single-File Works

## Single File Structure

```
<!DOCTYPE html>
<html>
<head><style>...vars...</style></head>
<body>
<header>...</header>
<aside>sidebar</aside>
<div id="view-mode-container">content-scroll + story-river</div>
<div id="editor-container">editor</div>
<div id="settings-page">settings</div>
<script id="wiki-data" type="application/json">{"wikiId":..., "revision":..., "pages":[...]}<\/script>
<script>... 1.8MB JS ...<\/script>
</body>
</html>
```

- No bundler, no build step, no npm
- `wiki-data` contains everything: `schemaVersion`, `wikiId`, `revision`, `wiki{title, modified}`, `settings{100+}`, `pages[]`, `encryption?`, `history?`

## Boot Flow

1. Parse `wiki-data` → `migrateToV5()` → `normalizeImportedPages()`
2. Check `isEncryptionEnabled()` + `encrypt_markdown` → if yes → `getFromRecoveryDB()` for newer snapshot → store pending → `enterLockedState()` + `setupEncryptionLockScreen()` → return
3. Otherwise, if not readonly → `getFromRecoveryDB()` → if snapshot newer → modal recovery → else `initUI()`
4. `initUI()` → `applyWikiSettings(false)`, `initSidebarCollapse()`, `applyWikiLanguage()`, `renderSidebar()`, `applyNavigationModeFromSettings()`, `openPage(hash || startupPageId || firstSorted)`, `setupEventListeners()`, `setupEncryptionSettingsUI()`, `updateStorageStatus()`, `initToolbar()`, `HistoryUI.ensureHistoryButton()`, `exitLockedState()`

## Key Modules (in single <script>)

- `WikiCrypto`: WebCrypto AES-GCM, PBKDF2, b64, generateSalt, encrypt/decrypt, wrap/unwrap DEK
- `getPersistableWikiData()`: clones `wikiData`, encrypts pages if `encrypt_markdown && encKey`
- `commitPageChange(page, reason)`: queue `commitQueueMap`, `page.modified=now`, `wiki.modified=now`, `revision++`, `unsavedChanges=true`, `saveToRecoveryDB(persistable)`, `VersionHistory.saveRevision()`, `buildSearchIndex()`, `updateVersionDisplays()`, `updateStorageStatus()`, `openPage()`
- `markModified(page)`: similar, `reason:'auto'`
- `handleFileImports()`: see [Import/Export](import-export.md)
- `generateCanonicalHTMLString()`: clones DOM, resets flags, serializes
- `WikiPermissions` (patch): `getRole()` → readonly/full/locked, `canEdit()`, `enforcePermission()`
- `DependencyLoader`: load mermaid/katex/chart
- `ShareSystem`, `AIAssistant`, `WikiUpdater`, `StoryRiver`, `VersionHistory`, `HistoryUI`

## Why No Backend?

- Privacy: data never leaves machine except explicit export
- Simplicity: no server to maintain, no external database
- Portability: one file = everything, copyable via USB, email, Git

## Limits

- Size: >10MB can be slow, IndexedDB limit ~50MB (check `MAX_FILE_SIZE`)
- Concurrency: no real-time multi-user (but export/import possible)
- Search: no advanced full-text index (simple fuzzy)
