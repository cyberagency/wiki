# Themes & Customization

> 100+ settings, CSS variables, live preview.

## Appearance

- **Mode**: `setting-appearance-mode` system/light/dark → `root.setAttribute('data-theme', ...)`
- **Preset**: `setting-theme-preset` classic, github-light, etc. → `THEME_REGISTRY`, `applyThemePresetRuntime(resolved)`
- **Content width**: `--content-w` 40-100% → `setting-content-width`
- **Content padding Y**: `--content-pad-y` 10-80px
- **Sidebar width**: `--sidebar-w` 180-420px
- **Header height**: `--header-h` 40-90px
- **Radius**: `--radius` 0-20px
- **UI Scale**: `--ui-scale`

## Colors (20+)

- `titleColor`, `sidebarColor`, `pageColor`, `baseFontSize`
- `colorAccent`, `colorAccentHover`, `colorBtnBg`, `colorBtnHover`, `colorBtnFg`, `colorBtnBorder`
- `colorBg`, `colorFg`, `colorBorder`, `colorMuted`, `colorMutedBg`, `colorCodeBg`
- `colorDanger`, `colorDangerHover`, `colorWarning`, `colorSuccess`, `colorInfo`, `colorLink`, `colorLinkHover`
- `btnPrimaryBg`, `btnPrimaryHover`, `btnPrimaryFg`, `btnPrimaryBorder`, etc.
- `headerBg`, `headerBorder`, `editorBg`, `editorFg`

Each color → `root.style.setProperty('--bg', ...)`

## Typography

- `titleFont`, `pageFont`, `sidebarFont`, `editorFont` → `font-preview` + `initFontSystem()`, `updateFontPreview(r)`
- `titleSize` rem, `editorFontSize`, `editorLineHeight`

## Buttons

- `buttonSize` small/medium/large → `sizes={small:['4px','8px','0.78rem'], ...}` → `--btn-padding-y/x`, `--btn-font-size`
- `btnRadius`, `btnBorderWidth`

## Step-by-Step: Create Your Theme

1. Settings → Appearance → choose preset `github-light`
2. Colors → change `Accent` #0969da → #ff0000 → live preview via `applyWikiSettings(true)` (temporary)
3. Typography → `Page Font` → `Georgia`
4. Layout → `Content Width` 60% → `updateSettingsValueLabels()`
5. **Save Options** → `readSettingsForm()` → `wikiData.settings` → `markModified(null)` → persists
6. Export → Save Canonical → your theme is in the file

## Sync Duplicate Controls

> Historical bug: `setting-color-accent` existed twice (Appearance + Colors). Fix: first keeps id, second becomes `id="setting-color-accent-alt" data-setting="colorAccent"`, sync via `setupDuplicateSync()` → on `input`/`change`, updates the other.

## Advanced

- `dynamic-settings-style`: `<style id="dynamic-settings-style">` injected with `header{background:var(--header-bg)!important; ...}`
- `applyWikiSettings(previewOnly)`: if `previewOnly=true`, does not save into `wikiData.settings`, just applies CSS

See [Features](features.md) for full var list.
