---
name: Tesla
version: beta
description: >
  Tesla's design system embodies minimalism, engineering precision, and futuristic
  clarity. Every pixel serves the mission of accelerating the world's transition
  to sustainable energy.
colors:
  primary: "#E82127"
  secondary: "#000000"
  accent: "#4D4D4D"
  background: "#FFFFFF"
  surface: "#F5F5F5"
  ink: "#171A20"
  ink-secondary: "#5C5E62"
  border: "#E2E3E4"
  success: "#12B76A"
  error: "#E82127"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "Gotham"
    fontSize: 72px
    fontWeight: 300
    lineHeight: 1.0
    letterSpacing: -0.03em
  display-lg:
    fontFamily: "Gotham"
    fontSize: 56px
    fontWeight: 300
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Gotham"
    fontSize: 44px
    fontWeight: 300
    lineHeight: 1.1
    letterSpacing: -0.02em
  h1:
    fontFamily: "Gotham"
    fontSize: 36px
    fontWeight: 400
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Gotham"
    fontSize: 28px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Gotham"
    fontSize: 22px
    fontWeight: 500
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Gotham"
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0.01em
  body-lg:
    fontFamily: "Gotham"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  body:
    fontFamily: "Gotham"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  body-sm:
    fontFamily: "Gotham"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.01em
  caption:
    fontFamily: "Gotham"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.02em
  label:
    fontFamily: "Gotham"
    fontSize: 14px
    fontWeight: 500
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

Tesla's design language strips away everything unnecessary. The system mirrors the product philosophy: clean lines, minimal ornamentation, and intuitive interaction. Large imagery does the heavy lifting, with typography and color playing supporting roles. Every interface feels like an extension of the vehicle itself — calm, capable, and forward-looking.

The design system covers the Tesla website, mobile app, vehicle touchscreen UI, and energy product interfaces. It prioritizes readability at a glance, especially for driving contexts where attention is divided.

## Colors

Red `#E82127` is the signature brand color, used as a restrained accent for calls to action and the iconic Tesla badge. Black `#000000` provides dramatic contrast in hero sections and the app's dark mode. The palette is intentionally narrow — grays from `#F5F5F5` to `#5C5E62` create subtle hierarchy without introducing decorative color. White space is treated as a design element.

## Typography

Gotham is the brand typeface, used in a lighter weight range than most automotive brands. Display sizes drop to `300` weight for an airy, premium feel. Body text stays at `400` weight with slightly looser letter spacing for legibility on vehicle screens. The system avoids condensed or bold weights in UI to maintain a calm tone.

## Layout

A 12-column grid with `32px` gutters creates spacious product pages. Vehicle configurators use full-bleed imagery with overlaid text at defined safe zones. The mobile app employs a bottom-navigation layout with card-based content. Generous padding — minimum `24px` on all viewport edges — prevents content from feeling cramped.

## Components

Key components include the Hero (full-bleed image with overlaid headline and CTA), Configurator (stepped flow with 3D model viewer), SpecCard (icon + metric for range, speed, power), Navigation (sticky top bar on web, bottom tab bar in app), and the Media Viewer (gallery with pinch-to-zoom on touch devices).

## Do's and Don'ts

Do use full-bleed imagery wherever possible. Don't layer text directly on complex image areas without a gradient overlay. Do reserve red exclusively for the Tesla badge and primary CTAs. Don't use secondary colors decoratively. Do keep touch targets at minimum `44px` for in-vehicle interfaces. Don't animate non-essential elements while driving.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The vehicle configurator reflows from side-by-side (desktop) to stacked (mobile). Product pages shift from multi-column spec grids to single-column lists below `768px`. The mobile app is designed iPhone-first, with tablet layouts using adaptive split views.

## Known Gaps

The system lacks comprehensive dark mode tokens for the website (the app is dark-only). Component documentation for the in-vehicle touchscreen UI is incomplete. Accessibility contrast ratios on image-overlaid text need validation. Print and email stylesheets are not maintained.
