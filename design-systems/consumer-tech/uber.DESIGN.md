---
name: Uber
version: beta
description: >
  Uber's design system powers mobility and delivery services globally with a
  clean, black-branded interface. The system prioritizes trip efficiency,
  driver communication, and real-time tracking.
colors:
  primary: "#000000"
  secondary: "#FFFFFF"
  accent: "#276EF1"
  background: "#FFFFFF"
  surface: "#F6F6F6"
  ink: "#1A1A1A"
  ink-secondary: "#6B6B6B"
  border: "#E0E0E0"
  success: "#05944F"
  error: "#E11900"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "Uber Move"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Uber Move"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Uber Move"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Uber Move"
    fontSize: 34px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Uber Move"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Uber Move"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Uber Move"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "Uber Move"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  body:
    fontFamily: "Uber Move"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0em
  body-sm:
    fontFamily: "Uber Move"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.01em
  caption:
    fontFamily: "Uber Move"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.02em
  label:
    fontFamily: "Uber Move"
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

Uber's design language is built around the core experience of getting from point A to point B. The black-and-white brand identity with blue accents creates a clean, professional interface. The system prioritizes the map, trip details, and driver communication above all else.

The design system powers the Uber Rides app, Uber Eats delivery app, Uber for Business, Uber Freight, and the driver app. It must serve riders, drivers, eaters, and delivery partners across 10,000+ cities.

## Colors

Black `#000000` is the primary brand color, used for the logo and key UI elements. Blue `#276EF1` provides the accent color for interactive elements and links. Green `#05944F` indicates successful trips and availability. The neutral palette uses clean grays. The system uses high-contrast colors for map readability.

## Typography

Uber Move is the custom brand typeface, designed for clarity at small sizes on mobile screens. The system uses `600` weight for trip destinations and pricing. Body text at `16px` for service descriptions. The type system is efficient — optimized for glanceable mobile reading.

## Layout

The app centers on the map as the primary interface element. Trip booking uses a bottom sheet that expands with destination input and ride options. The driver app uses a different layout optimized for navigation and trip acceptance. Uber Eats uses a card-based restaurant feed.

## Components

Core components include TripMap (real-time tracking with vehicle animation), RideOption (car type with price and ETA), DriverCard (driver photo, rating, vehicle details, location), PriceBreakdown (base fare, distance, time, surge with total), and the ETAIndicator (countdown with vehicle location on map).

## Do's and Don'ts

Do make the map the primary interface — it's the center of the Uber experience. Don't hide surge pricing — show the multiplier clearly before booking. Do show the driver's name, photo, and vehicle details prominently. Don't show rider pickup location as an approximate pin if the user set a precise address. Do support multiple payment methods with easy switching. Don't auto-tip without user preference settings.

## Responsive Behavior

The rider and driver apps are mobile-first. The web version (riders.uber.com) uses a responsive layout. Uber Eats uses a card-based layout that adapts to screen width. The business portal uses a standard dashboard layout. The map adapts to available screen real estate.

## Known Gaps

The driver app has a different design language from the rider app. Uber Eats uses distinct components from the rides platform. Uber Freight is a completely separate product with its own design system. Dark mode is not consistently implemented across all Uber products.
