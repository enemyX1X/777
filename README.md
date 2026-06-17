# RealityOS Live Detection — Vercel Deploy

Zero-cost static deploy. No build step, no dependencies to install —
this is a single HTML file that loads TensorFlow.js, COCO-SSD, and
MoveNet from CDN at runtime.

## Why this needs a real deploy (not the Claude preview)

The Claude app's artifact preview runs inside a sandboxed iframe that
blocks camera access and most outbound network requests. This app
needs:
- Real `getUserMedia` camera permission (blocked in sandboxed iframes)
- Outbound fetches to `storage.googleapis.com` for model weights
  (blocked by the preview's network policy)

A real HTTPS deployment removes both restrictions.

## Deploy via Vercel (web, no CLI needed)

1. Go to vercel.com → New Project → drag-and-drop this whole folder
   (or the zip, extracted) onto the import screen.
2. Framework preset: choose "Other" / static — no build command needed.
3. Deploy. You'll get a `*.vercel.app` HTTPS URL.
4. Open that URL directly on your phone (not through any preview) and
   tap "Activate Live Camera."

## Deploy via GitHub + Vercel (your usual workflow)

```
git init
git add .
git commit -m "RealityOS live detection"
git remote add origin <your-repo-url>
git push -u origin main
```

Then import the repo at vercel.com → New Project → Import Git Repository.
Every push to `main` auto-redeploys.

## Deploy via Vercel CLI

```
npm i -g vercel
vercel --prod
```

Run from inside this folder. Follow the prompts (link to existing
project or create new); it deploys the static files as-is.

## Notes

- `index.html` is the entire app — camera, detection loop, HUD, and
  the ambient Three.js background scene.
- `vercel.json` sets a Permissions-Policy header allowing camera/mic
  for the deployed origin.
- First load will be slightly slow while TF.js + COCO-SSD + MoveNet
  weights download (a few MB total) — subsequent loads are cached by
  the browser.
- Camera requires HTTPS (or localhost) to work at all — Vercel's
  `*.vercel.app` domains are HTTPS by default, so no extra config
  needed there.
