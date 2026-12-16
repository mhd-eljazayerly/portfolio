# Portfolio · Muhammad AlJazayerly

A fast, dependency-free static site: one `index.html` with inline CSS and JS, plus app icons and screenshots in `assets/icons/`.

- English and Arabic, with a toggle that mirrors the layout (left-to-right and right-to-left). Link to `?lang=ar` to open the Arabic version directly.
- Dark mode by default, with a light-mode toggle. Visitors' choices are remembered.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Publish on GitHub Pages

1. Create a repo named `<your-username>.github.io` (gives you `https://<your-username>.github.io`).
2. Push this folder to it:
   ```bash
   git init && git add . && git commit -m "Portfolio"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-username>.github.io.git
   git push -u origin main
   ```
3. In the repo: **Settings → Pages → Source: Deploy from a branch → main / root**.
4. Optional: add a custom domain under **Settings → Pages → Custom domain**.
