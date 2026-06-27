---
name: Kraken
version: beta
description: >
  Kraken's design system emphasizes security, transparency, and reliability for
  serious crypto traders. The interface balances institutional-grade charting with
  clear educational onboarding for the Kraken app.
colors:
  primary: "#5841D8"
  secondary: "#00B0F0"
  accent: "#7C6DE0"
  background: "#FAFAFA"
  surface: "#FFFFFF"
  ink: "#1A1A2E"
  ink-secondary: "#6B7280"
  border: "#E5E7EB"
  success: "#059669"
  error: "#DC2626"
  warning: "#D97706"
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

Kraken's design language communicates stability and security through a deep purple-primary palette that stands apart from the blue-dominated fintech landscape. The system prioritises readability of trading data with generous spacing and clear visual hierarchy, avoiding the information overload common in crypto exchanges.

The design system serves the Kraken Pro trading terminal, the Kraken app for retail investors, the NFT marketplace, and the Kraken Learn education portal. It is designed to scale across expertise levels while maintaining brand consistency.

## Colors

Primary purple `#5841D8` conveys trust and is used for primary buttons, links, and active states. Blue secondary `#00B0F0` provides a cool accent for informational elements. The neutral palette is warm-leaning, with ink `#1A1A2E` having a subtle blue tint. Semantic greens and reds are slightly muted to reduce visual noise in trading interfaces.

## Typography

Inter provides excellent readability across the platform's many data-dense screens. The system uses slightly larger body text (`16px`) than competitors for improved legibility. Heading weights use `600` to maintain hierarchy without excessive boldness. Monospace numerals in Inter support clean tabular alignment in the order book.

## Layout

The Pro trading terminal uses a flexible panel system with drag-to-resize zones. A 12-column grid with `20px` gutters governs marketing and app layouts. Content max-width is `1280px` for dashboards. The system favors `24px` minimum padding on viewport edges for a spacious feel.

## Components

Key components include ProChart (advanced candlestick with 100+ indicators), OrderPanel (buy/sell with multiple order types), StakeCard (staking dashboard with APY display), AssetTile (currency card with balance and quick actions), and SecurityBadge (2FA status, withdrawal confirmation). The NotificationCenter consolidates trade executions, deposits, and security alerts.

## Do's and Don'ts

Do use purple consistently for all clickable elements. Don't mute the primary color on hover — use a lighter shade instead. Do show confirmation dialogs for all withdrawal and trading actions. Don't place buy and sell buttons adjacent without clear color distinction. Do display 24h volume alongside price data. Don't auto-close positions without explicit user confirmation.

## Responsive Behavior

Breakpoints at `1280px`, `1024px`, `768px`, and `480px`. The Pro terminal switches from multi-panel to tabbed views below `1024px`. On mobile, the trading interface uses a swipeable bottom sheet pattern for order placement. Charts resize to full-width with controls collapsed into a toolbar icon menu.

## Known Gaps

Dark mode tokens exist only for the Pro terminal, not the consumer app or website. The NFT marketplace UI borrows components from a different system and feels disconnected. Accessible color contrast ratios fail WCAG AA for some purple-on-gray text combinations. Internationalization support for right-to-left languages is incomplete.
