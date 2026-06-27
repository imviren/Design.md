---
name: Glossier
version: beta
description: >
  Millennial-pink, editorial-minimalist beauty brand built on dewy, fresh-faced authenticity.
colors:
  primary: "#ffe5e8"
  secondary: "#000000"
  accent: "#f4aba6"
  background: "#ffffff"
  surface: "#fafafa"
  ink: "#1a1a1a"
  ink-secondary: "#6b6b6b"
  border: "#e8e8e8"
  success: "#22c55e"
  error: "#ef4444"
typography:
  display-xl:
    fontFamily: "Tiempos Text"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Tiempos Text"
    fontSize: 56px
    fontWeight: 650
    lineHeight: 1.06
    letterSpacing: -0.018em
  display:
    fontFamily: "Tiempos Text"
    fontSize: 44px
    fontWeight: 600
    lineHeight: 1.08
    letterSpacing: -0.014em
  h1:
    fontFamily: "Tiempos Text"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: -0.008em
  h2:
    fontFamily: "Tiempos Text"
    fontSize: 30px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.004em
  h3:
    fontFamily: "Tiempos Text"
    fontSize: 24px
    fontWeight: 550
    lineHeight: 1.2
    letterSpacing: 0em
  h4:
    fontFamily: "Suisse Works"
    fontSize: 20px
    fontWeight: 500
    lineHeight: 1.25
    letterSpacing: 0em
  body-lg:
    fontFamily: "Suisse Works"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: -0.01em
  body:
    fontFamily: "Suisse Works"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0em
  body-sm:
    fontFamily: "Suisse Works"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  caption:
    fontFamily: "Suisse Works"
    fontSize: 11px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.04em
  label:
    fontFamily: "Suisse Works"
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

Glossier pioneered the "skin first, makeup second" movement with a brand identity that feels like a direct message from your coolest friend. The visual language is unabashedly pink, soft-focus, and editorial — borrowing from the aesthetic of independent magazines and Tumblr-era authenticity rather than traditional beauty advertising. Every touchpoint, from packaging to Instagram, reinforces the idea that beauty should be fun, personal, and imperfect.

The typography leans on heritage serifs like Tiempos Text alongside the proprietary Suisse Works, creating a tension between old-world luxury and modern directness. Photography is dewy, natural-light, and often user-generated, with a deliberate lack of retouching. The palette orbits around Glossier Pink as a brand-owned color, supported by clean whites and statement-making black accents.

The Glossier design system is intentionally minimal — few components, generous whitespace, and a heavy reliance on typographic hierarchy. The store experience mirrors the website: clean, gallery-like, and designed for discovery rather than hard-selling.
## Colors

| Token | Hex | Usage |
|-------|-----|-------|
| primary | #ffe5e8 | CTAs, links, emphasis |
| secondary | #000000 | Highlight, tags, category cues |
| accent | #f4aba6 | Promo badges, urgency signals |
| background | #ffffff | Page background |
| surface | #fafafa | Cards, modals, sheet overlays |
| ink | #1a1a1a | Primary body text |
| ink-secondary | #6b6b6b | Secondary text, help text |
| border | #e8e8e8 | Dividers, input borders |
| success | #22c55e | Success states, confirmations |
| error | #ef4444 | Errors, destructive actions |

## Typography

The type system uses Tiempos Text as the primary display face with Suisse Works for body copy. The scale follows a 1.25 modular ratio. Display sizes are reserved for hero moments. Body sizes optimize for extended reading at standard distances.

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
