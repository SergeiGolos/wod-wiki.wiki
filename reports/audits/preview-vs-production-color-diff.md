# Preview vs Production Color Diff
> **Audit date:** 2026-05-13  
> **Auditor:** UXDesigner (WOD-328)  
> **Method:** CSS static analysis — fetched live bundles from both sites, diffed variables and generated utility classes  
> **Sites compared:**  
> - Production: `https://wod.wiki` (Tailwind v3, CSS hash `index-Bh1clnGS.css`)  
> - Preview: `https://preview.wod.wiki` (Tailwind v4.3.0, CSS hash `index-SS3YyO0K.css`)

---

## Executive Summary

The most critical difference is **not a palette value** — it is that the **preview build (Tailwind v4) does not generate any of the custom semantic utility classes** defined in `tailwind.config.cjs`. This means fragments, runtime state indicators, timer status colors, and brand tokens are silently unstyled on preview. The secondary difference is a warm-vs-cool shift in the page background token (`--background`).

---

## Task 1: Baseline Visual Differences

### Surface-by-surface checklist

| Surface | Production look | Preview look | Gap category |
|---------|----------------|-------------|--------------|
| Page canvas (body) | Warm cream — `hsl(40, 20%, 96%)` | Cool off-white — `hsl(215, 24%, 97%)` | Token value mismatch |
| Card / panel background | Warm white — `hsl(40, 38%, 98%)` | Warm parchment — `hsl(38, 32%, 95%)` | Token value mismatch (minor) |
| Primary text | `hsl(30, 16%, 15%)` | `hsl(30, 16%, 15%)` | ✅ Match |
| Muted text | `hsl(30, 13%, 45%)` | `hsl(30, 13%, 45%)` | ✅ Match |
| Border / divider | `hsl(36, 14%, 76%)` | `hsl(36, 14%, 76%)` | ✅ Match |
| Primary button | `hsl(212, 32%, 50%)` | `hsl(212, 32%, 50%)` | ✅ Match |
| Fragment pills (metric badges) | Colored per metric — `bg-metric-time/15`, etc. | **Transparent / unstyled** — class not generated | Missing utility classes |
| Running timer status dot | Green — `bg-success` | **No fill** — class not generated | Missing utility class |
| Runtime debug panel status | Green dot for complete — `bg-success` | **No dot color** | Missing utility class |
| Dark mode — all surfaces | `hsl(222, 16%, 21%)` bg etc. | `hsl(222, 16%, 21%)` bg etc. | ✅ Match |

### Root cause of the visual gap

Tailwind v4 **does not auto-detect `tailwind.config.cjs`**. The `src/index.css` entry has no `@config` directive pointing at the JS config file, so Tailwind v4 generates only built-in utilities. The custom colors (`success`, `warning`, `metric-*`, `brand`) declared in `tailwind.config.cjs` under `theme.extend.colors` are **never emitted as utility classes** in the preview build.

The CSS variables (`--success`, `--warning`, `--metric-time`, etc.) ARE present in the preview bundle because they come from `@layer base` in `src/index.css` — that part works correctly. But the utility classes that reference them (e.g., `bg-success { background: hsl(var(--success)) }`) are absent.

---

## Task 2: Production Site Color Surface Inventory

### CSS variables (light mode `:root`)

| Token | Production value | Role |
|-------|-----------------|------|
| `--background` | `40 20% 96%` | Page canvas — warm cream |
| `--foreground` | `30 16% 15%` | Primary text |
| `--card` | `40 38% 98%` | Card / panel background |
| `--card-foreground` | `30 16% 15%` | Card text |
| `--popover` | `40 38% 98%` | Popover surface |
| `--primary` | `212 32% 50%` | Slate blue — CTA, links |
| `--primary-foreground` | `40 38% 98%` | Text on primary |
| `--secondary` | `212 22% 88%` | Soft blue surface |
| `--secondary-foreground` | `212 32% 32%` | Text on secondary |
| `--muted` | `38 18% 90%` | Neutral surface |
| `--muted-foreground` | `30 13% 45%` | Subtle / caption text |
| `--accent` | `46 42% 85%` | Ochre tint accent |
| `--accent-foreground` | `46 52% 28%` | Text on accent |
| `--destructive` | `0 34% 48%` | Error / danger |
| `--destructive-foreground` | `0 0% 100%` | Text on destructive |
| `--success` | `140 28% 42%` | Moss green — running/complete |
| `--success-foreground` | `0 0% 100%` | Text on success |
| `--warning` | `46 52% 37%` | Ochre — caution/paused |
| `--warning-foreground` | `0 0% 100%` | Text on warning |
| `--border` | `36 14% 76%` | Dividers and borders |
| `--input` | `36 14% 82%` | Input field borders |
| `--ring` | `212 32% 50%` | Focus ring |
| `--radius` | `1rem` | Border radius base |
| `--metric-time` | `212 32% 50%` | Slate blue |
| `--metric-rep` | `30 46% 45%` | Raw sienna |
| `--metric-effort` | `140 28% 42%` | Moss green |
| `--metric-rounds` | `270 26% 50%` | Slate violet |
| `--metric-distance` | `180 36% 40%` | Deep teal |
| `--metric-resistance` | `0 34% 48%` | Terracotta |
| `--metric-action` | `46 52% 37%` | Ochre |

### Tailwind utility classes generated in production (custom tokens only)

