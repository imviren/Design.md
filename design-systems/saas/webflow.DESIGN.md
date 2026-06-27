---
name: Webflow
version: beta
description: >
  Webflow is a visual web design platform with a clean, design-centric aesthetic, using a blue-green brand palette that signals creativity and control.
colors:
  primary: "#146EFF"
  secondary: "#1A1A2E"
  accent: "#146EFF"
  background: "#FFFFFF"
  surface: "#F5F7FA"
  ink: "#1A1A2E"
  ink-secondary: "#6B7280"
  border: "#E2E6EF"
  success: "#22C55E"
  error: "#EF4444"
  warning: "#F59E0B"
  info: "#146EFF"
  designer-bg: "#1A1A2E"
  designer-surface: "#23233D"
  designer-ink: "#F0F0F5"
  designer-border: "#2E2E4A"
typography:
  display-xl:
    fontFamily: "Webflow Sans, Inter, sans-serif"
    fontSize: 64px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.03em
  display-lg:
    fontFamily: "Webflow Sans, Inter, sans-serif"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.025em
  display-md:
    fontFamily: "Webflow Sans, Inter, sans-serif"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.02em
  display-sm:
    fontFamily: "Webflow Sans, Inter, sans-serif"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.3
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

Webflow's design language is unique because Webflow is a tool for creating designs — its own interface must appeal to designers while not competing with what they're building. The brand blue (#146EFF) is clean and professional, conveying the precision of code with the fluidity of visual design. The marketing site is a showcase of Webflow's capabilities, featuring rich typography, animations, and layout experimentation.

The Designer interface is the core product, and its design is dark-themed by default — a deep navy (#1A1A2E) that provides a neutral backdrop for designing websites. The Designer uses a three-panel layout: a left panel for elements and settings, a center canvas showing the live site preview, and a right panel for styles and properties. This layout mirrors traditional design tools while being optimized for web output.

Webflow's marketing site is arguably the most design-forward in the SaaS space. It frequently experiments with layouts, scroll animations, and visual effects that would be risky for most brands but are natural for a company selling design capabilities. The site serves as a living portfolio.

## Colors

The blue palette is professional and versatile. The Designer uses a separate dark palette.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Brand mark, CTAs, links |
| Secondary | {secondary} | Dark mode, headings |
| Background | {background} | Marketing background |
| Surface | {surface} | Cards, feature panels |
| Designer BG | {designer-bg} | Designer canvas area |
| Designer Surface | {designer-surface} | Designer panels |
| Designer Ink | {designer-ink} | Designer text |
| Border | {border} | Dividers |

## Typography

Webflow uses its own brand typeface, Webflow Sans, for display headings — a geometric sans-serif with distinctive character shapes. Body text uses Inter for readability. This dual-typeface system is similar to many modern brands.

The Designer uses Inter exclusively at 13-14px for UI labels and properties. The canvas renders the user's chosen fonts in preview mode.

## Layout

The Designer uses a four-panel layout: 56px left toolbar (element types), 280px element/panel sidebar, fluid canvas area, and 300px right style panel. The toolbar is icon-only with drag-and-drop element access. The canvas previews the site at various breakpoints.

Marketing pages use varied, experimental layouts. The homepage frequently features full-screen hero sections, pinned scroll animations, and overlapping grid elements.

## Components

The element panel shows a categorized list of HTML elements (div, section, heading, paragraph, etc.) as draggable items with 16px icon + label rows. Elements can be dragged onto the canvas.

The style panel is the most complex component: a vertical form with collapsible sections (Typography, Spacing, Background, Borders, etc.). Each section contains labeled inputs for CSS properties. Color pickers show hex, RGB, and CSS variable support.

Canvas selection uses a blue (#146EFF) outline matching the brand color. Hovered elements show a blue dashed border. The navigator panel shows the DOM tree as an indented list.

Buttons in marketing use {primary} blue fill. The Designer uses minimal buttons — most actions are drag-and-drop or keyboard shortcuts.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Keep the Designer canvas as the focal point | Overcrowd the canvas with panels |
| Use dark theme for the design tool | Use light theme for the Designer |
| Show CSS properties in clear, labeled sections | Hide styling complexity |
| Experiment with marketing layouts | Be boring or templated in brand expression |
| Make the brand feel design-forward | Look like a generic SaaS tool |

## Responsive Behavior

The Designer is desktop-only (1280px minimum). Below that, a read-only preview mode activates. The published sites are fully responsive based on user configuration. Marketing site collapses to mobile layouts below 768px.

## Known Gaps

Webflow Sans is a custom font — exact metrics may differ from published info. Designer panel widths are adjustable by the user. The exact blue (#146EFF) has varied across Webflow branding. Some Designer UI elements use different colors for theming.