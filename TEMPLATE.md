---
name: TEMPLATE
description: >
  Every DESIGN.md in this repo follows this exact structure.
  YAML frontmatter is machine-readable (Google DESIGN.md spec compatible).
  Markdown prose below is human-readable with expanded guidance.
---

## Overview

One paragraph describing the brand's visual personality, design philosophy, and overall vibe.

## Colors

### Brand Palette

| Token | Hex | Role |
|-------|-----|------|
| `primary` | `#000000` | Primary brand color, interactive elements |
| `secondary` | `#666666` | Secondary brand color |
| `accent` | `#ff0000` | Accent for highlights, CTAs |
| `background` | `#ffffff` | Page background |
| `surface` | `#f5f5f5` | Card/section surfaces |
| `ink` | `#111111` | Primary text |
| `ink-secondary` | `#666666` | Secondary text |
| `border` | `#e5e5e5` | Dividers, outlines |
| `success` | `#22c55e` | Success states |
| `warning` | `#f59e0b` | Warning states |
| `error` | `#ef4444` | Error states |
| `info` | `#3b82f6` | Info states |

### Dark Mode

| Token | Hex | Role |
|-------|-----|------|
| `background` | `#111111` | Page background (dark) |
| `surface` | `#1a1a1a` | Card/section surfaces (dark) |
| `ink` | `#f5f5f5` | Primary text (dark) |
| `ink-secondary` | `#999999` | Secondary text (dark) |
| `border` | `#333333` | Dividers, outlines (dark) |

## Typography

### Font Families

| Role | Font | Stack |
|------|------|-------|
| Display | Custom/Variable Name | `'Font Name', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif` |
| Body | Custom/Variable Name | `'Font Name', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif` |
| Mono | Custom/Variable Name | `'Font Name', ui-monospace, SFMono-Regular, 'SF Mono', Menlo, Consolas, monospace` |

### Type Scale

| Token | Font | Size | Weight | Line Ht | Letter Sp | Use |
|-------|------|------|--------|---------|-----------|-----|
| `display-xl` | Display | 72px | 700 | 1.0 | -0.02em | Hero headlines |
| `display-lg` | Display | 56px | 700 | 1.05 | -0.02em | Section headers |
| `display` | Display | 48px | 600 | 1.1 | -0.02em | Page headers |
| `h1` | Display | 40px | 600 | 1.1 | -0.015em | Section headers |
| `h2` | Body | 32px | 600 | 1.2 | -0.01em | Sub-headers |
| `h3` | Body | 24px | 600 | 1.3 | -0.005em | Card headers |
| `h4` | Body | 20px | 600 | 1.4 | 0 | Group headers |
| `body-lg` | Body | 18px | 400 | 1.6 | 0 | Large body |
| `body` | Body | 16px | 400 | 1.6 | 0 | Body text |
| `body-sm` | Body | 14px | 400 | 1.5 | 0 | Small body |
| `caption` | Body | 13px | 500 | 1.4 | 0 | Captions |
| `label` | Body | 12px | 500 | 1.4 | 0 | Labels, badges |
| `code` | Mono | 14px | 400 | 1.5 | 0 | Code snippets |
| `code-sm` | Mono | 12px | 400 | 1.4 | 0 | Inline code |

## Spacing

| Token | Value | Use |
|-------|-------|-----|
| `xxs` | 2px | Micro adjustments |
| `xs` | 4px | Tight gaps |
| `sm` | 8px | Small gaps |
| `md` | 12px | Medium gaps |
| `base` | 16px | Standard gap |
| `lg` | 24px | Large gaps |
| `xl` | 32px | Section gaps |
| `xxl` | 48px | Major section gaps |

## Border Radii

| Token | Value | Use |
|-------|-------|-----|
| `none` | 0px | Sharp edges |
| `xs` | 2px | Subtle rounding |
| `sm` | 4px | Button corners |
| `md` | 8px | Card corners |
| `lg` | 12px | Modal corners |
| `xl` | 16px | Large surfaces |
| `full` | 9999px | Pill shapes |

## Shadows & Elevation

| Token | Value | Use |
|-------|-------|-----|
| `sm` | `0 1px 2px rgba(0,0,0,0.05)` | Subtle |
| `md` | `0 4px 6px rgba(0,0,0,0.07)` | Cards |
| `lg` | `0 10px 25px rgba(0,0,0,0.1)` | Modals |
| `xl` | `0 20px 50px rgba(0,0,0,0.15)` | Overlays |

## Breakpoints

| Name | Width | Key Changes |
|------|-------|-------------|
| Mobile | < 744px | Single column, collapsed nav |
| Tablet | 744–1128px | 2-column grids, sticky nav |
| Desktop | 1128–1440px | Multi-column, full nav |
| Wide | > 1440px | Max-width containers |

## Animation

| Token | Value |
|-------|-------|
| `duration-fast` | 150ms |
| `duration-normal` | 300ms |
| `duration-slow` | 500ms |
| `easing-default` | `cubic-bezier(0.4, 0, 0.2, 1)` |
| `easing-enter` | `cubic-bezier(0, 0, 0.2, 1)` |
| `easing-exit` | `cubic-bezier(0.4, 0, 1, 1)` |

## Components

### Buttons

**Primary:**
- `backgroundColor: {colors.primary}`
- `textColor: white`
- `rounded: {rounded.sm}`
- `padding: 12px 24px`
- `fontWeight: 600`
- Hover: opacity 0.9 / brighter shade
- Active: scale(0.97)
- Disabled: opacity 0.5

**Secondary:**
- `backgroundColor: transparent`
- `border: 1px solid {colors.border}`
- `textColor: {colors.ink}`
- `rounded: {rounded.sm}`
- `padding: 12px 24px`

### Cards

- `backgroundColor: {colors.surface}`
- `rounded: {rounded.md}`
- `shadow: {shadows.md}`
- `padding: {spacing.lg}`

### Inputs

- `backgroundColor: {colors.background}`
- `border: 1px solid {colors.border}`
- `rounded: {rounded.sm}`
- `padding: 12px 16px`
- Focus: `borderColor: {colors.primary}`

### Navigation

- Height: 64px (desktop), 56px (mobile)
- Sticky at top
- `backgroundColor: {colors.background}`
- `borderBottom: 1px solid {colors.border}`

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Use primary color sparingly for key actions | Don't apply color to decorative elements |
| Maintain consistent spacing (8px grid) | Don't mix radius styles in the same view |
| Use semantic color names in code | Don't hardcode hex values |
| Respect dark mode color tokens | Don't invert colors naively |

## Responsive Behavior

- Single-column layout below 744px
- Multi-column grids collapse to stacked on mobile
- Navigation collapses to hamburger menu on mobile
- Touch targets minimum 44x44px
- Typography scales down proportionally on mobile

## Known Gaps

- [ ] Dark mode tokens may be inferred where not directly observed
- [ ] Font sizes are estimated from CSS extraction; production values may vary
- [ ] Animation timing is a sensible default, not brand-specific
- [ ] Component states (focus, error, loading, empty) may be undocumented
- [ ] This is a best-effort extraction of publicly observable design decisions
