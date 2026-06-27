---
name: Sanity
version: beta
description: >
  Sanity is a composable content platform with a vibrant, creative design using a distinctive red accent and structured content visual language.
colors:
  primary: "#F03E2F"
  secondary: "#1A1A1A"
  accent: "#F03E2F"
  background: "#FFFFFF"
  surface: "#F7F7F7"
  ink: "#1A1A1A"
  ink-secondary: "#6B6B6B"
  border: "#E0E0E0"
  success: "#22C55E"
  error: "#F03E2F"
  warning: "#F59E0B"
  info: "#3B82F6"
  studio-bg: "#1A1A1A"
  studio-surface: "#262626"
  studio-ink: "#FFFFFF"
  studio-ink-secondary: "#8B8B8B"
  studio-border: "#333333"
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

Sanity's design language reflects its developer-first, content-as-data philosophy. The brand red (#F03E2F) is bold and creative, standing out in the CMS space dominated by blues and greens. The design communicates flexibility and power — Sanity is a "composable" platform, and the visual language reflects modularity through structured content blocks.

Sanity Studio (the admin interface) uses a dark theme with a customizable color scheme. The studio is designed to be white-labeled, so its default dark theme is intentionally neutral, allowing editors to focus on content. The brand red appears in the logo and marketing but recedes in the studio, where the content takes center stage.

The marketing site is creative and editorial, reflecting the belief that content is design. Typography is prominently featured, layouts are asymmetric, and the red accent is used sparingly. The site doubles as a showcase for what Sanity can achieve — it's built on Sanity itself.

## Colors

The brand red is distinctive but used sparingly. The Studio uses a separate dark palette.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Brand mark, CTAs, links |
| Background | {background} | Marketing pages |
| Surface | {surface} | Cards, code blocks |
| Ink | {ink} | Body text |
| Studio BG | {studio-bg} | Studio dark background |
| Studio Surface | {studio-surface} | Studio panels |
| Studio Ink | {studio-ink} | Studio text |

## Typography

Inter is the single typeface across all surfaces. Marketing uses a generous scale (64px hero) while the Studio uses a compact scale (14px base). Body text is 16px with 1.6 line-height.

Code uses JetBrains Mono at 14px. Sanity's content modeling uses GROQ queries, which are highlighted in documentation with the red accent on keywords.

## Layout

The marketing site uses an asymmetric, grid-breaking layout. Sections often overlap, images extend beyond their containers, and text wraps around elements. This expressive layout is a deliberate demonstration of Sanity's flexibility.

Sanity Studio uses a three-panel layout: 240px document list, fluid content editor, and 300px right panel for fields and settings. The document list is collapsible. The editor area adapts to the content type (text, image gallery, reference list, etc.).

## Components

The document editor is the primary Studio component. Each field type renders differently: text inputs are clean with minimal borders, portable text (rich text) renders in a WYSIWYG editor, image fields show thumbnails with crop controls.

The Studio navigation uses a 48px top bar with the project name and user menu. The left sidebar shows document types and schemas. Content lists support filtering and sorting.

Marketing buttons use {primary} red fill with white text at 44px height. The red is used only for primary CTAs — secondary actions are outline or ghost style.

Cards in marketing use white backgrounds with subtle shadows, often overlapping adjacent sections. The card component is flexible, containing images, text, or embedded media.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Use red as the attention-grabbing accent | Overuse red in the product UI |
| Design the Studio as a neutral content canvas | Force brand colors into the editing interface |
| Show content flexibility through asymmetric layouts | Use rigid, symmetrical templates |
| Make content queries (GROQ) visible | Hide the data layer from developers |
| Customize the Studio per project | Use the default theme as-is for clients |

## Responsive Behavior

Below 1024px the Studio right panel becomes an overlay. Below 768px the document list becomes a full-screen view with drill-down. Marketing layouts collapse to single-column stacked sections. The Studio's portable text editor adapts to mobile with floating formatting toolbar.

## Known Gaps

Studio is highly customizable — colors here reflect the default dark theme. The exact red may vary between brand iterations. GROQ syntax highlighting colors are not captured. The Sanity design system has evolved; newer components may differ.