---
title: Code Blocks & Highlighting
tags: [docs]
---

# Code Blocks & Highlighting

Prism.js bundled inside wiki.html works offline no CDN. Version inlined grammars included.

## Syntax

Write fenced blocks with language name:

````markdown
```python
print("Hello")
```
````

Word after backticks is language hint preserved as class="language-xxx" for Prism.

Parser uses placeholder @@CODEBLOCK_n@@ to protect code from other Markdown transforms.

## Aliases

Parser and highlighter normalize via alias map:

- js javascript → javascript
- ts typescript → typescript
- py python → python
- sh bash shell zsh → bash
- c++ → cpp
- c# cs c-sharp csharp → csharp
- golang go → go
- yml yaml → yaml
- md markdown → markdown
- rb ruby → ruby
- kt kotlin → kotlin
- pl perl → perl
- hs haskell → haskell
- html xml → markup
- patch → diff

Unknown language → plain text no highlight.

## Supported languages

Verified grammars in bundle: markup html xml css clike javascript js typescript ts c cpp java csharp cs python py go golang bash sh shell zsh ruby rb kotlin kt yaml yml markdown md json sql php swift rust lua r scala perl pl haskell hs diff patch makefile

30+ total. All via Prism.languages object and Prism.highlightAllUnder(container).

## Examples

Python:

```python
def greet(name):
    return f"Hello, {name}"
```

JavaScript:

```js
function greet(n) { return `Hello, ${n}` }
```

Bash:

```bash
cp wiki.html ~/backups/
```

JSON:

```json
{ "title": "My Wiki" }
```

SQL:

```sql
SELECT title FROM pages WHERE tag = 'docs';
```

## Copy button

Every code block gets Copy button via enhanceCodeBlocks():

- Hover to show on desktop always visible on mobile @media max-width 768px
- Copies raw code keeps whitespace via code.textContent
- Uses clipboard API navigator.clipboard.writeText with textarea fallback document.createElement textarea + select()
- Shows Copied! for 1.8s via showFeedback()

Sharing also copies code via clipboard when copying page as Markdown.

## Settings

Code Block Theme setting setting-code-block-theme Default/Dark/Light High Contrast stored but no effect Prism theme fixed via CSS vars. See [todo](todo.md).
