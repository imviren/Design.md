---
name: MongoDB
version: beta
description: >
  MongoDB is a document database with a lush, nature-inspired green design system that communicates growth, reliability, and developer focus.
colors:
  primary: "#00ED64"
  secondary: "#001E2B"
  accent: "#00ED64"
  background: "#FFFFFF"
  surface: "#F0F6F4"
  ink: "#001E2B"
  ink-secondary: "#5C7C7A"
  border: "#D8E4E2"
  success: "#00ED64"
  error: "#DB3030"
  warning: "#F7B731"
  info: "#016BF8"
  dark-bg: "#001E2B"
  dark-surface: "#002A3A"
  dark-ink: "#E8F6F3"
  dark-ink-secondary: "#8CACA8"
  dark-border: "#003D52"
typography:
  display-xl:
    fontFamily: "Euclid Circular B, Inter, sans-serif"
    fontSize: 64px
    fontWeight: 600
    lineHeight: 1.0
    letterSpacing: -0.03em
  display-lg:
    fontFamily: "Euclid Circular B, Inter, sans-serif"
    fontSize: 48px
    fontWeight: 600
    lineHeight: 1.05
    letterSpacing: -0.025em
  display-md:
    fontFamily: "Euclid Circular B, Inter, sans-serif"
    fontSize: 36px
    fontWeight: 500
    lineHeight: 1.15
    letterSpacing: -0.02em
  display-sm:
    fontFamily: "Euclid Circular B, Inter, sans-serif"
    fontSize: 28px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: -0.015em
  text-xl:
    fontFamily: "Euclid Circular B, Inter, sans-serif"
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  text-lg:
    fontFamily: "Euclid Circular B, Inter, sans-serif"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  text-base:
    fontFamily: "Euclid Circular B, Inter, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  text-sm:
    fontFamily: "Euclid Circular B, Inter, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-xs:
    fontFamily: "Euclid Circular B, Inter, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0em
  mono:
    fontFamily: "Source Code Pro, monospace"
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

MongoDB's design language is anchored by the brand green (#00ED64) — a vibrant, almost neon emerald that appears in the iconic leaf logo and throughout the product. The color choice is intentional: green symbolizes growth, data as a living organism, and the organic document model that distinguishes MongoDB from rigid relational databases.

The design system uses Euclid Circular B, a geometric sans-serif, for its clean, modern aesthetic. The deep teal-dark (#001E2B) backgrounds in the dark theme create a lush, immersive feel unique in the database space. The interface feels premium and polished, from the animated leaf logo to the carefully crafted documentation pages.

MongoDB's documentation is considered industry-leading. It uses a clean three-column layout with excellent typography, searchable navigation, and embedded live examples. The docs design language is distinct from but consistent with the marketing site, using the same green accent and typography system.

## Colors

The green palette is supported by deep teals and warm whites. Dark mode is well-implemented and popular.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Brand mark, CTAs, links |
| Secondary | {secondary} | Dark backgrounds, headings |
| Background | {background} | Light mode pages |
| Surface | {surface} | Cards, code block surfaces |
| Dark BG | {dark-bg} | Dark mode primary |
| Dark Surface | {dark-surface} | Dark mode cards |
| Ink | {ink} | Body text |
| Border | {border} | Dividers |

## Typography

Euclid Circular B is MongoDB's brand typeface, used for all headings and body text. It's a geometric sans-serif similar to Circular but with distinct character shapes. Display sizes range from 28px to 64px. Body text is 16px with 1.6 line-height.

Code uses Source Code Pro at 14px, a change from the more common JetBrains Mono. The documentation and product use consistent font stacks across all surfaces.

## Layout

The marketing site uses a centered 12-column grid at 1280px max-width. Full-width hero sections feature the leaf logo animation. Feature sections use alternating image-text layouts.

Documentation uses a three-column layout: 300px sidebar (collapsible), fluid content (820px max), and 240px right TOC. The sidebar has search and categorized navigation.

MongoDB Atlas (cloud product) uses a sidebar-main layout with a dark sidebar and light main content area. The sidebar uses {dark-bg} with {primary} green active indicators.

## Components

The MongoDB leaf logo is a signature animated component — a stylized green leaf that grows from a seed to a full leaf on hover. The animation is smooth and organic, using CSS transforms and SVG paths.

Buttons use {primary} green fill for primary CTAs. Button height is 44px with {rounded} sm (6px). Green buttons have white text. Secondary buttons are outline style with {border} stroke.

Cards use white backgrounds with {border} stroke and {rounded} lg (12px). Hover states include a subtle shadow lift (0 8px 24px rgba(0,0,0,0.08)). Feature cards often include an icon and headline.

Code blocks use {surface} background in light mode, {dark-surface} in dark mode, with Source Code Pro rendering. Syntax highlighting uses a green-accented theme matching the brand.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Use green as the primary brand color | Use green for destructive actions |
| Lead with the leaf logo in brand moments | Overuse the logo animation |
| Support dark mode as a first-class experience | Make dark mode feel secondary |
| Keep documentation clean and readable | Sacrifice documentation UX for marketing |
| Use Euclid Circular B for brand consistency | Fall back to system fonts unnecessarily |

## Responsive Behavior

Below 1024px the documentation TOC hides and sidebar becomes overlay. Below 768px marketing layouts stack. MongoDB Atlas becomes a single-column layout on mobile. The leaf animation reduces to static on devices that prefer reduced motion.

## Known Gaps

Euclid Circular B weight mapping is approximate. The exact green may vary between marketing (#00ED64) and Atlas product. Documentation syntax theme colors are not documented. Some Atlas Cloud UI elements may use different token values.