---
name: Vercel
version: beta
description: >
  Vercel's design is minimal, monochromatic, and performance-obsessed, built around a distinctive black-and-white palette with a single accent.
colors:
  primary: "#000000"
  secondary: "#666666"
  accent: "#0070F3"
  background: "#FFFFFF"
  surface: "#FAFAFA"
  ink: "#000000"
  ink-secondary: "#666666"
  border: "#EAEAEA"
  success: "#0070F3"
  error: "#FF0000"
  warning: "#F5A623"
  info: "#0070F3"
typography:
  display-xl:
    fontFamily: "Inter"
    fontSize: 80px
    fontWeight: 700
    lineHeight: 0.95
    letterSpacing: -0.04em
  display-lg:
    fontFamily: "Inter"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.03em
  display-md:
    fontFamily: "Inter"
    fontSize: 40px
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: -0.025em
  display-sm:
    fontFamily: "Inter"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.02em
  text-xl:
    fontFamily: "Inter"
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: -0.01em
  text-lg:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: -0.01em
  text-base:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  text-sm:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-xs:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  mono:
    fontFamily: "JetBrains Mono, monospace"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  base: 16px
  lg: 24px
  xl: 32px
  xxl: 64px
rounded:
  none: 0px
  xs: 4px
  sm: 6px
  md: 8px
  lg: 12px
  xl: 16px
  full: 9999px
---

## Overview

Vercel's design philosophy is "make it fast and make it disappear." The interface is starkly minimal — black text on white backgrounds, generous whitespace, and an almost complete absence of color except for the signature Vercel blue accent. The brand conveys engineering precision, edge computing speed, and a developer-first ethos that prizes clarity over decoration.

The marketing site uses extreme typographic scale: 80px headlines with -0.04em letter-spacing create dramatic impact, while the product dashboard is restrained and functional. Geometric layouts, grid-aligned content, and an obsession with loading performance define every surface. Vercel pioneered the "black-and-white with one blue" aesthetic that many developer tools now emulate.

Dark mode in the dashboard inverts the palette: near-black backgrounds (#000 or #111) with white text and the same blue accent. The design language extends consistently from marketing pages to the Vercel CLI, creating a unified brand experience across surfaces.

## Colors

Vercel's palette is intentionally sparse. The primary "color" is black, with a single blue accent. Neutrals span a tight range from white to near-black.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Headings, primary text |
| Accent | {accent} | Links, interactive highlights, geometric flourishes |
| Background | {background} | Page backgrounds |
| Ink | {ink} | Body text |
| Border | {border} | Hairline dividers |
| Success | {success} | Deploy success states |

## Typography

Inter is the sole typeface across all surfaces, selected for its neutral personality and exceptional legibility at both massive display sizes and small UI labels. The marketing site uses 700 weight heavily, with near-unit line heights on display text to create density and impact. Body copy runs at 16px with 1.6 line-height for comfortable reading.

JetBrains Mono is used for code blocks and terminal output. The type scale is dramatic: display sizes jump from 80px to 56px to 40px, while UI text stays at 14px. This deliberate gulf between hero text and interface text creates visual hierarchy without relying on color.

## Layout

Marketing pages use a centered max-width layout (1280px) with full-width hero sections that occasionally break the grid. The dashboard uses a fluid sidebar-main layout with the sidebar at 240px. Content grids are 12-column with 24px gutters. Sections are separated by generous vertical spacing (80-120px).

## Components

Buttons default to black fills with white text. The accent blue is reserved for primary CTAs and links. Button height is 44px with {rounded} sm (6px). Ghost buttons exist but are rare.

Cards use white backgrounds with {border} strokes and no shadow. Deployment cards include status indicators (green for success, red for error). Hover states shift the border to {accent} blue.

The sidebar uses {surface} background with 48px items. Active states use a subtle {border} left-border indicator, never a colored background.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Use black and white as primary colors | Introduce additional brand colors |
| Center align marketing content | Use heavy shadows or gradients |
| Keep code examples prominent | Decorate screenshots with frames |
| Use extreme typographic scale | Clutter the header with links |
| Prioritize loading performance | Add autoplaying video or motion |

## Responsive Behavior

Below 1024px the sidebar collapses to a top navigation bar. Below 768px typography scales down proportionally (display-xl becomes 48px). Touch targets increase to 48px minimum on mobile. The deployment grid switches from 3-column to single-column below 640px.

## Known Gaps

Exact dark mode surface colors may vary (shades of #111 vs #000). The precise blue accent (#0070F3) is confirmed for marketing but may differ in dashboard. Animation curves and durations are not documented here.