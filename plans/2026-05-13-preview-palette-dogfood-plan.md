# Preview Color Palette Alignment Plan

> **For Hermes:** Use this plan to dogfood the live deployed site and the preview site side-by-side, then implement only the palette/token changes needed to make `preview.wod.wiki` visually match `wod.wiki` while keeping Tailwind 4 on preview.

**Goal:** Identify the missing color system pieces on `preview.wod.wiki` and document the exact palette/token adjustments needed to match the deployed site.

**Architecture:**
Use the live production site as the visual source of truth and the preview site as the candidate implementation. Compare the two sites across core surfaces, collect screenshots and notes for mismatches, then reduce those observations into a token map: base neutrals, backgrounds, borders, text, links, accents, states, and any component-specific colors that are not yet represented in preview. The output is a concrete remediation checklist that can be handed to implementation with minimal ambiguity.

**Tech Stack:**
- Browser QA / visual comparison
- Obsidian notes in `~/wiki/wod-wiki`
- Tailwind 4 / CSS variables / theme tokens
- WOD Wiki preview and deployed production sites

---

## Scope

Compare these two sites:

- Production: `https://wod.wiki`
- Preview: `https://preview.wod.wiki`

The preview already using Tailwind 4 is correct. The question is which additional palette elements, variables, or semantic tokens are missing so that preview matches the deployed version more closely.

## What This Plan Should Produce

1. A side-by-side visual comparison checklist
2. A list of mismatched color surfaces
3. A token mapping from production look to preview implementation
4. A shortlist of palette additions or remaps needed in preview
5. A validation checklist for re-testing after changes

---

## Task 1: Capture the baseline visual differences

**Objective:** Establish where the two sites differ before making assumptions about the palette.

**Files:**
- Create: `~/wiki/wod-wiki/reports/audits/preview-vs-production-color-diff.md`
- Optional evidence folder: `~/wiki/wod-wiki/reports/audits/assets/preview-vs-production/`

**Steps:**
1. Open `https://wod.wiki` and capture the home page, header, navigation, hero/primary content, buttons, cards, and any footer or callout areas.
2. Open `https://preview.wod.wiki` and capture the same surfaces.
3. Record screenshots or visual notes for any of the following:
   - page background mismatch
   - text color mismatch
   - muted text / secondary text mismatch
   - border or divider mismatch
   - button color mismatch
   - link color mismatch
   - card / surface elevation mismatch
   - accent color mismatch
   - code block / inline badge mismatch
   - hover or focus state mismatch
4. Note whether the mismatch looks like a missing semantic token, a hardcoded color, or a broader theme issue.

**Verification:**
- Both sites are checked on the same browser and viewport.
- The comparison includes at least one light-surface area and one interactive component area.

---

## Task 2: Inventory the production site’s color surfaces

**Objective:** Identify which colors are actually used by the deployed site so preview can match the same semantic set.

**Files:**
- Update: `~/wiki/wod-wiki/reports/audits/preview-vs-production-color-diff.md`

**Steps:**
1. List the visible color roles used on production:
   - background / page canvas
   - surface / panel background
   - elevated surface / cards
   - primary text
   - secondary text
   - subtle text / captions
   - border / divider
   - primary action
   - secondary action
   - link / interactive text
   - accent / brand color
   - success / warning / danger states if present
2. Note whether these appear as:
   - literal hex colors
   - Tailwind classes
   - CSS variables
   - inherited theme tokens
3. Mark any colors that appear to be repeated in multiple places and should probably be tokenized.

**Verification:**
- The inventory produces a reusable list of semantic roles, not just raw hex values.

---

## Task 3: Inventory the preview site’s current palette coverage

**Objective:** Find which expected semantic roles are missing or under-specified in preview.

**Files:**
- Update: `~/wiki/wod-wiki/reports/audits/preview-vs-production-color-diff.md`

**Steps:**
1. Compare preview against the production inventory role by role.
2. Mark each role as one of:
   - matches production
   - close but slightly off
   - missing entirely
   - present but used inconsistently
3. Pay special attention to theme layers that often get overlooked:
   - background and surface hierarchy
   - muted foreground colors
   - border opacity / divider softness
   - hover/focus/active states
   - semantic status colors
4. Identify whether preview lacks a token family or whether the existing tokens are present but mapped to the wrong values.

**Verification:**
- Every major visual mismatch is assigned to a specific role or mapping problem.

---

## Task 4: Convert observations into a token map

**Objective:** Turn the visual notes into an implementation-ready palette map.

**Files:**
- Create or update: `~/wiki/wod-wiki/reports/audits/preview-palette-token-map.md`

**Steps:**
1. Create a table with columns:
   - semantic role
   - production appearance
   - preview appearance
   - likely cause
   - suggested preview token name
   - suggested value or direction
2. Group findings into categories:
   - base neutrals
   - surfaces and backgrounds
   - text hierarchy
   - borders and dividers
   - brand / accent / links
   - component states
3. Call out any palette additions preview needs beyond the obvious base colors.
4. Mark whether a difference should be solved by:
   - adding a missing CSS variable
   - remapping an existing token
   - adjusting opacity
   - updating component usage to consume the semantic token

**Verification:**
- The output is specific enough that an implementer can change files without redoing the analysis.

---

## Task 5: Define the implementation sequence for preview

**Objective:** Turn the token map into a minimal, safe change order.

**Files:**
- Create: `~/wiki/wod-wiki/plans/2026-05-13-preview-palette-implementation-sequence.md`

**Steps:**
1. Order changes from lowest-risk to highest-risk:
   - root theme variables
   - base surface/background values
   - text and muted text colors
   - borders/dividers
   - links and accents
   - component-specific overrides
2. Note which changes can be made globally versus which need component-level fixes.
3. Flag anything that should be validated in dark mode or across multiple viewport sizes.

**Verification:**
- The sequence minimizes visual churn and makes regressions easier to spot.

---

## Task 6: Re-test preview against production after changes

**Objective:** Confirm that the preview site now matches the deployed site closely enough for visual parity.

**Files:**
- Update: `~/wiki/wod-wiki/reports/audits/preview-vs-production-color-diff.md`
- Optional: add a follow-up report note under `~/wiki/wod-wiki/reports/`

**Steps:**
1. Revisit the same pages and components on both sites.
2. Confirm the following are improved or resolved:
   - page canvas consistency
   - component surface consistency
   - text hierarchy consistency
   - border softness and contrast consistency
   - call-to-action / accent consistency
3. Record any remaining differences as intentionally accepted or still needing work.

**Verification:**
- The final note clearly states what remains different and whether it is acceptable.

---

## Deliverable Criteria

The plan is complete when the audit note answers these questions:

- What exactly is visually different between production and preview?
- Which differences are palette/token problems, not layout problems?
- Which palette elements are missing from preview?
- Which elements should be remapped instead of added?
- What is the smallest safe implementation sequence?

---

## Notes

- Treat `wod.wiki` as the visual baseline.
- Treat `preview.wod.wiki` as the implementation candidate.
- Keep Tailwind 4 on preview.
- Prefer semantic palette changes over ad hoc one-off color fixes.
- If a mismatch is clearly not color-related, note it separately so it does not get mistaken for a token issue.
