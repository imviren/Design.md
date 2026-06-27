---
name: Ferrari
version: beta
description: >
  Ferrari's design system captures the passion, speed, and exclusivity of the
  Prancing Horse. The iconic red-and-yellow palette creates digital interfaces
  that are as emotional as the cars themselves.
colors:
  primary: "#FF2800"
  secondary: "#FFD700"
  accent: "#1A1A1A"
  background: "#FFFFFF"
  surface: "#F5F0F0"
  ink: "#1A1A1A"
  ink-secondary: "#7A7A7A"
  border: "#E0D5D5"
  success: "#2E8B57"
  error: "#FF2800"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "Ferrari Sans"
    fontSize: 80px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Ferrari Sans"
    fontSize: 60px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Ferrari Sans"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Ferrari Sans"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Ferrari Sans"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Ferrari Sans"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Ferrari Sans"
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "Ferrari Sans"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  body:
    fontFamily: "Ferrari Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0.01em
  body-sm:
    fontFamily: "Ferrari Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.01em
  caption:
    fontFamily: "Ferrari Sans"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.02em
  label:
    fontFamily: "Ferrari Sans"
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

Ferrari's digital design language must match the emotional impact of the cars themselves. The signature Rosso Corsa red dominates the palette, supported by gold accents that reference the Prancing Horse shield. Every interface element is designed to feel exclusive, performance-oriented, and unmistakably Italian.

The system covers Ferrari.com, the My Ferrari app, the Ferrari infotainment system, the Car Configurator, and the Ferrari F1 Club platform. It serves a discerning clientele who expect digital experiences as refined as their vehicles.

## Colors

Rosso Corsa red `#FF2800` is the undisputed hero — it's the color of Ferrari. Gold `#FFD700` serves as a noble secondary, used for the shield background, select accents, and the Cavallino Rampante details. The neutral palette uses warm undertones (`#F5F0F0` surface) that complement the red. Black `#1A1A1A` provides contrast for typography and dark sections.

## Typography

Ferrari Sans is a custom typeface designed to feel both heritage and modern. The system uses bold weights extensively — `700` is standard for all headings, creating a confident, authoritative voice. Labels use uppercase with wide `0.05em` tracking for a luxury branding feel. Body text stays at `400` weight.

## Layout

A 12-column grid with `32px` gutters. The website uses full-bleed hero sections with dramatic vehicle reveals. The configurator uses a full-screen 3D viewer with an overlaid sidebar. Content max-width is `1280px`. The system uses generous padding — minimum `48px` around content edges. Section separators use the signature red line as a brand divider.

## Components

Key components include the CavallinoHero (Prancing Horse logo reveal with vehicle entry animation), ConfiguratorScuderia (full 3D customization with every trim and stitching option), ModelSelector (horizontal card scroll with model hierarchy and pricing), MyFerrariStatus (vehicle telemetry and service history), and the SF90Stradale (hybrid performance data visualization component).

## Do's and Don'ts

Do feature the Prancing Horse prominently on every page — it is the most valuable brand asset. Don't use red for interactive elements when the primary context is informational. Do show the model name in the classic Ferrari script typeface on vehicle pages. Don't crop the Prancing Horse from any edge of the viewport. Do use yellow as a performance accent, not as a primary action color. Don't use stock photography — only official Ferrari imagery.

## Responsive Behavior

Breakpoints at `1280px`, `1024px`, `768px`, and `480px`. The configurator's full-screen 3D view becomes even more dominant on mobile, with options as a slide-up panel. The My Ferrari app uses a dark interface inspired by the instrument cluster. Vehicle galleries shift from grid to cinematic single-image scroll on mobile.

## Known Gaps

The Ferrari infotainment system uses a design language that predates the current digital design system. The configurator's 3D rendering is not performant on all devices. The My Ferrari app availability varies by market. Accessibility of the red-on-white and white-on-red text combinations needs review against WCAG standards.
