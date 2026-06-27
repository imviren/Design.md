---
name: Hyundai
version: beta
description: >
  Hyundai's design system reflects the brand's dramatic transformation with
  "Progress for Humanity." The blue-accented, clean interface supports a rapidly
  evolving lineup from N performance cars to Ioniq electric vehicles.
colors:
  primary: "#00A2FF"
  secondary: "#000000"
  accent: "#E6F7FF"
  background: "#FFFFFF"
  surface: "#F8F8F8"
  ink: "#1A1A1A"
  ink-secondary: "#7A7A7A"
  border: "#E0E0E0"
  success: "#2E8B57"
  error: "#C62828"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "Hyundai Sans"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Hyundai Sans"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Hyundai Sans"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Hyundai Sans"
    fontSize: 34px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Hyundai Sans"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Hyundai Sans"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Hyundai Sans"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "Hyundai Sans"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  body:
    fontFamily: "Hyundai Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0.01em
  body-sm:
    fontFamily: "Hyundai Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.01em
  caption:
    fontFamily: "Hyundai Sans"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.02em
  label:
    fontFamily: "Hyundai Sans"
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

Hyundai's design system reflects the brand's rapid evolution from value-oriented to technology and design leader. The signature blue and clean aesthetic communicate innovation and sustainability, with dedicated visual languages for the Ioniq electric sub-brand and N performance line.

The system powers Hyundai.com, the BlueLink connected car platform, the Hyundai infotainment system, the Ioniq electric vehicle portal, and the N performance microsite. It serves a global audience with consistent brand experience.

## Colors

Bright blue `#00A2FF` is Hyundai's forward-looking brand color, used for the logo, EV accents, and primary CTAs. Black `#000000` provides contrast for navigation and sport model branding. The palette varies by sub-brand — Ioniq uses softer, more sustainable tones while N uses bolder, darker treatments.

## Typography

Hyundai Sans is the brand's custom typeface, designed for clarity and modern appeal. The system uses `700` weight for headlines and model names. Body text at `400` weight with `1.45` line-height. The type scale accommodates both luxury Genesis-level content and subcompact car information.

## Layout

A 12-column grid with `24px` gutters. Ioniq EV pages use clean, minimal layouts emphasizing range and sustainability. N performance pages use more dramatic, dark-themed layouts. Main Hyundai pages balance accessibility with modern design. Content max-width is `1200px`.

## Components

Core components include the IoniqRange (EV range visualization with driving mode impact), NMode (performance gauge cluster for N models), BlueLinkDashboard (remote start, climate control, vehicle location), EVCharging (charger locator with speed and availability), and the HyundaiSmartSense (safety feature visualization with radar overlay).

## Do's and Don'ts

Do use the Hyundai H logo as a consistent brand identifier. Don't confuse Hyundai, Ioniq, and Genesis — use distinct visual languages for each brand. Do show EV range and charging time prominently on electric vehicle pages. Don't use blue for N performance models — use darker, more aggressive colors. Do highlight Hyundai's warranty coverage as a brand differentiator. Don't use pixelated or low-resolution vehicle imagery.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. Ioniq pages use generous whitespace that translates well to mobile. N pages use full-bleed imagery at all sizes. BlueLink is mobile-first with a clean dashboard. Vehicle galleries shift from grid to single-image swipe on mobile.

## Known Gaps

Genesis uses a completely separate design system with luxury-focused branding. The Ioniq sub-brand design language is still evolving and has inconsistencies. N performance components are not fully reconciled with the main brand system. Dark mode support varies across products.
