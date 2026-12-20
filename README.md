# deploy-snapshot-2026-12-20

This branch is not a source tree. It is the compiled output that the live LookersHub prompts site was serving on 20 December 2026, kept here because the source for the December 7 to 14 shelf work was never committed to this repository.

- Live site: https://lookershub-prompts.vercel.app/#/lookers-ai
- Vercel project: lookershub-prompts
- Deployment files last changed: 19 December 2026, 21:43 UTC (the last deploy before this capture)
- Captured: 20 December 2026, by fetching every file from the live site

## Why this exists

The newest commit in this repository is `main` at 0fd63a5 (8 December 2026). Branch `lookershub-prompts` stops at 20c743b (5 December 2026). No branch carries the December 7 to 14 shelf work: the trend image paths, the stills and thumbs paths that point at Supabase storage, the motion cards, and the shelf chat engine changes. That work exists only as the deployed bundle. A rebuild from source would drop it, and would put the shelf images back on broken paths. This branch is the copy that survives a lost deployment.

## What is here

53 files, 8,064,227 bytes in total:

- `index.html`
- `assets/index-vVVVLgiE.js`, the whole app in one minified bundle (1,736,571 bytes), no source map
- `assets/index-Rp3Ks9Wd.css` (209,325 bytes)
- 29 webp images, 2 svg, 1 png, 2 ttf, 16 woff2 fonts

`MANIFEST.txt` lists every file with its byte size and sha256, so this branch can be checked against the live site.

## What it is not

- No source: no TypeScript or TSX, no `package.json` from the build, no source maps. Do not edit these files expecting a build to pick them up.
- Not a full picture of the app either: 64 paths that the bundle references return 404 on the live site today (61 under `/assets/lookers-ai/examples`, plus `/images/service-strategy.png`, `/images/service-operations.png` and `/images/service-marketing.png`), and 16 `.woff` fallbacks named in the stylesheet also return 404. Those files are not part of the deployment, so they are not in this branch.
- The shelf images and motion clips are not here. They live in Supabase storage and load at runtime.

## How to check it

For each line in `MANIFEST.txt`, fetch `https://lookershub-prompts.vercel.app/<path>` and compare the sha256. `index.html` and the two `assets/index-*` files are what the site loads first.
