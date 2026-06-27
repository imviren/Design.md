---
name: Binance
version: beta
description: >
  Binance's design system supports the world's largest cryptocurrency exchange by
  volume. The system uses high-density information display for professional traders
  while maintaining approachability for retail users.
colors:
  primary: "#F0B90B"
  secondary: "#1E2329"
  accent: "#2B3139"
  background: "#0B0E11"
  surface: "#181A20"
  ink: "#EAECEF"
  ink-secondary: "#848E9C"
  border: "#2B3139"
  success: "#0ECB81"
  error: "#F6465D"
  warning: "#F0B90B"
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
    fontSize: 32px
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
    fontWeight: 600
    lineHeight: 1.35
    letterSpacing: 0.01em
  body-lg:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  body:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  body-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.01em
  caption:
    fontFamily: "Inter"
    fontSize: 11px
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

Binance's design system is built for speed and information density. As a dark-first platform, the interface uses deep charcoal backgrounds with yellow-gold accents to create a trading environment that reduces eye strain during extended sessions. Components are compact, borders are pronounced, and data density is prioritized over whitespace.

The system powers the Binance exchange, Binance Academy, Launchpad, NFT marketplace, and the Trust Wallet integration. It accommodates both novice users and institutional traders with adjustable layout densities.

## Colors

The signature gold `#F0B90B` provides high-contrast accents against dark backgrounds. The dark theme base `#0B0E11` with surface `#181A20` creates a true black interface that blends well with OLED screens. Green `#0ECB81` and red `#F6465D` are critical for readable bid/ask spreads. Alert yellow overlaps with the brand gold, which can cause ambiguity in warning states.

## Typography

Inter is used across the entire system for its excellent legibility at small sizes — critical for order books and trading pairs. Body text is smaller than typical systems (`14px`) to fit more data on screen. Monospace numerals in Inter ensure tabular alignment of financial figures in tables and charts.

## Layout

The trading interface uses a fixed-width multi-panel layout with resizable columns. The main dashboard employs a 12-column grid with minimal gutters (`8px`). Content areas max out at `1440px` for the exchange and `1200px` for marketing pages. Side panels are collapsible to maximize chart real estate.

## Components

Core components include OrderBook (real-time depth visualization with bid/ask spread), TradingChart (candlestick with overlay indicators), OrderForm (limit/market/stop-limit toggles), AssetTable (sortable columns with P&L color coding), and the TickerTape (horizontal scrolling price feed). The KlineChart is the marquee component for technical analysis.

## Do's and Don'ts

Do use the dark theme as default for all exchange interfaces. Don't use gold for both brand and warnings — differentiate with iconography. Do show network confirmation times prominently during withdrawals. Don't auto-refresh the order book without user consent. Do display both crypto and fiat values. Don't collapse critical order data behind hover interactions.

## Responsive Behavior

Breakpoints at `1400px`, `1200px`, `992px`, `768px`, and `480px`. The trading view collapses from four columns to two below `1200px`. The order book becomes a toggleable overlay on mobile. Charts remain full-width at all sizes, with controls moving from side panels to a bottom toolbar below `768px`.

## Known Gaps

The system lacks a comprehensive light theme — only the marketing site has light mode. Component documentation for the NFT marketplace is separate and inconsistent. Data visualization color ramps are not designed for color-blind users. The spacing scale is too dense for novice-oriented surfaces like Academy.
