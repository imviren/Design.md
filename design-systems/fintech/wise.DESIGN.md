---
name: Wise
version: beta
description: >
  Wise's design system is built around transparency in international money transfers.
  Every component is designed to make exchange rates, fees, and transfer times
  completely clear at a glance.
colors:
  primary: "#00B9F1"
  secondary: "#163300"
  accent: "#D4F2FF"
  background: "#FFFFFF"
  surface: "#F5F9FB"
  ink: "#0B1B3D"
  ink-secondary: "#5B6E8A"
  border: "#DCE5EB"
  success: "#12B76A"
  error: "#E11900"
  warning: "#FFB800"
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
    lineHeight: 1.55
    letterSpacing: 0em
  body:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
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

Wise (formerly TransferWise) built its brand on radical transparency. The design system reflects this mission by making cost comparison the centerpiece of every experience. Bright blue drives attention to savings, green signals the ethical alternative to banks, and every interface surfaces the mid-market rate and all fees before the user commits.

The system covers the Wise web platform, mobile app, business account, and the Wise API for embedded payments. It balances the needs of individual remittance senders with business treasury teams managing multi-currency operations.

## Colors

Primary blue `#00B9F1` represents clarity and openness. The deep green `#163300` secondary is unique in fintech — it signals money and growth without using standard banking colors. Light blue `#D4F2FF` fills backgrounds of comparison tables and information cards. The red `#E11900` is reserved for showing bank markup and hidden fees in price comparisons.

## Typography

Inter provides clean, neutral readability across markets and languages. The system uses a single type family to reduce complexity across the 50+ currency routes Wise supports. Body text at `16px` with generous `1.5` line-height makes terms and conditions actually readable. Numerals use tabular figures for consistent alignment in currency conversion tables.

## Layout

A 12-column grid with `24px` gutters on desktop and `16px` margins on mobile. The conversion flow is a stepper with progress indication — always showing the number of steps upfront. Comparison tables use a horizontal scroll on mobile with sticky first column showing the sending amount. Cards use `16px` padding with subtle shadows for depth.

## Components

Key components include RateComparisonTable (banks vs. Wise with savings highlighted), CurrencyConverter (real-time with flip-to-swap), TransferTracker (step-by-step progress with time estimates), RecipientCard (bank details with masked account numbers), and the FeeBreakdown (transparent cost display with no hidden lines). The SmartNotification alerts users of favorable rate movements.

## Do's and Don'ts

Do show the mid-market rate alongside the offered rate on every conversion screen. Don't hide any fees in fine print — display them inline in the order flow. Do use green to highlight savings vs. traditional banks. Don't use blue for non-interactive elements. Do show estimated delivery time with a confidence range. Don't require account creation to see pricing.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The multi-step transfer flow collapses from side-by-side to stacked for each step. Comparison tables become horizontally scrollable cards below `768px`. The dashboard reorganizes from multi-column widget layout to a single-column feed on mobile.

## Known Gaps

The business account interface uses a separate grid system with different spacing values. Dark mode tokens are not yet standardized — only the consumer app supports it. The color palette lacks a dedicated neutral for chart backgrounds in the spending analytics view. Right-to-left language support is incomplete for Arabic-speaking markets.
