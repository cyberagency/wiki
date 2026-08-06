---
title: Printing
tags: [docs]
---

# Printing

Print current page only. Calls window.print() via handlePrintPage() or ShareSystem printPage().

## How

- Click Print button in toolbar above page
- Or browser Print Ctrl+P / Cmd+P
- Or sharing menu → Print

Calls window.print() after ensuring view mode.

## What prints

- Rendered Markdown content markdown-body
- Page tags tag-badge
- Title h1
- Last modified

## Hidden via @media print

Header, sidebar, footer, toolbar, editor, settings, modals, lock screen, Markdown toolbar, tabs, copy buttons, autocomplete, search hint, search filters, share modal.

Print CSS:

- @page { margin: 1.5cm } fixed
- Black on white 12pt sans-serif
- Code and tables break-inside avoid, code white-space pre-wrap wraps, images max-width 100% scale
- No shadows no backgrounds

## Print settings (inactive)

Settings → Printing has:

- Hide Sidebar in Print and Hide Header in Print toggles setting-print-hide-sidebar/header — print stylesheet already hides these toggles not wired
- Print Font Size 12pt/14pt/16pt setting-print-font-size stored but fixed 12pt
- Print Margin 0.5in/0.75in/1in setting-print-margin stored fixed 1.5cm

These stored with wiki but currently no effect. See [todo](todo.md).

## Tips

- Use browser preview
- Save as PDF from print dialog
- Only active page prints — for whole wiki export Markdown bundle then print elsewhere or Share → Download Entire Wiki → print HTML file
