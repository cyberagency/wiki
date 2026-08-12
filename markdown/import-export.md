# Import / Export / Save

## Save Canonical HTML

- `saveCanonicalHTMLToFile()` → `generateCanonicalHTMLString()`
  - Clones `documentElement`, clears `story-river`, resets `modal-overlay`, resets `editor-tab`, removes `copy-code-btn`, removes `data-processed` mermaid/chart
  - Resets `data-bound` flags → `removeAttribute('data-bound')` so buttons revive after save
  - Serializes `persistable = getPersistableWikiData()` → `serializeWikiDataForHTML()` → `JSON.stringify(...,2).replace(/</g,'\\u003C')`
  - Injects into `<script id="wiki-data">`
  - Adds flag `IS_READONLY_EXPORT=false`
  - Download via blob URL or File System Access API `saveAsFileHandle()`
- After save: `clearRecoveryAfterSave()`? In original, after successful canonical save, clears recovery to avoid unnecessary modal

### Step-by-Step

1. Edit page → badge `Unsaved`
2. Export menu → Save Canonical → choose location
3. Footer `Canonical rev` = `Recovery rev`, badge `Saved`

## Readonly Export

- `exportReadOnlyHTML()` → `generateReadOnlyHTMLStringForPage()` or full wiki
- Adds `window.IS_READONLY_EXPORT=true; READ_ONLY_MODE=true; saveToRecoveryDB=noop` in exported HTML
- If encrypted: choice encrypted readonly vs plaintext readonly (see [Encryption](encryption.md))

## JSON Backup

- `exportJSONBackup()` → `persistable` → `wiki-backup-ISO.json`
- Contains `pages`, `settings`, `history` optional
- Importable via `handleFileImports()`

## MD Bundle

- `exportMarkdownBundle()` → `oneByOne` or zip
- Each page → `---\ntitle: ...\ntags: [...]\n---\n\ncontent`
- `safeZipName()` cleans title

## Import

### `handleFileImports(files)` (async version)

- `MAX_FILE_SIZE 10MB`, `MAX_TOTAL 50MB`
- Helpers: `formatFilenameAsTitle()`, `extractFrontMatter()`, `extractFirstH1()`, `slugify()`, `ensureUniqueId()`, `ensureUniqueTitle()`, `forceViewMode()`
- **HTML wiki**: `DOMParser`, `getElementById('wiki-data')`, `migrateToV5()`, check `encrypt_markdown` → if encrypted → `confirm` → `handleEncryptedImportNoReload()` (no `location.reload()`)
  - No-reload: `normalizeImportedPages()`, `saveToRecoveryDB(persistable with _recoveryKey)`, `enterLockedState()`, `setupEncryptionLockScreen()`
- **JSON**: `JSON.parse` with `__proto__` guard, same encryption logic
- **MD**: frontmatter + H1 + filename, `pendingMdCount`, `processedMdCount`, `commitPageChange(newPage, 'import')`, at end `openPage(lastImportedId)`, `renderSidebar()`

### Step-by-Step Import

1. Drag and drop `notes.md` into import input
2. If encrypted → confirm → lock screen
3. If MD → creates pages with tag `imported`
4. Check sidebar → new pages

## Recovery

- `openRecoveryDB()` → `indexedDB.open(DB_NAME, DB_VERSION)`, `onupgradeneeded` → `createObjectStore(STORE_NAME, {keyPath:'_recoveryKey'})`
- `saveToRecoveryDB(data)` → `data._recoveryKey = getRecoveryKey(data.wikiId)`, `store.put(data)`
- `getFromRecoveryDB(wikiId)` → `store.get(newKey)` → if not found, tries legacy keys
- On load, if `snapshot.revision > file.revision` or `snapshot.modified > file.modified` + same encrypted state → modal `modal-recovery-conflict`

See [Offline & Recovery](offline-recovery.md).
