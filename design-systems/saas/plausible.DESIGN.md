---
name: Plausible
version: beta
description: >
  Plausible is a lightweight, open-source web analytics platform with a clean, accessible design using a warm green brand color and ultra-simple dashboards.
colors:
  primary: "#5850EC"
  secondary: "#1A1A2E"
  accent: "#5850EC"
  background: "#FFFFFF"
  surface: "#F5F5FA"
  ink: "#1A1A2E"
  ink-secondary: "#6B7280"
  border: "#E0E0EC"
  success: "#22C55E"
  error: "#EF4444"
  warning: "#F59E0B"
  info: "#5850EC"
  dark-bg: "#1A1A2E"
  dark-surface: "#25253D"
  dark-ink: "#E8E8F0"
  dark-ink-secondary: "#8888AA"
  dark-border: "#353555"
typography:
  display-xl:
    fontFamily: "Inter"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.025em
  display-lg:
    fontFamily: "Inter"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  display-md:
    fontFamily: "Inter"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.015em
  display-sm:
    fontFamily: "Inter"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: -0.01em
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

Plausible's design language embodies the "less is more" philosophy of web analytics. The brand indigo (#5850EC) is distinctive and modern, appearing in the logo, primary CTAs, and chart accents. The design is intentionally minimal — no complex dashboards, no nested navigation, no overwhelming data tables. Just the essential metrics presented clearly.

The dashboard is a single-page view showing: current visitors (realtime), time-series chart, top sources, top pages, countries, and devices. Each section is a compact card with clear labeling. The realtime counter is prominently displayed at the top, showing active visitors with a subtle pulse animation. The entire dashboard loads in under 100ms, reinforcing the "lightweight" brand promise.

Plausible's marketing site mirrors this simplicity. Clean typography, limited color palette, and clear messaging. The open-source nature is highlighted throughout, with a "self-host" option prominently featured. The design feels honest and transparent — values that align with the privacy-focused analytics mission.

## Colors

The indigo palette is restrained and purposeful. Dark mode is fully supported.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Brand, CTAs, chart lines |
| Background | {background} | Dashboard |
| Surface | {surface} | Metric cards, panels |
| Ink | {ink} | Headings, values |
| Ink Secondary | {ink-secondary} | Labels |
| Border | {border} | Card borders |
| Dark BG | {dark-bg} | Dark mode |

## Typography

Inter is the single typeface. The dashboard uses generous sizing for easy scanning: visitor count at 32px bold, metric values at 24px, labels at 14px. Marketing pages use 48px hero headings.

Code uses JetBrains Mono at 13px for the integration snippet and API examples.

## Layout

The dashboard is a single-column layout with a 48px top bar (site selector, date range, settings) and a scrollable content area. The content is organized as a vertical stack: realtime counter, chart, then metric grids (sources, pages, countries, devices).

The marketing site uses a centered layout at 1000px with full-width sections. The hero features the realtime counter as the central visual element.

## Components

The realtime visitor counter is Plausible's signature component: a large number (32px bold) showing current visitors, with a pulsing green dot. Underneath, a compact list of current pages being viewed, updating in real-time.

The time-series chart is a simple area chart with {primary} indigo fill. The gradient fades from 30% opacity to 0. Hover shows date and value tooltip. The chart animates on data load.

Metric cards show: source/page name, visitor count, and % change. Cards use {surface} background with {rounded} lg (8px). The change percentage is colored {success} green for up, {error} red for down.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Keep the dashboard to a single page | Add tabs or drill-down navigation |
| Show realtime visitors prominently | Hide current activity |
| Minimize page load time | Use heavy JavaScript frameworks |
| Display only essential metrics | Add feature creep |
| Make the privacy stance visible in design | Collect or request unnecessary data |

## Responsive Behavior

Below 1024px metric grids collapse from 3-column to 1-column. Below 768px the chart reduces height. The realtime counter scales down proportionally. Bottom nav replaces top bar on mobile.

## Known Gaps

The exact indigo (#5850EC) is the Plausible brand color. Dark mode palette values are approximations. The chart area gradient and animation details may vary. Self-hosted instances may use different default colors.