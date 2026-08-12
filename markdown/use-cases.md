# Use Cases — Exhaustive

> Why this engine is useful? Each case is justified by a concrete feature.

## 1. Personal Knowledge Base / Zettelkasten

- **Why**: single-file, offline, tags, graph, fuzzy search, `[[id]]` links, history
- **How**: create `fleeting-notes` tag `Inbox`, `permanent-notes` tag `Zettel`, link via `[[id]]`, graph shows connections, Story River follows thought trail
- **Steps**: New Page → title `2026-08-12 Wiki Idea` → tags `Zettel, Idea` → content with `[[guide-tags|Tags]]` → Save → Graph → see cluster

## 2. Documentation Product Offline

- **Why**: readonly export, no server, searchable, themable, single-file distributable
- **How**: write docs in wiki, export readonly HTML → `IS_READONLY_EXPORT=true` → give to client, opens without edit (if readonly) or with readonly password
- **Steps**: Write pages `API`, `FAQ` tag `Doc` → Export → Readonly → choose Encrypted readonly if confidential → share

## 3. Encrypted Diary / Journal

- **Why**: AES-GCM, DEK wrapping, lock screen, encrypted recovery, no cloud
- **How**: enable `encrypt_markdown` → full password 12+ chars → all pages encrypted in `wiki-data` + IndexedDB
- **Steps**: Settings → Security → Enable → password → Save Canonical → close file → on open, lock screen → enter pwd → `decryptAllPagesInMemory()`

## 4. Portfolio / CV Interactive

- **Why**: single-file hostable on GitHub Pages, custom CSS vars, Mermaid timeline, QR share
- **How**: pages `Projects`, `Skills` with tags `Portfolio`, graph shows project-skill links, export readonly plaintext for web
- **Steps**: Customization → Colors → Accent #ff6600 → Typography → Page Font Inter → Save → Export Readonly → upload to `username.github.io`

## 5. Recipe / Collection Base

- **Why**: tags, search, images, tables, MD bundle export
- **How**: page per recipe, tags `Recipe, Vegetarian`, table ingredients, Mermaid flowchart steps, search `chicken` fuzzy
- **Steps**: New Page `Chicken Curry` tags `Recipe, Spicy` → content with table + image → Save → Sidebar filter `Recipe` → all recipes

## 6. Light Project Management

- **Why**: tasks `[x]/[ ]`, tags `Todo/Doing/Done`, history, Story River
- **How**: page `Sprint 12` with checklist, links to task pages `[[task-123|Implement login]]`, graph shows dependencies
- **Steps**: Create `Roadmap` with Gantt Mermaid → each bar links to task page

## 7. Encrypted Team Wiki Shared via File

- **Why**: no server, share via encrypted HTML + readonly password for read-only, full for editors
- **How**: create wiki, enable encryption with 2 passwords (full + readonly) → `wrappedDEK_full` + `wrappedDEK_readonly` → give file + readonly pwd to team, full to admins
- **Steps**: Settings → Security → Enable → Full pwd `team-full-2026!` + Readonly `team-read-2026!` → Save Canonical → share file + readonly pwd via Signal

## 8. Meeting Notes with AI

- **Why**: AI Assistant copies to meta.ai, custom base prompt
- **How**: during meeting, take notes in page, select → ✨ → brief with Header "You are assistant that summarizes meeting..." → launches meta.ai → paste → summarize
- **Steps**: Settings → AI → Base Prompt "Summarize in 5 bullets..." → open meeting page → select text → AI → Copy & Launch

## 9. Second Brain / PARA (Projects, Areas, Resources, Archives)

- **Why**: tags + startup page + default tag filter + graph
- **How**: tags `P-Website`, `A-Health`, `R-Maths`, `Archive`, Settings → Default Tag Filter = `P-` → on startup only projects, Graph shows PARA links
- **Steps**: Create 4 index pages `PARA-P`, `PARA-A`, etc. with lists `[[id]]` → graph = PARA view

## 10. Offline Code Documentation

- **Why**: Prism.js highlighting, MD, search code, export JSON
- **How**: pages `utils.js` with ```js code```, tags `Code, JS`, search `function add` → finds
- **Steps**: Import `.md` files generated from JSDoc → `handleFileImports` converts to pages

## 11. Travel Journal

- **Why**: offline, base64 images, maps embed (allowlist), QR share
- **How**: page per day with images `![...](data:image...)`, embed Google Maps `frame-src` allowed, export readonly for family
- **Steps**: New Page `Day 1 - Brussels` → add image → embed Maps → Save → Export Readonly → share

## 12. Client Knowledge Base (freelance)

- **Why**: one file per client, encrypted, tags `Client-A`, `Invoice`, search
- **How**: wiki per client `client-a.html`, pages `Meeting 2026-08-12`, `Quote`, tags, history for audit
- **Steps**: Duplicate `wiki_fixed.html` → rename `client-a.html` → change `wikiId` via `generateCanonicalHTMLString({newWikiId:true})` → new wiki

## 13. Classroom Wiki / Minimal LMS

- **Why**: readonly export + QR, no login, distributable by email
- **How**: teacher creates wiki with lessons, exports readonly plaintext, students open without edit, QR code to share local link
- **Steps**: Create lessons with LaTeX + Mermaid → Export Readonly → check QR → print QR → students scan

## 14. GDPR / Offline Vault Knowledge Base

- **Why**: strict CSP, no telemetry, encryption, `object-src none`, `base-uri self`
- **How**: store sensitive data encrypted, never on cloud, recovery local only
- **Steps**: Enable encryption, `encIterations` 1M, `encHash` SHA-512 → Save

## 15. Lab Notebook Scientific

- **Why**: history diff, date `modified`, code blocks, result tables, export JSON for backup
- **How**: page per experiment, tags `Lab, 2026-08`, history shows protocol evolution, diff side-by-side
- **Steps**: New Page `Exp 12 - Titration` → results table → Save → History → diff

## 16. Emergency / Survival Manual

- **Why**: single-file, offline, printable (`print-hide-sidebar`), QR
- **How**: pages `First Aid`, `Contacts`, tags `Emergency`, print CSS
- **Steps**: Settings → Printing → Hide Sidebar true → Print → PDF

## 17. Light Password Vault (not a replacement for password manager)

- **Why**: encryption, no cloud, file://, `confirmDelete`
- **How**: page per service with ```pwd``` encrypted, tags `PWD`, search
- **Warning**: no third-party security audit, use for notes, not banking

## 18. Static Blog Without Build

- **Why**: readonly export + static hosting, `content-w` 60%, `base-font-size` 18px for reading
- **How**: pages = posts with tags `Blog`, `2026`, `startupPageId` = index blog page listing `[[id]]`, export readonly → upload

... and 10+ more: CV, minimal CRM, inventory, family wiki, internal API docs, etc. — each time the combination **single-file + offline + encryption + tags + search + graph + Mermaid/LaTeX + export** is the justification.

See [Features](features.md) to map feature → use case.
