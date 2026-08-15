# СЕВЕР — website

A one-page site for the СЕВЕР clothing brand: home, catalog, about, journal,
contacts, cart, and product/login modals — all client-side, no backend.

## What to deploy

**`index.html`** is the file to publish. It's fully self-contained — all
images and fonts are embedded inline, so it has zero external dependencies
and will work exactly the same on GitHub Pages, Netlify, or opened directly
from disk.

`source/` holds the lighter, human-editable version (`Sever.dc.html` +
`support.js` + `image-slot.js`), which instead loads fonts from Google Fonts
and images from Unsplash live. Edit files here, then re-bundle into
`index.html` before deploying (or ask Claude to do it for you).

## Deploying with GitHub Pages

1. Push this repo to GitHub (see commands below).
2. In the repo on GitHub: **Settings → Pages → Source → Deploy from a
   branch → `main` / `(root)`** → Save.
3. Your site will be live at `https://<username>.github.io/<repo-name>/`
   within a minute or two.

```bash
git init
git add .
git commit -m "Initial site"
git branch -M main
git remote add origin https://github.com/<username>/<repo-name>.git
git push -u origin main
```

## Known limitations (front-end only, no backend)

- The contact form ("Записаться на примерку") and checkout
  ("Оформить заказ") show a success message but don't actually send
  anywhere — there's no server behind them yet.
- Login/Register in the header modal now switch between two real forms
  (previously "Register" was a dead link), but there's still no real
  account system behind either — submitting just closes the modal.
- The Telegram link in Contacts (`@sever_studio`) is a placeholder —
  point it at the real channel when you have one.
