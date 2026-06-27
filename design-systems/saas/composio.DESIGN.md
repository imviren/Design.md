---
name: Composio
version: beta
description: >
  Composio is an AI agent integration platform with a futuristic, tech-forward design using a deep purple-blue palette and glowing accent colors.
colors:
  primary: "#6C5CE7"
  secondary: "#0A0A1A"
  accent: "#00D2FF"
  background: "#FFFFFF"
  surface: "#F5F3FF"
  ink: "#0A0A1A"
  ink-secondary: "#6B7280"
  border: "#E2DFF5"
  success: "#22C55E"
  error: "#EF4444"
  warning: "#F59E0B"
  info: "#6C5CE7"
  dark-bg: "#0A0A1A"
  dark-surface: "#14142E"
  dark-ink: "#EDEDF5"
  dark-ink-secondary: "#8888AA"
  dark-border: "#222244"
  glow: "#00D2FF"
typography:
  display-xl:
    fontFamily: "Inter"
    fontSize: 60px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.03em
  display-lg:
    fontFamily: "Inter"
    fontSize: 44px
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

Composio's design language embraces the "AI-native" aesthetic — dark, glowing, and slightly futuristic. The brand purple (#6C5CE7) is augmented by a cyan accent (#00D2FF) that creates a neon glow effect on interactive elements. This glowing accent, combined with dark gradient backgrounds, gives the brand a sophisticated tech feel reminiscent of sci-fi interfaces.

The product interface is centered around connecting AI agents to external tools and APIs. The visual metaphor is one of connection and integration — network graphs, flow diagrams, and connector components make the integration structure visible. Dashboard cards glow with the accent color when agents are active, creating a sense of a living system.

The marketing site uses animated gradient backgrounds, floating geometric shapes, and glowing button effects. The dark theme is the default experience, creating an immersive, technology-forward brand impression. Typography is bold and confident, using heavy weights and tight letter-spacing.

## Colors

The purple-cyan glow palette is the defining visual signature. Both light and dark themes are supported.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Brand, CTAs, links |
| Accent | {accent} | Glow effects, active states |
| Background | {background} | Light mode pages |
| Dark BG | {dark-bg} | Dark mode (default) |
| Dark Surface | {dark-surface} | Cards, panels |
| Glow | {glow} | Neon accent, hover states |
| Ink | {ink} | Body text |
| Border | {border} | Light mode dividers |

## Typography

Inter is the single typeface across all surfaces. Marketing uses extreme bold weights (700-800) with tight letter-spacing (-0.03em) for a bold, confident feel. Body text is 15px with 1.6 line-height.

Code uses JetBrains Mono at 13px. API endpoints and integration code are displayed prominently, with the cyan accent used for syntax highlighting of key terms.

## Layout

The dashboard uses a sidebar-main layout with 240px sidebar. The dark sidebar uses {dark-surface} with {primary} purple active indicators. The main area uses card-based grids for integration management.

The integration flow editor uses a horizontal pipeline layout: trigger → action → action, with connector nodes between steps. Each step card shows the connected tool icon, operation, and configuration.

Marketing pages use full-width sections with dark gradient backgrounds. The hero section typically features an animated integration diagram with glowing connection lines.

## Components

Integration cards show the connected service icon, name, and connection status. Active connections glow with {glow} cyan. Cards use {dark-surface} with {dark-border} and a subtle purple tint on hover.

The glow button is the signature component: {primary} purple background with a cyan (#00D2FF) inner glow on hover. The glow is achieved with box-shadow: 0 0 20px rgba(0,210,255,0.4). Button height is 44px with {rounded} md (6px).

Flow diagram nodes show connected services as circular icons connected by lines with direction arrows. Active connections glow. The flow autolayout arranges nodes in a left-to-right DAG.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Use the purple-cyan glow aesthetic | Use flat, non-glowing design patterns |
| Keep dark mode as the default experience | Use light mode as primary |
| Show integration connections visually | Hide integration logic behind text |
| Use glowing effects on interactive elements | Apply glow to static content |
| Make the AI-agent connection visible | Abstract the connection layer |

## Responsive Behavior

Below 1024px the sidebar collapses to icon-only. Below 768px dashboard grids stack to single-column. The integration flow editor becomes a vertical list instead of horizontal pipeline. Touch targets are 44px minimum.

## Known Gaps

Composio's design is evolving rapidly. Exact glow shadow values may differ. The integration flow editor layout details are approximate. Some dashboard UI may use different color tokens. Animation durations and easing curves are not captured.