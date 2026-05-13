# WOD-322: Preview Pages Verification Report

**Date:** 2026-05-13  
**Issue:** [WOD-322](/WOD/issues/WOD-322)  
**Parent:** [WOD-319](/WOD/issues/WOD-319)  
**Status:** Verification complete; deployment remains broken

## Executive Summary

The `wod-wiki-preview` GitHub Pages deployment is **fresh but misconfigured**.

- GitHub Pages is configured for the custom domain `https://preview.wod.wiki/`
- The preview workflow builds the app with `VITE_BASE_PATH=/wod-wiki-preview/`
- The deployed `index.html` therefore points JS/CSS assets at `/wod-wiki-preview/assets/...`
- The actual deployed files are available at `/assets/...` on the custom-domain root
- Result: the live preview shell loads, but the app bundle 404s and the preview does not boot

This is **not a stale deployment** problem. The latest successful deploy was published on 2026-05-13 at approximately 12:20 UTC and the live site `Last-Modified` header matches that timestamp.

## What Was Verified

### 1. GitHub Pages settings

Verified via GitHub API (`gh api repos/SergeiGolos/wod-wiki-preview/pages`):

- **Custom domain:** `preview.wod.wiki`
- **Public URL:** `https://preview.wod.wiki/`
- **Build type:** `workflow`
- **Source:** `main` branch, `/` path
- **HTTPS enforced:** `true`
- **Protected domain state:** `verified`

### 2. Latest deployment freshness

Verified via GitHub Actions workflow runs for `preview.yml`:

- **Latest run:** `25798665647`
- **Workflow:** `Deploy Playground Preview`
- **Event:** `workflow_dispatch`
- **Conclusion:** `success`
- **Created:** `2026-05-13T12:19:45Z`
- **Updated:** `2026-05-13T12:20:30Z`
- **Run URL:** `https://github.com/SergeiGolos/wod-wiki-preview/actions/runs/25798665647`

Live site response:

- `https://preview.wod.wiki/` returns `200`
- `Last-Modified: Wed, 13 May 2026 12:20:24 GMT`

That timestamp aligns with the latest successful deployment.

### 3. Live HTML and asset paths

The deployed root document at `https://preview.wod.wiki/` contains these asset references:

- `/wod-wiki-preview/assets/main-B1BTOQL8.js`
- `/wod-wiki-preview/assets/index-DeBfz0S9.js`
- `/wod-wiki-preview/assets/index-_su3ClIJ.css`

Observed responses:

- `GET /wod-wiki-preview/assets/main-B1BTOQL8.js` → `404`
- `GET /wod-wiki-preview/assets/index-DeBfz0S9.js` → `404`
- `GET /wod-wiki-preview/assets/index-_su3ClIJ.css` → `404`

But the same files exist at the root-domain asset path:

- `GET /assets/main-B1BTOQL8.js` → `200`
- `GET /assets/index-DeBfz0S9.js` → `200`
- `GET /assets/index-_su3ClIJ.css` → `200`

Additional observation:

- `/images/wod-wiki-logo-light.png` currently returns `404`
- the playground build only ships `playground/public/404.html`; it does **not** ship the shared logo asset, so the favicon/logo request is a separate static-asset bug from the JS/CSS bundle outage

### 4. Broken deep-link entrypoint

The requested verification URL `https://preview.wod.wiki/wod-wiki-preview/` does **not** serve the app. It returns the GitHub Pages 404 fallback document with the SPA redirect script instead of the app shell.

## Root Cause

The mismatch is in deployment assumptions:

- Pages is serving the preview from the **custom-domain root**: `https://preview.wod.wiki/`
- The workflow builds the app as if it will be hosted under the **project subpath**: `/wod-wiki-preview/`

The preview workflow currently hardcodes:

```yaml
VITE_BASE_PATH: /wod-wiki-preview/
```

Because the Pages site is rooted at the custom domain, the generated HTML should reference root-relative assets (`/assets/...`) or the deployment should instead be hosted under the project subpath without the custom-domain-root expectation. Right now those two choices are mixed.

## Recommended Fix Direction

There are **two distinct fixes**:

1. **Preview outage fix — align hosting model and base path**
   - Keep `preview.wod.wiki`
   - Build with `VITE_BASE_PATH=/`
   - Validate root asset paths and SPA fallback

2. **Static asset fix — ship or relink the playground logo/favicon asset**
   - Either add the logo into `playground/public/images/...`
   - Or configure the playground build to publish the shared asset directory it references
   - Then verify `https://preview.wod.wiki/images/wod-wiki-logo-light.png` returns `200`

An alternative project-subpath model (`/wod-wiki-preview/`) is still possible, but it would require changing the Pages/domain strategy so the deployed URL shape matches the generated asset paths. Given the current Pages configuration, the simplest correction is **custom-domain root + `VITE_BASE_PATH=/`**.

## Validation Path For Fix

After implementing the fixes, verify:

1. `https://preview.wod.wiki/` returns `200`
2. HTML `<script>` and `<link>` tags reference deployable paths
3. Referenced JS/CSS assets return `200`
4. The app boots without bundle 404s
5. `https://preview.wod.wiki/images/wod-wiki-logo-light.png` returns `200` (or the favicon reference is intentionally changed)
6. `https://preview.wod.wiki/wod-wiki-preview/` behavior is either intentionally removed or redirected consistently with the chosen hosting model

## Durable Artifact

This report is the durable verification record for [WOD-322](/WOD/issues/WOD-322).
