---
name: The Pudding
version: beta
description: >
  The Pudding's design system powers data-driven visual essays that explain
  culture through interactive storytelling. The system prioritizes narrative
  data visualization and immersive scrolling experiences.
colors:
  primary: "#000000"
  secondary: "#FFFFFF"
  accent: "#FF0090"
  background: "#FFFFFF"
  surface: "#F5F5F5"
  ink: "#1A1A1A"
  ink-secondary: "#7A7A7A"
  border: "#E0E0E0"
  success: "#2E8B57"
  error: "#FF0090"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "GT America"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "GT America"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  display:
    fontFamily: "GT America"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h1:
    fontFamily: "GT America"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.01em
  h2:
    fontFamily: "GT America"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h3:
    fontFamily: "GT America"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: 0em
  h4:
    fontFamily: "GT America"
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.35
    letterSpacing: 0em
  body-lg:
    fontFamily: "GT America"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  body:
    fontFamily: "GT America"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0.01em
  body-sm:
    fontFamily: "GT America"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  caption:
    fontFamily: "GT America"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.02em
  label:
    fontFamily: "GT America"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.02em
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
---

## Overview

The Pudding's design language is built around data-driven storytelling. Each essay is a custom interactive experience where data visualizations, illustrations, and narrative text blend into a seamless scrolling narrative. The system provides a consistent structural foundation while giving each essay creative freedom.

The design system powers The Pudding website and individual essay pages. Each essay is a unique visual creation, but they share a common typographic system, color palette constraints, and scroll-based interaction patterns.

## Colors

Black `#000000` and white `#FFFFFF` form the base. Hot pink `#FF0090` provides a distinctive accent used in the logo, data highlights, and navigational elements. Each essay can introduce its own palette for data visualization, but the core brand stays black, white, and pink.

## Typography

GT America is the primary typeface — a versatile geometric sans-serif. Body text uses `400` weight with generous `1.6` line-height for readability. The type system is designed for both long-form narrative reading and data annotation. Display sizes are used for essay titles and section headers.

## Layout

Essays use a single-column narrative layout with `680px` reading width. Data visualizations and illustrations can break out to full-bleed or custom widths. Scrollytelling patterns are the primary interaction model — text triggers chart updates as the reader scrolls.

## Components

Core components include ScrollyContainer (text column with trigger points for data updates), DataViz (custom charts using D3.js or Observable), IllustrationBlock (full-bleed or inset artwork), Footnote (annotated source links with hover preview), and the EssayNavigation (progress bar with section titles).

## Do's and Don'ts

Do use scrollytelling as the primary narrative pattern. Don't lock data visualizations behind click interactions — use scroll. Do cite sources with links in every visualization. Don't use arbitrary colors without meaning — every color in a chart should represent data. Do support both light and dark themes for data visualization. Don't use flash or auto-playing animations that could be disorienting.

## Responsive Behavior

Essays are designed mobile-first. The reading column collapses to full viewport width on mobile. Data visualizations adapt from full-width (desktop) to scrollable or simplified (mobile). Scrollytelling patterns work across all screen sizes with adjusted trigger points.

## Known Gaps

Each essay is a custom build — there's no standardized template system. This means each project requires significant development time. The design system documentation is informal. Accessibility of custom D3 visualizations varies by essay. Archival support for older essays that use different technology stacks is inconsistent.
