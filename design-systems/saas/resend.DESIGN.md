---
name: Resend
version: beta
description: >
  Resend is an email API platform with a clean, minimal design using a distinctive dark theme and a vibrant indigo brand color.
colors:
  primary: "#4F46E5"
  secondary: "#0A0A0A"
  accent: "#4F46E5"
  background: "#FFFFFF"
  surface: "#F5F5F5"
  ink: "#0A0A0A"
  ink-secondary: "#6B7280"
  border: "#E0E0E0"
  success: "#22C55E"
  error: "#EF4444"
  warning: "#F59E0B"
  info: "#4F46E5"
  dark-bg: "#0A0A0A"
  dark-surface: "#141414"
  dark-ink: "#F5F5F5"
  dark-ink-secondary: "#8B8B8B"
  dark-border: "#2A2A2A"
typography:
  display-xl:
    fontFamily: "Inter"
    fontSize: 64px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.03em
  display-lg:
    fontFamily: "Inter"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.025em
  display-md:
    fontFamily: "Inter"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.02em
  display-sm:
    fontFamily: "Inter"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.2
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

Resend's design language is defined by dark minimalism with a vibrant indigo accent. The brand indigo (#4F46E5) is striking and modern, appearing in the logo, interactive elements, and data visualizations. The interface is sparse and focused, with generous negative space that gives the content room to breathe.

The dashboard is centered around email analytics — send volume, delivery rates, open rates, and engagement metrics presented as clean charts and data cards. The aesthetic is restrained; there are no decorative flourishes, no illustrations — just data, code, and purpose-built interface elements. This reflects Resend's positioning as a developer tool for transactional email.

The documentation and marketing site share the same design language. The marketing site uses large display typography with the indigo accent appearing in code examples and CTAs. The API-first approach is reflected in the design: code snippets and API responses are prominent, product screenshots show the React email editor, and the overall feel is of a polished, modern developer experience.

## Colors

The indigo-dark palette is intentionally minimal. The dark mode is the preferred default for the dashboard.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Brand, CTAs, links |
| Background | {background} | Light mode |
| Dark BG | {dark-bg} | Dark mode (dashboard default) |
| Dark Surface | {dark-surface} | Dashboard cards, panels |
| Dark Ink | {dark-ink} | Dashboard text |
| Border | {border} | Light mode dividers |
| Success | {success} | Delivered rate |

## Typography

Inter is the sole typeface across all surfaces. Marketing uses a generous scale (64px hero) with tight letter-spacing. Dashboard text is 14-16px. Code uses JetBrains Mono at 14px with syntax highlighting using the brand indigo.

The type scale is conventional but well-proportioned, with clear hierarchy between display, heading, body, and caption sizes.

## Layout

The dashboard uses a sidebar-main layout with a 240px sidebar. The main area uses card-based data visualization grids. Email analytics are displayed on a dashboard with sparkline charts and metric cards.

The marketing site uses a centered layout at 1200px max-width with full-width code feature sections. Documentation uses a three-column layout with sidebar navigation, content area, and right TOC.

## Components

Metric cards show a single number (large, bold), a label, and a trend indicator (up/down arrow). Cards use {dark-surface} in dark mode with {dark-border} stroke and {rounded} lg (8px).

Code blocks use {dark-surface} with JetBrains Mono. The copy button appears on hover. API response examples are formatted with syntax highlighting.

Buttons use {primary} indigo fill with white text. Button height is 40px with {rounded} md (6px). Secondary buttons use a subtle outline style. The brand indigo is used consistently for all interactive elements.

Navigation uses text links with the indigo accent on active items. No background fills on nav items — just text color and weight changes.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Keep the dashboard minimal and data-focused | Add decorative elements |
| Use indigo for all interactive states | Mix multiple accent colors |
| Lead with API examples and code | Use generic marketing imagery |
| Default to dark mode in the dashboard | Force light mode |
| Show email analytics clearly and simply | Overcomplicate metric displays |

## Responsive Behavior

Below 1024px the sidebar collapses to icon-only. Below 768px dashboard card grids stack to single-column. Code blocks become horizontally scrollable. The email editor collapses to full-width. Touch targets are 44px minimum.

## Known Gaps

Resend's dashboard dark mode colors are approximations. The exact indigo (#4F46E5) is confirmed from the brand. The React email editor component details are not captured. Email template preview exact sizing is omitted. The analytics chart component colors (series colors) are not documented.