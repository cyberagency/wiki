# Mermaid Diagrams

> Rendering via `mermaid@10` CDN, lazy loaded via `DependencyLoader.load('mermaid')`, offline fallback.

## Activation

In Settings → Advanced → `enableOnlineFonts` and online, or loader loads from `https://cdn.jsdelivr.net/npm/mermaid@10/dist/mermaid.min.js`.

In your page, write:

````md
```mermaid
graph TD
  A --> B
```
````

## Examples

### Flowchart

```mermaid
graph TD
  A[wiki_fixed.html] --> B{Encrypted?}
  B -->|Yes| C[Lock Screen]
  B -->|No| D[IndexedDB Recovery Check]
  D --> E{Snapshot newer?}
  E -->|Yes| F[Modal Recovery]
  E -->|No| G[initUI]
```

### Sequence

```mermaid
sequenceDiagram
  participant U as User
  participant W as Wiki
  participant DB as IndexedDB
  U->>W: Edit page
  W->>DB: saveToRecoveryDB(persistable)
  U->>W: Refresh
  W->>DB: getFromRecoveryDB(wikiId)
  DB-->>W: snapshot rev 447
  W->>U: Modal "Use Saved Wiki?"
```

### Class

```mermaid
classDiagram
  class WikiData {
    +wikiId
    +revision
    +pages[]
    +settings
    +encryption
  }
  class Page {
    +id
    +title
    +content
    +tags[]
  }
  WikiData "1" --> "*" Page
```

### Gantt

```mermaid
gantt
  title Wiki Workflow
  dateFormat  YYYY-MM-DD
  section Edit
  Create Page       :a1, 2026-08-12, 1d
  Save Recovery     :after a1, 1h
  section Export
  Save Canonical    :2026-08-13, 1d
```

### Pie

```mermaid
pie title Tags
  "Guide" : 19
  "Tutorial" : 6
  "Features" : 8
```

## Step-by-Step

1. Create page `test-mermaid`
2. Paste a `mermaid` block above
3. Save → `renderMermaidIn(container)` converts to SVG
4. If offline and mermaid not loaded, block stays as code (graceful degradation via `enhanceRenderedMarkdown` try/catch)

## Troubleshooting

- No render? Check `DependencyLoader.promises['mermaid']` in console, or enable `enableOnlineFonts`
- Mermaid syntax error → inline error message
