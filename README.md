# Readme Hub

A single-page Markdown editor for writing GitHub README files: live preview, starter templates, and export to `.md`. No build step, no dependencies to install, no sign-up.

## Features

- **Live preview** rendered with [marked](https://marked.js.org/) (GitHub-flavored Markdown, line breaks on) and sanitized with [DOMPurify](https://github.com/cure53/DOMPurify) before it is inserted into the page
- **Six templates** to start from: Minimal, Standard, Library / Package, CLI Tool, Full Stack App and Open Source
- **Markdown toolbar** for headings, bold, italic, strikethrough, inline code, code block, blockquote, link, image, horizontal rule, unordered and ordered lists, tables and task lists
- **Three layouts**: split editor and preview, editor only, preview only
- **Auto-save** of the draft and the file name to `localStorage`, so a reload keeps your work
- **Export**: download the document as `.md`, or copy the whole file to the clipboard
- **Live counts** of characters, words and lines
- **Keyboard shortcuts** for the common actions

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl`/`Cmd` + `B` | Bold |
| `Ctrl`/`Cmd` + `I` | Italic |
| `Ctrl`/`Cmd` + `K` | Link |
| `Ctrl`/`Cmd` + `1` | Heading |
| `Ctrl`/`Cmd` + `S` | Download the file |
| `Tab` | Insert two spaces |

## Run it locally

The app is one HTML file. Serve the folder with any static server:

```bash
git clone https://github.com/ramykatour/Readme-Hub.git
cd Readme-Hub
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

Opening `index.html` directly in a browser also works, but keep an internet connection: the styles, the Markdown renderer, the sanitizer and the fonts are loaded from CDNs.

## Deploy

Because it is a static page with no build step, any static host works: Netlify, Vercel, GitHub Pages, or a plain web server serving the repository root. Upload `index.html` with the icon files and `site.webmanifest` and it is live.

## Project structure

```
Readme-Hub/
├── index.html                 # the whole app: markup, styles, templates, editor logic
├── favicon.ico
├── favicon-16x16.png
├── favicon-32x32.png
├── apple-touch-icon.png
├── android-chrome-192x192.png
├── android-chrome-512x512.png
└── site.webmanifest
```

## Built with

- [Tailwind CSS](https://tailwindcss.com/) (CDN build)
- [marked](https://marked.js.org/) for Markdown parsing
- [DOMPurify](https://github.com/cure53/DOMPurify) for sanitizing the rendered HTML
- [Font Awesome](https://fontawesome.com/) icons and Google Fonts (Space Grotesk, JetBrains Mono)

Everything is loaded from CDNs, so there is nothing to install and nothing to compile.

## Notes

- Drafts stay in your browser's `localStorage`. Nothing is uploaded to a server.
- The page is plain HTML, CSS and JavaScript in a single file, so it can be edited without any tooling.
