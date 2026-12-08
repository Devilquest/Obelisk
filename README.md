<div align="center">

<img src="assets/logo.png" alt="Obelisk Logo" width="100" />

# Obelisk

**Client-side Markdown viewer and editor with GitHub Flavored Markdown, KaTeX math, Mermaid diagrams, and syntax highlighting.**

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](#changelog)
[![License: MIT](https://img.shields.io/badge/License-MIT-f59e0b.svg)](LICENSE)
[![Live Site](https://img.shields.io/badge/Live%20Site-Visit-10b981.svg)](https://devilquest.github.io/Obelisk/)

**[Open Obelisk](https://devilquest.github.io/Obelisk/)**

</div>

---

## Table of Contents
- [About the Project](#about-the-project)
- [Key Features](#key-features)
- [How it Works](#how-it-works)
- [Motivation](#motivation)
- [Getting Started](#getting-started)
- [Architecture & Technologies](#architecture-and-technologies)
- [Credits & Contact](#credits-and-contact)
- [Changelog](#changelog)
- [License](#license)

---

## About the Project

**Obelisk** is a client-side web application for viewing and editing Markdown files (`.md`, `.markdown`, and `.txt`) in the browser. It renders GitHub Flavored Markdown, alert callouts, footnotes, KaTeX equations, Mermaid diagrams, and syntax-highlighted code blocks.

All rendering libraries and fonts are bundled locally under `vendor/`. Documents stay in browser memory without external CDN calls, backend servers, or file uploads.

---

## Key Features

- **Local File Loading**: Opens `.md`, `.markdown`, and `.txt` files via drag-and-drop or the file picker, or creates blank documents (`untitled.md`) in memory.
- **GitHub Flavored Markdown**: Renders tables with horizontal scroll wrappers, task lists, footnotes with back-references, YAML frontmatter stripping, GitHub-compatible heading slugs, and GFM alert callouts (`NOTE`, `TIP`, `IMPORTANT`, `WARNING`, `CAUTION`).
- **Mathematical Formulas**: Renders inline (`$...$`), display (`$$...$$`), and fenced (`math`) LaTeX expressions via KaTeX.
- **Mermaid Diagrams**: Renders fenced `mermaid` code blocks into dark-themed SVGs using strict security mode.
- **Enhanced Code Blocks**: Highlights syntax via Highlight.js with language detection, language labels, toggleable line numbers, toggleable word wrap, and clipboard copy controls.
- **In-Memory Editor**: Provides a raw monospace editor with **Edit** and **Preview** tabs, 2-space `Tab` indentation, `Ctrl+S` (`Cmd+S` on macOS) in-memory saving, unsaved-change indicators, and discard confirmation dialogs.
- **Offline Bundled Execution**: Ships all third-party parsers, stylesheets, and KaTeX fonts locally without external network requests.
- **Local Export**: Downloads the active or edited Markdown document to disk.

---

## How it Works

1. **Load or create a document**: Drag and drop a `.md`, `.markdown`, or `.txt` file onto the landing screen, click **Browse file**, or click **New Document** to start with a blank document.
2. **Read the rendered document**: Follow internal heading anchors, toggle line numbers or word wrap on code blocks, and copy code snippets from block headers.
3. **Edit and preview**: Click **Edit** in the top bar to modify raw Markdown, switch between **Edit** and **Preview** tabs to check rendered output, and press `Ctrl+S` (`Cmd+S` on macOS) or click **Save** to update the viewer.
4. **Download or close**: Click **Download** to export the Markdown file locally, or click **Close** to return to the landing screen.

---

## Motivation

Inspecting standalone Markdown files such as local READMEs in plain text editors only displays raw syntax, while vault-based tools (such as Obsidian) require files to reside inside a configured workspace and remote repository previews require copying content into a web editor. Obelisk removes those intermediate steps by rendering any local Markdown file in the browser via drag-and-drop, with support for GitHub Flavored Markdown, KaTeX, Mermaid, and in-place editing.

---

## Getting Started

### Prerequisites
- **Local HTTP Server**: Required because the application loads ES Modules and cannot run over the `file://` protocol.
- **Python 3**: Recommended for serving the workspace locally via `http.server`.
- **Node.js**: Alternative runtime for serving the workspace via `npx serve`.

### Installation
1. **Clone the repository**:
   ```bash
   git clone https://github.com/Devilquest/Obelisk.git
   ```
2. **Navigate to the directory**:
   ```bash
   cd Obelisk
   ```
3. **Launch a local server**:

   Using Python (recommended):
   ```bash
   python -m http.server 8000
   ```

   Using Node.js:
   ```bash
   npx serve .
   ```

4. **Open the application**: Visit `http://localhost:8000` (or the URL printed by `serve`).

---

## Architecture & Technologies <a id="architecture-and-technologies"></a>

### Tech Stack

| Component | Technology | Purpose |
| :--- | :--- | :--- |
| **Application Logic** | Vanilla JavaScript (ESM) | Document lifecycle, off-DOM rendering pipeline, editor state, and anchor routing. |
| **Styling** | Vanilla CSS3 | Dark-mode design tokens, typography, GFM alert styling, and responsive layouts. |
| **Markdown Parser** | [Marked.js](https://marked.js.org/) | GFM compilation with custom heading slug and footnote processing. |
| **Math Engine** | [KaTeX](https://katex.org/) | Inline, block, and fenced LaTeX math rendering with bundled fonts. |
| **Syntax Highlighting** | [Highlight.js](https://highlightjs.org/) | Code block language detection and token highlighting. |
| **Diagrams** | [Mermaid.js](https://mermaid.js.org/) | Asynchronous SVG diagram rendering in dark mode (`securityLevel: 'strict'`). |

### Project Structure

```text
.
├── assets/
│   └── logo.png            Application logo and favicon
├── css/
│   ├── base.css            Global reset, typography, and layout shell
│   ├── components.css      Header controls, buttons, and code block chrome
│   ├── editor.css          Editor workspace, textarea, and segmented tab styles
│   ├── landing.css         Landing screen and drag-and-drop zone styles
│   ├── markdown.css        Rendered Markdown, table, footnote, and GFM alert styles
│   ├── modal.css           Confirmation and alert dialog styles
│   └── variables.css       Dark-theme color, spacing, and typography tokens
├── js/
│   ├── core/               In-memory document loader, download export, and hash anchor router
│   ├── editor/             Editor controller, in-memory saver, and keyboard shortcuts
│   ├── renderer/           Marked, KaTeX, Highlight.js code blocks, and Mermaid pipeline
│   ├── ui/                 Landing dropzone, modals, scroll-to-top, and loading veil
│   ├── app.js              Main application bootstrap and off-DOM render orchestration
│   └── icons.js            Inline SVG icon definitions
├── vendor/
│   ├── highlight/          Bundled Highlight.js script and GitHub Dark stylesheet
│   ├── katex/              Bundled KaTeX script, stylesheet, and local font files
│   ├── marked/             Bundled Marked.js library
│   └── mermaid/            Bundled Mermaid.js library
└── index.html              Single-page application shell with critical boot splash styles
```

### Rendering Pipeline
`renderMarkdownPipeline` in `js/app.js` executes compilation off-DOM inside a staging element before swapping child nodes into the viewport:

1. **Markdown and math**: Strips YAML frontmatter, resolves footnotes, and compiles GFM and KaTeX expressions via `Marked.js`.
2. **DOM post-processing**: Wraps tables for horizontal overflow, converts GFM alert blockquotes into styled callout cards, and sets external link targets.
3. **Code blocks and diagrams**: Highlights code blocks with line splitting and control headers (`enhanceCodeBlocks`), then asynchronously renders Mermaid SVGs (`renderMermaidDiagrams`).
4. **Atomic swap**: Replaces the active viewport contents in one operation to prevent intermediate layout shifts. The editor preview tab caches the last rendered text to skip redundant compilations when switching back unchanged.

---

## Credits & Contact <a id="credits-and-contact"></a>

### Authors
- **Devilquest** - *Lead Developer* - [@devilquest](https://github.com/devilquest)

### Acknowledgments
- **[Marked.js](https://marked.js.org/)**, Markdown parser and compiler.
- **[KaTeX](https://katex.org/)**, math typesetting library.
- **[Highlight.js](https://highlightjs.org/)**, syntax highlighting engine.
- **[Mermaid.js](https://mermaid.js.org/)**, diagram and flowchart renderer.

---

## Changelog

### [1.0.0]
- **Added**: Initial release.
  - **Local Markdown viewer**: Drag-and-drop and file picker loading for `.md`, `.markdown`, and `.txt` files, plus blank document creation.
  - **GFM rendering**: Tables, task lists, footnotes, YAML frontmatter stripping, GitHub heading slugs, and alert callouts (`NOTE`, `TIP`, `IMPORTANT`, `WARNING`, `CAUTION`).
  - **KaTeX and Mermaid support**: Inline, block, and fenced LaTeX math rendering alongside dark-mode Mermaid SVG diagrams.
  - **Enhanced code blocks**: Highlight.js syntax highlighting with language labels, line numbers toggle, word wrap toggle, and clipboard copy.
  - **In-memory editor**: Segmented **Edit** and **Preview** tabs, 2-space `Tab` indentation, `Ctrl+S` saving, unsaved-change guards, and local `.md` download export.
  - **Offline vendor bundle**: Local copies of Marked.js, KaTeX, Highlight.js, and Mermaid.js without external CDN dependencies.

---

## License
This project is licensed under the [MIT License](LICENSE).

Copyright &copy; 2026 Devilquest.

---

## Donations
**Donations are always greatly appreciated. Thank you for your support!**

<div align="center">
<a href="https://www.buymeacoffee.com/devilquest" target="_blank"><img src="https://i.imgur.com/RHHFQWs.png" alt="Buy Me A Dinosaur"></a>
</div>
