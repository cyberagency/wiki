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

# Universally Supported Programming Languages

This document lists programming languages with the highest compatibility across Markdown renderers (GitHub, GitLab, VS Code, Bitbucket, etc.), followed by syntax examples.

## Supported Languages Table

| Language | Identifiers | Category |
| :--- | :--- | :--- |
| **Python** | `python`, `py` | Scripting / Data Science |
| **JavaScript** | `javascript`, `js` | Web Frontend / Node.js |
| **TypeScript** | `typescript`, `ts` | Web Frontend / Node.js |
| **Java** | `java` | Enterprise Backend / Android |
| **C** | `c` | Systems Programming |
| **C++** | `cpp`, `c++` | Systems / Game Engines |
| **C#** | `csharp`, `cs`, `c#` | .NET / Unity |
| **Go** | `go`, `golang` | Cloud / Microservices |
| **Rust** | `rust` | Systems / Memory Safety |
| **Ruby** | `ruby`, `rb` | Web Backend (Rails) |
| **PHP** | `php` | Web Backend |
| **Swift** | `swift` | iOS / macOS |
| **Kotlin** | `kotlin`, `kt` | Android / JVM |
| **HTML** | `html` | Markup |
| **CSS** | `css` | Styling |
| **SQL** | `sql` | Database Queries |
| **Shell/Bash** | `bash`, `sh`, `shell`, `zsh` | Scripting / DevOps |
| **JSON** | `json` | Data Interchange |
| **YAML** | `yaml`, `yml` | Configuration |
| **XML** | `xml` | Markup / Data |
| **Diff** | `diff`, `patch` | Code Changes |
| **Markdown** | `markdown`, `md` | Documentation |
| **Lua** | `lua` | Scripting / Games |
| **Perl** | `perl`, `pl` | Text Processing |
| **R** | `r` | Statistics |
| **Scala** | `scala` | JVM / Big Data |
| **Haskell** | `haskell`, `hs` | Functional |
| **Makefile** | `makefile` | Build Automation |

---

## Syntax Samples

### 1. Python
```python
def greet(name: str) -> str:
    return f"Hello, {name}!"

print(greet("World"))
```

### 2. JavaScript
```javascript
const greet = (name) => `Hello, ${name}!`;
console.log(greet("World"));
```

### 3. TypeScript
```typescript
interface User {
    id: number;
    name: string;
}

const user: User = { id: 1, name: "Alice" };
```

### 4. Java
```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```

### 5. C
```c
#include <stdio.h>

int main() {
    printf("Hello, World!\n");
    return 0;
}
```

### 6. C++
```cpp
#include <iostream>

int main() {
    std::cout << "Hello, World!" << std::endl;
    return 0;
}
```

### 7. C#
```csharp
using System;

class Program {
    static void Main() {
        Console.WriteLine("Hello, World!");
    }
}
```

### 8. Go
```go
package main
import "fmt"

func main() {
    fmt.Println("Hello, World!")
}
```

### 9. Rust
```rust
fn main() {
    println!("Hello, World!");
}
```

### 10. Ruby
```ruby
def greet(name)
  "Hello, #{name}!"
end

puts greet("World")
```

### 11. PHP
```php
<?php
echo "Hello, World!";
?>
```

### 12. Swift
```swift
print("Hello, World!")
```

### 13. Kotlin
```kotlin
fun main() {
    println("Hello, World!")
}
```

### 14. HTML
```html
<!DOCTYPE html>
<html>
  <body>
    <h1>Hello, World!</h1>
  </body>
</html>
```

### 15. CSS
```css
body {
    background-color: #f0f0f0;
    font-family: Arial, sans-serif;
}
```

### 16. SQL
```sql
SELECT * FROM users WHERE active = true;
```

### 17. Bash
```bash
#!/bin/bash
echo "Hello, World!"
```

### 18. JSON
```json
{
  "message": "Hello, World!",
  "status": "success"
}
```

### 19. YAML
```yaml
message: Hello, World!
status: success
```

### 20. XML
```xml
<root>
  <message>Hello, World!</message>
</root>
```

### 21. Diff
```diff
- console.log("Old");
+ console.log("New");
```

### 22. Markdown
```markdown
# Heading
**Bold Text**
```

### 23. Lua
```lua
print("Hello, World!")
```

### 24. Perl
```perl
print "Hello, World!\n";
```

### 25. R
```r
print("Hello, World!")
```

### 26. Scala
```scala
object Main extends App {
  println("Hello, World!")
}
```

### 27. Haskell
```haskell
main :: IO ()
main = putStrLn "Hello, World!"
```

### 28. Makefile
```makefile
all:
	echo "Hello, World!"
```
   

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
