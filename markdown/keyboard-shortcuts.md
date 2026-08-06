---
title: Keyboard Shortcuts
tags: [docs]
---

# Keyboard Shortcuts

## Navigation

| Shortcut | Action | Implementation |
|---|---|---|
| Click page in sidebar | Open page | openPage(id) |
| #page-id in URL | Direct link | hash listener |
| #settings in URL | Open settings | openSettingsPage() unless importing |

## Search

| Shortcut | Action |
|---|---|
| Ctrl+K / Cmd+K | Focus search select text search-input.focus() + select() |
| / | Focus search when not typing in input/textarea/editor/contenteditable |
| ArrowDown / ArrowUp | Move through results adds keyboard-selected class outline accent |
| Enter | Open selected (or first) result openPage() |
| Esc | Clear search query show all hide filters or close modals |

Clear button × .search-input-clear visible when query non-empty right 34px.

## Editing

| Shortcut | Action |
|---|---|
| Ctrl+N / Cmd+N | New page createNewPage() slugifies title adds draft tag |
| Ctrl+E / Cmd+E | Edit current page openEditor() |
| Ctrl+S / Cmd+S | Save editor page if editing or save HTML file via handle or download saveCurrentEditorPage() or generateCanonicalHTMLString() + downloadBlob |
| Ctrl+B in editor | Bold selected text mdToolbar wraps ** |
| Ctrl+I in editor | Italic selected text wraps * |

Editor toolbar buttons also work via selection.

## Sidebar

| Shortcut | Action |
|---|---|
| Ctrl+B / Cmd+B | Toggle sidebar collapsed toggles class saves to localStorage wiki-sidebar-collapsed |

Note Ctrl+B conflicts between editor bold and sidebar toggle context decides if textarea focused bold else sidebar.

## Tags (in editor chip input)

| Shortcut | Action |
|---|---|
| Enter / , | Add tag creates chip dedup case-insensitive |
| Backspace (empty input) | Remove last tag |
| ArrowDown / ArrowUp | Navigate autocomplete dropdown |
| Enter (highlighted autocomplete) | Add suggested tag |
| Esc | Close autocomplete |

## Sharing & other

| Shortcut | Action |
|---|---|
| Ctrl+P / Cmd+P | Print browser print dialog window.print() via handlePrintPage() or ShareSystem |
| Drag link | Drag to email or file manager ShareSystem dragDrop via draggable=true anchor |

## General

| Shortcut | Action |
|---|---|
| Esc | Close any modal overlay recovery export encryption share-result |

Browser may intercept Ctrl+S / Ctrl+N / Ctrl+P. App calls preventDefault() but not always wins especially file://. Use buttons if needed. On Mac use Cmd instead of Ctrl code checks metaKey.

See [user-guide](user-guide.md), [search](search.md), [sharing](sharing.md).
