# Kalachitra Films — Funding Plan Tracker

A single-page site for tracking funding-plan routes, their sections, and contact
lists. No build step required — it's one `index.html` that loads React from a
CDN, so it can be hosted directly on GitHub Pages.

## Files
```
index.html        the whole app
assets/logo.png    Kalachitra Films logo
README.md          this file
```

## Host it on GitHub Pages (free)

1. Create a new repository on GitHub (e.g. `kalachitra-funding-tracker`).
2. Upload `index.html`, the `assets` folder, and this `README.md` to the
   repository root (drag-and-drop on the GitHub website works, or via git):
   ```
   git init
   git add .
   git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/kalachitra-funding-tracker.git
   git push -u origin main
   ```
3. In the repository, go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Under **Branch**, choose `main` and folder `/ (root)`, then **Save**.
6. After a minute, your site is live at:
   `https://YOUR-USERNAME.github.io/kalachitra-funding-tracker/`

No other setup, server, or database is needed.

## How data is stored — important to understand

This site keeps everything (accounts and plans) in the browser's local
storage on whichever device you use to open it. That means:

- Data persists across visits **on the same browser, on the same device**.
- It is **not shared** between different people's browsers or different
  devices — if you open the site on your phone and on your laptop, each will
  have its own separate set of accounts and plans, because there is no
  server in between them.
- Clearing browser data/cache on that device will erase it.

This is the tradeoff of a free, no-backend GitHub Pages site. If you want
everyone on the team to see the *same* plans and accounts from any device
(true shared, multi-device storage), the site needs a small backend or a
service like Firebase or Supabase added to it — that's a separate step from
hosting, and I'm happy to help wire one up if you want that later.

## Login accounts

- The first account anyone creates becomes the administrator.
- Admins get an "Accounts" tab to create or remove logins and set roles.
- Passwords are hashed (SHA-256) before being stored — reasonable for an
  internal tool, but this is browser-side storage, not a hardened production
  auth system. Don't use it for anything highly sensitive.
