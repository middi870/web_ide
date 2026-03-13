# Nova IDE

A browser-based live code IDE with separate HTML, CSS, and JavaScript editors and an instant preview pane. No installation, no server, no build step — just open and code.

![Nova IDE](https://img.shields.io/badge/version-2.0.0-f0a500?style=flat-square) ![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![CodeMirror](https://img.shields.io/badge/CodeMirror-5.x-d6d6d6?style=flat-square)

---

## Features

- **3-panel editing** — separate HTML, CSS, and JS editors, each with full syntax highlighting and autocomplete
- **Live preview** — preview updates automatically as you type (300ms debounce), no manual refresh needed
- **Combined output** — CSS and JS are injected into the HTML document at preview time, no manual linking required
- **Draggable divider** — drag the handle between editor and preview to resize either panel freely
- **Split / Stack layout** — toggle between side-by-side and stacked (top/bottom) layouts
- **Device preview modes** — Desktop, Tablet (768px), and Mobile (375px) with realistic frame shadows
- **Dark / Light theme** — toggle with `Ctrl+Shift+T`, persists across sessions, updates editor theme too
- **Download** — exports the full combined HTML/CSS/JS as a single `index.html` file
- **Copy** — copies the full combined output to clipboard
- **Reset** — restore all three editors to the default starter code
- **Toast notifications** — clean inline feedback instead of `alert()` popups
- **Status bar** — active language, live line/column, auto-update indicator
- **Responsive** — stacks vertically on small screens, editor adapts to mobile

---

## Usage

No build step needed. Just open `ide.html` in any modern browser.

```bash
git clone https://github.com/middi870/web_ide
cd web_ide
# open ide.html in your browser
```

Or use it live at: **[middi870.github.io/web_ide/ide.html](https://middi870.github.io/web_ide/ide.html)**

---

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Force refresh preview | `Ctrl + Enter` |
| Download combined file | `Ctrl + S` |
| Toggle theme | `Ctrl + Shift + T` |
| Autocomplete | `Ctrl + Space` |
| Indent | `Tab` |
| Unindent | `Shift + Tab` |

---

## How It Works

Each editor (HTML, CSS, JS) is a standalone CodeMirror instance. On every change, the IDE:

1. Takes the raw HTML from the HTML editor
2. Injects the CSS content inside a `<style>` tag before `</head>`
3. Injects the JS content inside a `<script>` tag before `</body>`
4. Renders the combined document in a sandboxed `<iframe>` via a Blob URL

This means you write clean, separated code and the IDE handles the wiring — just like a local dev setup.

---

## Tech Stack

- Vanilla HTML, CSS, JavaScript — zero frameworks, zero dependencies
- [CodeMirror 5](https://codemirror.net/5/) — editor core, syntax modes, autocomplete addons
- [JetBrains Mono](https://www.jetbrains.com/lp/mono/) — editor font
- Single self-contained `.html` file

---

## Related

- [Nova Editor](https://github.com/middi870/browser-text-editor) — the companion multi-tab text/code editor

---

## Author

**Aditya Ranjan Jha** · [github.com/middi870](https://github.com/middi870) · [middi870.github.io](https://middi870.github.io)