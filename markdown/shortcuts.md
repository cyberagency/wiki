# Keyboard Shortcuts

> Configurable, stored in `settings.shortcuts`.

## Defaults

- `Focus Search`: `Ctrl+K`
- `New Page`: `Ctrl+N`
- `Edit Page`: `Ctrl+E`
- `Save`: `Ctrl+S`
- `Toggle Sidebar`: `Ctrl+B`
- `Close`: `Escape`

## Settings → Shortcuts

- UI `shortcuts-settings-list` → each shortcut: label + input + Record button
- `Record` → listens `keydown` → captures `Ctrl+Alt+N` etc.
- `renderShortcutsSettings()` + `resetAllShortcuts()` → `btn-reset-shortcuts`

## Step-by-Step: Change

1. Settings → Shortcuts → click Record next to New Page
2. Press `Ctrl+Alt+N`
3. Save Options → `markModified(null)` → persists
4. Test `Ctrl+Alt+N` → `createNewPage()`

## Other Implicit Shortcuts

- `f` → fullscreen `btn-fullscreen` (in content-scroll-actions)
- `Esc` → closes modals, settings, editor

## Implementation

- `setupEventListeners()` adds global `keydown`, checks `e.ctrlKey`, `e.metaKey`, etc., compares with `settings.shortcuts`

See [Customization](themes.md) for UI scale affecting readability.
