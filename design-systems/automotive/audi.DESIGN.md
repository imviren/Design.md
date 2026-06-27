---
name: Audi
version: beta
description: >
  Audi's design system embodies "Vorsprung durch Technik" through progressive,
  minimalist digital interfaces. The red-accented black-and-white palette
  communicates precision and technological leadership.
colors:
  primary: "#000000"
  secondary: "#FFFFFF"
  accent: "#E30613"
  background: "#FFFFFF"
  surface: "#F5F5F5"
  ink: "#1A1A1A"
  ink-secondary: "#7A7A7A"
  border: "#E0E0E0"
  success: "#2E8B57"
  error: "#E30613"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "Audi Type"
    fontSize: 72px
    fontWeight: 400
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Audi Type"
    fontSize: 56px
    fontWeight: 400
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Audi Type"
    fontSize: 44px
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Audi Type"
    fontSize: 34px
    fontWeight: 400
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Audi Type"
    fontSize: 26px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Audi Type"
    fontSize: 20px
    fontWeight: 500
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Audi Type"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "Audi Type"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  body:
    fontFamily: "Audi Type"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0.01em
  body-sm:
    fontFamily: "Audi Type"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.01em
  caption:
    fontFamily: "Audi Type"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.02em
  label:
    fontFamily: "Audi Type"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: 0.03em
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

Audi's design language is defined by reduction to essentials — a philosophy that carries from vehicle design into digital interfaces. The black-and-white palette with precise red accents creates a clean, technical aesthetic. The interface avoids decorative elements entirely, with beauty emerging from typography, proportion, and imagery.

The design system powers the Audi website, the myAudi app, the Audi MMI infotainment system, and the Audi Configurator. It must scale across digital touchpoints while maintaining the brand's progressive identity.

## Colors

Black `#000000` is the primary brand color, used generously for headers, navigation, and the iconic four-ring logo. White `#FFFFFF` provides the clean canvas. Red `#E30613` is the signature accent, used sparingly for the brand rings, select CTAs, and the Sport models badge. The neutral scale is minimal — just four stops from light gray to dark.

## Typography

Audi Type is a custom geometric sans-serif that reflects the brand's design philosophy. The system uses a single weight (`400`) for most text, with `500` for emphasis. Unlike competitors, Audi avoids bold weights — the clean, consistent stroke weight is a design signature. Letter spacing is precise and consistent.

## Layout

A 12-column grid with `32px` gutters creates clean, organized layouts. The website uses modular grid sections with consistent content blocks. The configurator uses a floating sidebar over a full-bleed 3D viewer. Content max-width is `1240px`. The system uses generous padding — minimum `40px` on viewport sides.

## Components

Core components include the ModelGrid (modular vehicle card layout with clean lines), MMIInterface (in-vehicle tile-based UI with rotary control optimization), ConfiguratorOverlay (side panel with option categories and live preview), myAudiDashboard (vehicle status with service scheduling), and the VirtualCockpit (digital instrument cluster UI pattern).

## Do's and Don'ts

Do use the four-ring logo prominently but without additional ornamentation. Don't use the red accent for non-interactive decorative elements. Do align all text to clean grid lines — no ragged or centered text for body content. Don't use drop shadows or gradients on UI surfaces. Do show vehicle specifications in clean, organized tables. Don't animate elements without clear user intent signals.

## Responsive Behavior

Breakpoints at `1280px`, `1024px`, `768px`, and `480px`. The configurator's floating sidebar becomes a bottom sheet on mobile. The website's modular grid collapses from 4-column to single-column. The myAudi app uses a dark-themed interface with a bottom tab bar. Vehicle galleries shift from grid to single-image swipe on mobile.

## Known Gaps

The MMI system and digital products use different design tools and workflows — component parity is inconsistent. The configurator's 3D viewer performs poorly on lower-end mobile devices. Dark mode is only available in the myAudi app. The design system lacks comprehensive motion guidelines for micro-interactions.
