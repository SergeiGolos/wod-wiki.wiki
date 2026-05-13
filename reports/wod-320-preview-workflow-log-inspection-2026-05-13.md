# WOD-320: Preview Workflow Log Inspection

**Date:** 2026-05-13  
**Issue:** [WOD-320](/WOD/issues/WOD-320)  
**Parent:** [WOD-319](/WOD/issues/WOD-319)  
**Status:** Complete

## Executive Summary

The latest preview deployment workflow run in `SergeiGolos/wod-wiki-preview` is **not failing**. The most recent run (`25798665647`) completed successfully through clone, dependency install, build, artifact upload, and GitHub Pages deploy.

The preview is still broken in production, but the break is **not a GitHub Actions build/deploy failure**. The evidence points to a **base-path mismatch** between the built app and the live custom-domain deployment:

- workflow builds with `VITE_BASE_PATH=/wod-wiki-preview/`
- deploy finishes with environment URL `https://preview.wod.wiki/`
- live `index.html` requests `/wod-wiki-preview/assets/...`
- the deployed site actually serves assets at `/assets/...`
- `https://preview.wod.wiki/wod-wiki-preview/assets/main-B1BTOQL8.js` returns **404**
- `https://preview.wod.wiki/assets/main-B1BTOQL8.js` returns **200**

## Workflow Run Inspected

- Repository: `SergeiGolos/wod-wiki-preview`
- Workflow: `Deploy Playground Preview`
- Run URL: <https://github.com/SergeiGolos/wod-wiki-preview/actions/runs/25798665647>
- Run status: `completed`
- Conclusion: `success`
- Head SHA: `93388c931e759c4c7a75cd61c714a3ac22222d77`

## Step-by-Step Findings

All critical steps completed successfully:

1. **Set up Bun** — success
2. **Resolve source branch** — success (`dev`)
3. **Clone wod-wiki** — success
4. **Install dependencies** — success
5. **Inject optional analytics tag** — success
6. **Build playground** — success
7. **Stage pages output** — success
8. **Configure GitHub Pages** — success
9. **Upload Pages artifact** — success
10. **Deploy to GitHub Pages** — success

Deployment log confirms:

- Pages artifact uploaded successfully
- deployment created successfully
- Pages status reported success
- environment URL resolved to `https://preview.wod.wiki/`

## Warnings Observed

### 1. Vite bundle-size warning

Build log emitted a non-fatal warning:

- `main-B1BTOQL8.js` = `2,306.39 kB`
- Vite warns that some chunks exceed the 500 kB advisory threshold

This is a performance concern, not the cause of the preview outage.

### 2. GitHub Actions Node 20 deprecation warning

GitHub warned that several actions are still running on Node 20 and will be forced onto Node 24 starting 2026-06-02:

- `actions/configure-pages@v5`
- `actions/deploy-pages@v4`
- `actions/upload-artifact@v4`
- `oven-sh/setup-bun@v1`

This is not the current outage cause, but it is a future workflow maintenance risk.

## Root Cause Evidence

### Build-time config

The workflow file in `wod-wiki-preview/.github/workflows/preview.yml` sets:

```yaml
VITE_BASE_PATH: /wod-wiki-preview/
```

### Deploy-time URL

The workflow finishes with:

- environment URL: `https://preview.wod.wiki/`

### Live-site evidence

Live `index.html` contains:

```html
<script type="module" crossorigin src="/wod-wiki-preview/assets/main-B1BTOQL8.js"></script>
<link rel="modulepreload" crossorigin href="/wod-wiki-preview/assets/index-DeBfz0S9.js">
<link rel="stylesheet" crossorigin href="/wod-wiki-preview/assets/index-_su3ClIJ.css">
```

HTTP checks:

- `GET https://preview.wod.wiki/` → `200`
- `GET https://preview.wod.wiki/wod-wiki-preview/assets/main-B1BTOQL8.js` → `404`
- `GET https://preview.wod.wiki/assets/main-B1BTOQL8.js` → `200`

## Conclusion

The preview deployment pipeline is healthy. The outage is a **runtime asset-path mismatch after successful deployment**, not a failed workflow run.

## Recommended Next Step

Create or execute a fix to make the build base path match the deployed URL strategy:

### Option A — preferred if preview stays on the custom domain root
Build with:

```yaml
VITE_BASE_PATH: /
```

### Option B — if preview must live under `/wod-wiki-preview/`
Change the deployment/public URL strategy so the site is actually served from that subpath instead of the custom-domain root.

## Validation Path for the Fix

After the fix ships, verify:

1. latest GitHub Actions run still succeeds
2. `https://preview.wod.wiki/` loads without asset 404s
3. page source references the correct asset prefix
4. browser network tab shows JS/CSS assets loading with `200`

## Durable Artifacts

- Workflow logs: GitHub Actions run `25798665647`
- Live-site verification: `curl` against `https://preview.wod.wiki/`
- This report: `/home/serge/wiki/wod-wiki/reports/wod-320-preview-workflow-log-inspection-2026-05-13.md`
