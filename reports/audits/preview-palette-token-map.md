# Preview Palette Token Map
> **Created:** 2026-05-13  
> **Source:** [[preview-vs-production-color-diff]]  
> **Purpose:** Implementation-ready map of every palette/token change needed to make `preview.wod.wiki` visually match `wod.wiki`

---

## Category 1: Base Surfaces and Backgrounds

| Semantic role | Production appearance | Preview appearance | Likely cause | Suggested token name | Suggested action |
|--------------|----------------------|-------------------|--------------|---------------------|-----------------|
| Page canvas | Warm cream `hsl(40, 20%, 96%)` | Cool off-white `hsl(215, 24%, 97%)` | Wrong value in `src/index.css` | `--background` | **Remap** — change preview `:root --background` from `215 24% 97%` to `40 20% 96%` |
| Card / panel | Warm white `hsl(40, 38%, 98%)` | Warm parchment `hsl(38, 32%, 95%)` | Wrong value in `src/index.css` | `--card` | **Remap** — change preview `:root --card` from `38 32% 95%` to `40 38% 98%` |

**How to solve:** Single-file edit in `src/index.css`.

---

## Category 2: Missing Semantic Utility Classes

These classes are present in production (Tailwind v3 reads `tailwind.config.cjs`) but absent in preview (Tailwind v4 ignores `tailwind.config.cjs` without an `@config` directive).

**Root cause:** `src/index.css` has no `@config` directive pointing at `tailwind.config.cjs`.

| Semantic role | Production appearance | Preview appearance | Likely cause | Suggested token name | Suggested action |
|--------------|----------------------|-------------------|--------------|---------------------|-----------------|
| Running/active state | Green dot/text via `bg-success`, `text-success` | Transparent — class not generated | Missing utility | `--success` (CSS var exists) | **Add** `@theme` block or `@config` in CSS entry |
| Fragment pill — time | Slate-blue tint via `bg-metric-time/15 text-metric-time` | Transparent/unstyled | Missing utility | `--metric-time` (var exists) | Same fix as above |
| Fragment pill — rep | Sienna tint via `bg-metric-rep/15 text-metric-rep` | Transparent/unstyled | Missing utility | `--metric-rep` (var exists) | Same fix as above |
| Fragment pill — effort | Moss green tint | Transparent/unstyled | Missing utility | `--metric-effort` | Same fix |
| Fragment pill — rounds | Violet tint | Transparent/unstyled | Missing utility | `--metric-rounds` | Same fix |
| Fragment pill — distance | Teal tint | Transparent/unstyled | Missing utility | `--metric-distance` | Same fix |
| Fragment pill — resistance | Terracotta tint | Transparent/unstyled | Missing utility | `--metric-resistance` | Same fix |
| Fragment pill — action | Ochre tint | Transparent/unstyled | Missing utility | `--metric-action` | Same fix |
| Brand surface tint | Soft blue bg via `bg-brand-light` | Unstyled | Missing utility | `brand.light` in config | Same fix |
| Brand deep text | Dark blue text via `text-brand-deep` | Unstyled | Missing utility | `brand.deep` in config | Same fix |
| Border — all metric variants | Colored semi-transparent borders | No border color | Missing utility | All `border-metric-*` vars | Same fix |

---

## Recommended fix approach: `@theme` block in CSS (Tailwind v4-native)

Tailwind v4 supports custom tokens via an `@theme` block in the CSS entry. This is preferred over adding `@config` (which re-enables legacy mode):

```css
/* Add to src/index.css after the @import "tailwindcss" line */
@theme {
  /* ── Semantic state utilities ───────────────────────────────── */
  --color-success:            hsl(var(--success));
  --color-success-foreground: hsl(var(--success-foreground));
  --color-warning:            hsl(var(--warning));
  --color-warning-foreground: hsl(var(--warning-foreground));

  /* ── Per-metric utilities ────────────────────────────────────── */
  --color-metric-time:        hsl(var(--metric-time));
  --color-metric-rep:         hsl(var(--metric-rep));
  --color-metric-effort:      hsl(var(--metric-effort));
  --color-metric-rounds:      hsl(var(--metric-rounds));
  --color-metric-distance:    hsl(var(--metric-distance));
  --color-metric-resistance:  hsl(var(--metric-resistance));
  --color-metric-action:      hsl(var(--metric-action));

  /* ── Brand utilities ─────────────────────────────────────────── */
  --color-brand:              #5980a8;
  --color-brand-light:        #d6e4f0;
  --color-brand-deep:         #3d5c7a;
}
```

This makes Tailwind v4 generate `bg-success`, `text-success`, `bg-metric-time`, etc., as well as all opacity variants (`bg-metric-time/15`, `border-metric-rep/40`, etc.).

> **Note:** In Tailwind v4, `@theme` tokens under `--color-*` generate `bg-*`, `text-*`, `border-*`, `ring-*`, and `fill-*` utilities automatically, and also support arbitrary opacity modifiers.

---

## Alternative fix: `@config` directive (backward-compat)

If the `@theme` approach causes any build issues, a simpler fallback is:

```css
/* First line of src/index.css — before @import "tailwindcss" */
@config './tailwind.config.cjs';
```

This tells Tailwind v4 to use the legacy config. It preserves all existing custom token definitions without any rewrite.

---

## Summary Table: All Changes Needed

| # | File | Change type | Token(s) affected | Risk |
|---|------|-------------|-------------------|------|
| 1 | `src/index.css` `:root` | Value remap | `--background` | Low — visual only, affects page canvas color |
| 2 | `src/index.css` `:root` | Value remap | `--card` | Low — visual only, affects card surfaces |
| 3 | `src/index.css` | Add `@theme` block | `--color-success`, `--color-warning`, `--color-metric-*`, `--color-brand-*` | Low — additive only, no existing classes removed |

All three changes touch a single file (`src/index.css`) and are additive or minor value tweaks. No component code changes needed.
