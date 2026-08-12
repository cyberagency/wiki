# AI Assistant

> Assistant that builds a brief to send to an external AI agent (meta.ai, custom URL).

## How it Works

- `AIAssistant` IIFE
- `getActivePage()`: current page or text selection (mouseup)
- `buildPrompt(page)`: Header (from Settings → AI → `aiBasePrompt`) + Content (page or selection) + Footer (`aiSuffixPrompt`)
- `resolveUrl(prompt)`: `aiProvider` meta/custom → `aiCustomUrl` or `https://www.meta.ai/` + `?q=prompt` if <3000 chars, otherwise opens without prompt and copies to clipboard
- `copyText(txt, cb)` → `navigator.clipboard.writeText` + fallback `execCommand`
- `showToast(msg, isError, duration)` → feedback
- Modal `modal-ai-assistant`: editable textarea, info `isSelection ? 'Selected text' : 'Full page'`, buttons Copy / Copy & Launch

## AI Settings

- `aiEnabled` toggle
- `aiProvider` meta/custom
- `aiCustomUrl` wrapper visible only if `custom`
- `aiBasePrompt` / `aiSuffixPrompt`: e.g. teacher of mathematics

## Step-by-Step

1. Settings → AI Assistant (between Search and Printing) → Enable, choose Provider `meta`, Base Prompt: "You are a teacher..."
2. Open any page
3. Select a paragraph → floating AI button `✨` appears (via `ensureButton()` + `mouseup` listener)
4. Click ✨ → modal → full prompt (Header+Content+Footer) → editable
5. `Copy & Launch` → copies to clipboard, opens `meta.ai` in `_blank`, toast "Paste with Ctrl+V then Enter"
6. If prompt >3000 chars → copies + opens URL without prompt (avoids too long URL)

## Security

- `confirm()` before sending: "AI Assistant will send content to external provider. Page: ... Size: ... Provider: ... Continue?"
- No auto-send, always copy + manual open

## Use Cases

- Generate exercises from a lesson (see [Use Cases](use-cases.md))
- Summarize a page
- Translate

See [Features](features.md).
