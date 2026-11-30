# Portfolio site (MkDocs Material → GitHub Pages)

## Before you publish
Search the `docs/` folder for **CHECK** and replace each one with your own details (or delete the sentence). Nothing marked CHECK should go live.

## Publish (one time, about 10 minutes)
1. On GitHub, create a new **public** repo named `portfolio` (already created: github.com/victorradcliffe/portfolio) (no README).
2. In this folder:
   ```
   git init -b main
   git add .
   git commit -m "Initial portfolio site"
   git remote add origin https://github.com/YOUR-USERNAME/YOUR-USERNAME.github.io.git
   git push -u origin main
   ```
3. Wait for the "Publish site" action to finish (repo → Actions tab). It creates a `gh-pages` branch.
4. Repo → Settings → Pages → Source: **Deploy from a branch** → Branch: **gh-pages**, folder **/ (root)** → Save.
5. In `mkdocs.yml`, set `site_url: https://YOUR-USERNAME.github.io/` and push again.

Your site will be at `https://YOUR-USERNAME.github.io/`.

## Preview locally
```
pip install "mkdocs<2" mkdocs-material
mkdocs serve
```
Then open http://127.0.0.1:8000.

## Add a page
Create a Markdown file under `docs/samples/`, then add it to `nav:` in `mkdocs.yml` and to the table in `docs/samples/index.md`.

## Planned samples
- API reference + quickstart for a free public API (test every call yourself)
- Step-by-step how-to guide (for example, an emulation setup on Bazzite)
- Before/after edit of a public help article or app screen
- Optional: Japanese → English translation sample
