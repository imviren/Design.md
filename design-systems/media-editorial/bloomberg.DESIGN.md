---
name: Bloomberg
version: beta
description: >
  Bloomberg's design system delivers financial news and market data with
  precision and speed. The terminal-inspired interface prioritizes data
  density while maintaining editorial quality for feature journalism.
colors:
  primary: "#000000"
  secondary: "#2094EA"
  accent: "#F5F5F5"
  background: "#FFFFFF"
  surface: "#F8F8F8"
  ink: "#121212"
  ink-secondary: "#757575"
  border: "#E0E0E0"
  success: "#2E8B57"
  error: "#C62828"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "Bloomberg"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Bloomberg"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  display:
    fontFamily: "Bloomberg"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h1:
    fontFamily: "Bloomberg"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.01em
  h2:
    fontFamily: "Bloomberg"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h3:
    fontFamily: "Bloomberg"
    fontSize: 22px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0em
  h4:
    fontFamily: "Bloomberg"
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.35
    letterSpacing: 0em
  body-lg:
    fontFamily: "Georgia"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  body:
    fontFamily: "Georgia"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0.01em
  body-sm:
    fontFamily: "Bloomberg"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  caption:
    fontFamily: "Bloomberg"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.02em
  label:
    fontFamily: "Bloomberg"
    fontSize: 14px
    fontWeight: 600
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

Bloomberg's design system bridges the gap between financial data and journalism. The system uses a clean, blue-accented interface for news articles while providing data-rich components for market coverage. The design draws subtle inspiration from the iconic Bloomberg Terminal without mimicking its dense orange-on-black aesthetic.

The design system powers Bloomberg.com, the Bloomberg app, Bloomberg TV digital, and the Terminal's news interface. It must serve financial professionals and general readers with market data, breaking news, and long-form features.

## Colors

Black `#000000` anchors the brand. Blue `#2094EA` provides a bright, financial-services-appropriate accent used for links, data highlights, and the brand mark. The neutral palette is clean and professional. The system uses color for market movement (green for up, red for down) consistent with financial conventions.

## Typography

Bloomberg is the custom headline typeface, a clean sans-serif. Georgia provides the serif body text for articles. The system uses compact sizes for market data displays and standard sizes for editorial content. The type system must accommodate both single-line data displays and long-form journalism.

## Layout

The homepage blends editorial stories with market data panels. Article pages use a single-column layout. The market data pages use dashboard-style layouts with tables, charts, and tickers. The system uses horizontal scroll for wide data tables. Content is organized into "TV", "Markets", "Tech", "Pursuits" sections.

## Components

Core components include MarketTicker (real-time index data with change indicators), ArticleCard (image, headline, source, timestamp), DataTable (sortable financial data with sticky headers), ChartWidget (interactive stock/crypto chart with time ranges), and the BreakingNewsAlert (push notification-style banner for urgent stories).

## Do's and Don'ts

Do use the Bloomberg blue for the brand and navigation. Don't use blue for market movement — use green (up) and red (down). Do show market data alongside relevant news stories. Don't use auto-play video on article pages. Do support both editorial and data-dense views. Don't hide the Terminal integration links — they're a key differentiator.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The market data dashboard collapses from multi-column to stacked below `992px`. Article pages maintain reading width. Data tables become horizontally scrollable on mobile. The TV section uses a full-width video player.

## Known Gaps

The Bloomberg Terminal has its own design language that predates the web design system. The Bloomberg TV digital platform uses video-first components. The mobile app has feature gaps compared to the website. Dark mode is not consistently implemented.
