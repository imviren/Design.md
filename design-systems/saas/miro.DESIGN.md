---
name: Miro
version: beta
description: >
  Miro is an online whiteboard platform with a colorful, expansive design built around the infinite canvas and real-time collaboration.
colors:
  primary: "#FFD02E"
  secondary: "#050038"
  accent: "#FFD02E"
  background: "#FFFFFF"
  surface: "#F5F5F7"
  ink: "#050038"
  ink-secondary: "#6B6B8D"
  border: "#E2E2EE"
  success: "#00B383"
  error: "#FF4D4D"
  warning: "#FF8C00"
  info: "#4285F4"
  canvas-dot: "#C4C4D4"
typography:
  display-xl:
    fontFamily: "Inter"
    fontSize: 64px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.025em
  display-lg:
    fontFamily: "Inter"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display-md:
    fontFamily: "Inter"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.015em
  display-sm:
    fontFamily: "Inter"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.01em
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
    fontFamily: "SF Mono, monospace"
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
  xs: 4px
  sm: 6px
  md: 8px
  lg: 12px
  xl: 16px
  full: 9999px
---

## Overview

Miro's design language is centered on the infinite whiteboard — a boundless canvas that invites freeform thinking. The brand yellow (#FFD02E) is warm and optimistic, appearing in the logo, primary CTAs, and key UI accents against a deep navy (#050038) that anchors the brand. This yellow-navy combination is distinctive and memorable in the collaboration space.

The infinite canvas is the primary interface paradigm. Users can pan, zoom, place sticky notes, draw connections, embed documents, and sketch diagrams across an unlimited surface. The canvas uses subtle dot-grid background at low zoom levels that adjusts to grid lines at closer zooms. This grid provides spatial orientation without being visually noisy.

Miro's design extends to hundreds of templates, each styled consistently with the brand color palette. The template library uses card-based browsing with category navigation. The toolbar is contextual — showing relevant tools based on what's selected on the canvas — keeping the interface clean while providing access to Miro's extensive toolset.

## Colors

The yellow-navy combination is the most recognizable brand signature. Surface colors are neutral with cool undertones.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Brand mark, CTAs, highlights |
| Secondary | {secondary} | Text, navigation |
| Background | {background} | Page backgrounds |
| Surface | {surface} | Panels, toolbar |
| Ink | {ink} | Primary text |
| Ink Secondary | {ink-secondary} | Labels, metadata |
| Border | {border} | Panel dividers |
| Canvas Dot | {canvas-dot} | Grid background dots |

## Typography

Inter is the interface typeface across all surfaces. The canvas text tool supports multiple fonts (including headings, body, and monospace). The UI chrome uses Inter at 13-15px.

Marketing pages use larger Inter (64px hero) with bold weights. The Miro logo uses a custom wordmark, but all other text is rendered in Inter.

## Layout

The whiteboard canvas is full-screen with a floating toolbar (left side, 56px wide) and a top bar (48px) for the board name, share button, and collaboration indicators. The toolbar is icon-only with expandable sub-menus. Right-click context menus provide additional tool access.

Templates and dashboard views use a card-based grid layout with 16px gaps. The dashboard sidebar (280px) shows team boards, favorites, and recent boards. Board view uses a 280px left panel for frames and layers when visible.

## Components

Sticky notes are Miro's signature component. Notes are 160x160px squares with 12px padding and a slight rotation for the "sticky" look. Colors include yellow, green, blue, pink, purple, and orange. Text is 14px Inter within notes.

Connectors are bezier curves with arrow endpoints. They connect sticky notes, shapes, and other objects. Line color defaults to {ink-secondary} with 2px stroke.

The toolbar uses 40x40px icon buttons with tooltip labels. Active tools get a {surface} dark background. The toolbar stays visible during canvas pan/zoom but auto-hides when presenting.

Collaborator cursors show colored dots with user names. Each participant gets an automatically-assigned color from a 12-color palette.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Use the infinite canvas as the primary surface | Restrict to fixed page sizes |
| Keep sticky notes colorful and approachable | Use drab, uniform note colors |
| Show collaborator presence clearly | Make cursors hard to distinguish |
| Make templates visually consistent with brand | Let templates diverge in styling |
| Provide context-sensitive toolbars | Show all tools at all times |

## Responsive Behavior

Below 1024px the toolbar collapses to a bottom bar on mobile devices. Below 768px the canvas enters touch mode with pinch-zoom and two-finger pan. The sidebar overlay replaces the panel layout. The board becomes read-only on very small screens unless editing is explicitly enabled.

## Known Gaps

The exact sticky note rotation angle is an assumption. Canvas grid dot exact size and color may vary with zoom level. The collaborator color assignment algorithm is not documented. Miro's color palette has evolved across versions.