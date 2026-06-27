---
name: Porsche
version: beta
description: >
  Porsche's design system translates the brand's motorsport heritage and luxury
  performance into a distinctive digital experience. The black-and-red palette
  with dynamic typography creates interfaces worthy of the crest.
colors:
  primary: "#000000"
  secondary: "#FFFFFF"
  accent: "#D50032"
  background: "#FFFFFF"
  surface: "#F5F5F5"
  ink: "#1A1A1A"
  ink-secondary: "#7A7A7A"
  border: "#E0E0E0"
  success: "#2E8B57"
  error: "#D50032"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "Porsche Next"
    fontSize: 80px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.03em
  display-lg:
    fontFamily: "Porsche Next"
    fontSize: 60px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Porsche Next"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  h1:
    fontFamily: "Porsche Next"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Porsche Next"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Porsche Next"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Porsche Next"
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "Porsche Next"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  body:
    fontFamily: "Porsche Next"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0.01em
  body-sm:
    fontFamily: "Porsche Next"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.01em
  caption:
    fontFamily: "Porsche Next"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.02em
  label:
    fontFamily: "Porsche Next"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.04em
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

Porsche's digital design language channels the emotional power of the brand. Bold typography, dramatic imagery, and restrained use of the signature red create interfaces that feel fast even when standing still. The system balances the brand's track heritage with modern luxury technology.

The design system powers Porsche.com, the My Porsche app, the Porsche Communication Management (PCM) infotainment system, the Car Configurator, and the Porsche Tequipment accessories portal.

## Colors

Black `#000000` dominates — it's the color of tires, tarmac, and purpose. White `#FFFFFF` provides crisp contrast. The signature Porsche red `#D50032` is used with extreme restraint: the crest, the start button, the brake calipers on the configurator, and select CTAs. The palette is deliberately minimal — any additional color would dilute the brand's intensity.

## Typography

Porsche Next is a custom typeface designed to feel both motorsport and luxury. The system uses bold weights extensively — `700` for displays and `600` for headings — creating an authoritative, performance-oriented voice. Labels are uppercased with wide `0.04em` tracking. Body text uses standard `400` weight for readability.

## Layout

A 12-column grid with `32px` gutters on desktop. The website uses full-bleed, full-height hero sections that create a dramatic reveal experience. The configurator uses the iconic three-quarter rear view as the default camera angle. Content max-width is `1280px`. The system uses generous section padding — typically `80px` top and bottom.

## Components

Key components include the HeroReveal (full-screen vehicle reveal with cinematic animation), Configurator3D (real-time rendering with 50+ exterior and interior options), ModelLineup (horizontal scroll with 911, Taycan, Cayenne, Macan, Panamera), SportChrono (performance timer component with lap tracking), and the PCMInterface (in-vehicle tile-based UI with Porsche-specific widgets).

## Do's and Don'ts

Do use the crest as a permanent brand presence — never remove it from the navigation. Don't use red for any interactive element that isn't performance-related. Do show the model designation in the classic Porsche font on every vehicle page. Don't use images of Porsches with the crest cropped or obscured. Do support the configurator's 360° view with touch/mouse drag. Don't auto-rotate the 3D model without user initiation.

## Responsive Behavior

Breakpoints at `1280px`, `1024px`, `768px`, and `480px`. The configurator switches from two-panel (3D view + sidebar) to full-screen 3D with overlay controls below `1024px`. Hero sections reduce height on mobile while preserving visual impact. The My Porsche app uses a driver-focused dark interface. PCM is optimized for both touch and rotary controller input.

## Known Gaps

The PCM infotainment system uses a separate design language from the mobile app — not all components have cross-platform parity. The configurator's real-time rendering is not available in all markets. Dark mode is standard in the app but not consistently applied on the website. Accessibility of the configurator's color and material selection needs improvement.
