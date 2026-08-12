# Markdown Capabilities

> Rendering via `markdown-it` + plugins, Prism, and post-process enhance.

## Basics (CommonMark)

````md
# H1
## H2
### H3

**bold** *italic* ***both*** ~~strikethrough~~

> blockquote
> > nested

- bulleted
  - nested
    - deep
- [x] done task
- [ ] todo

1. ordered
2. second

[external link](https://example.com)
[[guide-features|internal wiki link]] → syntax `[[id|label]]` or `[[id]]`
````

Rendered:

- **bold** *italic* ***both*** ~~strikethrough~~
> blockquote

- [x] task
- [ ] todo

## Code

Inline `const x=1` and block:

```js
function add(a,b){ return a+b; }
```

```python
def hello():
    print("wiki")
```

## Tables (GFM)

| Year | Lesson | Domain |
|------|--------|--------|
| 3rd | Product Zero Rule | Algebra |
| 4th | Triangle Properties | Geometry |

## Images and Embeds

```md
![alt](https://via.placeholder.com/150)
```

> YouTube embed allowed if URL in allowlist: `https://www.youtube.com/embed/...`

## Frontmatter for MD Import

```md
---
title: My lesson
tags: [Algebra, 3rd]
---
# Content...
```

On import, `extractFrontMatter()` reads `title` and `tags`, `extractFirstH1()` fallback, `formatFilenameAsTitle()` otherwise.

## Step-by-Step

1. `New Page` → title
2. Type markdown above
3. Toggle `Markdown` / `Preview` tabs
4. `Save` → Prism highlight + Mermaid + KaTeX run via `enhanceRenderedMarkdown()`

See also [Mermaid](mermaid.md) and [LaTeX](latex-math.md) for extensions.
