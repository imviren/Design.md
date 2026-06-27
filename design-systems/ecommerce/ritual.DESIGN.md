---
name: Ritual
version: beta
description: >
  Transparent vitamin brand with a clean, scientific aesthetic and signature mint-green identity.
colors:
  primary: "#9dd3c1"
  secondary: "#1e3a3a"
  accent: "#f7c35c"
  background: "#fcfcf9"
  surface: "#ffffff"
  ink: "#1c2a2a"
  ink-secondary: "#6b7a76"
  border: "#dbe4d9"
  success: "#22c55e"
  error: "#ef4444"
typography:
  display-xl:
    fontFamily: "Maison Neue"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Maison Neue"
    fontSize: 56px
    fontWeight: 650
    lineHeight: 1.06
    letterSpacing: -0.018em
  display:
    fontFamily: "Maison Neue"
    fontSize: 44px
    fontWeight: 600
    lineHeight: 1.08
    letterSpacing: -0.014em
  h1:
    fontFamily: "Maison Neue"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: -0.008em
  h2:
    fontFamily: "Maison Neue"
    fontSize: 30px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.004em
  h3:
    fontFamily: "Maison Neue"
    fontSize: 24px
    fontWeight: 550
    lineHeight: 1.2
    letterSpacing: 0em
  h4:
    fontFamily: "GT America"
    fontSize: 20px
    fontWeight: 500
    lineHeight: 1.25
    letterSpacing: 0em
  body-lg:
    fontFamily: "GT America"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: -0.01em
  body:
    fontFamily: "GT America"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0em
  body-sm:
    fontFamily: "GT America"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  caption:
    fontFamily: "GT America"
    fontSize: 11px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.04em
  label:
    fontFamily: "GT America"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 1.33
    letterSpacing: 0.05em
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  base: 16px
  lg: 24px
  xl: 32px
  xxl: 48px
rounded:
  none: 0px
  xs: 2px
  sm: 4px
  md: 8px
  lg: 12px
  xl: 16px
  full: 9999px
## Overview

Ritual built a vitamin brand on transparency — traceable ingredients, delayed-release capsules, and a clean visual identity that communicates scientific rigor without sterility. The design language is crisp, modern, and built around the signature mint-green capsule.

The palette centers on a soft mint paired with deep forest and warm yellow. Maison Neue provides clean, approachable typography. The brand's visual system revolves around the capsule — it appears in photography, illustration, iconography, and as a recurring visual motif.

The Ritual design system is subscription-first, with components optimized for recurring purchase flows. The product page prioritizes ingredient transparency — each ingredient is clickable for sourcing details. The system uses generous whitespace and a restrained color palette to let product visuals and claims drive trust.
## Colors

| Token | Hex | Usage |
|-------|-----|-------|
| primary | #9dd3c1 | CTAs, links, emphasis |
| secondary | #1e3a3a | Highlight, tags, category cues |
| accent | #f7c35c | Promo badges, urgency signals |
| background | #fcfcf9 | Page background |
| surface | #ffffff | Cards, modals, sheet overlays |
| ink | #1c2a2a | Primary body text |
| ink-secondary | #6b7a76 | Secondary text, help text |
| border | #dbe4d9 | Dividers, input borders |
| success | #22c55e | Success states, confirmations |
| error | #ef4444 | Errors, destructive actions |

## Typography

The type system uses Maison Neue as the primary display face with GT America for body copy. The scale follows a 1.25 modular ratio. Display sizes are reserved for hero moments. Body sizes optimize for extended reading at standard distances.

Headlines tighten tracking at larger sizes and open up as scale decreases. Label size is reserved for button text and form inputs. All type sizes use rem units for accessibility scaling.

## Layout

A 12-column fluid grid with 20px gutters and a 1200px max-width container. Full-bleed sections handle hero and storytelling modules. Section spacing is 80px between major blocks and 120px for page-level transitions.

Product grids collapse from 3 columns (desktop) to 2 (tablet) to 1 (mobile). PDP layout uses a 60/40 image-to-content split on desktop, stacking vertically on smaller screens.

## Components

- **Navigation** — Sticky top bar with transparent-to-solid scroll transition; mega-nav on desktop, hamburger on mobile.
- **Product Card** — Image-first tile with hover zoom, quick-add, and wishlist favorite toggle.
- **Button** — Three tiers: filled primary, outline secondary, text-only tertiary.
- **Input** — Rounded fields with floating labels and real-time inline validation.
- **Accordion** — Used for product specs and FAQ; smooth CSS height transitions.
- **Carousel** — Product image gallery with gesture swipe, dot indicators, and pinch-to-zoom.
- **Toast** — Auto-dismiss notifications for cart interactions and form submissions.
- **Modal** — Overlay for quick-view, size guides, and authentication flows.

## Do's and Don'ts

- DO lead with product photography over decorative illustration.
- DO maintain consistent spacing rhythm across all viewports.
- DO use the primary color sparingly for maximum impact.
- DON'T introduce unapproved accent colors into the system.
- DON'T overlay text on busy imagery without scrim or backdrop.
- DON'T break the grid without a justified layout reason.
- DO ensure all touch targets meet 44px minimum sizing.
- DON'T animate content that affects layout without will-change hints.

## Responsive Behavior

- **Desktop (1200px+)** — 12 columns, multi-row grids, sticky PDP sidebar, mega-nav visible.
- **Tablet (768-1199px)** — 8 columns, 2-3 column product grids, collapsed navigation.
- **Mobile (0-767px)** — 4 columns, single-column layouts, bottom tab bar, stacked PDP.

Mobile headlines reduce one step in size. All carousels become swipeable horizontal scrolls. Images use srcset with density descriptors. Minimum tap target is 44px.

## Known Gaps

- Proprietary font licensing may prevent self-hosting; verify web font licensing per market.
- Dark mode token values are provisional pending contrast audit against WCAG 2.1 AA.
- Animation easing curves are not yet standardized into a single timing function map.
- Color roles for disabled/interactive states need definition beyond the base palette.
