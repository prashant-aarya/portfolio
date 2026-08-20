# Nancy Yadav — Portfolio

A single-page portfolio built with plain HTML, CSS and JavaScript — no build step, no dependencies.

## Files
- `index.html` — page content
- `style.css` — all styling
- `script.js` — nav toggle, scroll reveal, animated experience counter
- `assets/nancy-photo.jpeg` — profile photo

## Run locally
Just open `index.html` in a browser. No server needed.

## Deploy on GitHub Pages
1. Create a new repository on GitHub (e.g. `nancy-portfolio`).
2. Upload all files in this folder to the repo, **keeping the folder structure**
   (the `assets` folder must stay next to `index.html`).
   - Easiest way: on the repo page, click **Add file → Upload files**, drag in
     `index.html`, `style.css`, `script.js`, `README.md`, and the `assets` folder.
3. Go to the repo's **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Under **Branch**, choose `main` and folder `/ (root)`, then click **Save**.
6. Wait a minute, then your site will be live at:
   `https://<your-username>.github.io/<repo-name>/`

### Using git instead of the web UI
```bash
git init
git add .
git commit -m "Initial portfolio"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```
Then follow steps 3–6 above.

## Customizing
- Colors and fonts are defined as CSS variables at the top of `style.css` (`:root`).
- Content lives directly in `index.html` — edit text inside each `<section>`.
- The "years of experience" counter in the hero is calculated automatically from
  a start date in `script.js` (`calcYearsSince`) — update that date if needed.
