# LaTeX Math with KaTeX

> Rendering via `katex@0.16` CDN, `renderMathIn()`.

## Syntax

- Inline: `$...$` → $E=mc^2$
- Display: `$$...$$` →

$$\sum_{i=1}^{n} i = \frac{n(n+1)}{2}$$

## Examples

### Quadratic Formula

$$x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$$

### Pythagoras

$$a^2 + b^2 = c^2$$

$$c = \sqrt{a^2 + b^2}$$

### Derivative

$$f'(x) = \lim_{h \to 0} \frac{f(x+h)-f(x)}{h}$$

### Integral

$$\int_{a}^{b} f(x) dx = F(b) - F(a)$$

### Matrix

$$
\begin{pmatrix}
1 & 2 \\
3 & 4
\end{pmatrix}
\times
\begin{pmatrix}
5 \\ 6
\end{pmatrix}
=
\begin{pmatrix}
17 \\ 39
\end{pmatrix}
$$

## Step-by-Step

1. In page, type `$x^2$` for inline, or `$$...$$` for block
2. Save → KaTeX renders
3. If KaTeX not loaded (offline), remains plain text (graceful)

## Combining Markdown + LaTeX + Mermaid

> Possible in same page: see [README](../README.md) which mixes all.

Example:

> **Theorem**: Let $ABC$ be right-angled at $A$, then $$BC^2 = AB^2 + AC^2$$

```mermaid
graph LR
  A[Right Triangle] --> B[Pythagoras]
  B --> C[BC^2 = AB^2 + AC^2]
```
