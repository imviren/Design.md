---
name: Plane.so
version: beta
description: >
  Plane is an open-source project management tool with a clean, modern design using a deep blue brand color and kanban-focused interface.
colors:
  primary: "#3F76FF"
  secondary: "#111827"
  accent: "#3F76FF"
  background: "#FFFFFF"
  surface: "#F8F9FB"
  ink: "#111827"
  ink-secondary: "#6B7280"
  border: "#E2E4EB"
  success: "#22C55E"
  error: "#EF4444"
  warning: "#F59E0B"
  info: "#3F76FF"
  dark-bg: "#0F172A"
  dark-surface: "#1E293B"
  dark-ink: "#E2E8F0"
  dark-ink-secondary: "#94A3B8"
  dark-border: "#334155"
typography:
  display-xl:
    fontFamily: "Inter"
    fontSize: 52px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.025em
  display-lg:
    fontFamily: "Inter"
    fontSize: 38px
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

Plane's design language is modern and functional, drawing inspiration from Linear while establishing its own identity with a distinctive blue (#3F76FF) and a clean, open-source aesthetic. The interface is organized around the kanban board as the primary view, with additional layouts for list, calendar, and spreadsheet-style views.

The project management interface uses a three-panel layout popularized by Linear: a compact icon sidebar, a project/cycle list, and a detail view. The design is clean and uncluttered, with generous whitespace and clear typography. The brand blue appears in the sidebar active states, primary CTAs, and issue priority indicators.

Plane's open-source nature influences the design — the interface feels transparent and straightforward, without the dark patterns or upselling common in commercial project management tools. The dashboard shows project progress with cycle charts and issue distribution graphs.

## Colors

The blue palette is professional and versatile. Surface colors are clean and light. Dark mode is available.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Sidebar active, CTAs, links |
| Background | {background} | Light mode |
| Surface | {surface} | Cards, panels |
| Ink | {ink} | Body text |
| Dark BG | {dark-bg} | Dark mode |
| Dark Surface | {dark-surface} | Dark cards |
| Border | {border} | Card borders |

## Typography

Inter is the sole typeface. The product uses a compact scale: 14px for most UI text, 13px for secondary labels. Display heading sizes are moderate (52px max). The type hierarchy follows standard project management tool conventions.

Code uses JetBrains Mono at 13px for inline code references in issues and comments.

## Layout

The main layout uses a three-panel structure: 48px icon sidebar, 280px project/issue list (collapsible), and fluid detail view. The kanban board view uses horizontal columns for each status (Backlog, In Progress, Done, etc.) with cards that can be dragged between columns.

The cycle view shows a calendar-like timeline with issue distribution. The spreadsheet view shows issues in a table with sortable columns.

## Components

Issue cards in kanban view show: issue ID, title (14px), priority icon, assignee avatar, and due date. Cards are {surface} with {border} stroke and {rounded} md (6px). Drag state shows a ghost card at the original position.

The project sidebar shows cycles, modules, and views. Active items use {primary} blue left-border. Navigation is category-based with collapsible groups.

Priority indicators use a four-color system: urgent (red), high (orange), medium (yellow), low (gray). Priorities are shown as colored squares on issue cards.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Keep the kanban board as the primary view | Hide board behind menu navigation |
| Use consistent priority colors | Vary priority indicator styling |
| Show issue details in the side panel | Navigate to separate pages |
| Make cycles and sprints visible | Hide project timeline |
| Keep the open-source aesthetic clean | Add unnecessary decorative elements |

## Responsive Behavior

Below 1024px the sidebar collapses to icon-only. Below 768px kanban columns switch to a horizontal scrollable row. The issue detail panel becomes a full-page view on mobile. Touch targets are 44px minimum.

## Known Gaps

Plane is actively developed and may have design changes. The exact blue (#3F76FF) is from the brand. Priority colors are from the Plane default theme. The spreadsheet view layout details are not captured.