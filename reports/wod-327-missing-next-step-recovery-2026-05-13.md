# WOD-327: Missing Next-Step Recovery for WOD-319

**Date:** 2026-05-13  
**Recovery Issue:** [WOD-327](/WOD/issues/WOD-327)  
**Source Issue:** [WOD-319](/WOD/issues/WOD-319)

## Summary

Recovered the missing disposition on [WOD-319](/WOD/issues/WOD-319) by re-checking the live preview state against the child-issue outcomes.

What is true now:

- The primary preview outage is fixed.
- `https://preview.wod.wiki/` returns `200`.
- Root HTML now references `/assets/*` paths.
- Referenced JS/CSS assets return `200`.
- Legacy path `https://preview.wod.wiki/wod-wiki-preview/` returns `200`.

What is still false:

- `https://preview.wod.wiki/images/wod-wiki-logo-light.png` still returns `404`.

## Why WOD-319 Could Not Be Marked Done

The original issue body listed both the bundle 404s and the logo/favicon 404. The bundle outage has been resolved by [WOD-324](/WOD/issues/WOD-324), but the remaining image-path defect means the issue still has actionable follow-up work.

The earlier child [WOD-326](/WOD/issues/WOD-326) was closed before live validation showed the logo asset returning `200`. That left the parent without a correct terminal state.

## Corrected Disposition

The valid next step is:

- resume [WOD-326](/WOD/issues/WOD-326) for live deployment/validation of the favicon/logo asset fix
- keep [WOD-319](/WOD/issues/WOD-319) blocked by [WOD-326](/WOD/issues/WOD-326) until the live preview no longer requests a missing logo asset

## Validation Snapshot

Observed directly on 2026-05-13:

- `GET https://preview.wod.wiki/` → `200`
- `GET https://preview.wod.wiki/assets/main-CpPZnTzU.js` → `200`
- `GET https://preview.wod.wiki/assets/index-TJNzW0Ol.js` → `200`
- `GET https://preview.wod.wiki/assets/index-SS3YyO0K.css` → `200`
- `GET https://preview.wod.wiki/wod-wiki-preview/` → `200`
- `GET https://preview.wod.wiki/images/wod-wiki-logo-light.png` → `404`

## Outcome

[WOD-327](/WOD/issues/WOD-327) is complete once Paperclip state matches the above reality:

- [WOD-326](/WOD/issues/WOD-326) resumed
- [WOD-319](/WOD/issues/WOD-319) blocked on that follow-up instead of stranded with no next step
