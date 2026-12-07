# Center Six — GitHub Pages upload guide

This folder is the complete Center Six website, ready to upload to GitHub.
When it's live, the store and all 4 games will run at **https://center6.co.uk**.

## What's in here

- `index.html` — the Center Six store (home page)
- `welcome-to-6/index.html` — Welcome to 6 (plus `assets/voices/` — the game's voice files, keep them with it)
- `sixcloud/index.html` — SixCloud
- `macaua/index.html` — Macaua
- `wemmbu/index.html` — Wemmbu
- `downloads/` — the 4 Android APK files the store's APK buttons download
- `CNAME` — tells GitHub Pages this site is center6.co.uk (do not rename or edit it)

## Upload steps (one-time, about 10 minutes)

1. Log in to GitHub as **Marian6IX**.
2. Create a new repository named exactly: **center6**
   - Set it to **Public**. Don't tick "Add a README" (we already have the files).
3. In the new repo, click **uploading an existing file** and upload **everything in this folder**,
   keeping the same structure (folders included — `welcome-to-6`, `sixcloud`, `macaua`,
   `wemmbu`, `downloads`, and inside `welcome-to-6` the `assets/voices` folder with all its mp3s).
   - Tip: on a computer you can drag the whole contents of the folder in at once.
   - GitHub's web upload caps at 100 files per batch in some browsers — if it complains,
     upload the voices folder in 2–3 batches.
4. Go to the repo's **Settings → Pages**:
   - Under "Build and deployment", Source = **Deploy from a branch**, Branch = **main**, folder = **/ (root)**. Save.
   - Under "Custom domain", type **center6.co.uk** and Save. (The CNAME file in the repo
     does the same job — both pointing at the same name is fine.)
   - Wait for the DNS check to pass, then tick **Enforce HTTPS** once it becomes available.
5. In the **IONOS** control panel for center6.co.uk, set the DNS records GitHub asks for:
   - Four **A** records on the root domain (@) pointing to:
     185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - One **CNAME** record for **www** pointing to: **marian6ix.github.io**
   - Delete any old A/CNAME records on @ and www that conflict with these.
6. Wait for DNS to spread (usually minutes, can take a few hours). Then open
   **https://center6.co.uk** — the store should load, PLAY buttons open the games
   in the browser, and APK buttons download the apps.

## Notes

- The old WelcomeTo6.apk is a "hybrid" build: it tries to load the live website first
  (the old muse.ai address) and falls back to its built-in copy. After center6.co.uk
  is live, the APK should be rebuilt to point at the new address so web updates reach
  app players too.
- To update a game later: replace its `index.html` in the repo with the new version —
  the site updates itself within a minute or two.
