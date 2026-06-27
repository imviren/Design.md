---
name: Fidelity
version: beta
description: >
  Fidelity's design system brings institutional-grade investing tools to retail
  investors. The green-branded interface balances comprehensive research capabilities
  with clear, educational guidance for long-term wealth building.
colors:
  primary: "#207245"
  secondary: "#000000"
  accent: "#E8F0E8"
  background: "#FFFFFF"
  surface: "#F8FAF8"
  ink: "#1A1A2E"
  ink-secondary: "#5A6B7C"
  border: "#D9E0D9"
  success: "#207245"
  error: "#B22222"
  warning: "#D4A017"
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

Fidelity's design system reflects the firm's heritage as a trusted asset manager while embracing modern digital experiences. The green palette signals growth and prosperity, with a conservative typographic approach that prioritizes readability of research reports and portfolio analytics.

The system covers Fidelity's brokerage platform, retirement planning tools, the mobile app, Active Trader Pro desktop application, and the wealth management advisor portal. It must accommodate both DIY investors and managed account clients.

## Colors

Signature green `#207245` is used for primary actions, positive returns, and brand elements. The palette includes a dedicated green-tinted neutral range for surfaces and borders. Red `#B22222` is reserved for losses and warnings. The system uses muted secondary colors to avoid alarming long-term investors with short-term volatility signals.

## Typography

Inter is used throughout for its clean, professional appearance. The system favors longer line lengths (`65-75 characters`) for research article readability. Body text at `16px` with `1.5` line-height ensures comfortable extended reading of fund prospectuses and market analysis. Labels use `500` weight for clear hierarchy in navigation.

## Layout

The research and trading dashboards use a 12-column grid with `24px` gutters. Mutual fund and ETF comparison tools use table-based layouts with sticky headers. The retirement planner uses a stepper layout with progress visualization. Content areas max out at `1200px` with `32px` minimum side padding.

## Components

Core components include ResearchCard (fund snapshot with rating, expense ratio, and performance chart), TradeTicket (order entry with order type selector and estimated cost), PortfolioAllocation (donut chart with rebalance recommendations), WatchlistTable (sortable with real-time price updates), and the RetirementCalculator (slider-driven projection with Monte Carlo simulation).

## Do's and Don'ts

Do show expense ratios and fees prominently on every fund page. Don't use green for any branding purpose on pages showing losses. Do include educational tooltips for every investing term. Don't encourage short-term trading with prominent day-trading features. Do show realized and unrealized gains separately. Don't auto-enroll users in features without explicit consent.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The trading dashboard collapses from a three-column layout to a single column on mobile. Fund comparison tables switch from side-by-side to stacked below `768px`. The Active Trader Pro desktop app is fixed at minimum `1280px`. Navigation condenses from a full menu bar to a hamburger at `992px`.

## Known Gaps

The Active Trader Pro desktop application uses an older design system with different visual language than the web platform. Dark mode is not available on any Fidelity surface. The mobile app lags behind the web platform in features available. Accessibility of the real-time streaming data components needs improvement for screen reader users.
