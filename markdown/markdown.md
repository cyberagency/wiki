---
title: Markdown Support
tags: [docs]
---

# Markdown Support

Custom lightweight parser WikiMarkdown not full GFM. Fast offline placeholder-based.

## Works

### Headings

```
# H1
## H2
### H3
#### H4
##### H5
###### H6
```

### Bold, italic, inline code

```
**bold**
*italic*
`inline code`
```

### Code blocks

With language hint for Prism:

```python
print("hello")
```

Language kept for highlighting. Aliases normalized. See [code-blocks](code-blocks.md)

### Tables

```
| Name | Age |
|------|-----|
| Ada  | 36  |
```

Parser looks for | lines.

### Blockquote

```
> quote
> nested
```

Border color from --blockquote-border setting-blockquote-border.

### HR

Both make a horizontal rule (verified in code /^\s*(---|===)\s*$/m):

```
---
```

```
===
```

### Lists

```
- bullet
- another
  - nested (2 spaces indent)

1. numbered
2. second
   1. nested numbered
```

Via parseLists().

### Task lists

```
- [ ] todo
- [x] done
```

In view mode checkboxes input checkbox enabled onchange toggleTaskListItem(pageId, idx, checked) regex replace - [ ] / - [x] → markModified(). When encrypted locked toggle blocked.

### Internal wiki links

```
[[page-id]]
```

Becomes <a class="internal-link" href="#page-id">page-id</a> clickable. See [links](links.md)

### Paragraphs

Blank line separates. Single newline stays inside paragraph.

## Does NOT work

- External links [text](https://example.com) — parser has no handler shows literally
- Images ![alt](url) — not rendered
- Strikethrough ~~text~~
- Footnotes reference links autolinks raw HTML escaped via <→\u003C in canonical save

Note editor toolbar Link button inserts [text](url) anyway but will render literally — use `[[page-id]]` for wiki links. See [links](links.md).

If you paste from GitHub most looks fine except links/images.

For code details: [code-blocks](code-blocks.md) — 30+ languages copy button hover desktop always visible mobile alias map.
