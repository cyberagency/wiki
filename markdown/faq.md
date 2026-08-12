# FAQ & Troubleshooting

## Delete Button Dead in Preview?

- Cause: iframe sandbox blocks `confirm()` + IndexedDB `file://` vs `https://`
- Solution: download file, open as `file://` locally → delete works

## Recovery Modal Not Showing?

- Check DevTools → Application → IndexedDB → `PersonalWikiRecoveryDB` → `wiki_recovery` → key `origin+pathname+search::wikiId`
- If `file://` blocked by browser (Safari) → serve via `python -m http.server 8000`

## Settings Not Saved?

- Historical bug duplicate IDs `setting-color-accent` (2 times). Fix: `data-setting` + sync `setupDuplicateSync()`
- Make sure to click `Save Options` → `markModified(null)` → `Canonical rev` increments

## Import Encrypted Wiki Reload?

- Old code did `location.reload()` after `saveToRecoveryDB()` → lost state
- Fix: no-reload → `enterLockedState()` + `setupEncryptionLockScreen()` without reload

## Mermaid / KaTeX Not Rendering Offline?

- `DependencyLoader` loads from CDN only if online + `enableOnlineFonts`
- Offline: block stays as code (graceful degradation)

## How to Change wikiId to Duplicate Wiki?

- `generateCanonicalHTMLString({newWikiId:true})` → generates new `wikiId` + `wiki-o3kaf0o9t-...` → avoids recovery collision

## Encryption: Forgot Password?

- No recovery possible (no server) → restore from unencrypted JSON backup if you have one

## Readonly Export Still Editable?

- Check `IS_READONLY_EXPORT` flag in exported HTML → if true, `saveToRecoveryDB=noop`, edit/new/delete buttons hidden via CSS

## Graph Empty?

- No `[[id]]` links → create internal links → graph populates

## Performance with 100+ Pages?

- `buildSearchIndex()` on each save can slow → keep `historyLimit` low (10), or disable `searchHighlight`

For any other question, open [Architecture](architecture.md) or [Features](features.md).
