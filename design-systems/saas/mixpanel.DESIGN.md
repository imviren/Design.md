---
name: Mixpanel
version: beta
description: >
  Mixpanel is a product analytics platform with a bold, colorful design using a deep teal brand color and event-focused data visualization.
colors:
  primary: "#1D1D2B"
  secondary: "#2D9CDB"
  accent: "#2D9CDB"
  background: "#FFFFFF"
  surface: "#F5F7FA"
  ink: "#1D1D2B"
  ink-secondary: "#6B7280"
  border: "#E2E6EF"
  success: "#22C55E"
  error: "#EF4444"
  warning: "#F59E0B"
  info: "#2D9CDB"
  dark-bg: "#1D1D2B"
  dark-surface: "#2D2D45"
  dark-ink: "#E8E8F0"
  dark-ink-secondary: "#8888AA"
  dark-border: "#3D3D55"
typography:
  display-xl:
    fontFamily: "Inter"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.03em
  display-lg:
    fontFamily: "Inter"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.025em
  display-md:
    fontFamily: "Inter"
    fontSize: 30px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.02em
  display-sm:
    fontFamily: "Inter"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: -0.015em
  text-xl:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-lg:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-base:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-sm:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0em
  text-xs:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0em
  mono:
    fontFamily: "JetBrains Mono, monospace"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.5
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

Mixpanel's design language has evolved significantly, moving from a playful, colorful brand to a more mature, data-focused aesthetic. The deep navy (#1D1D2B) paired with a blue accent (#2D9CDB) creates a professional, analytical feel. The design centers on event-based analytics — every user action is an event, and the interface is built around exploring, segmenting, and visualizing event data.

The core analysis interface uses a query builder that lets users define events, apply filters, and choose visualization types. The results render as interactive charts with table views below. Mixpanel's signature view is the user flow — a Sankey-style diagram showing how users navigate between events, with branch thickness representing volume.

Mixpanel's recent redesign unified the product experience across web and mobile, introduced a Cmd+K command palette, and modernized the visual design with cleaner spacing and refined typography. The brand maintains a distinctive identity through its color-coded event types and the Mixpanel wordmark with the iconic "p" arrow logo.

## Colors

The navy-blue palette is serious and analytical. Dark mode uses near-black backgrounds.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Sidebar, brand mark, headings |
| Accent | {accent} | Links, analysis CTAs |
| Background | {background} | Light mode |
| Surface | {surface} | Chart backgrounds, cards |
| Dark BG | {dark-bg} | Dark mode |
| Dark Surface | {dark-surface} | Dark cards |
| Ink | {ink} | Body text |
| Border | {border} | Chart gridlines |

## Typography

Inter is the sole typeface. The product uses a compact scale for data density: 14px body, 12-13px for labels. Marketing uses larger sizes with 56px hero headings.

Code uses JetBrains Mono at 12px for event property names. The type system is straightforward with clear weight hierarchy (400 body, 600 subheadings, 700 display).

## Layout

The analysis workspace uses a two-panel layout: the query builder panel (350px, left) and the results view (fluid, right). The query builder is always visible on desktop. The results area shows the chart with a data table below.

The dashboard view uses a card-based grid layout. Each card is a saved chart with a title, visualization, and optional description. Cards are 1/3 width by default.

User profiles show a timeline of events in reverse chronological order. Each event is a compact card with event name, timestamp, and property details.

## Components

The user flow diagram is Mixpanel's signature visualization. It renders as a left-to-right Sankey diagram with event nodes and connecting flows. Flow thickness represents event volume. Colors cycle through a ten-hue palette.

The query builder uses a form-like interface with: event selector (autocomplete dropdown), property filters (key-value pairs), and metric configuration (count, unique, sum). The "Run" button is prominent.

Buttons use 36px height with {rounded} md (6px). Primary buttons use {secondary} blue fill. Analysis controls use icon buttons with tooltips.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Make event analysis accessible without SQL | Require query language knowledge |
| Show user flow visualization clearly | Use complex diagrams that overwhelm |
| Keep chart interactions responsive | Use heavy rendering that lags |
| Provide clear filter and segment controls | Hide filtering capabilities |
| Support saved dashboards and reports | Force ad-hoc analysis only |

## Responsive Behavior

Below 1280px the query builder becomes collapsible. Below 1024px sidebar collapses. Dashboard grids stack below 768px. User flow diagrams simplify to linear views on mobile.

## Known Gaps

Mixpanel's 2024 redesign may have updated exact color values. The user flow diagram colors are approximated. Event property details component is simplified. Exact query builder layout varies by analysis type.