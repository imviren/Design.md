---
name: Robinhood
version: beta
description: >
  Robinhood's design system democratizes finance with a clean, approachable
  interface. The green-and-white palette, generous typography, and card-based
  layouts make investing feel accessible to first-time traders.
colors:
  primary: "#00C805"
  secondary: "#000000"
  accent: "#E8F5E9"
  background: "#FFFFFF"
  surface: "#FAFAFA"
  ink: "#1A1A1A"
  ink-secondary: "#6B7280"
  border: "#E5E7EB"
  success: "#00C805"
  error: "#FF3B30"
  warning: "#F59E0B"
typography:
  display-xl:
    fontFamily: "Inter"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.03em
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
    letterSpacing: -0.02em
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

Robinhood's design system strips investing down to its essentials. The signature green communicates growth and approachability, while minimal chrome and card-based layouts reduce the intimidation factor of financial interfaces. The system is designed for quick scanning — users check portfolios, execute trades, and discover new assets in seconds.

The design system covers the Robinhood mobile app, Robinhood Web, Robinhood Cash Management, and Robinhood Crypto. It prioritizes mobile-first interactions with thumb-friendly navigation and gesture-based trading.

## Colors

The distinctive green `#00C805` is the brand centerpiece — fresh, energetic, and positive. It's used for buy actions, portfolio gains, and brand elements. Black `#000000` provides dramatic contrast for headers and bottom navigation. The palette avoids traditional banking colors deliberately. Red `#FF3B30` follows iOS conventions for losses and sells.

## Typography

Inter provides clean readability with a slightly warmer weight distribution than typical fintech. Display sizes use `700` weight for confident headlines in marketing and onboarding. Body text remains neutral at `400` weight. The system uses relatively compact body sizes (`14px-16px`) to fit more information on mobile screens without scrolling.

## Layout

Mobile uses a single-column scroll with `20px` margins. The portfolio view is a card-based layout with the primary balance as a hero number. The watchlist uses a dense table format with sortable column headers. Web expands to a 12-column grid with the same card components. The system prioritizes vertical information hierarchy over horizontal density.

## Components

Key components include PortfolioCard (total value with day-change and chart sparkline), AssetRow (ticker symbol, price, change percentage, buy/sell buttons), ChartView (interactive area chart with time-range selector), TradeSheet (slide-up panel for order entry with market/limit toggles), and the SearchOverlay (full-screen search with recent tickers and trending assets).

## Do's and Don'ts

Do use green exclusively for positive movement and buy actions. Don't show portfolio values in red for losses — use semantic red sparingly. Do display after-hours trading data with clear labeling. Don't encourage margin trading without prominent risk disclosures. Do support fractional shares with clear quantity display. Don't show price alerts without context about the asset.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The mobile app uses a bottom tab bar with five sections. The web dashboard mirrors the mobile layout but expands to show more columns in the watchlist. Charts resize from full-viewport (mobile) to fixed-width panels (desktop). The trade sheet remains a bottom slide-up at all sizes.

## Known Gaps

The crypto trading interface uses different component tokens than the equities side. Dark mode is implemented inconsistently across the app — some screens use true black backgrounds while others use dark gray. The web platform lacks parity with mobile features (no options trading on web). Accessibility of the real-time chart data for screen readers is incomplete.
