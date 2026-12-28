# Host Detonator 360 on Vercel — Checklist

Current setup: static site (`index.html`, `babylon.js`, `babylonjs.loaders.min.js`). All game assets are served locally from `assets/` (`assets/audio/...`, `assets/model/...`) on the same Vercel deployment — no external CDN for assets, no git submodule, no build step. `vercel.json` sets immutable caching on static files and no-cache on `index.html`.

## 1. Prepare the repo
- [ ] Commit everything: `git add -A && git commit -m "Serve assets locally from assets/ and add vercel.json"`
- [ ] Check branch: `git branch` — decide whether to deploy `move-assets` or merge into `main` (Vercel production branch defaults to `main`).
- [ ] Push: `git push -u origin <branch>` (remote `origin` is already set to `https://github.com/warathepj/Detonator-360.git`).
- [ ] Confirm `assets/` is **committed with real files** (not a gitlink/submodule) — the nested `Detonator-assets` `.git` was removed so the files deploy with the site.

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
- [ ] Open DevTools → Network: all `/assets/...`, `babylon.js`, `babylonjs.loaders.min.js` and (fallback) `cdn.babylonjs.com` requests return **200**, no CORS errors.
- [ ] Test on mobile / another browser.

## 4. Optional improvements
- [x] `vercel.json` already added: immutable caching for `.js/.mp3/.wav/.glb/.png`, `no-cache` for `index.html`.
- [ ] (Further speedup) Remove the blocking `tactical_timer_charge.base64.js` script tag and load it only as a fallback; change both `<audio>` tags to `preload="none"`.
- [ ] Set a custom domain under Project → Settings → Domains.
- [ ] Enable deployment protection only if the game should be private.

## 5. Updating assets later
- [ ] Replace the file in `assets/` and commit + push to `Detonator-360` — Vercel redeploys automatically.
- [ ] If the filename is unchanged, browsers may serve the cached immutable copy; bump the URL (e.g. `?v=2`) in `index.html` to bust the cache.

## Troubleshooting
| Symptom | Cause / Fix |
| --- | --- |
| 404 on page or blank screen | Output Directory must be `.` (root), not `public` or `dist`. |
| Silent audio / missing 3D prop | Check DevTools Network for failed `/assets/...` requests; confirm the files are committed in the repo (not a gitlink). |
| Old assets after updating | Immutable cache — append `?v=<timestamp>` to the URL in `index.html`. |
| Deploy not triggering | Check Settings → Git → Connected Repository and Ignored Build Step. |
