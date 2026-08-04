
# 📚 Markdown Wiki

> A portable, offline-first, single-file Markdown wiki for your browser. Zero servers, zero databases, zero installation required.

`Markdown Wiki` is a self-contained knowledge base compiled entirely into one HTML file (`wiki.html`). Content, tags, custom styling, markdown parsers, and data storage logic travel together inside the file.

---

## ✨ Core Philosophy & Architecture

Most modern note-taking tools rely on heavy backend frameworks, container engines, or subscription services. **Markdown Wiki** is engineered around one core invariant:

> **The saved `wiki.html` file is the canonical, self-contained source of truth.**

Whether copied to a USB thumb drive, synced across cloud folders, or emailed to an air-gapped terminal, opening `wiki.html` on any device immediately launches an interactive GitHub-Flavored Markdown workspace.

---

## 🚀 Complete Feature Reference

- **Single-File Portability:** All CSS, JavaScript, icons, HTML templates, and Markdown notes exist inside one file without CDN dependencies.
- **GitHub-Flavored Markdown (GFM):** Fully supports task checklists (interactive checkboxes!), syntax-highlighted code fences, tables, blockquotes, and custom internal links using the `[[page-id]]` syntax.
- **Full-Text Search & Filtering:** Instant filtering across page titles, content bodies, and tags using keyboard shortcuts (`Ctrl+K` or `/`).
- **Resilient Dual-Layer Persistence:**
  - **Canonical Storage:** Edits are serialized directly into the embedded JSON store inside the HTML DOM.
  - **Autosave Recovery:** Every keystroke mirrors to browser `IndexedDB`. If a tab closes without saving, recovery snapshots restore lost work automatically on reboot.
- **Universal Backup & Exchange:** Export your knowledge base as a timestamped self-contained `.html` file, a JSON backup, or individual `.md` Markdown files.
- **Typography & UI Personalization:** Fully custom fonts, layout spacing, corner radii, and color palettes controlled via dropdowns and swatches in the Settings panel.
- **Integrated GitHub Update Checker:** Easily track upstream updates against the canonical repository (`https://github.com/cyberagency/wiki`).

---

## 📖 Detailed Usage Scenarios

### Scenario 1: Offline Field Manual / USB Drive Knowledge Base
Keep technical documentation, incident playbooks, and server checklists on an encrypted USB flash drive. Plug the drive into any computer and double-click `wiki.html` to read or update documentation without network connectivity or installation rights.

### Scenario 2: Personal Software Documentation & Snippets
Maintain project notes, terminal commands, and Arch Linux system setup guides. Use **internal links** (`[[page-id]]`) to cross-reference configuration files and organize pages with tags like `#Howto`, `#Config`, or `#Scripts`.

### Scenario 3: Cloud-Synced Multi-Device Vault
Store `wiki.html` inside a synced directory (Nextcloud, Dropbox, Syncthing, or Google Drive). Edit notes on your desktop browser and save directly back to disk using the **File System Access API**; your synced file updates instantly across all connected devices.

---

## 💾 Persistence & Storage Guide

### 1. Chromium Browsers (Chrome, Edge, Brave, Opera)
Chromium browsers support the **File System Access API**. Click **💾 Save / Import -> Save As File...** once to link the application to your local `wiki.html` file. Subsequent `Ctrl+S` commands write updates **directly back to your disk file** without generating duplicate downloads.

### 2. Firefox & Apple Safari (Universal Fallback)
Because Firefox and Safari sandbox `file://` modification, pressing `Ctrl+S` (or clicking **Save Canonical HTML**) generates a timestamped `.html` download containing all your latest pages. Simply replace your old file with the newly downloaded copy.

