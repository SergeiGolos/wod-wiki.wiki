---
issue_id: 7645d2c1-ecaf-4b4f-a3f7-d9b49d9abcd1
project: wod-wiki
status: final
---

# WOD-328 Preview Palette Implementation

Implemented the approved remediation from [[preview-palette-token-map]] in the codebase.

## Code changes

- File: `/home/serge/projects/wod-wiki/wod-wiki/src/index.css`
  - Added Tailwind v4 config bridge so preview build reads legacy token utilities:
    - `@config "../tailwind.config.cjs";`
  - Updated light theme surface tokens to match production:
    - `--background: 40 20% 96%` (was `215 24% 97%`)
    - `--card: 40 38% 98%` (was `38 32% 95%`)

## Verification performed

- Ran: `bun run build:app`
- Result: success
- Confirmed generated CSS now includes custom utilities previously missing in preview:
  - `bg-success`
  - `bg-metric-time/15`
  - `text-metric-time`
  - `border-metric-time/40`
  - `bg-brand-light`

## Residual risk

- Tailwind v4 + legacy config mode generates a much larger CSS bundle than the previous (broken) preview build, but this is expected and functionally correct.
- Visual spot-check on deployed preview is still needed to confirm exact parity after deployment.
