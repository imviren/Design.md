---
name: Volkswagen
version: beta
description: >
  Volkswagen's design system serves the world's largest automaker with a clean,
  accessible interface. The blue palette and friendly typography communicate
  reliability and "Das Auto" engineering for millions of customers worldwide.
colors:
  primary: "#001E50"
  secondary: "#FFFFFF"
  accent: "#E6F0FA"
  background: "#FFFFFF"
  surface: "#F5F7FA"
  ink: "#1A1A1A"
  ink-secondary: "#6B7C93"
  border: "#D9E2EC"
  success: "#2E8B57"
  error: "#C62828"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "VW Head"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "VW Head"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "VW Head"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "VW Head"
    fontSize: 34px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "VW Head"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "VW Head"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "VW Head"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "VW Text"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  body:
    fontFamily: "VW Text"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0.01em
  body-sm:
    fontFamily: "VW Text"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.01em
  caption:
    fontFamily: "VW Text"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.02em
  label:
    fontFamily: "VW Text"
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

Volkswagen's design language is built for mass-market accessibility. The clean blue-and-white palette, straightforward navigation, and friendly typography make vehicle research and purchase accessible to the broadest possible audience. The system balances digital innovation with the approachability that has made VW a household name.

The design system covers the VW global website, local market sites across 150+ countries, the Volkswagen app (We Connect), the ID. digital ecosystem for electric vehicles, and the dealer portal. It must scale across cultures and languages while maintaining consistent brand identity.

## Colors

Deep blue `#001E50` is the brand's foundation, used for navigation, primary buttons, and the iconic VW logo. White `#FFFFFF` provides the clean canvas. The neutral palette uses cool undertones that complement the blue. The system uses light blue `#E6F0FA` for surfaces and information callouts. The palette is designed for cost-effective reproduction across print and digital.

## Typography

VW Head is the brand's display typeface for headlines, used in bold weights for impact. VW Text is the complementary body typeface for readability. This dual-typeface system provides flexibility — bold headlines capture attention while clean body text ensures comfortable reading. The system uses `600` weight for section headers.

## Layout

A 12-column grid with `24px` gutters is standard across markets. Vehicle detail pages use a hero image with model name and starting price. The ID. electric vehicle pages feature range and charging information prominently. Content max-width is `1200px`. The dealer locator uses a full-width map with sidebar results.

## Components

Key components include the ModelCard (vehicle image with name, price range, and fuel type), Configurator (model selector with trim/color/option steps), WeConnectDashboard (EV range, charging status, and climate control), ID.Charger (charging station locator with route integration), and the ServiceBooking (dealership appointment scheduler with service history).

## Do's and Don'ts

Do feature the VW logo prominently on every page — it's one of the most recognized brands globally. Don't use blue for non-interactive text — reserve it for the brand and CTAs. Do show the range in WLTP miles prominently on all EV model pages. Don't use model-specific styling that makes it harder to compare vehicles. Do support right-to-left languages for Middle Eastern markets. Don't assume all markets use the same model lineup.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The configurator uses a responsive two-panel layout that collapses to single-column below `768px`. The We Connect app is mobile-first with a vehicle status dashboard. Model galleries shift from grid to single-image swipe on mobile. Dealer locator switches from side-by-side to stacked on small screens.

## Known Gaps

The ID. digital ecosystem uses a more progressive design language than the traditional VW brand. Regional market sites have significant local customizations that diverge from the global design system. Dark mode is not consistently implemented. The design system documentation is primarily available only in German and English.
