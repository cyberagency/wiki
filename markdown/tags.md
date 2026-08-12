# Tags & Organization

> Each page has `tags[]`. For documentation we use `Guide`, `Tutorial`, `Features`, etc.

## Create / Edit Tags

1. Edit page → Tags field (bottom)
2. Type `Guide, Tutorial` → comma separated
3. Autocomplete: `initTagAutocompleteListeners()` suggests existing tags
4. Save → `commitPageChange(page)` → `buildSearchIndex()`

## Filtering

- Sidebar → Tags section → click `Guide` → shows only 19 doc pages
- Combined with search: type `mermaid` + filter `Guide` → finds only [Mermaid Diagrams](mermaid.md)
- URL hash: `#tag=Guide` (depending on implementation)

## Best Practices

- **Guide**: all documentation you are reading
- **Features**: pages describing an engine feature
- **Tutorial**: step-by-step
- **Security**, **Advanced**, **Use Cases**: sub-categories

Example of this page: tags `Guide`, `Tutorial`, `Tags`

## Internal Links and Tags

Use `[[id|label]]` to link: [Search](search.md) + tag filter `Guide` = focused navigation.

## Step-by-Step: Organize Your Personal Wiki

1. Create `project-x` with tags `Project, Personal`
2. Create `project-x-notes` with same tags
3. Sidebar → filter `Project` → see your project grouped
4. Export MD bundle → filter by tag via `exportMode`

See [Search](search.md) for combined search.
