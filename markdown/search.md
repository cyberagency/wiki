---
title: Search
tags: [docs]
---

# Search

Instant, offline, inside file. No worker, rebuilt on every save O(n).

## What is searched

- Titles (highest weight exact>startsWith>contains)
- Plain text from content (code fences stripped, links reduced to visible text via stripMarkdownToPlain)
- Tags (tagsLower)

Case-insensitive partial — `fire` finds `firewall`. NFC normalized.

## How

Click search or `Ctrl+K` / `Cmd+K` focus+select or `/` focus when not typing in input/textarea/editor/contenteditable.

- `backup` → anywhere
- `offline backup` → both words, close together ranks higher proximity bonus
- `#security` or `tag:security` → tags only via parseSearchQuery()

## Filters

When searching, pills appear: All / Title / Content / Tags. Click to narrow active accent background. Implementation filters client-side after scoring. Active filter keyboard-selected outline 2px solid accent.

If tag filter active in sidebar activeTagFilter, search respects it intersects.

## Results

- Count meta: “1 page found” / “N pages found” search-meta
- Each result nav-item search-result: title with <mark> search-highlight safe, snippet ~70 before +110 after with … ellipsis, tags small badges search-result-tags
- Matches highlighted with <mark class="search-highlight"> background --search-highlight-bg #fff8c5 / #ffd500 dark text
- Ranked: exact title > startsWith > contains, then tag matches, then content phrase, all-terms + proximity bonus
- Keyboard nav keyboard-selected class background --border outline accent

## Keyboard

- `Ctrl+K` / `Cmd+K`: focus + select text
- `/`: focus when not typing
- `ArrowDown` / `ArrowUp`: move keyboard-selected
- `Enter`: open selected (or first) result openPage
- `Esc`: clear query show all hide filters

Clear button × .search-input-clear visible when query non-empty, right 34px.

## Search settings

Settings → Search:

- Highlight Background and Highlight Text colors used by <mark> --search-highlight-bg/fg
- Search Input BG color --search-bg
- Fuzzy Search, Highlight Matches, Include Tags toggles stored but no effect yet highlighting always applied tags always included see [todo](todo.md).

Implementation buildSearchIndex() on boot and after markModified.

See [tags](tags.md) for #tag search, [saving-and-persistence](saving-and-persistence.md) for browser notes, [keyboard-shortcuts](keyboard-shortcuts.md).
