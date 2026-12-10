# Rakugaki — Crop & Annotate Images in Your Browser

A tiny, single-file web app to **crop images and annotate them** — arrows, shapes, freehand, text, highlighter and blur — by drag & drop. No upload, no server, no tracking: every file stays on your machine.

> **Rakugaki** (落書き) is Japanese for "doodle / scribble". Drop an image in, mark it up, done.

---

## Features

- **Drag & drop**, click or **paste** (`Cmd/Ctrl + V`) a screenshot straight from the clipboard
- **Annotate** — arrow, line, rectangle, ellipse, freehand, text, highlighter
- **Blur / pixelate** — drag over sensitive areas (emails, faces, tokens) to make them unreadable
- **Crop** — interactive crop box with aspect-ratio presets (Free · Original · 1:1 · 4:3 · 3:2 · 16:9)
- **Select, move, scale, rotate, delete** any element
- **Undo / redo** — `Cmd/Ctrl + Z` and `Shift + Cmd/Ctrl + Z`
- **Export** — PNG, JPG or WebP with a quality slider, at the image's original resolution
- **Copy to clipboard** — grab the result as a PNG for a quick paste into Slack or mail
- **Save & load project** — keep the scene as a `.rakugaki.json` and edit it again later
- **Bilingual UI** — German & English, remembered across sessions
- **100% client-side** — files never leave the browser; nothing is uploaded

---

## Usage

1. Drop an image onto the canvas (or click, or paste a screenshot).
2. Pick a tool, set color / stroke width / fill, and draw on the image.
3. **Crop** if needed, then **download** as PNG / JPG / WebP — or **copy** it.
4. Need to continue later? **Save the project** and **load** it another day.

---

## Keyboard

| Shortcut | Action |
|---|---|
| `Cmd/Ctrl + V` | Paste image from clipboard |
| `Cmd/Ctrl + Z` | Undo |
| `Shift + Cmd/Ctrl + Z` | Redo |
| `Delete` / `Backspace` | Delete selected element |
| `Esc` | Clear selection / cancel crop |

---

## Run locally

Single `index.html`, no build step — just open it:

```bash
open index.html          # or serve it: python3 -m http.server
```

> The canvas engine (Konva) is loaded from a CDN on first use, so the first load needs an internet connection; everything else works fully offline.

---

## Tech

- Vanilla JS, single `index.html`, no framework, no build step
- [`Konva.js`](https://konvajs.org/) for the canvas (shapes, transform, pixelate filter, export)
- Canvas API for PNG / JPG / WebP encoding
- Hosted on GitHub Pages

## License

GPLv2 © Markus Bäck · [lake-studio.de](https://www.lake-studio.de)
