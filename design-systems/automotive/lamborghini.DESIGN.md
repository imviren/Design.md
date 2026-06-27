---
name: Lamborghini
version: beta
description: >
  Lamborghini's design system channels the brand's bold, avant-garde aesthetic.
  The black-and-yellow palette reflects the raging bull's heritage, creating
  digital interfaces as dramatic as the cars themselves.
colors:
  primary: "#FFD700"
  secondary: "#000000"
  accent: "#1A1A1A"
  background: "#000000"
  surface: "#1A1A1A"
  ink: "#FFFFFF"
  ink-secondary: "#8A8A8A"
  border: "#333333"
  success: "#2E8B57"
  error: "#FF2800"
  warning: "#FFD700"
typography:
  display-xl:
    fontFamily: "Lamborghini Sans"
    fontSize: 84px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Lamborghini Sans"
    fontSize: 64px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Lamborghini Sans"
    fontSize: 50px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Lamborghini Sans"
    fontSize: 38px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Lamborghini Sans"
    fontSize: 30px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Lamborghini Sans"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Lamborghini Sans"
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "Lamborghini Sans"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  body:
    fontFamily: "Lamborghini Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0.01em
  body-sm:
    fontFamily: "Lamborghini Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.01em
  caption:
    fontFamily: "Lamborghini Sans"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.02em
  label:
    fontFamily: "Lamborghini Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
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
---

## Overview

Lamborghini's design language is unapologetically bold. The dark-first interface with striking yellow accents mirrors the brand's dramatic styling language. Sharp angles, geometric layouts, and high-contrast typography create a digital environment that feels as aggressive and exclusive as a V12 engine.

The system powers Lamborghini.com, the Lamborghini Unica app, the Lamborghini Infotainment System (LIS), the Car Configurator, and the Lamborghini Squadra Corse motorsport portal. The brand targets ultra-luxury buyers who expect digital experiences as extreme as their vehicles.

## Colors

Yellow `#FFD700` is the iconic Lamborghini color — the bull shield, the accents, the brand's energy. Black `#000000` provides the dramatic dark foundation. The palette is intentionally high-contrast: yellow on black for maximum visual impact. The system uses a true dark theme as default, with light theme as a secondary option for the website only.

## Typography

Lamborghini Sans is a custom typeface with distinctive geometric angles that echo the vehicles' design. Display sizes are the largest in automotive (`84px`), using bold `700` weight for maximum impact. Labels are uppercased with wide `0.05em` tracking. The type system is designed for drama, not subtlety.

## Layout

A 12-column grid with `32px` gutters. The website uses full-bleed, high-contrast hero sections with vehicles emerging from dark backgrounds. The configurator uses a full-screen 3D view with a floating bottom panel. Content max-width is `1280px`. The system uses sharp 45-degree angle cutouts as a recurring design motif.

## Components

Key components include the AventadorHero (full-screen vehicle reveal with dramatic lighting), ConfiguratorAdPersonam (full 3D customization with exclusive Ad Personam options), YpsilonDivider (a design element using the signature Y-shape motif from the Taillight), UnicaDashboard (owner portal with vehicle telemetry and concierge), and the StradaCorsa (driving mode selector inspired by the steering wheel).

## Do's and Don'ts

Do use yellow as the primary brand color on every interface. Don't mute or tone down the yellow — it must be full saturation `#FFD700`. Do feature the raging bull logo prominently. Don't use rounded corners on UI elements that reference the brand's angular design language. Do use black backgrounds as the default. Don't place yellow text on white backgrounds — it fails readability.

## Responsive Behavior

Breakpoints at `1280px`, `1024px`, `768px`, and `480px`. The configurator shifts from full-screen 3D with floating panel to full-screen 3D with collapsed controls. The Unica app uses a dark interface inspired by the instrument cluster. Vehicle galleries use a full-bleed swipe layout on mobile. The website's dramatic hero sections reduce in height while maintaining impact.

## Known Gaps

The LIS infotainment system uses a different design language optimized for in-vehicle use. The Lamborghini Unica app has regional feature gaps. The configurator's real-time 3D rendering is demanding on mobile devices. Accessibility of the yellow-on-black text combination needs WCAG AA compliance review for smaller text sizes.
