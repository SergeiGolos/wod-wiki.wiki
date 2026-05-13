# Preview Palette Implementation Sequence
> **Created:** 2026-05-13  
> **Source:** [[preview-palette-token-map]] · [[preview-vs-production-color-diff]]  
> **Scope:** Minimum safe changes to `src/index.css` to align `preview.wod.wiki` palette with `wod.wiki`

---

## Overview

Three ordered changes to a single file (`src/index.css`). Each can be applied and tested independently; later steps build on earlier ones but are not blocked by them.

All changes are **additive or value-only** — no component code, no new files, no breaking changes.

---

## Step 1 — Fix page canvas and card surface tokens (lowest risk)

**File:** `src/index.css`  
**Risk:** Low — affects background color only  
**Validates:** Page canvas warmth matches production

### Change

In the `:root` block, update two token values:

```css
/* Before */
--background: 215 24% 97%;   /* cool off-white */
--card: 38 32% 95%;           /* warm parchment */

/* After */
--background: 40 20% 96%;    /* warm cream — matches production */
--card: 40 38% 98%;           /* warm white — matches production */
```

**Validation:** Open preview in browser. The page canvas should shift from a slightly blue-grey tone to a warm cream tone. Card surfaces (panels, modals) should be near-white instead of parchment.

**Dark mode:** No change needed — dark mode tokens already match production.

---

## Step 2 — Add `@theme` block for semantic and metric utilities (core fix)

**File:** `src/index.css`  
**Risk:** Low — additive only; generates missing utility classes without touching existing ones  
**Validates:** Fragment pills, timer status, runtime debug panel, metric overlays

### Change

After the `@import "tailwindcss";` line, add:

```css
@theme {
  /* Semantic state utilities */
  --color-success:            hsl(var(--success));
  --color-success-foreground: hsl(var(--success-foreground));
  --color-warning:            hsl(var(--warning));
  --color-warning-foreground: hsl(var(--warning-foreground));

  /* Per-metric utilities */
  --color-metric-time:        hsl(var(--metric-time));
  --color-metric-rep:         hsl(var(--metric-rep));
  --color-metric-effort:      hsl(var(--metric-effort));
  --color-metric-rounds:      hsl(var(--metric-rounds));
  --color-metric-distance:    hsl(var(--metric-distance));
  --color-metric-resistance:  hsl(var(--metric-resistance));
  --color-metric-action:      hsl(var(--metric-action));

  /* Brand utilities */
  --color-brand:              #5980a8;
  --color-brand-light:        #d6e4f0;
  --color-brand-deep:         #3d5c7a;
}
```

**Validation checklist after this step:**
- [ ] Fragment pills (time, rep, effort, rounds, distance, resistance, action) show tinted backgrounds matching production
- [ ] Fragment pill borders are colored (semi-transparent)
- [ ] Running timer text is green (`text-success`)
- [ ] Runtime debug panel "complete" status dot is green (`bg-success`)
- [ ] `bg-brand-light` and `text-brand-deep` render with their intended colors

**Note for dark mode:** The `@theme` tokens reference CSS variables via `hsl(var(--*))`. The `.dark` class already overrides those CSS variables to the Arctic Frost palette. So dark mode metric colors automatically work correctly with no additional changes.

---

## Step 3 — Validate opacity modifier variants (confirmatory)

**File:** None — this is a test step  
**Risk:** None  
**Validates:** That Tailwind v4 generates opacity variants for `@theme` color tokens

Tailwind v4 generates opacity modifier utilities (e.g., `bg-metric-time/15`) automatically for all `@theme` color tokens. After Step 2, verify that the following patterns render correctly:

| Pattern | Expected rendering |
|---------|------------------|
| `bg-metric-time/15` | Slate blue at 15% opacity background |
| `border-metric-rep/40` | Sienna at 40% opacity border |
| `bg-metric-effort/10` | Moss green at 10% opacity background |
| `bg-muted/70` | This uses built-in `muted` — should already work |

If any opacity variant fails, add explicit `@theme` entries for those specific stops, or move to the `@config` fallback (see token map for details).

---

## Flags for additional validation

- **Dark mode:** Test the fragment pills and runtime state indicators in dark mode after Step 2. The `.dark` class overrides CSS variables but the `@theme` tokens point at those variables, so dark mode should work automatically.
- **Multiple viewport sizes:** The palette changes are color-only and do not affect layout. No responsive breakpoint testing required for this change.
- **Build size:** The preview CSS bundle should grow slightly due to the newly generated utility classes. Compare before/after. A 5–15% size increase is expected and acceptable.

---

## Change summary

| Step | Target | Type | CSS variable(s) / token(s) | Regression risk |
|------|--------|------|---------------------------|-----------------|
| 1 | `src/index.css` `:root` | Value update × 2 | `--background`, `--card` | None — visual only |
| 2 | `src/index.css` | Add `@theme` block | `--color-success`, `--color-warning`, `--color-metric-*` (×7), `--color-brand-*` (×3) | None — additive |
| 3 | — | Test only | Opacity modifier variants | N/A |

**Estimated implementation time:** 15–30 minutes (code edit + build + visual spot check).
