---
name: Datadog
version: beta
description: >
  Datadog is a monitoring and analytics platform with a dense, data-rich design using a purple brand color and customizable dashboard visualizations.
colors:
  primary: "#632CA6"
  secondary: "#1D1D1D"
  accent: "#632CA6"
  background: "#FFFFFF"
  surface: "#F5F5F5"
  ink: "#1D1D1D"
  ink-secondary: "#6B6B6B"
  border: "#E0E0E0"
  success: "#22C55E"
  error: "#EF4444"
  warning: "#F59E0B"
  info: "#632CA6"
  dark-bg: "#1D1D1D"
  dark-surface: "#2D2D2D"
  dark-ink: "#F0F0F0"
  dark-ink-secondary: "#8B8B8B"
  dark-border: "#404040"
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
    fontSize: 32px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.02em
  display-sm:
    fontFamily: "Inter"
    fontSize: 24px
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

Datadog's design language is built for maximum data density. The platform is one of the most information-rich SaaS products, displaying multiple time-series graphs, host maps, trace waterfalls, and log streams on a single screen. The brand purple (#632CA6) appears in the logo, navigation, and key UI accents, but the interface is intentionally neutral to let the vibrant data visualizations take center stage.

The dashboard is the core interface — a customizable grid of widgets (graphs, tables, top lists, heat maps) that users arrange to monitor their infrastructure. Each widget has its own color scheme for data series, selected from a palette designed for maximum discriminability. The layout is dense: widgets sit on a 12-column grid with minimal padding between them.

Dark mode is the dominant experience in Datadog, used by most engineers who spend long hours monitoring production systems. The dark palette uses warm grays that reduce eye strain. The brand purple appears in navigation links, active states, and the "Add Widget" buttons. APM traces use a warm color gradient (red → yellow → green) to indicate service health.

## Colors

The purple brand is subtle in the product. Data visualization colors are more prominent.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Brand, navigation active |
| Background | {background} | Light mode |
| Dark BG | {dark-bg} | Dark mode (primary experience) |
| Dark Surface | {dark-surface} | Dashboard cards, panels |
| Ink | {ink} | Light mode text |
| Border | {border} | Dividers |

## Typography

Inter is the interface typeface. Dashboard uses a compressed scale: widget titles at 14px, metric values at 20px, axis labels at 11px. The goal is fitting as much information as possible without scrolling.

Monospace uses JetBrains Mono at 12px for log viewer and trace details. This small size is necessary for reading long stack traces.

## Layout

The dashboard uses a grid-based widget layout. The default is a 12-column grid with widgets spanning 2, 3, 4, 6, or 12 columns. Widgets have 8px gutter spacing. The layout is fully customizable by the user.

APM service pages use a top-down layout: service overview → resource list → trace detail, each section expanding as the user drills down. The trace waterfall shows spans as horizontal bars with timing.

The infrastructure list uses a table with host-level metrics, tags, and status indicators. Rows are 40px with compact padding.

## Components

The time-series graph widget is Datadog's signature component. It renders multiple metric lines on a shared timeline, with hover tooltips showing exact values. The graph uses a 12-color palette (optimized for colorblind safety) with solid fills for areas.

The host map is a hexbin grid showing infrastructure as colored hexagons. Color intensity represents metric value, with the brand purple at the high end. Hover shows host details.

Log viewer uses a virtualized list of log entries. Each row shows timestamp (12px), severity badge, service name, and message. Severity badges: error (red), warn (yellow), info (blue).

Buttons in the dashboard are small (32px) and compact. The "Add Widget" button uses {primary} purple with a plus icon. Most dashboard controls are icon-only with tooltips.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Maximize data density in dashboards | Add unnecessary whitespace |
| Use the graph color palette consistently | Use random colors for data series |
| Default to dark mode for the product | Use light mode as default |
| Make dashboards fully customizable | Force a fixed layout |
| Show all data at multiple granularities | Limit to single time ranges |

## Responsive Behavior

Datadog is primarily a desktop product. Below 1280px dashboard widgets stack vertically instead of grid layout. APM traces become single-column. The sidebar collapses to icon-only below 1024px. Mobile experience is limited to alert acknowledgment and basic monitoring.

## Known Gaps

The exact 12-color graph palette is not documented here (Datadog uses a proprietary discriminable palette). APM coloring by service health is approximate. Dashboard widget dimensions are user-customizable. Log viewer colors for different log levels are approximate.