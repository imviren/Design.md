---
name: Supabase
version: beta
description: >
  Supabase is an open-source Firebase alternative with a dark, tech-forward design driven by a vibrant forest-green brand color.
colors:
  primary: "#3ECF8E"
  secondary: "#1E1E1E"
  accent: "#3ECF8E"
  background: "#181818"
  surface: "#202020"
  ink: "#EDEDED"
  ink-secondary: "#8B8B8B"
  border: "#2E2E2E"
  success: "#3ECF8E"
  error: "#E5484D"
  warning: "#FFB224"
  info: "#3ECF8E"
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
    lineHeight: 1.1
    letterSpacing: -0.025em
  display-md:
    fontFamily: "Inter"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.02em
  display-sm:
    fontFamily: "Inter"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: -0.015em
  text-xl:
    fontFamily: "Inter"
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: -0.01em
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
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.5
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
  xxl: 64px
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

Supabase's design language is rooted in the open-source ethos — transparent, accessible, and functional. The dark theme is the default experience, using deep charcoal backgrounds punctuated by a distinctive forest-green accent. The aesthetic feels modern and technical without being cold, balancing the rigor of a database tool with approachability.

The marketing site uses animated diagrammatic illustrations — flowcharts, database schemas, and network graphs rendered in the brand green on dark backgrounds. These reinforce the product category while being visually distinctive. Code snippets are prominent, styled in dark terminal-like blocks with green syntax highlighting that echoes the brand color.

Layouts are clean and well-structured with clear information hierarchy. The documentation follows the same design language, creating a seamless experience from marketing to product to docs. Green is used intentionally: primary CTAs get the green treatment, as do success states and active indicators.

## Colors

Green dominates the palette with warm neutrals for surfaces. The dark theme uses layered surfaces to create depth.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | CTAs, links, active states |
| Background | {background} | Page level |
| Surface | {surface} | Cards, sidebar, code blocks |
| Ink | {ink} | Body and heading text |
| Ink Secondary | {ink-secondary} | Labels, placeholder text |
| Border | {border} | Dividers, input outlines |
| Success | {success} | Operational status |

## Typography

Inter is the sole typeface, used across all scales. The marketing site uses large display sizes (64px hero) with tight letter-spacing. Documentation and dashboard text uses a 14-16px base. Code renders in JetBrains Mono at 14px with green syntax highlighting that matches the brand.

Line heights are generous in body text (1.6) for readability. Heading line heights tighten progressively as size increases, reaching 1.0 at 64px.

## Layout

The marketing site uses a centered column layout at 1200px max-width, occasionally breaking to full-width for feature sections. The dashboard uses a 240px sidebar with a fluid main area and optional right panel for detail views. Documentation uses a three-column layout: 280px navigation, fluid content, and a 200px right rail for table of contents.

## Components

Buttons use {primary} green fill with white text at 14px. The button height is 40px with {rounded} md (6px). Ghost and outline variants exist for secondary actions. The green is reserved for primary CTAs only.

Cards use {surface} background with {border} stroke. Dashboard cards displaying stats use large 28px numbers with 14px labels in {ink-secondary}. Status badges are {rounded} full pills in green for healthy, red for error.

The sidebar uses 40px items with 8px left padding. Active items show a {primary} green left-border and slightly brighter text. Navigation icons use a 20px stroke-based icon set.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Default to dark theme | Use light theme as primary |
| Use green for primary actions | Overuse color on non-interactive elements |
| Show code prominently in context | Hide technical details |
| Use status badges for service health | Use vague status indicators |
| Keep diagrams minimal and schematic | Use photorealistic imagery |

## Responsive Behavior

Below 1024px the sidebar collapses to a top nav bar. Below 768px the dashboard tables switch to card lists. Documentation nav becomes a hamburger menu. The SQL editor adapts to full-width with a floating action bar below 640px.

## Known Gaps

Supabase may have added a light mode since capture. The exact green value (#3ECF8E) may differ in dashboard vs marketing. Syntax highlighting colors are not fully documented. Icon set naming conventions are omitted.