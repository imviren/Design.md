---
name: Grubhub
version: beta
description: >
  Grubhub's design system connects local restaurants with hungry diners through
  a friendly orange-branded interface. The system balances restaurant discovery
  with reliable order management and delivery tracking.
colors:
  primary: "#FA4A0A"
  secondary: "#000000"
  accent: "#F5F5F5"
  background: "#FFFFFF"
  surface: "#F9F9F9"
  ink: "#1A1A1A"
  ink-secondary: "#7A7A7A"
  border: "#E0E0E0"
  success: "#2E8B57"
  error: "#FA4A0A"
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

Grubhub's design language focuses on connecting diners with their local restaurant ecosystem. The distinctive orange brand color creates a warm, appetizing interface. The system emphasizes restaurant variety, reliable delivery estimates, and seamless group ordering.

The design system powers the Grubhub consumer app, Grubhub for Drivers, Grubhub for Restaurants, and the corporate ordering platform. It serves diners, drivers, and restaurant partners across US cities.

## Colors

Orange `#FA4A0A` is the signature Grubhub color — warm, energetic, and food-friendly. It's used for the logo, CTAs, and the order tracking indicator. Black `#000000` provides bold contrast. The neutral palette uses clean whites and grays.

## Typography

Inter is the system typeface. Body text at `16px` for menu items and restaurant descriptions. The type system is efficient for scanning restaurant listings. Labels use `500` weight for order status and pricing.

## Layout

The app uses a search-first approach with a persistent search bar at the top. Restaurant discovery uses a card-based feed with category filters. The menu uses an expandable category layout. Order tracking uses a progress bar. The group order feature has a shared cart interface.

## Components

Core components include RestaurantCard (photo, name, cuisine, rating, delivery ETA), MenuSection (expandable category with item selection), OrderStatus (ordered, confirmed, prepared, picked up, delivered), DeliveryTracker (map with driver location), and the GroupCart (shared order with individual item labels).

## Do's and Don'ts

Do use orange as the primary brand color consistently. Don't use orange for error states. Do show delivery fees and estimated times upfront. Don't hide per-item customization options behind taps. Do support scheduled ordering for future delivery. Don't use stock photos for restaurant listings. Do show the driver's name and photo during delivery.

## Responsive Behavior

The consumer app is mobile-first with a responsive web version. The driver app is optimized for driving. The restaurant portal uses a web dashboard with standard breakpoints. Corporate ordering uses a simpler interface for office lunch orders.

## Known Gaps

Grubhub's driver app has a less polished design than the consumer app. The restaurant portal has inconsistent component usage. Dark mode is not available. Seamless (a sister brand) uses a different design language. The web experience differs from the mobile app.
