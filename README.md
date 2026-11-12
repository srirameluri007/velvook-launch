# Velvook — Launching soon

A single-page static "coming soon" site for Velvook, with a premium dark-purple
theme (brand purple `#6B2D8B`), an animated rocket + starfield hero, and a
built-in **Rocket Run** endless-runner mini-game (Chrome-dino style).

Everything is self-contained in `index.html` (CSS and JS inline). There are **no
external assets, no backend, and no build step.**

## Files
- `index.html` — the whole site (hero + game, all inline).
- `README.md` — this file.

## Preview locally
Just open the file — it runs from `file://`:

    # macOS
    open index.html
    # Linux
    xdg-open index.html

Or serve it over http (optional):

    python3 -m http.server 8000
    # then visit http://localhost:8000

## Controls
- **Jump / start:** Space, Arrow Up, click, or tap.
- Score and best score shown above the game (best is saved in `localStorage`
  when the browser allows it).

## Deploy
It's a plain static site — no build step required.

- **Vercel:** import the repo (or drag the folder in) and deploy. Framework
  preset: "Other". Output directory: the folder itself.
- **GitHub Pages:** push to a repo and enable Pages on the branch root.

Pointing a GoDaddy domain at the deployment is a DNS step done in the host's
dashboard once it's live.
