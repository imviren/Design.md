---
name: Figma
version: beta
description: >
  Figma's design is a collaborative canvas interface with a purple-centric brand system and a focus on layer-based tooling.
colors:
  primary: "#A259FF"
  secondary: "#1E1E1E"
  accent: "#F24E1E"
  background: "#FFFFFF"
  surface: "#F5F5F5"
  ink: "#1E1E1E"
  ink-secondary: "#7B7B7B"
  border: "#E1E1E1"
  success: "#1BC47D"
  error: "#F24E1E"
  warning: "#FFC700"
  info: "#A259FF"
  selection: "#486BFF"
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
    lineHeight: 1.5
    letterSpacing: 0em
  text-lg:
    fontFamily: "Inter"
    fontSize: 18px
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
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-xs:
    fontFamily: "Inter"
    fontSize: 11px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0em
  mono:
    fontFamily: "JetBrains Mono, SF Mono, monospace"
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

Figma's design identity revolves around the concept of the infinite canvas — a zoomable, pannable workspace that mirrors the designer's mental model. The brand purple is distinctive and memorable, appearing in the logo, marketing, and key interactive elements. The interface itself is neutral and utilitarian, designed to recede so the user's work takes center stage.

The toolbar-and-layers paradigm follows decades of design tool convention, refined with modern sensibilities. Figma's innovation in design is primarily collaborative and infrastructural (multiplayer cursors, component libraries, version history) rather than visual. The interface uses dense, compact panels that maximize canvas space, with properties and layers organized in collapsible right-side panels.

The brand extends from the web app into marketing with bold purple gradients, geometric abstract shapes, and motion that feels organic and flowing. Community assets use the same visual language, creating a recognizable ecosystem.

## Colors

Figma's brand purple is the primary identifier. The editor UI uses a neutral gray palette where tool panels are subtly differentiated from the canvas.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Brand, active states, links |
| Accent | {accent} | Selection controls, warnings |
| Background | {background} | Modal, marketing backgrounds |
| Surface | {surface} | Panel backgrounds |
| Selection | {selection} | Object selection, frame highlights |
| Border | {border} | Panel dividers, input borders |

## Typography

Inter is the interface typeface across all of Figma. The editor uses a compact scale: property labels at 11px, body text at 12px, and panel headers at 14px. Marketing pages use a dramatically larger scale with 64px hero text.

JetBrains Mono is used for code-related UI. Figma's own font picker within the editor spans the full Google Fonts library, but the chrome itself is exclusively Inter.

## Layout

The Figma editor uses a three-panel layout: a 48-64px left toolbar, a 240px left layers/assets panel, a 240-320px right properties panel, and the infinite canvas in the center. Panels can be collapsed individually. The top bar is 48px tall with file name, toolbar actions, and collaboration indicators.

Marketing pages use a centered 12-column grid at 1280px max-width. Hero sections frequently use split layouts with product UI on one side and explanatory text on the other.

## Components

Toolbar buttons are icon-only, 32x32px, with tooltip labels on hover. Active tools show a {primary} purple fill. The color picker is a custom component with hex input, eyedropper, and recently-used swatches.

Panels are collapsible sections with 8px internal padding. Panel headers are 14px bold Inter with a chevron toggle. Layer items show thumbnail previews and double-click to rename.

The multiplayer cursor system shows colored circles with user avatars. Each collaborator gets an automatically-assigned hue. Cursor positions update in real-time via WebSocket.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Keep the canvas area dominant | Overcrowd the side panels |
| Use purple sparingly as an accent | Apply purple to non-interactive elements |
| Show collaborator presence clearly | Block the canvas with modals |
| Enable infinite zoom and pan | Constrain the viewport |
| Use compact property panels | Waste vertical space |

## Responsive Behavior

Figma is primarily a desktop application via browser. Below 1280px side panels collapse to icon-only. Below 768px the editor enters a mobile viewer mode (read-only). Touch targets on the canvas use 44px minimum. The prototype player adapts to device frames.

## Known Gaps

The exact selection blue (#486BFF) and its relationship to the brand purple is unclear. Dark mode palette (Figma recently shipped dark mode) values are approximate. The toolbar icon grid and specification may not reflect current versions.