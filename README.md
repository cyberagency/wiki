# Wiki — README

> **Single-file, offline-first, encrypted, extensible Markdown Wiki** — everything lives in one HTML file (`wiki_fixed.html`), zero backend, zero install.

This README is the entry point to the full documentation. The documentation itself is stored as wiki pages to demonstrate the engine.

## Quick Links

- [Getting Started](markdown/getting-started.md) — open, create, save in 30s
- [Features Overview](markdown/features.md) — exhaustive feature list
- [Use Cases](markdown/use-cases.md) — 30+ real scenarios with justification

---

## What is it?

- **One file = one wiki**: `<!DOCTYPE html>` + CSS + JS + JSON in `<script id="wiki-data">`
- **Offline-first**: works as `file://`, no server, no tracking, CSP `default-src 'self' blob: data:`
- **Markdown native** with live preview, toolbar, Mermaid, KaTeX, Prism.js
- **Tags, fuzzy search, graph view, Story River, history diff/restore, shortcuts**
- **Client-side encryption**: AES-GCM + PBKDF2 + DEK wrapping (full / readonly passwords)
- **Recovery**: IndexedDB `PersonalWikiRecoveryDB` auto-save, recovery modal on reload
- **Import/Export**: canonical HTML, readonly HTML, JSON backup, Markdown bundle, MD import with frontmatter
- **AI Assistant**: builds a prompt (header + content + footer) and copies to clipboard for external agents
- **Share**: copy text/md/html/link, download txt/md/html/wiki, email, print, QR code

---

## Documentation Map (filter by tag `Guide`)

| Page | Description | Tags |
|------|-------------|------|
| [Getting Started](markdown/getting-started.md) | Install, open, first page | `Guide`, `Tutorial` |
| [Features Overview](markdown/features.md) | Complete engine features | `Guide`, `Features` |
| [Markdown](markdown/markdown.md) | Full Markdown demo | `Guide`, `Markdown` |
| [Mermaid Diagrams](markdown/mermaid.md) | Flowcharts, sequence, gantt | `Guide`, `Mermaid` |
| [LaTeX Math](markdown/latex-math.md) | KaTeX inline and block | `Guide`, `LaTeX` |
| [Tags & Organization](markdown/tags.md) | Using tags to organize | `Guide`, `Tutorial` |
| [Search & Filtering](markdown/search.md) | Fuzzy, highlight, tag filter | `Guide` |
| [Graph & Navigation](markdown/graph-navigation.md) | Graph view, Story River, sidebar | `Guide` |
| [History & Versions](markdown/history-versions.md) | Diff, restore, limits | `Guide` |
| [Encryption & Security](markdown/encryption.md) | Encryption, passwords, CSP | `Guide`, `Security` |
| [Import / Export / Save](markdown/import-export.md) | Canonical, readonly, JSON, MD | `Guide` |
| [Themes & Customization](markdown/themes.md) | Colors, typography, layout | `Guide` |
| [AI Assistant](markdown/ai-assistant.md) | How the AI brief works | `Guide`, `AI` |
| [Shortcuts](markdown/shortcuts.md) | Keyboard shortcuts | `Guide` |
| [Offline & Recovery](markdown/offline-recovery.md) | IndexedDB, file://, recovery modal | `Guide`, `Advanced` |
| [Architecture](markdown/architecture.md) | How single-file works | `Guide`, `Advanced` |
| [Use Cases](markdown/use-cases.md) | 30+ use cases explained | `Guide`, `Use Cases` |
| [FAQ](markdown/faq.md) | Troubleshooting | `Guide` |

> Tip: Click tag `Guide` in the sidebar to see only documentation.

---

## Live Capability Demo (inside this README)

### Markdown

**Bold**, *italic*, ~~strikethrough~~, `inline code`, [external link](https://github.com), [internal wiki link](markdown/markdown.md).

> Blockquote with **formatting**.

- Bulleted list
  - Nested
  - [x] done task
  - [ ] todo

1. Ordered list
2. Second item

| Column A | Column B |
|----------|----------|
| 1 | 2 |

```js
// code block with Prism highlighting
function hello(){ console.log("wiki"); }
```

### Mermaid (see [dedicated page](markdown/mermaid.md))

```mermaid
graph TD
  A[wiki_fixed.html] --> B{Encrypted?}
  B -->|Yes| C[Lock Screen]
  B -->|No| D[IndexedDB Recovery Check]
  D --> E[Render Page]
```

### LaTeX (see [dedicated page](markdown/latex-math.md))

Inline: $E=mc^2$, display:

$$\sum_{i=1}^{n} i = \frac{n(n+1)}{2}$$

---

## Why this wiki?

See [Use Cases](markdown/use-cases.md) — from course notes to encrypted team knowledge base, portfolio, Zettelkasten, offline product docs, etc. Each case is justified by a specific engine feature.

## Get Started in 30 Seconds

See [Getting Started](markdown/getting-started.md) for step-by-step.

*Version 1.2.0 — schema 5.*