### 3. Crash Recovery (IndexedDB)
Every edit is automatically mirrored to `IndexedDB`. If your browser crashes or the tab is closed before saving to HTML, the startup engine detects the newer unsaved snapshot and prompts you to restore your changes.

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl + K` / `Cmd + K` | Focus instant search bar |
| `Ctrl + N` / `Cmd + N` | Create a new wiki page |
| `Ctrl + E` / `Cmd + E` | Edit active page |
| `Ctrl + S` / `Cmd + S` | Save active editor / Save canonical HTML |
| `Escape` | Close dialogs / Exit search focus |

---


## 🌍 LANGUAGES

Markdown Wiki supports **Unicode text in Markdown content**. You can write pages in different languages, mix languages on the same page, and use Unicode characters in headings, paragraphs, lists, tables, blockquotes, and other supported Markdown elements.

The **wiki interface language** and the **language of your Markdown content** are independent. The interface currently supports **English, Français, Nederlands, and Deutsch**, while Markdown pages can contain text in any Unicode-supported writing system.

### English

> Welcome to Markdown Wiki. This page demonstrates multilingual Markdown content.

### Français

> Bienvenue dans Markdown Wiki. Cette page démontre la prise en charge du contenu Markdown multilingue.

### Nederlands

> Welkom bij Markdown Wiki. Deze pagina toont meertalige Markdown-inhoud.

### Deutsch

> Willkommen bei Markdown Wiki. Diese Seite demonstriert mehrsprachige Markdown-Inhalte.

### Español

> Bienvenido a Markdown Wiki. Esta página demuestra contenido Markdown multilingüe.

### Italiano

> Benvenuto in Markdown Wiki. Questa pagina dimostra contenuti Markdown multilingue.

### Português

> Bem-vindo ao Markdown Wiki. Esta página demonstra conteúdo Markdown multilíngue.

### Polski

> Witamy w Markdown Wiki. Ta strona pokazuje wielojęzyczną zawartość Markdown.

### Русский

> Добро пожаловать в Markdown Wiki. Эта страница демонстрирует многоязычное содержимое Markdown.

### Ελληνικά

> Καλώς ήρθατε στο Markdown Wiki. Αυτή η σελίδα παρουσιάζει περιεχόμενο Markdown σε πολλές γλώσσες.

### العربية

> مرحبًا بك في Markdown Wiki. توضح هذه الصفحة دعم محتوى Markdown متعدد اللغات.

### עברית

> ברוכים הבאים ל-Markdown Wiki. דף זה מדגים תוכן Markdown רב-לשוני.

### हिन्दी

> Markdown Wiki में आपका स्वागत है। यह पृष्ठ बहुभाषी Markdown सामग्री को प्रदर्शित करता है।

### ไทย

> ยินดีต้อนรับสู่ Markdown Wiki หน้านี้แสดงเนื้อหา Markdown หลายภาษา

### 中文

> 欢迎使用 Markdown Wiki。本页面展示多语言 Markdown 内容。

### 日本語

> Markdown Wikiへようこそ。このページでは、多言語のMarkdownコンテンツを紹介します。

### 한국어

> Markdown Wiki에 오신 것을 환영합니다. 이 페이지는 다국어 Markdown 콘텐츠를 보여줍니다.

### Mixed-Language Markdown

Markdown content can also mix languages in a single page:

- **English:** Documentation and notes
- **Français :** Documentation et notes
- **Nederlands:** Documentatie en notities
- **Deutsch:** Dokumentation und Notizen
- **日本語:** ドキュメントとメモ
- **中文:** 文档和笔记
- **한국어:** 문서 및 메모
- **العربية:** الوثائق والملاحظات

### Multilingual Table

| Language | Example |
| :--- | :--- |
| English | Hello |
| Français | Bonjour |
| Nederlands | Hallo |
| Deutsch | Hallo |
| Español | Hola |
| Italiano | Ciao |
| Português | Olá |
| Polski | Cześć |
| Русский | Привет |
| Ελληνικά | Γεια σου |
| العربية | مرحبًا |
| עברית | שלום |
| हिन्दी | नमस्ते |
| ไทย | สวัสดี |
| 中文 | 你好 |
| 日本語 | こんにちは |
| 한국어 | 안녕하세요 |

### Unicode and Markdown

Unicode characters can be used directly in Markdown content, including:

- Latin characters: `é`, `à`, `ç`, `ñ`, `ø`, `ß`
- Cyrillic: `Привет`
- Greek: `Καλημέρα`
- Arabic: `مرحبا`
- Hebrew: `שלום`
- Devanagari: `नमस्ते`
- Thai: `สวัสดี`
- Chinese: `你好`
- Japanese: `こんにちは`
- Korean: `안녕하세요`

This support is intended for **Markdown content**. It does not automatically translate pages or change the wiki interface language.

---
## 🌐 Browser Compatibility Matrix

| Browser | Direct Save (File System Access API) | IndexedDB Recovery (`file://`) | LocalStorage (`file://`) |
| :--- | :--- | :--- | :--- |
| **Google Chrome** | ✅ Yes | ✅ Yes (Per file path) | ✅ Yes |
| **Microsoft Edge** | ✅ Yes | ✅ Yes (Per file path) | ✅ Yes |
| **Mozilla Firefox** | ❌ Uses download fallback | ✅ Yes (Per profile) | ✅ Yes |
| **Apple Safari** | ❌ Uses download fallback | ✅ Yes (Per file URL) | ✅ Yes |

---

## 📄 License & Source

Distributed under the MIT License. Upstream source available at `https://github.com/cyberagency/wiki`.
