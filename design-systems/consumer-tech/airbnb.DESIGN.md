---
name: Airbnb
version: beta
description: >
  Airbnb's design system creates a warm, belonging-focused travel experience.
  The coral-red palette and rounded typography make booking accommodations feel
  personal and trustworthy across 220+ countries.
colors:
  primary: "#FF5A5F"
  secondary: "#00A699"
  accent: "#FC642D"
  background: "#FFFFFF"
  surface: "#F7F7F7"
  ink: "#222222"
  ink-secondary: "#717171"
  border: "#DDDDDD"
  success: "#008A05"
  error: "#FF5A5F"
  warning: "#FFB400"
typography:
  display-xl:
    fontFamily: "Circular"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.03em
  display-lg:
    fontFamily: "Circular"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Circular"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  h1:
    fontFamily: "Circular"
    fontSize: 34px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Circular"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Circular"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Circular"
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "Circular"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  body:
    fontFamily: "Circular"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0em
  body-sm:
    fontFamily: "Circular"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.01em
  caption:
    fontFamily: "Circular"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.02em
  label:
    fontFamily: "Circular"
    fontSize: 14px
    fontWeight: 600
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

Airbnb's design language centers on "belonging" — the color palette, typography, and photography all work together to make users feel like they're booking experiences with trusted hosts rather than just transactions. The signature coral red is warm and welcoming, while the teal secondary adds a travel-inspired accent.

The design system powers the Airbnb mobile app, website, host tools, experiences platform, and business travel portal. It must scale from a single room booking to luxury villa rentals across diverse global markets.

## Colors

Coral red `#FF5A5F` is the heart of the brand, used for the logo, primary buttons, and key interactive elements. Teal `#00A699` provides a cool, trustworthy secondary for links and informational elements. Orange `#FC642D` adds energy as an accent. The neutral palette uses warm grays that feel approachable. The system uses `#222222` for primary text instead of pure black.

## Typography

Circular is Airbnb's primary typeface — a geometric sans-serif with warm, approachable character. The system uses `700` weight extensively for headlines. Body text at `16px` with `1.45` line-height. Labels use `600` weight. The type system is designed for scannability in listing search results.

## Layout

A 12-column grid with `24px` gutters. The search results page uses a split layout: map (half) and listing cards (half). Listing detail pages use a full-width photo hero followed by description, amenities, and reviews. Content max-width is `1080px`.

## Components

Core components include ListingCard (photo, title, price, rating with heart icon), SearchBar (destination, dates, guests with autocomplete), DatePicker (calendar with price-per-night display), HostProfile (verified badge, response rate, superhost status), and the ReviewSummary (star ratings breakdown with photo reviews). The MapView integrates listing pins with price bubbles.

## Do's and Don'ts

Do feature high-quality photography as the primary design element. Don't use the coral color for error states — it's a positive brand color. Do show the total price (including fees) before booking. Don't hide the cleaning fee or service fee until checkout. Do display host response rates prominently. Don't use generic travel stock photography — use listing photos or destination imagery.

## Responsive Behavior

Breakpoints at `1128px`, `992px`, `768px`, and `480px`. The split map/list view collapses to full-width list with a map toggle button below `768px`. Listing detail photos switch from full-width grid to single-image swipe on mobile. The booking flow uses a stepper on desktop and a bottom sheet on mobile.

## Known Gaps

The business travel portal uses slightly different components from the consumer app. The host tools interface is less polished than the guest experience. Dark mode is available in the app but not consistently applied. The date picker component needs improvement for longer stays.
