---
name: Postmates
version: beta
description: >
  Postmates' design system powers on-demand delivery of anything from anywhere.
  The green-accented interface emphasizes speed, reliability, and the unique
  "order anything" value proposition.
colors:
  primary: "#00C34A"
  secondary: "#000000"
  accent: "#F5F5F5"
  background: "#FFFFFF"
  surface: "#F9F9F9"
  ink: "#1A1A1A"
  ink-secondary: "#7A7A7A"
  border: "#E0E0E0"
  success: "#00C34A"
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

Postmates (now part of Uber, but historically an independent brand) pioneered the "deliver anything" model. The green brand color communicates growth, speed, and the freshness of the platform's real-time logistics. The interface is designed for quick ordering with minimal friction.

The design system covers the Postmates consumer app, Postmates Fleet (driver app), and the Postmates API. As a brand folded into Uber Eats, the design language is in transition, but it retains a distinctive identity focused on local delivery variety.

## Colors

Green `#00C34A` is the signature Postmates color — fresh, fast, and distinctive from the red-dominated food delivery space. It's used for the logo, CTAs, and order progress. Black `#000000` provides contrast. The neutral palette is clean and simple.

## Typography

Inter is the system typeface. Body text at `16px`. The type system is straightforward and efficient. The Postmates logo uses a distinctive green wordmark with a forward-leaning "P." Labels use `500` weight.

## Layout

The app uses a search-centric interface for finding anything to order. Categories are prominently displayed. The order form is simplified — fewer steps than traditional food-only delivery apps. The tracking interface is real-time with map integration.

## Components

Core components include AnythingSearch (search bar for any product or restaurant), QuickCategory (pre-set categories like food, drinks, groceries, convenience), OrderAnything (special order form with text and photo), DeliveryOtter (the Postmates delivery person interface with the signature otter icon), and the RealTimeTracker (map with delivery progress and ETA).

## Do's and Don'ts

Do emphasize the "anything" value proposition — Postmates is not just restaurant food. Don't use green for error states. Do show delivery fees based on distance and order type. Don't require a minimum order for convenience store items. Do support alcohol delivery where legal with appropriate age verification. Don't use food-only imagery — Postmates delivers from all types of stores.

## Responsive Behavior

The consumer app is mobile-first. The Fleet driver app is optimized for delivery navigation. As part of the Uber Eats integration, the Postmates brand is gradually being phased out in favor of the Uber Eats interface.

## Known Gaps

As a brand being integrated into Uber Eats, the Postmates design system is in a transitional state. The Fleet driver app has been merged with Uber's driver platform. New feature development is primarily happening under the Uber Eats brand. The Postmates API is maintained for existing partners. Dark mode is not available.