**Background utilities:**
`bg-success`, `bg-metric-time`, `bg-metric-time/10`, `bg-metric-time/15`, `bg-metric-rep/10`, `bg-metric-rep/15`, `bg-metric-effort/10`, `bg-metric-effort/15`, `bg-metric-distance/10`, `bg-metric-distance/15`, `bg-metric-resistance/10`, `bg-metric-resistance/15`, `bg-metric-rounds/10`, `bg-metric-rounds/15`, `bg-metric-action/10`, `bg-metric-action/15`, `bg-brand-light`

**Text utilities:**
`text-success`, `text-metric-time`, `text-metric-rep`, `text-metric-effort`, `text-metric-distance`, `text-metric-resistance`, `text-metric-rounds`, `text-metric-action`, `text-brand-deep`

**Border utilities:**
`border-metric-time/30`, `border-metric-time/40`, `border-metric-rep/30`, `border-metric-rep/35`, `border-metric-rep/40`, `border-metric-effort/30`, `border-metric-effort/40`, `border-metric-distance/30`, `border-metric-distance/40`, `border-metric-resistance/30`, `border-metric-resistance/40`, `border-metric-rounds/30`, `border-metric-rounds/35`, `border-metric-rounds/40`, `border-metric-action/30`, `border-metric-action/40`

### Notes on encoding

- All CSS variables are expressed as HSL space-separated values (no `hsl()` wrapper) — consumed via `hsl(var(--token))`.
- Custom token utilities are defined in `tailwind.config.cjs` under `theme.extend.colors` — Tailwind v3 picks this up; Tailwind v4 does not.

---

## Task 3: Preview Site Palette Coverage

### Role-by-role comparison

| Token role | Production (wod.wiki) | Preview (preview.wod.wiki) | Status |
|------------|----------------------|---------------------------|--------|
| `--background` (light) | `40 20% 96%` | `215 24% 97%` | ⚠️ Close but different — warm vs cool canvas |
| `--card` (light) | `40 38% 98%` | `38 32% 95%` | ⚠️ Close but different — slightly darker/less warm |
| All other `:root` tokens | (see table above) | Identical | ✅ Match |
| All `.dark` tokens | (see table above) | Identical | ✅ Match |
| `bg-success` utility | ✅ Present | ❌ Missing | Missing entirely |
| `text-success` utility | ✅ Present | ❌ Missing | Missing entirely |
| `bg-metric-*` utilities (×15) | ✅ Present | ❌ Missing | Missing entirely |
| `text-metric-*` utilities (×7) | ✅ Present | ❌ Missing | Missing entirely |
| `border-metric-*` utilities (×15) | ✅ Present | ❌ Missing | Missing entirely |
| `bg-brand-light` utility | ✅ Present | ❌ Missing | Missing entirely |
| `text-brand-deep` utility | ✅ Present | ❌ Missing | Missing entirely |

### Affected components

| Component | Classes used | Visual effect of missing classes |
|-----------|-------------|----------------------------------|
| `metricColorMap.ts` | `bg-metric-*/15`, `border-metric-*/40`, `text-metric-*` | All fragment pills render transparent with no text color |
| `BlockTimerDisplay.tsx` | `text-success` | Running timer label is muted-grey instead of green |
| `RuntimeDebugPanel.tsx` | `bg-success` | Status dot is invisible; "complete" state has no indicator |
| `MetricInlinePanel.tsx` | `bg-metric-*/15`, `border-metric-*/40`, `text-metric-*` | Inline metric overlays render unstyled |
| `WodCompanion.tsx` | `bg-metric-*/15`, `border-metric-*/40`, `text-metric-*` | Companion metric panels render unstyled |

### Theme layers checked

| Layer | Status |
|-------|--------|
| Background and surface hierarchy (CSS vars) | ⚠️ Background token differs; card token differs slightly |
| Muted foreground colors | ✅ Match |
| Border opacity / divider softness | ✅ Match |
| Hover/focus/active states | ✅ Match (CSS vars match; utility generation difference would affect bg-success animate-pulse) |
| Semantic status colors (CSS vars) | ✅ Match |
| Semantic status colors (utility classes) | ❌ Preview missing all custom utilities |

---

## Task 4 is covered in preview-palette-token-map.md

See [[preview-palette-token-map]].

---

## Task 6: Re-test Checklist (post-fix validation)

After implementing the changes defined in the token map and implementation sequence:

- [ ] Page canvas background matches production warm cream tone (`hsl(40, 20%, 96%)`)
- [ ] Card surfaces match production warm white (`hsl(40, 38%, 98%)`)
- [ ] Fragment pills display colored backgrounds, borders, and text matching production
- [ ] Running timer dot displays green (`bg-success`)
- [ ] Runtime debug panel complete state shows green dot (`bg-success`)
- [ ] Inline metric panels have proper colored backgrounds
- [ ] Companion metric panels have proper colored backgrounds
- [ ] Dark mode surfaces remain unchanged (they already match)
- [ ] No Tailwind purge warnings in the build output
- [ ] Build output CSS size is comparable to production (±15%)

### Remaining differences after fix (intentionally accepted)

- Preview runs Tailwind v4 vs production Tailwind v3 — some micro-differences in reset/normalize CSS are expected and acceptable.
- Preview GA tag placeholder `G-PROD-ID` is not replaced at build time — out of scope for palette alignment.
- Preview CSS bundle will be larger than production due to Tailwind v4 generating `@layer properties` and the full `@layer theme` block — acceptable.
