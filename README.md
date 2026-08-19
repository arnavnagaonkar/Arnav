# TATA Select

A single-page product-selection site for browsing Tata Group products across categories (Mobility, Home & Living, Everyday Essentials, Style & Living, Technology) — with search, filters, sorting, and a compare/selection tray.

Built with plain HTML/CSS/JS — no build step, no dependencies to install.

## File structure

```
your-repo/
└── index.html   ← the entire site (HTML + CSS + JS in one file)
```

## Upload to GitHub

1. Create a new repository on GitHub (e.g. `tata-select`).
2. Add `index.html` to the root of the repo — either:
   - drag-and-drop it into the GitHub web UI ("Add file" → "Upload files"), or
   - via git:
     ```bash
     git init
     git add index.html
     git commit -m "Add TATA Select site"
     git branch -M main
     git remote add origin https://github.com/<your-username>/<your-repo>.git
     git push -u origin main
     ```

## Publish it live with GitHub Pages (free hosting)

1. In your repo, go to **Settings → Pages**.
2. Under "Build and deployment", set **Source** to `Deploy from a branch`.
3. Set **Branch** to `main` and folder to `/ (root)`, then **Save**.
4. Wait ~1 minute — GitHub will give you a live URL, typically:
   `https://<your-username>.github.io/<your-repo>/`

That's it — no server, no build tools, no config files needed.

## Editing the product catalog

Open `index.html` and find the `PRODUCTS` array near the top of the `<script>` section. Each entry looks like:

```js
{id:'p1', name:'Tata Nexon EV', brand:'Tata Motors', category:'Mobility', price:1474000, icon:'🚙', desc:'...'}
```

Add, remove, or edit entries here — categories, brand filters, and the price slider all update automatically from this list, no other code changes needed.
