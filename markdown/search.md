# Search & Filtering

## Engine

- `buildSearchIndex()`: builds index from `wikiData.pages` → titles, contents, tags, `stripMarkdownToPlain`
- Fuzzy: `setting-search-fuzzy` (Levenshtein)
- Highlight: `setting-search-highlight` + `search-highlight-bg/fg`
- `searchTags`: include tags in results

## UI

- Input `search-input` → `searchState` {query, terms, phrase, isTagQuery, filter}
- Debounce 150ms
- Results: title + snippet + tags, `selectedIndex` keyboard navigable
- `Esc` clear, `Enter` open

## Step-by-Step

1. `Ctrl+K` → focus search
2. Type `encryption` → finds [Encryption](encryption.md)
3. Type `#Guide` or filter tag `Guide` → limits to doc
4. Click result → `openPage(id)` + `StoryRiver` update

## Advanced Filters

- Empty search + tag `LaTeX` → all pages with that tag
- `searchBg`, `searchHighlightBg` customizable in Settings → Search

## Tips

- For docs: filter `Guide` then search `import` → [Import / Export](import-export.md)
- Combine with graph: search then graph shows filtered subgraph
