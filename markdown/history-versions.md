# History, Diff & Restore

## VersionHistory

- Stored separately: IndexedDB `PersonalWikiHistoryDB` (or same DB with different store)
- `saveRevision(page, {reason})` → called in `commitPageChange()` and `markModified()`
- `reason`: `manual`, `auto`, `import`
- `historyLimit`: 1-100 (Settings → Advanced)

## UI

- Button `History` (if not readonly) → `HistoryUI.ensureHistoryButton()`
- Modal `modal-history`: timeline, `history-timeline`
- Diff modes: `history-diff-mode` inline / side-by-side
- `btn-restore-version` → restores page to that version → `commitPageChange()`

## Step-by-Step

1. Edit [Markdown](markdown.md) → add line → Save
2. Click History → you see 2 revisions
3. Click Diff → see `+ new line`
4. Restore → page reverts

## Encryption and History

- If `encrypt_markdown` + unlocked + `encryptionKey` → `VersionHistory.saveRevision` encrypts content with `WikiCrypto.encryptWithKey(key, plain)` → stores `_encrypted:true`
- If locked → `saveRevision` returns `null` (no history in clear text)
- On restore, decrypts if needed

## Limits and Cleanup

- `clearRevisions(pageId, wikiId)` → on page delete
- `deleteAllForWiki(wikiId)` → on import of new wiki (avoids mixing)
- `btn-clear-history` → clear all

> Tip: for personal wiki, keep `historyLimit=10`. For critical docs, 100.
