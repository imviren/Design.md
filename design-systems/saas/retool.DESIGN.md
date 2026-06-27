---
name: Retool
version: beta
description: >
  Retool is an internal tool builder with a utilitarian, developer-focused design using a modern blue-gray palette and component-centric interface.
colors:
  primary: "#3B82F6"
  secondary: "#111827"
  accent: "#3B82F6"
  background: "#FFFFFF"
  surface: "#F9FAFB"
  ink: "#111827"
  ink-secondary: "#6B7280"
  border: "#E5E7EB"
  success: "#22C55E"
  error: "#EF4444"
  warning: "#F59E0B"
  info: "#3B82F6"
  dark-bg: "#111827"
  dark-surface: "#1F2937"
  dark-ink: "#F9FAFB"
  dark-ink-secondary: "#9CA3AF"
  dark-border: "#374151"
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

Retool's design language is utilitarian and component-first, reflecting its mission of enabling rapid internal tool development. The brand uses a standard blue (#3B82F6) as the primary accent — intentionally generic, since Retool is a platform for building tools that should look like they belong to the builder's company, not Retool. The design philosophy is "get out of the way."

The Retool editor is the core product — a drag-and-drop interface for building internal tools. The layout mirrors an IDE: a left panel with the component tree and query manager, a center canvas showing the tool preview, and a right panel for component properties. The canvas updates in real-time as components are added and configured.

Retool's own website and documentation follow the same utilitarian ethos. Clean, readable, and focused on functionality. The blue accent appears in CTAs and links, but the overall impression is neutral and professional. This restraint is intentional — Retool wants its users' tools to be the visual focus.

## Colors

The blue palette is intentionally standard. Dark mode follows the Tailwind default palette.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Buttons, links, editor accents |
| Background | {background} | Light mode |
| Surface | {surface} | Canvas, panels |
| Ink | {ink} | Body text |
| Dark BG | {dark-bg} | Dark mode |
| Dark Surface | {dark-surface} | Editor panels |
| Border | {border} | Grid guides |

## Typography

Inter is the sole typeface. The editor uses 13-14px for property labels and table data. The component tree uses 13px. Display sizes are moderate (48px max).

Code uses JetBrains Mono at 13px. The query editor (JavaScript/SQL) uses syntax highlighting with the Retool blue accent.

## Layout

The Retool editor uses a three-panel layout: 240px left panel (query manager + component tree), fluid canvas area, and 300px right properties panel. The canvas shows the tool being built in real-time. A 48px top bar shows the app name and preview/share buttons.

Retool's documentation uses a three-column layout: 280px sidebar, fluid content, 200px right TOC.

## Components

The component tree shows the app's component hierarchy as an indented list. Each component shows its type (icon) and name. Dragging reorders components.

The property panel shows configuration fields for the selected component. Fields are grouped by category (Data, Style, Behavior). Input types include text, number, select, color picker, and JSON editor.

The table component is the most commonly used tool component. It supports sorting, filtering, pagination, and inline editing. Columns can be resized and reordered.

Buttons in the editor are compact (32px) with icon+label. Primary actions use {primary} blue fill. Canvas controls (zoom, fit, undo/redo) are in the top bar.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Keep the editor canvas responsive | Make the canvas lag behind property changes |
| Organize the component tree clearly | Let components get lost in a flat list |
| Provide real-time preview of changes | Require manual refresh to see updates |
| Make queries and components visible together | Hide the data layer from the builder |
| Keep the property panel organized by category | Mix styling and data settings |

## Responsive Behavior

The Retool editor requires 1280px minimum width. Below that, panels collapse to overlays. Built apps are responsive based on the builder's configuration. Documentation is responsive at 768px breakpoint.

## Known Gaps

Retool allows extensive customization; colors here reflect defaults. The exact component library variant styles may differ. The workflow automation UI uses additional patterns. Retool Mobile has separate design considerations.