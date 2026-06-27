---
name: Mintlify
version: beta
description: >
  Mintlify is a documentation platform with a clean, content-first design that makes reading docs feel as polished as the product itself.
colors:
  primary: "#0D9373"
  secondary: "#155934"
  accent: "#0D9373"
  background: "#FFFFFF"
  surface: "#F9FAFB"
  ink: "#0D0D0D"
  ink-secondary: "#6B7280"
  border: "#E5E7EB"
  success: "#0D9373"
  error: "#DC2626"
  warning: "#F59E0B"
  info: "#3B82F6"
  code-bg: "#1E293B"
typography:
  display-xl:
    fontFamily: "Inter"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.025em
  display-lg:
    fontFamily: "Inter"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.02em
  display-md:
    fontFamily: "Inter"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: -0.015em
  display-sm:
    fontFamily: "Inter"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: -0.01em
  text-xl:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.7
    letterSpacing: 0em
  text-lg:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.7
    letterSpacing: 0em
  text-base:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.7
    letterSpacing: 0em
  text-sm:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.6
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
    lineHeight: 1.7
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
  xs: 4px
  sm: 6px
  md: 8px
  lg: 12px
  xl: 16px
  full: 9999px
---

## Overview

Mintlify's design language is built around reading comfort. The platform prioritizes typographic excellence — generous line heights (1.7), comfortable measure (65-75 characters per line), and a clean, uncluttered layout that lets content breathe. The brand green is present but restrained, used primarily for the logo, links, and code syntax highlighting accents.

The aesthetic sits at the intersection of modern SaaS and editorial design. Sidebar navigation is persistent and scrollable, the content area uses a warm white background with subtle top/bottom padding, and code blocks are styled as dark containers with the brand green as the syntax accent color. Mintlify pioneered inline code blocks with a distinctive light-green tinted background that makes inline references instantly scannable.

Mintlify's design extends to the search experience with a Cmd+K palette that follows the same visual language. The overall impression is polish — every interaction, from table of contents highlighting to API endpoint formatting, feels deliberately crafted.

## Colors

The palette is anchored by a deep emerald green with warm grays and a signature dark code block theme.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Links, inline code accents, brand |
| Background | {background} | Content area |
| Surface | {surface} | Sidebar, nav background |
| Ink | {ink} | Body text |
| Ink Secondary | {ink-secondary} | Metadata, TOC labels |
| Border | {border} | Sidebar dividers, search border |
| Code BG | {code-bg} | Code block backgrounds |

## Typography

Inter is the sole typeface across all Mintlify sites. Body text is 15px with 1.7 line-height — slightly larger and more airy than typical documentation tools (which often use 14px/1.6). This small increase compounds across pages to create a markedly more comfortable reading experience.

Headings use tighter line-heights and jump by a modified scale: 22px, 28px, 36px, 48px. The heading-to-body ratio is conservative; even the largest heading is only 48px.

Code blocks use JetBrains Mono at 14px with a dark background (#1E293B). Inline code uses a light green-tinted background with {primary} text color.

## Layout

Mintlify uses a three-column layout: 280px left sidebar, fluid content area (~720px max-width), and a 200px right TOC rail. The sidebar is sticky with a scrollable section list. Content is centered within the available space. Sections are separated by 32-48px of vertical space.

API reference pages use a different layout: a wide content area with endpoints in a scrollable left column and examples in the main area. This is the only layout variation.

## Components

The search bar uses a Cmd+K trigger button styled as a 36px input with {border} background and "Search docs..." placeholder. On activation it opens a 640px modal with results grouped by section.

Code blocks use a custom component with: title bar (file name), copy button, and optional language badge. The background is {code-bg} with JetBrains Mono rendering. Line numbers are optional.

Navigation uses a tree structure with collapsible sections. Active pages use {primary} green text with a left border indicator. Section headers are 12px uppercase with 1.2 tracking.

The TOC (table of contents) is a right-rail component showing H2-H3 anchors. Active heading uses {primary} text, inactive uses {ink-secondary}. The TOC hides on scroll and reappears on stop.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Prioritize reading comfort above all | Use low line-height for body text |
| Keep the sidebar persistent on desktop | Use hamburger menus on large screens |
| Style code blocks dark with green accents | Use syntax highlighting that diverges from brand |
| Include a visible TOC for navigation | Hide page structure below the fold |
| Show search instantly via Cmd+K | Require clicking a search icon |

## Responsive Behavior

Below 1024px the TOC rail is hidden. Below 768px the sidebar becomes an overlay menu. Below 640px the content padding reduces from 48px to 16px. Code blocks become horizontally scrollable. The search modal goes full-screen on mobile.

## Known Gaps

Mintlify allows custom themes; colors here reflect the default theme. The exact inline code tint is not captured. Some sites may use custom fonts via configuration. Dark mode colors (if supported) are not documented here.