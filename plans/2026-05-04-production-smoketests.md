# Production Smoketests

Created on: 2026-05-04

## Overview

Production smoketests for <https://wod.wiki> using Playwright.

## Files Created

1. **playwright.smoke.config.ts** - Playwright config targeting production
2. **e2e/smoke/production.smoke.e2e.ts** - Smoketest suite

## Tests

- Homepage loads and renders title
- Can navigate to journal page
- No console errors on homepage
- WOD index page loads

## Running Smoketests

From `~/projects/wod-wiki/wod-wiki-e2e/`:

```bash
bun run test:smoke
```

Or with explicit config:

```bash
bun x playwright test --config playwright.smoke.config.ts
```

## Results

All tests passed on first run (2026-05-04):
- 4 tests passed
- Duration: 8.6s
- Target: https://wod.wiki

## Screenshots

Smoketests capture screenshots on success for visual verification:
- `e2e/screenshots/smoke-homepage.png`
- `e2e/screenshots/smoke-journal.png`
- `e2e/screenshots/smoke-wod-index.png`
