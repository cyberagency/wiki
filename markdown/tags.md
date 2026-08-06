---
title: Tags
tags: [docs]
---

# Tags

Tags are strings per page array page.tags[] persisted canonical JSON and frontmatter.

## Creating

In editor chip input under title editor-tags-wrapper:

- Type `docs` + Enter or comma → adds chip deduplicates case-insensitively
- Paste `idea, todo, work` → splits by comma adds three
- Duplicates ignored case-insensitively Docs vs docs
- Internal array currentEditorTags

## Removing

- Click × on chip
- Empty input + Backspace → removes last tag

## Autocomplete

Remembers all tags ever used across pages getAllTags() sorted alphabetically.

- Typing suggests existing tags: starts-with first then contains max 15
- If ≤20 total tags shows up to 10 even when empty input
- Arrows ArrowDown/ArrowUp to move Enter to add highlighted Esc to close
- Dropdown #tag-autocomplete

## Imported pages

Markdown files imported without frontmatter tags: automatically get tag imported. Frontmatter tags: bracket list [a, b] or comma list a, b used when present. See [import-export](import-export.md).

New pages via + New Page get draft.

## Cloud and filtering

Sidebar cloud shows all tags as #tag badges with count.

- Click tag → filters list to pages with tag activeTagFilter active state styled
- Click again → clears filter
- Combines with search query search respects active tag filter
- Default tag filter setting None or #tag applies on load setting-default-tag-filter

## Where tags show

- Editor: chips with remove ×
- View: badges under title tag-badge
- Search results: small badges search-result-tags
- Sidebar: cloud #tag

Use for status draft done topics security type meeting.

## Search integration

#security or tag:security in search input filters tags only. See [search](search.md).

Next: [links](links.md), [getting-started](getting-started.md), [search](search.md)
