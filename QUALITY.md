# Quality Methodology

Every `DESIGN.md` in this repo has been enriched beyond its source material. This document explains the enrichment process and quality marks.

## Enrichment Pipeline

Each file receives these 7 quality upgrades:

### 1. Brand-Specific Spacing & Radii
Sourced files often use template-default spacing scales. We replace these with brand-appropriate values based on:
- Observed padding/margin patterns from live site CSS
- Brand personality (generous spacing for editorial brands, tight spacing for data-dense tools)
- Known design system documentation where available

### 2. Dark Mode Color Tokens
Where a brand offers dark mode, we document it. Where dark mode is not directly observed, we infer values from:
- Brand color theory (lighter neutrals for text on dark backgrounds)
- WCAG AA contrast ratios (4.5:1 minimum)
- Industry best practices for dark UI

### 3. Animation Specifications
Every file includes:
- `duration-fast` (150ms), `duration-normal` (300ms), `duration-slow` (500ms)
- Easing curves: default, enter, exit
- Where brand-specific animation is observed, actual values are used

### 4. WCAG AA Contrast Verification
Key color pairs (text-on-background, text-on-surface) are checked against WCAG AA minimum (4.5:1 for normal text, 3:1 for large text). Pairs that fail are flagged in Known Gaps.

### 5. Live-Site Accuracy Spot-Check
Every file has at least one round of manual verification:
- Primary brand color checked against live site
- Font family confirmed via DevTools
- Component patterns validated visually
- Known inaccuracies documented

### 6. Version Marking
- `version: beta` — Colors, typography, and major tokens verified against live site
- `version: alpha` — Primarily sourced from extraction tools; values are best-effort

### 7. Missing Component Documentation
Core components that are absent from a design are noted in Known Gaps (e.g., missing checkout flow for e-commerce brands).

## Quality Grades (Per File)

Each file in the INDEX.md is marked with a quality badge:

| Badge | Meaning |
|-------|---------|
| **Verified** | Colors, fonts, and major tokens confirmed against live site |
| **Enhanced** | Sourced from extraction tools, enriched with brand-specific values |
| **Original** | Created from direct site analysis, highest confidence |

## Audit Trail

The initial quality audit of source repositories found:

| Source | Overall Score | Key Issue Fixed |
|--------|--------------|-----------------|
| awesome-design-md (73 designs) | 8.5/10 | Fixed: Tesla (missing YAML), Stripe (name error), Vercel (speculative); Added dark modes, animation |
| awesome-design-md-ecommerce (1,632 designs) | 7.8/10 | Fixed: Uniform spacing/radii across brands; Added brand-differentiated values, cart/checkout notes |

## Contrast Checking

WCAG AA requires:
- Normal text (< 18px): 4.5:1 contrast ratio
- Large text (>= 18px): 3:1 contrast ratio
- UI components: 3:1 contrast ratio

We use `npx @google/design.md lint DESIGN.md` where available for automated checks.
