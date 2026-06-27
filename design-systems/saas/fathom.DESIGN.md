---
name: Fathom
version: beta
description: >
  Fathom is a privacy-focused web analytics platform with a clean, minimal design using a distinctive teal brand color and simple data dashboards.
colors:
  primary: "#00BFA5"
  secondary: "#1A202C"
  accent: "#00BFA5"
  background: "#FFFFFF"
  surface: "#F7FAFC"
  ink: "#1A202C"
  ink-secondary: "#718096"
  border: "#E2E8F0"
  success: "#22C55E"
  error: "#EF4444"
  warning: "#F59E0B"
  info: "#00BFA5"
  dark-bg: "#1A202C"
  dark-surface: "#2D3748"
  dark-ink: "#E2E8F0"
  dark-ink-secondary: "#A0AEC0"
  dark-border: "#4A5568"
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

Fathom's design language is a direct reflection of its product philosophy: simple, private, and fast. The brand teal (#00BFA5) is calm and trustworthy — a deliberate contrast to the anxiety-inducing dashboards of traditional analytics platforms. The interface strips analytics down to its essentials: page views, visitors, bounce rate, and visit duration, presented in a clean, single-page dashboard.

The Fathom dashboard is intentionally limited. A single-page view shows: a summary bar with key metrics, a time-series sparkline, a top pages table, and referral/source breakdowns. There are no funnels, no cohort analyses, no A/B test results. This simplicity is the design's defining feature — it resists feature creep in favor of clarity.

The marketing site follows the same philosophy: clean typography, generous whitespace, and a clear value proposition. The teal accent is used sparingly in CTAs and links. The brand positions itself against Google Analytics, and the design language reinforces the "simple alternative" message.

## Colors

The teal palette is small and intentional. Dark mode inverts to cool grays.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Brand, CTAs, links |
| Background | {background} | Dashboard background |
| Surface | {surface} | Cards, metric blocks |
| Ink | {ink} | Metric values, headings |
| Ink Secondary | {ink-secondary} | Labels, sources |
| Border | {border} | Table dividers |
| Dark BG | {dark-bg} | Dark mode |

## Typography

Inter is the sole typeface. The dashboard uses a focused scale: metric values at 28px bold, page titles at 15px, source labels at 14px. The simplicity of the data allows for generous font sizes.

Marketing uses larger display sizes (48px hero) with the same clean, readable approach.

## Layout

Fathom uses a single-column, single-page dashboard layout. The structure is: site selector (top bar), metric overview cards (4 across), time-series chart (full width), and data tables (pages, referrers, browsers, countries). No sidebar, no nested navigation.

The marketing site uses a centered layout at 1000px max-width. Feature sections are alternating text-image blocks with generous vertical spacing.

## Components

Metric cards show a single number (28px bold), a label (14px), and a trend indicator. Cards use {surface} background with {border} stroke and {rounded} lg (8px). Trend direction is shown with an arrow and percentage in {success} green or {error} red.

The time-series chart is a simple line or area chart showing visitors over time. The default period is 30 days. Hover shows a tooltip with the date and value. The chart uses {primary} teal fill.

Data tables are minimal: 2-3 columns (name, count, % of total). Rows are 40px with light dividers. Top rows are often highlighted.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Keep the dashboard to a single page | Add nested navigation or tabs |
| Show only essential metrics | Add feature-bloat analytics |
| Use the teal accent sparingly | Overuse the brand color |
| Make the page load instantly | Show loading spinners |
| Represent privacy in the design language | Collect or display personal data |

## Responsive Behavior

Below 1024px the metric cards stack to 2-column. Below 768px they stack to single-column. The time-series chart reduces height. Tables become horizontally scrollable. The marketing site stacks sections vertically.

## Known Gaps

Fathom's dashboard is intentionally simple — most analytics features are absent by design. The exact teal (#00BFA5) is from the Fathom brand. Dark mode colors are estimates. The time-series chart rendering library is not specified.