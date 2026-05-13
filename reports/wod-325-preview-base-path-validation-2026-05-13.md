# WOD-325: Preview Pages Base Path Validation

**Date:** 2026-05-13  
**Issue:** [WOD-325](/WOD/issues/WOD-325)  
**Parent:** [WOD-319](/WOD/issues/WOD-319)

## Summary

Followed CTO handoff and re-validated the live preview deployment for the base-path mismatch.

Current production behavior at `https://preview.wod.wiki/` is now aligned with custom-domain root hosting.

- Root HTML loads with `200`
- Root HTML references `/assets/*` bundle paths (not `/wod-wiki-preview/assets/*`)
- Referenced JS/CSS assets return `200`
- Legacy wrong path under `/wod-wiki-preview/assets/*` returns `404` as expected
- Preview app shell can load bundle from root-relative paths

## Verification Evidence

### 1) Root document status

- `GET https://preview.wod.wiki/` → `200`

### 2) Asset references in deployed root HTML

Observed in root HTML:

- `<script type="module" crossorigin src="/assets/main-CpPZnTzU.js"></script>`
- `<link rel="modulepreload" crossorigin href="/assets/index-TJNzW0Ol.js">`
- `<link rel="stylesheet" crossorigin href="/assets/index-SS3YyO0K.css">`

No `/wod-wiki-preview/assets/*` references were present.

### 3) Wrong-path regression check

- `GET https://preview.wod.wiki/wod-wiki-preview/assets/index-CwMoy-2X.js` → `404`

This confirms the prior broken URL family is no longer what the root HTML points to.

## Disposition

The base-path outage described in [WOD-325](/WOD/issues/WOD-325) is resolved in live preview behavior.

Remaining static asset bug from earlier investigations continues as separately tracked work in [WOD-326](/WOD/issues/WOD-326).
