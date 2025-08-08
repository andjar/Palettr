# Palettr — Browser-based Palette Library

Self-contained, single-file color palette register that runs entirely in your browser. Add colors manually or extract palettes from images, manage them inline, export to R, and optionally save updates directly back to GitHub — all without any server.

See it in action: https://andjar.github.io/Palettr/

![Palettr screenshot](screenshot.png)

## Features
- Minimal UI: one row per palette with inline color chips and right-side actions
- Add colors manually via hex or color picker
- Extract palette from an image (in-browser k-means), with small image preview
- Copy a single palette as an R vector, or copy all palettes as an R list
- Light/Dark theme toggle (persists in the browser)
- Save the app as a self-contained `index.html` with your data embedded
- Optional: Commit updates back to GitHub using a Personal Access Token

## Quick start
- Local: open `index.html` in a modern browser. Everything runs locally and stores data inside the file.
- GitHub Pages: push this repo and enable Pages (see below). Your app will be served from a public URL.

## Host on GitHub Pages
GitHub Pages serves either the repository root or the `/docs` folder (for the selected branch).

Pick ONE of these setups:

- Place `index.html` at repository root and enable Pages from the root.
- OR create a `docs/` folder, move `index.html` (and assets like `screenshot.png`) into `docs/`, and enable Pages from the `/docs` folder.

Steps (Deploy from a branch):
1. In GitHub, go to Settings → Pages.
2. Under "Build and deployment", set "Source" to "Deploy from a branch".
3. Select your branch (e.g., `main`) and pick either `/ (root)` or `/docs` as the folder.
4. Click Save. After a short build, your site will be live at:
   - `https://<your-username>.github.io/<your-repo>/`

Tip: Use the app’s “Save as HTML” button (or Ctrl/Cmd+S) to download an updated `index.html`, then commit and push to update the site.

## Using Palettr
- Create a palette: use the input at the top of the Palettes panel.
- Add colors: click “Add color” on a row to show inline hex/picker, then Add.
- Manage colors: click a chip to copy hex; right-click a chip to remove it.
- Extract from image: choose a file or drag & drop; adjust number of colors and sampling; click Extract.
- Copy to R:
  - Per palette: click “Copy R” on the row (vector format `c("#112233", ...)`).
  - All palettes: “Copy R list” in the header (`palettes <- list(...)`).
- Theme: use the Light/Dark toggle in the header.

## Data storage
Data is stored inside `index.html` in a JSON script block:

```html
<script id="palettr-data" type="application/json">
  { "version": 1, "palettes": [ ... ], "meta": { ... } }
</script>
```

When you click “Save as HTML” (or use Ctrl/Cmd+S), the app rewrites that block with the current library and downloads a new `index.html` that embeds your data.

## Save to GitHub (optional)
You can commit the updated `index.html` back to GitHub without leaving the app.

- Click “Settings” in the header and fill:
  - Owner, Repository, Branch (e.g., `main`), File path (`index.html`), and a Personal Access Token.
- Token: create one in GitHub with “repo” scope. The token is stored only in this browser’s localStorage.
- Click “Save to GitHub” to PUT the file via GitHub’s Contents API.

Notes:
- If the file doesn’t exist, it will be created. If it does, the app fetches its SHA and updates it.
- For public GitHub Pages, ensure `index.html` is at repo root or inside `/docs` depending on your Pages settings.

## Keyboard shortcuts
- Ctrl/Cmd+S: Download updated `index.html` (self-contained)

## Privacy
- All image processing and palette extraction runs in your browser via a `<canvas>`.
- No data leaves your machine unless you use the GitHub integration to push `index.html` to your repo.

## Tech notes
- Image palette extraction: k-means over sampled pixels with luminance sorting
- Self-contained app: zero dependencies, everything in `index.html`
- Theme persistence: saved in `localStorage` as `palettr-theme`

## Contributing
- Most edits happen directly in `index.html`. After changes, open in a browser and use “Save as HTML” to regenerate a self-contained file.
- Optional: Add CI or pre-commit checks as desired. The app has no external build step.

---

Made with ❤️ for quick, portable palette management.
