# Graph View & Navigation

## Graph View

- Button `Graph` → `ensureGraphButton()` → canvas
- Nodes = pages, size = number of incoming/outgoing links
- Edges = links `[[id]]` or `[[id|label]]`
- Force-directed layout

### Step-by-Step

1. Click `Graph`
2. Hover node → title + tags
3. Click node → `openPage(id)`
4. Filter by tag `Guide` → graph shows only documentation and links between guides

### Use Case for Graph

- See hub pages like [README](../README.md) linking to all guides
- Detect orphan pages (no incoming links)

## Story River vs Single Page

- `navigationMode`: `both`, `single`, `river`
- Single: `content-scroll` shows 1 page
- River: `story-river` shows stack of opened pages, `StoryRiver.openIds[]`
- Toggle via Settings → Navigation or logo click → `getStartupPageId()`

### Step-by-Step River

1. Settings → Navigation → `both`
2. Open [Markdown](markdown.md), then `Ctrl+click` [Mermaid](mermaid.md) → adds below
3. Scroll → infinite river
4. `sessionStorage` keeps river state per `wikiId`

## Sidebar

- Width `--sidebar-w`, collapsible `sidebar-collapsed`, `sidebarVisible` toggle
- `renderSidebar()` sorts by `defaultSort` alpha/modified/created
- `defaultTagFilter`: default filter on startup

See [Customization](themes.md) to style.
