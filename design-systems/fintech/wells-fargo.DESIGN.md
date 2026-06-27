---
name: Wells Fargo
version: beta
description: >
  Wells Fargo's design system reflects the bank's distinctive red stagecoach
  brand. The warm red palette and clean typography serve a broad customer base
  from everyday banking to wealth management.
colors:
  primary: "#CD1900"
  secondary: "#000000"
  accent: "#FEF0ED"
  background: "#FFFFFF"
  surface: "#F8F6F5"
  ink: "#1D252D"
  ink-secondary: "#5E6B79"
  border: "#D9D2CE"
  success: "#2E7D32"
  error: "#CD1900"
  warning: "#E6A817"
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

Wells Fargo's design language is anchored by the brand's iconic red stagecoach. The warm, approachable palette differentiates the bank from the blue-dominated banking landscape. The interface balances comprehensive financial management tools with educational content that helps customers make informed decisions.

The design system powers the Wells Fargo mobile app, online banking portal, commercial banking platform, and the Wealth & Investment Management portal. It serves both consumer and institutional clients with a unified visual language.

## Colors

Signature red `#CD1900` is distinctive and warm, used for the logo, primary CTAs, and the signature stagecoach icon. The neutral palette uses warm undertones (`#F8F6F5` background, `#D9D2CE` borders) that differentiate from cooler competitors. The palette is intentionally compact — the system avoids secondary colors that might compete with the bold primary.

## Typography

Inter provides professional readability with a neutral character that balances the warm color palette. The type system uses comfortable line-height (`1.5`) for body text. Headings use `600` weight. The system uses consistent `16px` body text across surfaces. Labels use `500` weight for navigation and form fields.

## Layout

Online banking uses a 12-column grid with `24px` gutters. The dashboard is organized into primary account cards with predictive insights below. Account view uses a three-section layout: balance header, transaction filter, and transaction list. Content max-width is `1024px`. The system uses `16px` card padding with subtle drop shadows for depth.

## Components

Core components include AccountCard (balance with APY, routing details, and quick actions), PredictInsight (AI-powered spending alert with actionable recommendations), TransactionSearch (date range, amount, category with check image), and the StagecoachNav (unique navigation component with the stagecoach icon). The SecurityCenter aggregates login history, devices, and alerts.

## Do's and Don'ts

Do use the distinctive red for primary navigation and the brand icon. Don't use red for error states in forms — use a different red tone or iconography to differentiate. Do show check images alongside all check transactions. Don't use the stagecoach icon as a tappable element if its primary role is branding. Do display all account fees in a consolidated view. Don't require customers to visit a branch for document uploads.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The mobile app uses a single-column layout with bottom navigation. Web banking switches from multi-column to single-column below `768px`. Account transactions change from a table to a card-based list on mobile. The commercial banking portal has a minimum width of `1024px`.

## Known Gaps

The commercial banking portal uses a legacy design system with components that differ significantly from the consumer platform. Dark mode is not available on any Wells Fargo surface. The Wealth Management portal has inconsistent typography scaling. Accessibility of the predictive insight cards needs improvement for screen reader users.
