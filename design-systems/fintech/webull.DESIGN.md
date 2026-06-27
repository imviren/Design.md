---
name: Webull
version: beta
description: >
  Webull's design system targets active traders with advanced charting, real-time
  data, and a dark-first interface. The system prioritizes information density and
  customizable layouts for power users.
colors:
  primary: "#1A1D29"
  secondary: "#00BFFF"
  accent: "#2D3548"
  background: "#131722"
  surface: "#1C2030"
  ink: "#D1D4DC"
  ink-secondary: "#787B86"
  border: "#2A2E39"
  success: "#0ECB81"
  error: "#F6465D"
  warning: "#F0B90B"
typography:
  display-xl:
    fontFamily: "Inter"
    fontSize: 64px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Inter"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Inter"
    fontSize: 38px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Inter"
    fontSize: 30px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Inter"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0em
  body:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.01em
  body-sm:
    fontFamily: "Inter"
    fontSize: 11px
    fontWeight: 400
    lineHeight: 1.35
    letterSpacing: 0.01em
  caption:
    fontFamily: "Inter"
    fontSize: 10px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.02em
  label:
    fontFamily: "Inter"
    fontSize: 12px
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

Webull's design language is engineered for the serious trader. The dark interface maximizes screen real estate for charts and order books, with a dense information architecture that professional traders expect. The cyan-accented dark theme reduces eye fatigue during extended trading sessions while maintaining high contrast for critical data.

The system covers the Webull mobile app, Webull desktop trading platform, and web-based trading interface. It must serve both US equities and crypto traders with a unified experience.

## Colors

The dark base `#131722` with surface `#1C2030` creates a true TradingView-inspired dark interface. Cyan `#00BFFF` accents key interactive elements and active states. The palette uses TradingView's established green/red convention (`#0ECB81`/`#F6465D`) for bid/ask spreads. The neutral scale provides subtle differentiation between data levels without relying on borders.

## Typography

Inter is used at smaller sizes than typical consumer fintech — body text at `13px` with captions at `10px` — to accommodate the high data density of trading interfaces. The type scale is compressed, with minimal size jumps between levels. Monospace numerals are standard for all price displays. The `500` weight is used more than `400` for improved readability at small sizes.

## Layout

The desktop trading view uses a fully customizable panel layout — users can drag, resize, and detach panels. The default is a four-panel layout: watchlist (left), chart (center), order book (right), and positions (bottom). Mobile uses a tabbed single-panel layout with swipeable views. The grid system uses `4px` as the atomic unit.

## Components

Key components include ProChart (multi-timeframe with 80+ indicators and drawing tools), Level2 (order book depth with bid/ask visualization), WatchlistGroup (collapsible list with real-time price and change), OptionChain (strike prices with Greeks and bid/ask), and the TradeTicket (quick order form with one-click trading). The AlertManager handles price, volume, and technical indicator triggers.

## Do's and Don'ts

Do provide one-click trading options for experienced users. Don't show after-hours data without distinguishing it from regular session data. Do display all fees and commissions in the trade ticket, not on a separate page. Don't use cyan for non-interactive decorative elements. Do support multiple monitor layouts with panel linking. Don't clear chart drawings when switching timeframes.

## Responsive Behavior

Breakpoints at `1440px`, `1200px`, `992px`, `768px`, and `480px`. The desktop app is designed for minimum `1366px` width. The four-panel layout collapses to two panels below `1200px`. On mobile, the chart takes full screen with overlay controls. The order entry switches from inline panel to full-screen modal below `768px`.

## Known Gaps

The mobile and desktop apps use different codebases with diverging component implementations. Level 2 data visualization needs better color coding for institutional vs. retail order flow. The crypto trading module uses a separate order book component with different interaction patterns. Paper trading environment lacks parity with live trading UI.
