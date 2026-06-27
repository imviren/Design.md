---
name: Lyft
version: beta
description: >
  Lyft's design system creates a friendly, approachable rideshare experience
  with a distinctive pink-and-purple brand identity. The system prioritizes
  community feel, driver respect, and transparent pricing.
colors:
  primary: "#FF00BF"
  secondary: "#000000"
  accent: "#E8E8E8"
  background: "#FFFFFF"
  surface: "#F5F5F5"
  ink: "#1A1A1A"
  ink-secondary: "#7A7A7A"
  border: "#E0E0E0"
  success: "#2E8B57"
  error: "#FF3B30"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "Inter"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Inter"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Inter"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Inter"
    fontSize: 34px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Inter"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Inter"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  body:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0em
  body-sm:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.01em
  caption:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.02em
  label:
    fontFamily: "Inter"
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

Lyft's design language differentiates through friendliness and personality. The hot pink brand color and warm, approachable interface create a distinct alternative to the more utilitarian rideshare competitor. The system emphasizes the human element — driver information, community guidelines, and tipping are prominently featured.

The design system powers the Lyft rider app, Lyft Driver app, Lyft Business, Lyft Rentals, and the Lyft bikeshare program. It serves a US-focused market with a pro-driver, pro-community brand position.

## Colors

Hot pink `#FF00BF` is the unmistakable Lyft brand color, used for the logo, the signature pink mustache (now retired), and key UI accents. Black `#000000` provides bold contrast. The neutral palette uses clean, warm grays. The color is intentionally distinctive — you can spot a Lyft in a crowd of blue-and-black competitors.

## Typography

Inter is the system typeface, chosen for readability and neutrality. Body text at `16px`. The type system is friendly and approachable, matching the brand voice. The Lyft logo uses a custom wordmark with a distinctive "y."

## Layout

The app centers on the map with a bottom sheet for trip booking. The driver app is optimized for navigation and ride acceptance. The rental and bikeshare interfaces use card-based layouts. The system uses generous spacing for a less-dense feel than competitors.

## Components

Core components include RideSelector (car type with pricing and ETA), PinkLine (route visualization with the signature pink), DriverProfile (driver photo, rating, since date, car details), RideHistory (trip list with route map thumbnail and receipt), and the WaitingScreen (map with driver ETA and contact options).

## Do's and Don'ts

Do use pink as the primary brand color consistently across the experience. Don't use pink for error states — it's a positive brand color. Do make tipping easy and suggested amounts visible. Don't hide driver earnings information. Do show the estimated price range before booking. Don't require riders to walk to a pickup point — let them set their precise location.

## Responsive Behavior

The rider and driver apps are mobile-first. Lyft Business uses a web-based dashboard with responsive layout. Bikeshare uses a map-centric interface adapted for the service. The web trip booking is a recent addition with a simplified layout.

## Known Gaps

Lyft's driver app uses a different design language from the rider app. The bikeshare program has a separate branded interface. Lyft Business has less visual polish than the consumer apps. The Android app historically lags behind iOS in design updates. Dark mode is not available.
