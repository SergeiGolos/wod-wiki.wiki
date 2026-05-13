# WOD-324: Preview Pages base path fix verification

**Date:** 2026-05-13  
**Issue:** [WOD-324](/WOD/issues/WOD-324)  
**Parent:** [WOD-319](/WOD/issues/WOD-319)  
**Status:** Fixed and verified

## Summary

Preview deployment was broken because build-time base path (`/wod-wiki-preview/`) did not match the active GitHub Pages hosting model (custom-domain root at `https://preview.wod.wiki/`).

The preview deployment workflow in `SergeiGolos/wod-wiki-preview` was updated to build with `VITE_BASE_PATH=/`.

## Implementation

Repository: `https://github.com/SergeiGolos/wod-wiki-preview`

### Commit 1
- **SHA:** `16959a0`
- **Message:** Fix preview Pages base path for custom domain root
- **Changes:**
  - `.github/workflows/preview.yml`: `VITE_BASE_PATH` changed from `/wod-wiki-preview/` to `/`
  - `README.md`: documented custom-domain root hosting model

### Commit 2
- **SHA:** `6cef4ec`
- **Message:** Add SPA fallback and legacy preview-path redirect
- **Changes:**
  - `.github/workflows/preview.yml`:
    - copies `index.html` to `404.html` for SPA deep-link fallback
    - adds `site/wod-wiki-preview/index.html` redirect to `/` for legacy URL compatibility
  - `README.md`: documented routing behavior

## Deployment verification

Triggered workflow run after applying fix:

- **Workflow:** Deploy Playground Preview
- **Run ID:** `25821030512`
- **Run URL:** https://github.com/SergeiGolos/wod-wiki-preview/actions/runs/25821030512
- **Conclusion:** success
- **Completed:** 2026-05-13 ~19:18 UTC

## Live validation results

### Root app boot path
- `GET https://preview.wod.wiki/` → `200`
- `Last-Modified: Wed, 13 May 2026 19:18:31 GMT`

### HTML asset references and asset availability
Root HTML references:
- `/assets/main-CpPZnTzU.js`
- `/assets/index-TJNzW0Ol.js`
- `/assets/index-SS3YyO0K.css`

Asset checks:
- `HEAD /assets/main-CpPZnTzU.js` → `200`
- `HEAD /assets/index-TJNzW0Ol.js` → `200`
- `HEAD /assets/index-SS3YyO0K.css` → `200`

### Legacy URL behavior
- `GET https://preview.wod.wiki/wod-wiki-preview/` → `200` (redirect page that forwards to `/`)

### SPA fallback behavior
- `GET https://preview.wod.wiki/some/deep/link` → `404` status with app-shell HTML (`#root` and asset scripts present) from `404.html`
- This is expected GitHub Pages fallback behavior for unknown paths and is compatible with SPA client-side route recovery.

## Outcome

The preview now serves deployable asset paths that exist on the custom-domain root and no longer 404 on the app bundle at startup.