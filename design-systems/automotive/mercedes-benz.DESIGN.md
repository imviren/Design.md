---
name: Mercedes-Benz
version: beta
description: >
  Mercedes-Benz's design system embodies "The Best or Nothing" with a
  sophisticated, luxury-first digital experience. The silver-and-blue palette
  reflects the brand's heritage of automotive excellence.
colors:
  primary: "#00B2FF"
  secondary: "#000000"
  accent: "#E6F7FF"
  background: "#FFFFFF"
  surface: "#F5F5F5"
  ink: "#1A1A1A"
  ink-secondary: "#7A7A7A"
  border: "#E0E0E0"
  success: "#008A45"
  error: "#C62828"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "Corporate A"
    fontSize: 74px
    fontWeight: 300
    lineHeight: 1.0
    letterSpacing: -0.03em
  display-lg:
    fontFamily: "Corporate A"
    fontSize: 56px
    fontWeight: 300
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Corporate A"
    fontSize: 44px
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: -0.02em
  h1:
    fontFamily: "Corporate A"
    fontSize: 34px
    fontWeight: 400
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Corporate A"
    fontSize: 26px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Corporate A"
    fontSize: 20px
    fontWeight: 500
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Corporate A"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "Corporate A"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0.01em
  body:
    fontFamily: "Corporate A"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  body-sm:
    fontFamily: "Corporate A"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.01em
  caption:
    fontFamily: "Corporate A"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.02em
  label:
    fontFamily: "Corporate A"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: 0.03em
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

Mercedes-Benz's digital design language reflects the brand's commitment to luxury and engineering excellence. The interface uses generous whitespace, refined typography, and a restrained blue accent to create a premium digital environment that complements the vehicle experience.

The system powers the Mercedes-Benz website, Mercedes me app (remote services and vehicle management), MBUX in-vehicle infotainment system, and the online configurator. It must deliver a seamless brand experience across the entire customer journey from research to ownership.

## Colors

The bright blue `#00B2FF` is the brand's digital accent color, used sparingly for interactive elements and highlights against the predominantly neutral palette. True black `#000000` provides dramatic contrast in hero sections and the MBUX dark interface. The neutral scale uses warm-toned whites and grays that feel substantial and premium.

## Typography

Corporate A is the exclusive Mercedes-Benz typeface, designed specifically for the brand's communications. The system uses lighter weight variants — `300` for display sizes and `400` for body — creating an airy, elegant typographic voice. Letter spacing is slightly wider than typical automotive brands, enhancing readability.

## Layout

A 12-column grid with generous `40px` gutters creates an editorial, spacious layout. The website uses full-bleed imagery with floating text blocks. The configurator employs a two-panel layout: vehicle visualization (dominant) and option selection (sidebar). Content max-width is `1280px` with minimum `48px` side padding.

## Components

Key components include the ModelHero (full-screen vehicle reveal with spec animation), MBUXInterface (in-vehicle card-based UI for infotainment), ConfiguratorPanel (step-by-step option selection with live 3D preview), MeDashboard (vehicle status with remote functions), and the ChargePlanner (EV route optimization with charging stops for EQ models).

## Do's and Don'ts

Do use the star logo as a brand anchor on every page. Don't overuse the blue accent — it should feel like a highlight, not a theme. Do show the full model name and trim level on every vehicle page. Don't use images of vehicles without the Mercedes star visible. Do support both touch and rotary controller interaction patterns. Don't animate the configurator without user interaction.

## Responsive Behavior

Breakpoints at `1280px`, `1024px`, `768px`, and `480px`. The configurator collapses from two-panel to single-column below `1024px`. The website hero scales from full-screen (desktop) to reduced height (mobile). The Mercedes me app is mobile-first with a bottom tab bar. Vehicle detail pages reorganize from side-by-side specs to vertical list on mobile.

## Known Gaps

The MBUX in-vehicle system uses a separate design language optimized for glanceable driving interactions — not fully reconciled with the mobile/web system. Regional variations (US, EU, China) have diverging component implementations. Dark mode is implemented only in the MBUX system, not the website. The configurator's 3D viewer has limited accessibility support.
