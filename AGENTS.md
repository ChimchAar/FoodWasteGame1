# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is a **Food Waste Simulator** — a static client-side browser game using Phaser.js 3.70 (loaded via CDN). There is no package manager, no build system, no backend, and no database. The repo currently contains only HTML entry points and documentation; the JS/CSS source files referenced in `index.html` have not yet been committed.

### Running the dev server

Serve files with Python's built-in HTTP server (no dependencies needed):

```bash
python3 -m http.server 8001 --directory /workspace
```

Then open `http://localhost:8001/test.html` (Phaser sanity check) or `http://localhost:8001/index.html` (main game).

### Important caveats

- **No JS/CSS source files exist yet.** `index.html` references ~15 JS files under `js/` and `css/styles.css`, none of which are in the repo. The page will show 404 errors in the console until these are created.
- **`test.html` is the only fully working page.** It loads Phaser.js from CDN and renders a canvas confirming the framework works.
- **CDN dependency.** Phaser.js and Google Fonts are loaded from external CDNs (`cdn.jsdelivr.net`, `fonts.googleapis.com`). Internet access is required.
- **No linting, testing framework, or build step.** There are no automated tests, no ESLint config, no CI pipeline. Testing is manual via the browser.
- **No package.json.** Do not attempt `npm install` or similar — there are no Node.js dependencies.
- **Save/load uses `localStorage`.** The game persists state in the browser; no server-side storage.
