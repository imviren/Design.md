---
name: Zapier
version: beta
description: >
  Zapier is an automation platform connecting apps, with a friendly, accessible design using a bold orange-yellow palette and flow-based visual language.
colors:
  primary: "#FF4A00"
  secondary: "#1A1A2E"
  accent: "#FF4A00"
  background: "#FFFFFF"
  surface: "#F8F8FA"
  ink: "#1A1A2E"
  ink-secondary: "#6B7280"
  border: "#E2E2E8"
  success: "#00C853"
  error: "#E53E3E"
  warning: "#F6AD55"
  info: "#3182CE"
typography:
  display-xl:
    fontFamily: "Inter"
    fontSize: 56px
    fontWeight: 800
    lineHeight: 1.0
    letterSpacing: -0.03em
  display-lg:
    fontFamily: "Inter"
    fontSize: 42px
    fontWeight: 800
    lineHeight: 1.05
    letterSpacing: -0.025em
  display-md:
    fontFamily: "Inter"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.02em
  display-sm:
    fontFamily: "Inter"
    fontSize: 24px
    fontWeight: 700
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
    fontFamily: "SF Mono, monospace"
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
  xs: 4px
  sm: 6px
  md: 8px
  lg: 12px
  xl: 16px
  full: 9999px
---

## Overview

Zapier's design language focuses on making automation visual and approachable. The brand orange (#FF4A00) is bold and energetic, communicating action and transformation. The core visual metaphor is the "Zap" — a connection between a trigger and an action, represented as a flow diagram with app icons, connecting lines, and logical branches.

The editor interface (Zap editor) is the heart of the product. It uses a step-based flow layout where each step is a card-like block showing the connected app, the operation, and configuration fields. Steps are connected by vertical lines with plus buttons for adding steps. This visual representation makes complex multi-step automations comprehensible at a glance.

Zapier's marketing site is clean and content-rich, using the orange accent sparingly for CTAs and headings. Product screenshots show the flow editor in context. The brand extends to a comprehensive library of app icons and integrations, each styled consistently.

## Colors

Zapier's orange is dominant and associated with all primary actions. Secondary colors are muted to let the orange stand out.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Brand mark, CTAs, active links |
| Secondary | {secondary} | Headings, dark elements |
| Background | {background} | Main content |
| Surface | {surface} | Cards, editor step backgrounds |
| Ink | {ink} | Primary text |
| Ink Secondary | {ink-secondary} | Labels, descriptions |
| Border | {border} | Dividers, step outlines |
| Success | {success} | Zap running, connected |

## Typography

Inter is the sole typeface, used across all surfaces with weights from 400 to 800. The brand uses 800 weight (extra bold) for display headings, creating a distinctive, punchy hierarchy. Body text is 16px with 1.6 line-height.

The Zap editor uses a slightly compressed scale: step titles at 14px, field labels at 13px, descriptions at 12px. This density is necessary for the multi-step form layout.

## Layout

The Zap editor uses a single-column centered flow layout. Each step is a 600px-wide card, connected by a vertical line with a circular plus button for adding steps. The trigger steps sit at the top, followed by action steps. Filter and delay steps sit between them.

The dashboard uses a sidebar-main layout with a 280px app sidebar. The main area shows Zaps in a table or grid view with status indicators.

Marketing pages use a centered layout with full-width feature sections, often using split layouts pairing text with editor screenshots.

## Components

The step card is the primary component: a 600px-wide card with app icon, step type label (Trigger/Action), and configuration form. Cards use {surface} background with {border} stroke and {rounded} lg (12px). Connecting lines are 2px solid {border} with a 32px circular plus button.

App icons are a key visual element — each connected service has a consistent square icon with rounded corners that appears in step cards, search results, and integration listings. Icon size varies by context (20px in-line, 40px in cards, 80px in integration pages).

The Zap status indicator uses a simple traffic-light system: green (running), red (off), yellow (paused). Status pills are {rounded} full with an icon and text.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Use the flow diagram as the primary visual | Use abstract non-visual metaphors for automation |
| Keep step cards self-contained and scannable | Make steps too wide or dense |
| Show app icons consistently throughout | Vary icon styles between contexts |
| Use orange sparingly for maximum impact | Flood the interface with orange |
| Show Zap status clearly and simply | Use ambiguous status indicators |

## Responsive Behavior

Below 1024px the Zap editor becomes single-column full-width. Below 768px step cards stack vertically with reduced padding. The app selector becomes a full-screen modal on mobile. The dashboard table switches to a card list below 640px.

## Known Gaps

Zapier uses many app-specific colors for third-party icons — these are not captured. The exact step card shadow and connecting line styling may vary. Zapier's interface has evolved significantly; newer UI patterns may differ.