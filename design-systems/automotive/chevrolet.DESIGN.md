---
name: Chevrolet
version: beta
description: >
  Chevrolet's design system embodies "Find New Roads" with a bold gold-and-red
  palette. The interface serves America's most diverse vehicle lineup from
  Silverado trucks to Corvette sports cars to Bolt EVs.
colors:
  primary: "#CD1030"
  secondary: "#FFCD00"
  accent: "#1A1A1A"
  background: "#FFFFFF"
  surface: "#F8F8F8"
  ink: "#1A1A1A"
  ink-secondary: "#7A7A7A"
  border: "#E0E0E0"
  success: "#2E8B57"
  error: "#CD1030"
  warning: "#FFCD00"
typography:
  display-xl:
    fontFamily: "Chevrolet Type"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Chevrolet Type"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Chevrolet Type"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Chevrolet Type"
    fontSize: 34px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Chevrolet Type"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Chevrolet Type"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Chevrolet Type"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "Chevrolet Type"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  body:
    fontFamily: "Chevrolet Type"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0.01em
  body-sm:
    fontFamily: "Chevrolet Type"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.01em
  caption:
    fontFamily: "Chevrolet Type"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.02em
  label:
    fontFamily: "Chevrolet Type"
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

Chevrolet's design language captures the brand's diverse identity — from the workhorse Silverado to the iconic Corvette to the pioneering Bolt EV. The gold-and-red bowtie palette communicates energy and confidence across the broadest lineup in the automotive industry.

The system powers Chevrolet.com, the myChevrolet app, the Chevrolet Infotainment 3 system, the Corvette configurator, and the Chevy Truck capability portal. It must serve truck buyers, sports car enthusiasts, and EV adopters with equal authenticity.

## Colors

Red `#CD1030` is the primary Chevrolet color, used for the bowtie logo, sport models, and primary CTAs. Gold `#FFCD00` provides a distinctive secondary that references the full-color bowtie emblem. The neutral palette is clean and straightforward. The system uses darker treatments for the Corvette and performance models.

## Typography

Chevrolet Type is the brand's custom typeface family. The system uses `700` weight for model names and headlines. Body text at `400` weight with `1.45` line-height. The type scale is designed for versatility across Chevy's diverse product range.

## Layout

A 12-column grid with `24px` gutters. Truck pages use bold imagery with towing/hauling specs. Corvette pages use dramatic, sporty layouts with dark backgrounds. EV pages emphasize range, charging, and sustainability features. Content max-width is `1200px`. The configurator uses a step-based flow with the bowtie as a progress marker.

## Components

Core components include the TruckCapability (towing capacity visualization with trailer profile), CorvetteBuilder (visual configurator with engine sound preview), myChevroletApp (remote start, vehicle health, and dealer service scheduling), Infotainment3 (touchscreen UI with smartphone integration), and the BoltRange (EV range calculator with driving conditions and climate effects).

## Do's and Don'ts

Do feature the gold bowtie as the primary brand identifier. Don't use gold as an interactive color — reserve it for the brand identity. Do show truck capability specs (towing, payload) in bold visual formats. Don't use Corvette styling for truck pages or vice versa. Do highlight the unique features of each model line distinctly. Don't hide the fact that a model is available in multiple body styles.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The Corvette configurator uses a full-screen layout on desktop, optimized for the visual experience. Truck capability pages use a wide format on desktop. myChevrolet is mobile-first with a dark interface option. Vehicle galleries shift from grid to single-image swipe on mobile.

## Known Gaps

GMC uses a different design system within GM's brand portfolio. The Corvette configurator uses unique components not shared with other Chevy models. The myChevrolet app has Inconsistent feature availability across model years. Dark mode is not consistently implemented.
