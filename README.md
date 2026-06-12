# Danie Brink — CV

A modern, self-contained personal CV / web résumé.

- **`index.html`** — the web CV (no build step, no dependencies). Open it directly in a browser, or serve the folder.
- **`Danie-Brink-CV-2026-DRAFT.md`** — the CV content in editable Markdown.
- **`Danie Brink — CV (12-6-2026).pdf`** — printable PDF version.

## View locally

Just open `index.html` in any browser, or serve the folder:

```powershell
python -m http.server 3001
# then visit http://localhost:3001
```

## Export a PDF

Open the page → **Print** (Ctrl+P) → **Save as PDF** → A4, *Background graphics* ON, default margins.

## Publish (GitHub Pages)

Push this repo to GitHub, then **Settings → Pages → Build from branch → `main` / root**.
The CV will be live at `https://<username>.github.io/<repo>/`.
