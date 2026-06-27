---
name: Amplitude
version: beta
description: >
  Amplitude is a product analytics platform with a data-dense, insight-focused design using a deep purple brand color and chart-heavy interfaces.
colors:
  primary: "#5A2D82"
  secondary: "#1A1A2E"
  accent: "#5A2D82"
  background: "#FFFFFF"
  surface: "#F8F7FA"
  ink: "#1A1A2E"
  ink-secondary: "#6B7280"
  border: "#E2E0ED"
  success: "#22C55E"
  error: "#EF4444"
  warning: "#F59E0B"
  info: "#5A2D82"
  dark-bg: "#0F0A1A"
  dark-surface: "#1A1230"
  dark-ink: "#ECE8F5"
  dark-ink-secondary: "#8880AA"
  dark-border: "#2A2245"
typography:
  display-xl:
    fontFamily: "Inter"
    fontSize: 52px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.03em
  display-lg:
    fontFamily: "Inter"
    fontSize: 38px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.025em
  display-md:
    fontFamily: "Inter"
    fontSize: 28px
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
    lineHeight: 1.6
    letterSpacing: 0em
  text-lg:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.6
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

Amplitude's design language is built for data exploration and insight discovery. The brand purple (#5A2D82) is distinctive and premium, differentiating Amplitude from the blue-dominated analytics market. The interface is dense but organized, with charts, tables, and filters working together to help product teams understand user behavior.

The core analysis interface uses a query-builder pattern: users select events, user segments, and metrics, and the results render as charts with summary tables below. The chart library includes line charts, bar charts, funnel analyses, retention cohorts, and user flow diagrams. The design challenge is making complex behavioral data comprehensible without overwhelming the user.

Amplitude's recent redesign (2023-2024) modernized the interface with increased whitespace, refined typography, and a cleaner navigation structure. The search-based command palette (Cmd+K) lets users quickly find projects, charts, and insights. The left sidebar organizes projects, while the top bar shows the current chart or analysis context.

## Colors

The purple brand is supported by neutral surfaces. Chart colors use a ten-color analytics palette.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Brand, links, CTAs |
| Background | {background} | Light mode |
| Surface | {surface} | Sidebar, chart backgrounds |
| Ink | {ink} | Body text |
| Dark BG | {dark-bg} | Dark mode |
| Dark Surface | {dark-surface} | Dark cards |
| Border | {border} | Chart gridlines |

## Typography

Inter is the interface typeface. The product uses a compressed scale: chart titles at 14px, axis labels at 11px, metric values at 20px. Marketing uses larger display sizes.

Code uses JetBrains Mono at 12px for event property names and SQL-like queries.

## Layout

The analysis workspace uses a three-panel layout: 240px left sidebar (projects, folders), fluid main area (chart + table), and 320px right panel (query builder). The query builder panel is collapsible.

The dashboard view uses a grid of chart widgets, similar to Datadog. Widgets are resizable and configurable. The event segmentation view shows a line chart with a data table below.

## Components

The query builder is Amplitude's signature component: a form-like interface with event selectors, property filters, and metric configuration. Each section is collapsible. The "Run" button triggers the analysis.

Charts use a consistent color palette: ten hues optimized for discriminability. Line charts use 2px strokes with hover tooltips. Funnel charts use decreasing bar heights with conversion percentages.

The user timeline component shows individual user events in chronological order. Each event is a row with timestamp, event name, and property details.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Make the query builder intuitive | Require SQL knowledge for analysis |
| Use consistent chart colors across analyses | Assign random colors per chart |
| Show funnel conversion clearly | Hide drop-off between steps |
| Provide cohort analysis as a core view | Treat retention as secondary |
| Keep dashboards customizable and shareable | Force fixed dashboard layouts |

## Responsive Behavior

Below 1280px the right query panel becomes an overlay. Below 1024px the sidebar collapses. Dashboard grids become single-column below 768px. Chart interaction switches to touch-friendly on mobile.

## Known Gaps

The exact chart color palette (10 colors) details are not documented here. Amplitude's recent redesign may have updated some tokens. The query builder exact field structure is simplified. Cohort visualization colors are beyond the scope of this file.