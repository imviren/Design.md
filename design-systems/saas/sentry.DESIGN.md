---
name: Sentry
version: beta
description: >
  Sentry is an error monitoring platform with a dark, data-dense design centered on the distinctive orange-red error brand color.
colors:
  primary: "#FB422A"
  secondary: "#1D1D1D"
  accent: "#FB422A"
  background: "#FFFFFF"
  surface: "#F5F5F5"
  ink: "#1D1D1D"
  ink-secondary: "#6E6E6E"
  border: "#E0E0E0"
  success: "#2ECC71"
  error: "#FB422A"
  warning: "#F39C12"
  info: "#3498DB"
  dark-bg: "#1A1A1A"
  dark-surface: "#242424"
  dark-ink: "#F0F0F0"
  dark-ink-secondary: "#8B8B8B"
  dark-border: "#333333"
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
    letterSpacing: -0.02em
  display-md:
    fontFamily: "Inter"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.015em
  display-sm:
    fontFamily: "Inter"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: -0.01em
  text-xl:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-lg:
    fontFamily: "Inter"
    fontSize: 16px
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

Sentry's design is defined by its purpose: making errors visible, scannable, and actionable. The brand orange-red (#FB422A) is one of the most aggressive primary colors in SaaS — it's the color of warnings, errors, and danger. This is intentional: Sentry's core value proposition is surfacing problems, and the color choice reinforces the emotional urgency of errors.

The dashboard is data-dense with a focus on tabular timelines, sparkline charts, and distribution graphs. Lists of errors show critical context at a glance: event count, user impact, first seen, last seen, and assignee. The design minimizes chrome to maximize signal. Filters, search, and project selectors are compact and collapsible.

Sentry supports both light and dark modes, with the dark mode being increasingly popular among developers who keep their IDEs in dark theme. The dark palette uses warm grays rather than pure blacks, creating a slightly softer reading experience for the typically stressful task of debugging.

## Colors

The Sentry orange-red is unmistakable. The rest of the palette is intentionally neutral to let the error data stand out.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Brand, errors, critical CTAs |
| Background | {background} | Light mode page |
| Dark BG | {dark-bg} | Dark mode page |
| Dark Surface | {dark-surface} | Dark mode cards |
| Ink | {ink} | Body text |
| Border | {border} | Table dividers |
| Success | {success} | Resolved status |

## Typography

Inter is the UI font across all surfaces. The dashboard uses a tight scale: most data is displayed at 13-14px to fit more information per view. Stack trace frames use JetBrains Mono at 13px with line numbers.

The Sentry marketing site uses larger display sizes (56px hero) with the same orange-red accent. The documentation uses a reading-optimized 16px body.

## Layout

The dashboard uses a sidebar-main layout with a 240px project sidebar. The main area is fluid with a top-level tab bar (Issues, Performance, Replays, etc.). Each tab has its own sub-layout optimized for the data type: Issues use a filterable table, Performance uses timeline charts, Replays use a video player with timeline scrubber.

The event detail view uses a split layout: stack trace on the left, context panels (breadcrumbs, tags, user) on the right. This is Sentry's most distinctive layout pattern.

## Components

The issue list is the primary component: table rows with severity icon, title, event count sparkline, and metadata. Each row links to the event detail. Rows are 48px in light mode, 40px in compact mode.

Sparkline charts are tiny inline SVGs showing event frequency over time. They use {primary} for error counts, {success} for resolved.

The stack trace component renders monospaced frames with file paths, line numbers, and code context. Frames from application code are highlighted with a {surface} background; framework frames are dimmed.

Status badges use {rounded} full pills. Resolved is {success} green, unresolved is {primary} orange-red, ignored is {ink-secondary} gray.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Use orange-red for error states and CTAs | Use the brand color for non-error UI |
| Show sparklines for event frequency | Show raw numbers without context |
| Highlight application frames in traces | Treat all stack frames equally |
| Provide compact and normal density modes | Force dense mode as default |
| Make filters compact and accessible | Hide critical filtering in sub-menus |

## Responsive Behavior

Below 1024px the sidebar collapses. Below 768px tables become card lists. Stack trace views switch to single-column on mobile. The event detail panels stack vertically below 640px. Touch targets are 44px minimum.

## Known Gaps

The exact dark mode palette is an approximation of Sentry's dark theme. Performance monitoring UI has additional color tokens not captured here. The Issues stream has evolved layout patterns across Sentry versions.