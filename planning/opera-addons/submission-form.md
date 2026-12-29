# Opera Add-ons submission copy

Draft for package **1.0.1.2**, which passed the blocking checks in [manual QA](./manual-qa.md) on Opera 142 for macOS. Upload `releases/markdown-plus-v1.0.1.2/markdown-plus-v1.0.1.2.zip`. Field names come from Opera's public guidelines; the signed-in form has not been inspected. Update the version, commit and reproducibility statement if the package changes.

## Fields

| Field | Value |
| --- | --- |
| Name | Markdown Plus - Free Markdown Viewer |
| Version | 1.0.1.2 |
| Category | Productivity |
| License | MIT (matches the repository `LICENSE`). Select it explicitly: Opera otherwise applies CC BY-NC-ND 4.0 when no EULA is provided. |
| Support page | `https://github.com/thaibalong7/markdown-viewer-chrome-extension/issues` |
| Homepage, if requested | `https://thaibalong7.github.io/markdown-viewer-chrome-extension/` |
| Privacy policy, if requested | `https://thaibalong7.github.io/markdown-viewer-chrome-extension/privacy/` (review for Opera first) |
| Source code | `https://github.com/thaibalong7/markdown-viewer-chrome-extension/tree/5a45f3d` |
| Icon | `assets/chrome-web-store/icon-128.png` |

## Summary

```text
Markdown Plus opens local Markdown files in your browser as formatted, easy-to-read documents.
```

## Description

```text
Markdown Plus is a free viewer for Markdown files stored on your computer. Open a local .md file and read a formatted document instead of raw text. No account or document upload is required.

HOW TO USE IT

1. Install Markdown Plus.
2. Open opera://extensions, find Markdown Plus, and enable "Allow access to file URLs".
3. Open or reload a local .md, .markdown, .mdown, or .mdc file in the browser.
4. Click the toolbar button to change the reading theme, font, text size, and other options.

WHAT IT LOOKS LIKE

Your document appears in the center of the page. A Files panel lets you move between documents in a folder, and an Outline panel lists the headings so you can jump to any section.

FEATURES

• Syntax highlighting, tables, task lists, footnotes, emoji, and GitHub-style alerts
• Mermaid diagrams and KaTeX math formulas
• Search within a document or across a folder
• Light, dark, high-contrast, and custom themes
• Export to HTML or Word-compatible .doc, and diagrams to SVG or PNG
• Notice when an open file changes, then review what was added or removed
• Optional experimental editor with live preview, off by default
• Interface in English, Vietnamese, Simplified Chinese, Spanish, German, Japanese, and Romanian

BACKGROUND ACTIVITY

Markdown Plus reads local files and folder listings in the background to display documents, build the Files panel, search, and detect changes to the open file. It only writes to an original file after you select that file, grant write permission, and save.

PRIVACY

Documents are processed in your browser and are not sent to the developer. A document may load remote images that it references, and exported documents containing math link to an external stylesheet.

Report a problem or request a feature:
https://github.com/thaibalong7/markdown-viewer-chrome-extension/issues
```

The file-access label, rendering, folder browsing and search were verified on Opera 142. Change detection, editor saving and exports were not tested on Opera.

## Permission justifications

```text
storage: Saves reader, editor, theme, file-explorer, and language preferences, plus the optional recent-files list.
offscreen: Reads local files and folder listings, and runs text search in a packaged worker. Service workers do not provide the required DOM APIs.
downloads: Saves HTML, Word-compatible, SVG, and PNG exports requested by the user.
file:///*: Detects and displays local Markdown files and reads the supported files the user browses. The user must also enable "Allow access to file URLs".
```

## Build instructions for reviewers

```text
The JavaScript in this package is bundled and minified by Vite. It is not obfuscated. The full source is public under the MIT license:
https://github.com/thaibalong7/markdown-viewer-chrome-extension/tree/5a45f3d

Requirements: Git, Node.js 20.19.5, and npm (10.8.2 was used for verification).

  git clone https://github.com/thaibalong7/markdown-viewer-chrome-extension.git
  cd markdown-viewer-chrome-extension
  git checkout 5a45f3d
  npm ci
  npm run build

The output is in dist/. The only difference from the submitted package is in manifest.json: our packaging script adds "version_name": "1.0.1.2" and rewrites the file. All other files should be identical.

To reproduce the package including that field on macOS or Linux, with zip and unzip installed:

  npm run release -- --bump none

The output is in releases/<name>/extension/. This was verified on macOS. The ZIP checksum itself can differ because ZIP files contain timestamps.

Third-party libraries are installed from the npm registry at the versions locked in package-lock.json and are bundled into the output.
```

## Test instructions

```text
No account, payment, or test credentials are required.

1. Install the package. Open the toolbar popup: it explains that local file access is disabled.
2. Open opera://extensions, find Markdown Plus, and enable "Allow access to file URLs".
3. Create a local .md file with a heading, a table, a fenced JavaScript block, and a Mermaid block. Open it in the browser: it is displayed as a formatted document.
4. Use the Files panel to open another document in the same folder, and the Outline panel to jump to a heading.
5. Open the popup and change the reading theme. The open document updates.
6. Optional: enable the experimental editor, select the original file when asked, grant write permission, edit, and save.
```

## Screenshots

Upload in this order from [`assets/opera-addons/`](../../assets/opera-addons/). All are 612 × 408 non-interlaced PNGs captured in Opera 142 from the demo workspace, whose copy says "browser" instead of "Chrome".

1. `01-read-local-markdown.png` — a document with the Files and Outline panels.
2. `02-code-and-diagrams.png` — highlighted code and a Mermaid diagram.
3. `03-search-a-folder.png` — search results across a folder.
4. `04-dark-theme.png` — the dark theme.

These show page content only. Opera also recommends one screenshot with the browser window and toolbar button; add it manually if wanted.
