# Peter Wayne Yenawine — Archival Monograph

Static tribute site built from the verified archival dossier (`pwy_archive.md`).

## Project Structure
- `index.html` — Main single-page layout with chronology, filterable works, patents, civic legacy, and media index.
- `styles.css` — Dark/Light studio theme designed for viewing optical crystal.
- `app.js` — Client-side renderer, category filters, and lightbox modal.
- `archive.json` — Structured data source for all biographical entries, works, patents, and citations.
- `images/` — Drop family photos, catalog scans, or studio shots here and set `"image": "images/filename.jpg"` inside `archive.json`.

## Local Preview
Because `app.js` fetches `archive.json`, open the folder via a local HTTP server rather than double-clicking `index.html`:

```bash
python -m http.server 8080
```

Then visit `http://localhost:8080` in Brave.

## Deploy to Vercel
1. Push this folder to a new GitHub repository (`wilver09`).
2. Import the repository into Vercel under team `bigcactis` with Framework Preset set to **Other** (no build command).
