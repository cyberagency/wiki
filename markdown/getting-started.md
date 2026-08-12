# Getting Started

> Goal: open, create, save in 2 minutes.

## Step 1 — Open

1. Double-click `wiki_fixed.html` (no server needed, `file://` works)
2. Wiki loads `wiki-data` from `<script id="wiki-data">`
3. If a newer IndexedDB snapshot exists, Recovery modal appears → choose `Use Saved Wiki` or `Use Canonical`

**Tags:** `Guide`, `Tutorial`, `Getting Started`

## Step 2 — Navigate

- Sidebar: filter by tag (e.g. `Guide`), fuzzy search (`Ctrl+K`)
- Click a page title to open
- Internal links use `[[id|label]]` syntax, e.g. [Features Overview](features.md)
- Header logo = go to startup page (configurable in Settings)

## Step 3 — Create a Page

1. Click `New Page` (or `Ctrl+N`)
2. Title: e.g. `My first note`
3. Content in Markdown:
```md
# My note
- idea 1
- idea 2 with $x^2$
```
4. Click `Save` (`Ctrl+S`) → `markModified()` → increments `revision`, saves to IndexedDB (key = `origin+pathname+search::wikiId`), footer badge `Unsaved to HTML (Recovery Saved)`

## Step 4 — Save the Canonical File

> IndexedDB is not the file. To persist to disk:

- Export menu → `Save Canonical HTML` → overwrites file (via File System Access API if allowed, otherwise downloads)
- Check footer: `Canonical rev` updates, badge becomes `Saved`

## Step 5 — Settings

- Settings (gear icon) → General: title, startup page, language
- Appearance: theme system/light/dark, preset
- Click `Save Options` → `markModified(null)` → recovery

See [Customization](themes.md) for details.

## Essential Shortcuts

- `Ctrl+K` focus search
- `Ctrl+N` new page
- `Ctrl+E` edit
- `Ctrl+S` save
- `Esc` close modal

Details: [Shortcuts](shortcuts.md)

## Next

Read [Features Overview](features.md) then [Markdown](markdown.md).
