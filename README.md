# ainolmiah.com

Personal portfolio of Ainol Miah — Electrical Technician, Cluj-Napoca, Romania.

## Hosting
- Hosted on Hostinger (account dgainol90@gmail.com).
- This GitHub repo is connected in hPanel: Websites → ainolmiah.com → Advanced → Git.
- Every push to the `main` branch auto-deploys to `public_html`.

## Updating
1. Edit `index.html` (single file, images embedded).
2. Commit and push to `main`.
3. Hostinger pulls the new version automatically — no manual upload.

## Notes
- `.htaccess` makes `index.html` the homepage while the old WordPress
  install remains in `public_html` as a fallback (nothing deleted).
- To roll back to the old WordPress homepage, remove the
  `DirectoryIndex` line from `.htaccess` and push.
