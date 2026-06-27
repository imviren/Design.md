---
name: BMW
version: beta
description: >
  BMW's design system expresses the brand's "Sheer Driving Pleasure" philosophy
  through precision engineering aesthetics. The kidney-grille blue and clean
  typography create a premium, performance-oriented digital experience.
colors:
  primary: "#0066B1"
  secondary: "#FFFFFF"
  accent: "#E6F0FA"
  background: "#FFFFFF"
  surface: "#F8F8F8"
  ink: "#1A1A1A"
  ink-secondary: "#6B6B6B"
  border: "#E0E0E0"
  success: "#2E8B57"
  error: "#C62828"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "BMW Type"
    fontSize: 76px
    fontWeight: 300
    lineHeight: 1.0
    letterSpacing: -0.03em
  display-lg:
    fontFamily: "BMW Type"
    fontSize: 58px
    fontWeight: 300
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "BMW Type"
    fontSize: 44px
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: -0.02em
  h1:
    fontFamily: "BMW Type"
    fontSize: 34px
    fontWeight: 400
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "BMW Type"
    fontSize: 26px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "BMW Type"
    fontSize: 20px
    fontWeight: 500
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "BMW Type"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "BMW Type"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  body:
    fontFamily: "BMW Type"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0.01em
  body-sm:
    fontFamily: "BMW Type"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.01em
  caption:
    fontFamily: "BMW Type"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.02em
  label:
    fontFamily: "BMW Type"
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

BMW's digital design language mirrors the precision of its vehicles. Clean lines, generous whitespace, and a restrained blue palette create an interface that feels premium without being flashy. Large hero imagery does the heavy lifting — product pages let the car speak through full-bleed photography with minimal text overlay.

The system powers the BMW website, My BMW mobile app, BMW iDrive in-vehicle infotainment, and the BMW Configurator. It must deliver a consistent brand experience from the first website visit through years of vehicle ownership.

## Colors

The signature BMW blue `#0066B1` is used sparingly — primarily for the brand logo, select CTAs, and the iconic kidney grille highlight. The palette is intentionally neutral beyond the blue, with clean whites and grays letting the vehicle imagery provide all the color. The system uses a warm-white surface `#F8F8F8` for a premium paper-like feel.

## Typography

BMW Type is a custom corporate font with clean geometric forms. The system prefers lighter weights (`300-400`) for a sophisticated, airy feel. Display sizes at `76px` with tight tracking create impact in hero sections. Body text stays at `400` weight with slightly increased letter spacing for a premium editorial quality.

## Layout

A 12-column grid with generous `32px` gutters creates spacious, editorial-quality layouts. Vehicle detail pages use a full-bleed hero with floating text overlay. The configurator uses a two-panel layout: 3D model on the left, options on the right. Content max-width is `1280px` with minimum `48px` side padding. The system uses `24px` card padding.

## Components

Key components include VehicleHero (full-bleed 360° image carousel with spec overlay), Configurator (3D model viewer with real-time option toggles), ModelSelector (horizontal card scroll with model hierarchy), MyBMWCard (vehicle status with range, fuel level, and service alerts), and the ChargeMap (EV charging stations with route planning for electric models).

## Do's and Don'ts

Do use full-bleed vehicle imagery as the primary visual element on every product page. Don't place text directly on complex image areas without a gradient overlay. Do show the model hierarchy clearly — 3 Series, 5 Series, 7 Series — with visual differentiation. Don't use the BMW blue for non-brand decorative elements. Do support 360° vehicle views in the configurator. Don't animate the configurator 3D model automatically.

## Responsive Behavior

Breakpoints at `1280px`, `1024px`, `768px`, and `480px`. The configurator collapses from side-by-side to stacked below `1024px`. Vehicle detail pages reflow from full-width hero to letterboxed on mobile. The MyBMW app uses a bottom tab bar with a vehicle dashboard as the home screen. Model selector shifts from horizontal scroll to vertical card list on mobile.

## Known Gaps

The iDrive in-vehicle system uses a different design language optimized for rotary controller interaction — not fully aligned with the mobile/web system. My BMW app features vary significantly by market and vehicle model. Dark mode is inconsistently applied across the website. Accessibility of the 3D configurator for keyboard-only users is limited.
