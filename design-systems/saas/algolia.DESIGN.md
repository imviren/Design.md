---
name: Algolia
version: beta
description: >
  Algolia is a search API platform with a vibrant, tech-forward design using a bright blue brand color and search-first interface patterns.
colors:
  primary: "#003DFF"
  secondary: "#1A1A2E"
  accent: "#003DFF"
  background: "#FFFFFF"
  surface: "#F5F7FB"
  ink: "#1A1A2E"
  ink-secondary: "#6B7280"
  border: "#E2E6EF"
  success: "#22C55E"
  error: "#EF4444"
  warning: "#F59E0B"
  info: "#003DFF"
  dark-bg: "#0A0A1A"
  dark-surface: "#14142E"
  dark-ink: "#EDEDF5"
  dark-ink-secondary: "#8888AA"
  dark-border: "#222244"
typography:
  display-xl:
    fontFamily: "Inter"
    fontSize: 64px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.03em
  display-lg:
    fontFamily: "Inter"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.025em
  display-md:
    fontFamily: "Inter"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.02em
  display-sm:
    fontFamily: "Inter"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: -0.015em
  text-xl:
    fontFamily: "Inter"
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  text-lg:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  text-base:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  text-sm:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-xs:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0em
  mono:
    fontFamily: "JetBrains Mono, monospace"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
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
  md: 6px
  lg: 8px
  xl: 12px
  full: 9999px
---

## Overview

Algolia's design language is built around the concept of instant search — fast, predictive, and visually clear. The brand blue (#003DFF) is bold and confident, communicating speed and reliability. The design emphasizes search as the primary interaction pattern, with prominent search bars, instant result previews, and faceted navigation components.

The dashboard (Algolia Dashboard) focuses on search analytics, index management, and configuration. The interface is data-dense but organized, with clear sections for API keys, indices, rules, and synonyms. The search preview component lets developers test search queries directly in the dashboard, showing results in real-time with ranking details.

Algolia's marketing site and documentation use the same design language. The documentation is particularly well-organized, with categorized sections, embedded search demos, and API reference pages that include interactive code examples. The brand blue appears in links, code keyword highlighting, and primary CTAs.

## Colors

The blue brand palette is supported by cool neutrals. Dark mode is available for the dashboard.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Brand, CTAs, links |
| Background | {background} | Marketing, docs |
| Surface | {surface} | Cards, code block bg |
| Ink | {ink} | Body text |
| Dark BG | {dark-bg} | Dashboard dark mode |
| Dark Surface | {dark-surface} | Dark cards, panels |
| Border | {border} | Dividers |

## Typography

Inter is the single typeface across all surfaces. Marketing uses a generous scale (64px hero) with 700 weight. Documentation uses 16px body text. Dashboard uses 14px UI text.

Code uses JetBrains Mono at 14px. Algolia API examples are syntax-highlighted with the brand blue as the keyword color.

## Layout

The dashboard uses a sidebar-main layout with a 240px sidebar. Indices, API keys, and configuration each have dedicated sections. The search preview is a 50/50 split layout: query configuration on the left, results on the right.

Documentation uses a three-column layout: 280px sidebar, fluid content, 200px right TOC. Documentation search is powered by Algolia itself, with instant results in a dropdown.

Marketing pages use centered layouts with full-width feature sections. The hero typically includes a search bar animation demonstrating instant results.

## Components

The search preview component is Algolia's signature UI: a query input at the top, configuration panels on the left, and results on the right. Results show ranking scores, highlighting, and metadata.

Search bars in documentation use a 40px input with {primary} blue focus ring. The search dropdown shows categorized results (sections, pages, API references) with highlights matching the query.

Dashboard tables show index statistics: records count, last build time, operations per second. Tables use 48px rows with alternating {surface} backgrounds for readability.

Buttons use {primary} blue fill with white text at 40px height. The blue is used consistently for primary actions.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Make search the dominant interaction | Hide search behind a menu icon |
| Show instant search results | Require pressing Enter |
| Display ranking and relevance details | Hide search logic from developers |
| Use blue for interactive elements | Use blue for non-interactive text |
| Keep dashboard organized by concern | Mix indices, keys, and settings |

## Responsive Behavior

Below 1024px dashboard sidebar collapses to icon-only. Below 768px search preview becomes single-column. Documentation sidebar becomes overlay. The search result dropdown becomes full-screen on mobile.

## Known Gaps

The exact blue (#003DFF) is the current brand color but has changed over time. Dark mode dashboard colors are approximate. The search preview component exact layout varies. InstantSearch UI library components are not documented here.