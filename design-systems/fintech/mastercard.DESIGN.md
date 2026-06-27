---
name: Mastercard
version: beta
description: >
  Mastercard's design system expresses a connected, inclusive payments network.
  The iconic overlapping circles and vibrant red-yellow palette communicate
  energy, security, and global reach.
colors:
  primary: "#EB001B"
  secondary: "#F79E1B"
  accent: "#FF5F00"
  background: "#FFFFFF"
  surface: "#F8F8F8"
  ink: "#1A1A1A"
  ink-secondary: "#7A7A7A"
  border: "#E0E0E0"
  success: "#2E7D32"
  error: "#C62828"
  warning: "#F9A825"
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
    lineHeight: 1.1
    letterSpacing: -0.02em
  display:
    fontFamily: "Inter"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h1:
    fontFamily: "Inter"
    fontSize: 34px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.01em
  h2:
    fontFamily: "Inter"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h3:
    fontFamily: "Inter"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: 0em
  h4:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.35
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

Mastercard's design language is built around the brand's most recognizable asset — the overlapping red and yellow circles. The system uses this vibrant palette across digital products, from payment authentication interfaces to the Mastercard Priceless platform and business analytics portals.

The design system covers Mastercard's consumer-facing payment experiences (Mastercard Identity Check, Mastercard Send), the Priceless.com platform, business intelligence tools, and the Mastercard Developer API portal. It must maintain brand consistency across partner integrations while being flexible enough for diverse use cases.

## Colors

The dual-primary palette is unique: red `#EB001B` and yellow `#F79E1B` represent the iconic overlapping circles. An orange accent `#FF5F00` bridges the two. Neutral surfaces stay light and clean to let the vibrant brand colors pop. The system uses a warm-neutral scale `#F8F8F8` to `#7A7A7A` that complements the warm primary palette.

## Typography

Inter provides a neutral counterpoint to the bold color palette. Display sizes range from `72px` down with generous negative letter-spacing for impact. Body text is set at `16px` with `1.45` line-height for readable content. The type system avoids overly decorative styles to maintain professionalism in banking contexts.

## Layout

A 12-column grid with `24px` gutters is standard for marketing and product pages. Payment authentication flows use a centered single-column layout with max width of `440px`. The brand uses generous whitespace — minimum `48px` section padding — to create a premium feel. Cards use the signature rounded corners of `12px`.

## Components

Key components include PaymentButton (branded with the overlapping circles), AuthenticationFlow (step-by-step with biometric options), TransactionCard (merchant details with spend categorization), SecurityBadge (tokenization indicator with MC logo), and the RewardsHub (points balance with redemption options). The CircleDivider is a unique component using the overlapping circles motif.

## Do's and Don'ts

Do use the overlapping circles logo at the top of every payment experience. Don't separate the red and yellow circles — they must overlap. Do show the contactless symbol on all tap-to-pay interfaces. Don't use the circles pattern as a background texture. Do display the card network logo on all transaction receipts. Don't modify the circle overlap percentage from the brand specification.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The Priceless platform uses a full-bleed hero on desktop and a reduced-height hero on mobile. Payment flows remain single-column at all sizes. Navigation collapses from a centered top bar to a hamburger at `768px`. Marketing pages use a card grid that goes from 4 columns to 2 below `768px`.

## Known Gaps

The developer portal uses an older design language that hasn't been updated to the current brand system. Business analytics dashboards have different grid and spacing standards. Dark mode is not supported on any Mastercard consumer surface. The brand specification for accessibility contrast on yellow backgrounds is challenging to implement.
