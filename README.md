# PDF Editor

A simple browser-based PDF editor. 
- Upload a PDF, add text, rectangular shape, or cross/check mark anywhere on the page, delete pages, and download the modified version. 
- Original PDF stays unchanged.
- PDF is processed locally in the browser memory. 

https://pheapk.github.io/pdf-editor/

## Features

- Drag & drop or file picker PDF upload
- Click anywhere on a page to add text. Copy, move, delete. Adjust font size, color, and family controls
- Add, copy, move, delete rectangle. Adjust fill color, opacity, border color, opacity and border width
- Add, copy, move, delete cross or check mark. Adjust color and width. 
- Multi-page navigation
- Undo and clear page actions
- Save & download with edits baked into the PDF
- Keyboard shortcuts: Ctrl+S (save), Ctrl+Z (undo), Ctrl + C (copy), Ctrl + v (paste)

## Run Locally

Clone the repo and serve with any static HTTP server:

```bash
git clone https://github.com/<your-username>/pdf-editor.git
cd pdf-editor
python3 -m http.server 8000
```

Then open http://localhost:8000.

> Opening `index.html` directly via `file://` won't work because PDF.js requires an HTTP server to load its web worker.

## GitHub Pages

The site is served straight from the `main` branch. There's no build step and no workflow. To host your own copy (for example, from a fork):

1. Go to **Settings > Pages**
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**
3. Pick branch **`main`** and folder **`/ (root)`**, then click **Save**

After that, every push to `main` updates the site automatically.

## Tech Stack

- [PDF.js](https://mozilla.github.io/pdf.js/) - PDF rendering (via CDN)
- [pdf-lib](https://pdf-lib.js.org/) - PDF modification (via CDN)
- Vanilla HTML/CSS/JavaScript - no build step required
