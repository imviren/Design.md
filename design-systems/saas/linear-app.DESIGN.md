---
name: Linear
version: beta
description: >
  Linear is an issue tracking and project management tool with a premium, minimal dark-first design inspired by modern code editors.
colors:
  primary: "#5E6AD2"
  secondary: "#8B5CF6"
  accent: "#F59E0B"
  background: "#141517"
  surface: "#1C1D1E"
  ink: "#F2F2F3"
  ink-secondary: "#858699"
  border: "#2B2D2E"
  success: "#22C55E"
  error: "#EF4444"
  warning: "#F59E0B"
  info: "#5E6AD2"
typography:
  display-xl:
    fontFamily: "Inter"
    fontSize: 48px
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: -0.03em
  display-lg:
    fontFamily: "Inter"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.025em
  display-md:
    fontFamily: "Inter"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.02em
  display-sm:
    fontFamily: "Inter"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: -0.015em
  text-xl:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: -0.01em
  text-lg:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: -0.01em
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
    lineHeight: 1.5
    letterSpacing: 0em
  text-xs:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  code:
    fontFamily: "SF Mono, Monaco, monospace"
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

Linear's design language is defined by dark-first minimalism, extreme attention to typographic detail, and a developer-focused information density. The interface feels like a native macOS app translated to the browser — crisp, responsive, and relentlessly performant. Every pixel serves a purpose, with generous negative space around focused content areas and tight spacing for secondary data.

The brand communicates speed and precision. Micro-interactions are subtle but purposeful: sidebar collapses animate at 200ms, modals scale in with a slight transparency fade, and keyboard navigation is first-class. Linear avoids decorative flourishes entirely, relying instead on hierarchy, color, and motion to guide the user.

Layout is asymmetric with a persistent collapsed sidebar, a dynamic main column, and a detail panel that slides in from the right. This three-panel architecture mirrors tools like Xcode and VS Code, reinforcing the developer audience.

## Colors

Linear uses a monochromatic dark palette anchored by a vibrant indigo primary. The surface colors are extremely close in luminance, creating a subtle hierarchy without high contrast.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Interactive states, links, accents |
| Background | {background} | Page backdrop |
| Surface | {surface} | Cards, sidebars, panels |
| Ink | {ink} | Primary text |
| Ink Secondary | {ink-secondary} | Labels, metadata |
| Border | {border} | Dividers, input borders |
| Success | {success} | Done states |
| Error | {error} | Delete, errors |

## Typography

Inter is the sole typeface at all scales, chosen for its readability at small sizes and excellent hinting on screens. Linear uses 14px as the body default — smaller than most SaaS products — to increase information density. Display sizes use tighter letter-spacing and near-unit line heights.

Code snippets render in SF Mono. The scale is compressed relative to traditional systems: there is no heading larger than 48px, and most UI text falls in the 12-14px range.

## Layout

Linear follows a three-column responsive layout: a 48px icon sidebar, a 240-320px list column, and a fluid detail area. Content width is unconstrained within the detail panel, but reading-focused sections max out around 720px. Density is controlled via a "compact" toggle that reduces padding by 4px across all components.

## Components

Buttons use {rounded} md (6px) with solid primary fills. Primary buttons are {primary} indigo, destructive actions are {error} red. Buttons collapse icon-only at narrower viewports.

Cards are minimal — {surface} background, {border} 1px stroke, {rounded} lg (8px). No shadows. Cards rarely contain images; they are text-and-metadata containers.

Inputs use a 14px text size with {border} bottom-border that shifts to {primary} on focus. No outlines. The focus transition is a 150ms border-color ease.

The sidebar is a narrow persistent rail with tooltips on hover. Only icons are shown by default; labels appear on hover or when expanded.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Use dark surfaces as the default | Use white backgrounds |
| Keep information dense but scannable | Add decorative illustrations |
| Leverage keyboard shortcuts | Rely on hover-only interactions for mobile |
| Use subtle micro-animations | Add bounce or elastic easing |
| Use monospace for all code blocks | Mix serif or display fonts |

## Responsive Behavior

Below 1024px the detail panel overlays instead of sitting adjacent. Below 768px the list column becomes a full-page view with drill-down navigation. The sidebar collapses to a bottom tab bar on mobile. Touch targets meet 44x44px minimum on small screens.

## Known Gaps

Dark mode is the only mode (no light variant). Exact animation easing curves (ease-out quad at 200ms assumed). The compact density toggle's exact spacing deltas are approximate. Some brand details may have evolved since capture.