---
title: Internal Wiki Links
tags: [docs]
---

# Internal Wiki Links

Connect pages with `[[page-id]]`. Implemented in WikiMarkdown.parse() regex.

## Syntax

```
[[my-page]]
```

Allowed letters numbers dash underscore case-insensitive slug. Example `[[project-roadmap]]` `[[meeting-2024-08-04]]`.

Parser renders `[[page-id]]` as <a class="internal-link" href="#page-id">page-id</a> clickable link that opens page via openPage(id).

## How IDs are made — important for import

When you create or import a page:

```
title = file name without .md (e.g., GETTING_STARTED)
baseId = title.toLowerCase().replace(/[^a-z0-9]+/g, '-').replace(/(^-|-$)/g, '') || 'page'
```

So:

- GETTING_STARTED.md → title GETTING_STARTED → id getting-started
- My Project.md → my-project
- My Project! → my-project
- Collision → my-project-2 my-project-3 via ensureUniqueId()
- New page via + New Page → draft tag automatically

Verified in code handleFileImports() for .md does file.name.replace(/\.md$/i,'') then slugifies; createNewPage(title) slugifies same way pushes with draft.

## Reserved page IDs

Some IDs reserved because they collide with app's own element IDs and #settings URL hash:

```
settings, settings-page, editor-container, view-mode-container, editor, wiki-data
```

A page whose slugified ID would be reserved gets renamed on import or creation:

1. Base becomes base-page (e.g. settings → settings-page)
2. If result still reserved or already taken -2 -3 ... appended via ensureUniqueId()

So file named settings.md imports as page ID settings-page-2 in fresh wiki (since settings-page itself reserved). This documentation set therefore refers to settings page as [settings-page-2](settings-page-2.md) — plain `[[settings]]` link can never resolve to imported page because hash #settings opens settings panel not page.

Verified in code normalizeImportedPages(), ensureUniqueId() in handleFileImports(), and createNewPage().

## Navigation

- Click link in page → jumps via link.onclick preventDefault → window.location.hash=targetId; openPage(targetId)
- Sidebar click → openPage()
- URL hash #my-page → opens page history
- If page doesn't exist → confirm dialog “Page does not exist. Create it?” → createNewPage(targetId) with that ID as title

Hash change listener handles #settings → openSettingsPage() unless window._isImporting.

## What it does NOT do

- No backlinks list
- No graph
- No orphan detection
- No relationship analytics

Just navigational links task checkbox state and tag filtering.

## External links are not wiki links

Editor toolbar Link button inserts [text](url) but parser only renders `[[page-id]]` wiki links — external links and images show literally. See [markdown](markdown.md).

## Sharing links

Page URL sharing via [sharing](sharing.md) → Copy Page URL copies baseUrl#page-id (e.g., file:///wiki.html#my-page). Works offline but recipient needs same HTML file.

## File naming tip

Use lowercase hyphenated filenames like getting-started.md so ID matches filename. Then link [getting-started](getting-started.md) works intuitively. Frontmatter stripped.

See [markdown](markdown.md) for other syntax, [tags](tags.md) for tag links.
