# Derivatives Practice — Millionaire-Style (Banking + Teacher CSV)

This folder is ready to publish on **GitHub Pages** and embed into a **Google Site**.

## Files
- `index.html` — the full interactive activity (no libraries, works offline once loaded)

## Publish on GitHub Pages
1. Create a **public** GitHub repository (e.g., `derivatives-game`).
2. Upload `index.html` to the repository **root** (not inside a subfolder).
3. Repo → **Settings → Pages** → Build & deployment:
   - Source: **Deploy from a branch**
   - Branch: **main**
   - Folder: **/** (root)
4. Save and wait ~1 minute for the site URL, e.g.
   `https://<username>.github.io/<repo>/`

## Embed in Google Sites
1. Open your Google Site → **Insert → Embed → By URL**
2. Paste the GitHub Pages URL and **Insert**
3. Publish your Site and test on an iPad (Safari)

## Teacher Tools
- Unlock with PIN `314159` (default) in the Challenge sidebar
- Export **Session CSV** or **Local Best**; a text fallback appears if downloads are blocked

## Notes
- Trig limited to `sin`/`cos`. No `exp`/`ln`.
- Uses `localStorage` for best score and run logs.
- If embedding inside another LMS viewer limits JavaScript, open the page directly in Safari.
