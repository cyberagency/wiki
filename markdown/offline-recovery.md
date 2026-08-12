# Offline & Recovery

## Offline-first

- No mandatory fetch, everything inline `<style>` + `<script>`
- CDN optional: mermaid, katex, chart.js, prism → loaded via `DependencyLoader.load()` only if online and `enableOnlineFonts`
- `DependencyLoader`: `promises{}` + `loaded{}` + `loadScript(src)` → `document.createElement('script')`

## File://

- Works as `file://` → `origin = null`, `pathname = /path/file.html`
- `getRecoveryKey(wikiId)` = `location.origin + pathname + search + '::' + wikiId` → unique key per file + wikiId
- So each HTML file has its own recovery, no collision

## IndexedDB Recovery

- `DB_NAME = PersonalWikiRecoveryDB`, `STORE_NAME = wiki_recovery`
- `openRecoveryDB()` → `indexedDB.open(DB_NAME, DB_VERSION)`, `onupgradeneeded` → `createObjectStore(STORE_NAME, {keyPath:'_recoveryKey'})`
- `saveToRecoveryDB(data)` → `data._recoveryKey = getRecoveryKey(data.wikiId)`, `store.put(data)`, `tx.oncomplete → updateStorageStatus(true)`
- `getFromRecoveryDB(wikiId)` → `store.get(newKey)` → if not found, tries legacy keys
- `clearRecoveryAfterSave()`? In original, after successful canonical save, clears recovery to avoid unnecessary modal
- `clearOldRecoveriesForWiki()` → deletes old entries with same wikiId but different key (migration)

## Recovery Modal

- On load, if not `IS_READONLY_EXPORT`: `snapshot = await getFromRecoveryDB(wikiData.wikiId)`
- If `snapshot && (snapshot.revision > file.revision || snapshot.modified > file.modified)` + same encrypted state → modal `modal-recovery-conflict`
  - Description: `Your canonical HTML file is at revision #X, but an unsaved recovery snapshot exists at revision #Y`
  - Buttons: `Use Canonical` → `initUI()` with file, `Recover Snapshot` → `wikiData=snapshot; unsavedChanges=true; initUI()`
- If encrypted: stores `window._pendingEncryptedRecovery = snapshot` and `enterLockedState()`, after unlock offers recovery

## Step-by-Step: Test Recovery

1. Open `wiki_fixed.html`
2. Edit [README](../README.md) → Save → footer `Unsaved to HTML (Recovery Saved)`, `Canonical rev 347`, `Recovery rev 348`
3. **Do NOT** do Save Canonical, just refresh (F5)
4. Modal appears → choose `Use Saved Wiki` → your edit is there
5. Now `Save Canonical` → file on disk updated, recovery cleared, refresh → no modal, `Canonical rev 348`

## Troubleshooting

- No modal? Check DevTools → Application → IndexedDB → `PersonalWikiRecoveryDB` → `wiki_recovery` → key `file:///....html::wiki-...` exists?
- If `file://` blocked by browser (Safari): serve via `python -m http.server 8000`
