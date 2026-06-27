---
name: Square
version: beta
description: >
  Square's design system empowers small businesses with professional payment
  tools. The minimalist black-and-white foundation creates a neutral canvas for
  merchants' own branding.
colors:
  primary: "#000000"
  secondary: "#FFFFFF"
  accent: "#006AFF"
  background: "#FFFFFF"
  surface: "#F5F5F5"
  ink: "#1A1A1A"
  ink-secondary: "#6B6B6B"
  border: "#D4D4D4"
  success: "#0FA573"
  error: "#D9202E"
  warning: "#E68A00"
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

Square's design language is deliberately minimal — black and white with blue as the only accent color. This neutrality ensures that the thousands of small businesses using Square's tools see their own brand reflected, not Square's. The interface prioritises point-of-sale speed, inventory management, and clear payment reporting.

The system powers the Square POS hardware and software, Square Online store builder, Square Dashboard analytics, the Square Reader payment terminal UI, and Square for Restaurants. It must work across touchscreens, desktops, and small terminal displays.

## Colors

True black `#000000` serves as both primary and brand color, used generously for buttons, headers, and the iconic square logo. White `#FFFFFF` provides the clean canvas. Blue `#006AFF` is the only accent color, reserved exclusively for interactive elements and links. The neutral scale runs from near-black to light gray `#F5F5F5` with minimal warmth.

## Typography

Inter is the default typeface, chosen for screen readability at both large display sizes and small terminal screen sizes. The system uses an efficient scale — body text at `16px` for dashboards and `14px` for POS interfaces where screen real estate is precious. Bold weights are used for actionable labels and monetary values.

## Layout

POS interfaces use a grid of large touch targets — minimum `48px` with generous `16px` gaps between items. The dashboard uses a 12-column grid with `20px` gutters. Payment flows center on a single-column `480px` wide container. The system favors `24px` padding around all content edges for a clean, uncluttered feel.

## Components

Core components include POSButton (large square touch target with icon and label), PaymentReader (hardware status with connection state), ItemGrid (catalog grid with search and category filter), SalesSummary (daily stats card with trend indicators), and the CustomerDisplay (rotatable screen showing cart and total). The ReceiptPreview generates printable and email formats.

## Do's and Don'ts

Do use black backgrounds sparingly — save them for primary actions and the navigation bar. Don't use blue for anything other than interactive elements. Do show payment processing status with clear animation on the POS screen. Don't require network connectivity for core POS functions. Do support offline mode with sync indicators. Don't use ambiguous icons without text labels on the POS.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. POS interfaces are fixed at specific hardware resolutions. The dashboard transitions from a multi-column analytics view to stacked cards on mobile. The Square Online storefront is fully responsive with a mobile-first approach. The POS register view adapts between landscape and portrait orientations.

## Known Gaps

The hardware POS UI runs on a custom embedded system with limited CSS support — many design tokens can't be applied. The Square Online storefront builder uses a different component library from the dashboard. Dark mode is not supported on any Square surface. Accessibility of the touchscreen POS for visually impaired users needs significant improvement.
