---
title: Themes & Appearance
tags: [docs]
---

# Themes & Appearance

Wiki ships with 12 built-in presets across 8 families plus fully customizable design system for colors shapes button styles. All lives in Settings open panel with 🌓 Theme & Options button.

## Theme Mode

Settings → General → Appearance Mode setting-appearance-mode:

- System auto follows OS prefers-color-scheme light/dark via matchMedia('(prefers-color-scheme: dark)') listener re-applies preset on change when mode=system
- Light always light
- Dark always dark

Setting applies immediately via applyThemePresetRuntime() and stored.

## Theme Presets — 12 total

Settings → Appearance → Theme Preset setting-theme-preset grouped:

Light Themes 6:
- classic-light Classic Light Neutral white GitHub-inspired light family classic mode light
- github-light GitHub Light GitHub.com light palette #ffffff/#24292f primary btn green #1f883d family github
- paper Paper Warm paper tones sepia-like #fdfbf7/#3d3529 accent #8a5a2b family paper
- solarized-light Solarized Light Ethan Schoonover light #fdf6e3/#657b83 family solarized
- soft-blue Soft Blue Subtle blue tinted #f8fbff/#1e2a3a accent #3b82f6 family soft-blue
- ayu-light Ayu Light Ayu mirage inspired #fafafa/#5c6773 accent #ff9940 family ayu

Dark Themes 6:
- classic-dark Classic Dark Classic GitHub dark #0d1117/#e6edf3 family classic
- github-dark GitHub Dark GitHub dark palette family github
- dracula Dracula Dracula theme family dracula
- nord Nord Nord palette family nord
- midnight Midnight Deep dark family midnight
- solarized-dark Solarized Dark Solarized dark family solarized

Each preset object id name family mode description colors 40+ keys colorBg Fg Border Muted MutedBg CodeBg colorAccent/Hover colorBtnBg/Hover/Fg/Border colorDanger/Hover/Fg Warning Success Info colorLink/Hover btnPrimary/Secondary/Danger Bg/Hover/Fg/Border titleColor sidebarColor pageColor sidebarBg/Border/HoverBg/ActiveBg headerBg/Border editorBg/Fg blockquoteBorder searchBg/HighlightBg/Fg selectionBg scrollbarThumb/Hover.

Resolution getResolvedTheme() takes raw preset setting could be family name classic or specific id + effective mode getEffectiveColorMode() → resolveThemeId() → id → THEME_REGISTRY[id]. If family name given picks light/dark variant based on mode. Example Mode=Dark + Theme=GitHub family → GitHub Dark.

## Base Palette

Settings → Appearance → Base Palette Background Foreground/Text Border Color Muted Text Muted Background Code Background maps to --bg --fg --border --muted --muted-bg --code-bg.

## Brand & State Colors

Settings → Appearance → Brand & State Accent Primary + Hover Link Color + Hover Danger/Delete + Hover Warning Success Info maps to --accent --link-color --danger etc.

## Shape & Scale

Settings → Appearance → Shape & Scale:

- Corner Radius setting-radius 0–20px range --radius
- Button Size setting-button-size Small/Medium/Large sets --btn-padding-y/x and --btn-font-size via applyWikiSettings()
- UI Scale setting-ui-scale Compact 90% / Default 100% / Comfortable 105% / Large 115% --ui-scale transform scale

## Interface Colors

Settings → Colors exposes complete color system including default button colors setting-color-btn-bg/hover/fg/border previously hardcoded maps to --btn-bg etc.

## Buttons

Settings → Buttons Full Customization:

- Primary Background Hover Text Border setting-btn-primary-* → --btn-primary-bg etc
- Secondary / Default Background Hover Text Border setting-btn-secondary-* → --btn-bg etc
- Delete / Danger Background Hover Text Border setting-btn-danger-* → --btn-danger-bg etc
- Button Radius setting-btn-radius 4px/6px/8px/Pill 999px → --btn-radius
- Border Width setting-btn-border-width 1px/0px/2px

## Live preview

While settings panel open Live Preview panel shows buttons badges typography updating real time as you change values via input listeners updateSettingsValueLabels() + temporary wikiData.settings = old+prev → applyWikiSettings(true) → revert. Color inputs synced on preset change via previewThemePreset().

## Persistence

Colors stored as settings and travel with HTML file no CSS editing required. Preset choice stored as themePreset mode as theme. Applied via applyThemePresetRuntime() writing CSS vars to :root style and setting data-preset and data-preset-family attributes for Prism theme switching.

## Notes

- Theme and color settings only affect interface and rendered page text they do not alter Markdown parsing.
- data-theme attribute on root drives light/dark overrides.
- Scrollbar colors via --scrollbar-thumb.

See [settings-page-2](settings-page-2.md) for full reference [markdown](markdown.md) for content look [browser-compatibility](browser-compatibility.md) for file:// vs http.
