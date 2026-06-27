---
name: Ford
version: beta
description: >
  Ford's design system embodies "Built Ford Tough" with a rugged, blue-branded
  interface. The system balances truck authority with the new electric vehicle
  future, serving America's best-selling automaker.
colors:
  primary: "#003D6B"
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
    fontFamily: "Ford One"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Ford One"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Ford One"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Ford One"
    fontSize: 34px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Ford One"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Ford One"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Ford One"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "Ford One"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  body:
    fontFamily: "Ford One"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0.01em
  body-sm:
    fontFamily: "Ford One"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.01em
  caption:
    fontFamily: "Ford One"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.02em
  label:
    fontFamily: "Ford One"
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

Ford's design language captures the spirit of American innovation and rugged capability. The blue oval anchors a palette that serves everyone from F-150 truck buyers to Mustang enthusiasts to Mach-E EV adopters. The system balances traditional truck authority with forward-looking electric vehicle design.

The design system powers Ford.com, the FordPass app, the SYNC infotainment system, Ford Pro commercial vehicle platform, and the Ford Credit financing portal. It must serve both retail consumers and commercial fleet customers.

## Colors

Ford blue `#003D6B` is the iconic brand color, used for the blue oval logo, navigation, and primary actions. The palette uses clean neutrals with blue undertones. The system uses `#E6F0FA` for information callouts. The palette is designed for versatility across truck, SUV, car, and EV product lines.

## Typography

Ford One is the brand's custom typeface, used for headlines and model names. The system favors bold weights (`700`) for headings, reflecting the confident brand voice. Body text uses `400` weight with `1.45` line-height. The type scale is consistent across vehicle categories.

## Layout

A 12-column grid with `24px` gutters is used across the website. Truck pages (F-150, Super Duty) use rugged, dramatic imagery with capability specs prominent. Mustang and performance pages use a more dynamic, dark-themed layout. EV pages (Mustang Mach-E, F-150 Lightning) emphasize range and charging information. Content max-width is `1200px`.

## Components

Core components include the TruckSpecs (towing capacity, payload, torque with visual comparisons), FordPassDashboard (remote start, fuel level, lock status, and service scheduling), SYNCInterface (infotainment screen with Apple CarPlay/Android Auto integration), MachECharge (charging status, public charger locator, and trip planner), and the F150Configurator (trim levels with work truck to Platinum options).

## Do's and Don'ts

Do feature the blue oval prominently on every page — it's Ford's most valuable asset. Don't use blue for non-interactive decorative elements. Do show towing and payload specs on every truck page. Don't use sports car imagery for truck pages and vice versa. Do differentiate EV models with distinct visual cues (charging ports, blue accents). Don't hide the MSRP — show starting prices clearly.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. Truck configurators use a wide layout on desktop, collapsing to single-column on mobile. FordPass is mobile-first with a vehicle dashboard. The SYNC infotainment simulator adapts to different screen sizes. Vehicle galleries shift from grid to single-image swipe on mobile.

## Known Gaps

Lincoln uses a separate design system with luxury-focused branding. SYNC infotainment versions vary significantly across model years. Ford Pro commercial platform uses different navigation patterns. Dark mode is not consistently implemented across Ford digital products.
