---
name: Toyota
version: beta
description: >
  Toyota's design system reflects the world's largest automaker with a reliable,
  approachable interface. The red-and-white palette communicates quality and
  innovation, supporting the widest product lineup in the industry.
colors:
  primary: "#D31010"
  secondary: "#000000"
  accent: "#FEF0F0"
  background: "#FFFFFF"
  surface: "#F8F8F8"
  ink: "#1A1A1A"
  ink-secondary: "#7A7A7A"
  border: "#E0E0E0"
  success: "#2E8B57"
  error: "#D31010"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "Toyota Type"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Toyota Type"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Toyota Type"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Toyota Type"
    fontSize: 34px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Toyota Type"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Toyota Type"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Toyota Type"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "Toyota Type"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  body:
    fontFamily: "Toyota Type"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0.01em
  body-sm:
    fontFamily: "Toyota Type"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.01em
  caption:
    fontFamily: "Toyota Type"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.02em
  label:
    fontFamily: "Toyota Type"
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

Toyota's design language is built for the widest possible audience. The bold red primary and clean layouts communicate reliability, durability, and the brand's "Let's Go Places" spirit. The system must accommodate the industry's broadest product range — from the Corolla to the Supra to the Mirai hydrogen vehicle.

The design system powers Toyota.com, the Toyota app, the Toyota infotainment system, the hybrid and EV information portal, and the Toyota Financial Services platform. It serves customers across 170+ countries with diverse needs and preferences.

## Colors

Toyota red `#D31010` is the iconic brand color, used for the logo, primary CTAs, and sport model accents. Black `#000000` provides strong contrast for navigation and headers. The neutral palette is clean and straightforward — `#F8F8F8` surfaces with `#7A7A7A` secondary text. Light red `#FEF0F0` fills informational backgrounds.

## Typography

Toyota Type is a custom font family designed for the brand. The system uses `700` weight for headlines and model names. Body text uses `400` weight with `1.45` line-height. The type scale is broad to accommodate everything from compact hatchback pages to luxury Lexus-level content. Labels use `500` weight.

## Layout

A 12-column grid with `24px` gutters is standard. Vehicle detail pages use a hero image with key specs overlaid. The model lineup uses a filterable grid layout. Hybrid and EV pages prominently feature fuel economy and range data. Content max-width is `1200px`. The build-and-price configurator uses a horizontal step progression.

## Components

Key components include the ModelGrid (vehicle cards with fuel type icons and starting price), HybridSynergyDrive (visualization of electric/motor power distribution), BuildAndPrice (step-through configurator with monthly payment display), ToyotaApp (remote start, fuel level, and maintenance alerts), and the SafetySense (Toyota Safety Sense feature visualization with radar/camera overlay).

## Do's and Don'ts

Do use red for the Toyota badge and primary actions consistently. Don't put red text on red backgrounds — maintain readable contrast. Do show fuel economy (MPG or equivalent) prominently on every vehicle page. Don't use model-specific terminology without explanation for non-enthusiast buyers. Do support hybrid and EV powertrain options with clear visual differentiation. Don't hide the starting MSRP — display it clearly.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The model grid collapses from 4-column to 2-column below `768px`. The configurator switches from horizontal steps to vertical accordion on mobile. The Toyota app is mobile-first with a vehicle status home screen. Vehicle galleries shift from grid to single-image swipe on mobile.

## Known Gaps

The Lexus brand uses a separate design system with different visual language. Toyota's infotainment system varies significantly across markets and model years. The Toyota Financial Services platform has legacy components that predate the current design system. Dark mode is not supported on any Toyota surface.
