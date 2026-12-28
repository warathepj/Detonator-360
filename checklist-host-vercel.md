# Host Detonator 360 on Vercel — Checklist

Current setup: static site (`index.html`, `babylon.js`, `babylonjs.loaders.min.js`). All game assets load from `https://cdn.jsdelivr.net/gh/warathepj/Detonator-assets@main/...`, so an internet connection is required at runtime. No git submodule, no build step.

## 1. Prepare the repo
- [x] Commit changes: `git add index.html && git commit -m "Load assets from Detonator-assets via CDN"`
- [ ] Check branch: `git branch` — decide whether to deploy `move-assets` or merge into `main` (Vercel production branch defaults to `main`).
- [ ] Add GitHub remote (none configured yet):
  `git remote add origin https://github.com/<your-user>/<your-repo>.git`
- [ ] Push: `git push -u origin <branch>`
- [ ] Confirm `Detonator-assets` is **public** on GitHub (jsDelivr needs public access).

## 2. Import into Vercel
- [ ] Sign in at https://vercel.com with GitHub.
- [ ] New Project → import the Detonator 360 repository.
- [ ] Configure:
  - Framework Preset: **Other**
  - Root Directory: **./** (default)
  - Build Command: **leave empty / override to none**
  - Output Directory: **.** (root, where `index.html` lives)
  - Install Command: leave default (no `package.json` → nothing to install)
- [ ] Click **Deploy**.

## 3. Verify the live site
- [ ] Game canvas renders and drag rotation works.
- [ ] Soundtrack (`Tick Tick Defuse.mp3`) plays after first interaction; sound toggle works.
- [ ] Countdown beeps (`countdown_beeps_1000hz.wav`) play during the 3-2-1 countdown.
- [ ] 3D timer charge prop (`tactical_timer_charge.glb` / base64 fallback) appears on the right.
- [ ] Win banner (`ปลอดภัยแล้ว`) and explosion effect trigger correctly.
- [ ] Open DevTools → Network: all `cdn.jsdelivr.net` and `cdn.babylonjs.com` requests return **200**, no CORS errors.
- [ ] Test on mobile / another browser.

## 4. Optional improvements
- [ ] Add `vercel.json` to cache big static files (`babylon.js` ~9 MB, `babylonjs.loaders.min.js` ~900 KB):
  ```json
  {
    "headers": [
      {
        "source": "/(.*)\\.(js|mp3|wav|glb|png)",
        "headers": [{ "key": "Cache-Control", "value": "public, max-age=31536000, immutable" }]
      }
    ]
  }
  ```
  (Avoid long immutable caching on `index.html` so updates appear immediately.)
- [ ] Set a custom domain under Project → Settings → Domains.
- [ ] Enable deployment protection only if the game should be private.

## 5. Updating assets later
- [ ] Push changes to the `Detonator-assets` repo (`main` branch).
- [ ] jsDelivr picks up new commits automatically (may take a few minutes due to CDN cache).
- [ ] No redeploy of Detonator 360 needed — the live game fetches from CDN on each load.
- [ ] To force-refresh a cached asset immediately: `https://purge.jsdelivr.net/gh/warathepj/Detonator-assets@main/<path>`

## Troubleshooting
| Symptom | Cause / Fix |
| --- | --- |
| 404 on page or blank screen | Output Directory must be `.` (root), not `public` or `dist`. |
| Silent audio / missing 3D prop | Check DevTools Network for failed `cdn.jsdelivr.net` requests; confirm `Detonator-assets` is public. |
| CORS error | jsDelivr sends `Access-Control-Allow-Origin: *`; if blocked, switch the URL host to `raw.githubusercontent.com/warathepj/Detonator-assets/main/...` (also sends `*`). |
| Old assets after updating repo | CDN cache — purge via `purge.jsdelivr.net` or append `?v=<timestamp>` to the URL in `index.html`. |
| Deploy not triggering | Check Settings → Git → Connected Repository and Ignored Build Step. |
