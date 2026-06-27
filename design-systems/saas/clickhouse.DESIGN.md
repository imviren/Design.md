---
name: ClickHouse
version: beta
description: >
  ClickHouse is a real-time analytics database with a bold, technical design using a distinctive red-black palette and data-visualization-heavy interface.
colors:
  primary: "#FF3D00"
  secondary: "#000000"
  accent: "#FF3D00"
  background: "#FFFFFF"
  surface: "#F4F5F7"
  ink: "#0A0A0A"
  ink-secondary: "#6B7280"
  border: "#E2E4E8"
  success: "#22C55E"
  error: "#FF3D00"
  warning: "#F59E0B"
  info: "#3B82F6"
  dark-bg: "#0D0D0D"
  dark-surface: "#1A1A1A"
  dark-ink: "#F0F0F0"
  dark-ink-secondary: "#888888"
  dark-border: "#2A2A2A"
typography:
  display-xl:
    fontFamily: "Inter"
    fontSize: 64px
    fontWeight: 800
    lineHeight: 1.0
    letterSpacing: -0.03em
  display-lg:
    fontFamily: "Inter"
    fontSize: 48px
    fontWeight: 800
    lineHeight: 1.05
    letterSpacing: -0.025em
  display-md:
    fontFamily: "Inter"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.02em
  display-sm:
    fontFamily: "Inter"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.015em
  text-xl:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  text-lg:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  text-base:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  text-sm:
    fontFamily: "Inter"
    fontSize: 13px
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
    fontSize: 13px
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

ClickHouse's design language is bold and uncompromising — a red-black palette that signals speed and power. The brand red (#FF3D00) is intense and aggressive, used prominently in the logo, CTAs, and data visualizations. The design targets developers and data engineers who appreciate density, performance, and minimal ornamentation.

The documentation and website prioritize technical content over marketing gloss. Code examples are featured prominently, query results are shown in formatted tables, and performance benchmarks are displayed as visual indicators. The aesthetic is closer to a technical specification than a traditional marketing site, which aligns with ClickHouse's audience of database professionals.

The product interface (ClickHouse Cloud) uses a clean dark-mode-first design with the red accent appearing in query buttons, status indicators, and chart elements. Data visualizations use a warm color palette anchored by the brand red, creating consistency between marketing and product surfaces.

## Colors

The red-black palette is intentionally limited. Dark mode is the primary experience for the cloud product.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Brand, CTAs, accent elements |
| Background | {background} | Light mode pages |
| Dark BG | {dark-bg} | Dark mode (primary) |
| Dark Surface | {dark-surface} | Cards, code blocks |
| Dark Ink | {dark-ink} | Dark mode text |
| Ink | {ink} | Light mode text |
| Success | {success} | Query success, performance |

## Typography

Inter is used across all surfaces, with 800 weight (extra bold) for display headings. This heavy weight gives the typography a powerful, confident presence. Body text is 15px with 1.6 line-height.

Code uses JetBrains Mono at 13px. Code blocks are prominent throughout the site, often taking up a third or more of the page width in documentation sections. SQL keywords are highlighted in the brand red in code examples.

## Layout

Documentation uses a three-column layout: 280px sidebar, fluid content (~800px max), and 200px right TOC. The sidebar is searchable with categorized sections. Content pages are dense with minimal vertical padding.

The ClickHouse Cloud dashboard uses a dark sidebar-main layout. Query results display in virtualized tables. Monitoring dashboards use chart grids with real-time updating visualization panels.

Marketing pages use a centered layout at 1200px with full-width hero sections that often feature terminal-style animations.

## Components

Query playground is the signature component: a code editor (SQL) with a run button (brand red), results table, and execution stats. The editor uses JetBrains Mono at 14px with dark background. The run button uses {primary} red fill at 40px height.

Charts use the brand red as the default series color. Line charts have 2px stroke, bar charts use 80% opacity fills. Chart tooltips show formatted numbers with dark backgrounds.

Status badges use {rounded} full pills. Query status shows green (success), red (error), or yellow (running).

Navigation uses a text-link style with {primary} red for active items. No background colors on nav items — just text weight and color changes.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Use red as the dominant brand color | Use red for non-primary elements |
| Lead with code examples and benchmarks | Use generic marketing imagery |
| Prioritize data density in dashboards | Pad dashboards with whitespace |
| Use dark mode as the cloud default | Force light mode |
| Show query performance metrics prominently | Hide execution details |

## Responsive Behavior

Below 1024px documentation sidebar becomes hamburger. Below 768px code blocks become horizontally scrollable. The query playground collapses to single-column. Dashboard chart grids switch to single-column stacking below 640px.

## Known Gaps

ClickHouse Cloud UI colors are approximations based on the product. The exact red shade may vary between marketing and cloud product. Syntax highlighting color scheme is not documented. The OLBench benchmark visualization colors are omitted.