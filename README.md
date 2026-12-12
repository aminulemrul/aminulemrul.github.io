# Md. Aminul Islam — Personal Website

A single-page, interactive portfolio built with plain HTML, CSS and JavaScript
(no build step, no dependencies). Content is taken from the CV.

## Preview locally

```bash
cd ~/website
python3 -m http.server 8000
# open http://localhost:8000
```

## Files

- `index.html` — the page and content (edit text here)
- `styles.css` — colours, layout, light/dark theme
- `script.js` — nav, theme toggle, project filters, animations
- `assets/Md_Aminul_Islam_CV.pdf` — the downloadable CV
- `assets/favicon.svg` — the MA icon

## Deploy for free on GitHub Pages

Everything is committed and ready. Pick one:

**A) User site (cleanest URL: `https://<username>.github.io`)**
1. On GitHub, create a new **public** repo named `<username>.github.io`
   (your GitHub username, exactly).
2. From this folder, push:
   ```bash
   git remote add origin git@github.com:<username>/<username>.github.io.git
   git branch -M main
   git push -u origin main
   ```
3. Settings → Pages → Source: "Deploy from a branch" → Branch: `main` / root.
   Live in ~1 minute.

**B) Project site (`https://<username>.github.io/website`)**
1. Create a public repo named `website`.
2. Push the same way (change the repo name in the URL above).
3. Enable Pages as in step 3.

Relative asset paths mean it works at any URL — no config to change.

## Editing

- Change wording in `index.html`.
- Swap the CV by replacing `assets/Md_Aminul_Islam_CV.pdf`.
- Change colours in `:root` at the top of `styles.css`.

## Later: custom domain

Buy a domain, add it under Settings → Pages → Custom domain, and create a
`CNAME` file containing just the domain.
