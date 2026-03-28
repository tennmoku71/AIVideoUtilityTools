# AI Video Utility Tools

Browser-based utilities for working with video in the browser.

## Live site (GitHub Pages)

https://tennmoku71.github.io/AIVideoUtilityTools/

### If deploy fails with 404 (`Failed to create deployment`)

GitHub must be told to publish this repo with **Actions** (not “Deploy from a branch”).

1. Open **Settings → Pages** for this repository:  
   https://github.com/tennmoku71/AIVideoUtilityTools/settings/pages  
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.  
3. Re-run the failed workflow (**Actions** tab → workflow run → **Re-run all jobs**), or push a new commit.

Until that source is set, `actions/deploy-pages` cannot create a deployment and returns HTTP 404.

## Repository

https://github.com/tennmoku71/AIVideoUtilityTools

## Local development

```bash
npm install
npm run dev
```

## Production build

```bash
npm run build
```

Output is written to `dist/`. The production build uses `base: '/AIVideoUtilityTools/'` for GitHub Pages.
