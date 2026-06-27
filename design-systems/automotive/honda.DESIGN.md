---
name: Honda
version: beta
description: >
  Honda's design system expresses the brand's engineering heritage and
  "Power of Dreams" philosophy. The red-accented clean interface serves
  a diverse lineup from Civic to NSX to lawn equipment.
colors:
  primary: "#C60101"
  secondary: "#000000"
  accent: "#FEF0F0"
  background: "#FFFFFF"
  surface: "#F8F8F8"
  ink: "#1A1A1A"
  ink-secondary: "#7A7A7A"
  border: "#E0E0E0"
  success: "#2E8B57"
  error: "#C60101"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "Honda Sans"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Honda Sans"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Honda Sans"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Honda Sans"
    fontSize: 34px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Honda Sans"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Honda Sans"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Honda Sans"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "Honda Sans"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  body:
    fontFamily: "Honda Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0.01em
  body-sm:
    fontFamily: "Honda Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.01em
  caption:
    fontFamily: "Honda Sans"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.02em
  label:
    fontFamily: "Honda Sans"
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

Honda's design system reflects the brand's reputation for engineering excellence and accessible performance. The clean, red-accented interface serves everyone from Civic daily drivers to NSX collectors to Pioneer lawn equipment buyers. The system balances youthful energy with the trustworthiness of a brand that has built millions of reliable vehicles.

The design system covers Honda.com, the HondaLink app, the Honda infotainment system, the powersports portal (motorcycles, ATVs, marine), and Honda Financial Services. It must accommodate Honda's unusually diverse product portfolio.

## Colors

Honda red `#C60101` is one of the most recognizable brand colors in the world, used for the logo, Type-R and sport model accents, and primary CTAs. The neutral palette is clean and functional — `#F8F8F8` surfaces with `#E0E0E0` borders. Light red `#FEF0F0` fills information backgrounds. The palette is designed for clarity and recognition at scale.

## Typography

Honda Sans is a custom geometric sans-serif typeface. The system uses `700` weight for model names and headlines, reflecting the brand's confident engineering voice. Body text at `400` weight stays approachable. The typeface includes optimized characters for displaying horsepower, torque, and displacement figures.

## Layout

A 12-column grid with `24px` gutters. Vehicle pages use a hero image with the model name and starting price. The sports models (Type-R, Si) use more dramatic, dark-themed layouts. Power equipment pages use a different visual hierarchy focused on utility features. Content max-width is `1200px`.

## Components

Core components include the ModelCard (vehicle image with type, MPG, and price), HondaLinkDashboard (vehicle status with remote start, door lock, and location), VTECIndicator (performance gauge visualization for sport models), BuildAndPrice (3-step configurator with payment estimator), and the DealerLocator (map with inventory availability).

## Do's and Don'ts

Do use the Honda wing logo as a consistent brand identifier across all products. Don't use red for informational text — reserve it for the brand and CTAs. Do show fuel economy ratings prominently on every vehicle page. Don't confuse Honda cars with Acura — use distinct visual treatments. Do support the broad product range with consistent navigation patterns. Don't bury the sport model variants (Si, Type-R) — give them distinct visual space.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. Vehicle pages switch from multi-section to single-scroll below `768px`. The build-and-price configurator uses a responsive step layout. HondaLink is mobile-first with a dark interface. Powersports pages use larger, more dramatic imagery compared to automotive pages.

## Known Gaps

Acura uses a completely separate design system with different brand language. The powersports section uses different component patterns from automotive. HondaLink app features vary significantly by vehicle model and year. Dark mode is not consistently implemented across Honda digital products.
