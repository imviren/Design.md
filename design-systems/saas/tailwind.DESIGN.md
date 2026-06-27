---
name: Tailwind
version: beta
description: >
  Tailwind is a utility-first CSS framework with a clean, modern design using a sky-blue brand color and a developer-education-focused interface.
colors:
  primary: "#06B6D4"
  secondary: "#0F172A"
  accent: "#06B6D4"
  background: "#FFFFFF"
  surface: "#F8FAFC"
  ink: "#0F172A"
  ink-secondary: "#64748B"
  border: "#E2E8F0"
  success: "#22C55E"
  error: "#EF4444"
  warning: "#F59E0B"
  info: "#06B6D4"
  dark-bg: "#0F172A"
  dark-surface: "#1E293B"
  dark-ink: "#E2E8F0"
  dark-ink-secondary: "#94A3B8"
  dark-border: "#334155"
typography:
  display-xl:
    fontFamily: "Inter"
    fontSize: 64px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.035em
  display-lg:
    fontFamily: "Inter"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.03em
  display-md:
    fontFamily: "Inter"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.025em
  display-sm:
    fontFamily: "Inter"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.02em
  text-xl:
    fontFamily: "Inter"
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.7
    letterSpacing: 0em
  text-lg:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.7
    letterSpacing: 0em
  text-base:
    fontFamily: "Inter"
    fontSize: 16px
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

Tailwind's design language is an interesting case of a design tool that practices what it preaches. The website and documentation are built with Tailwind CSS itself, serving as a living showcase of the framework's capabilities. The brand cyan (#06B6D4) is clean and modern, appearing in the logo, links, and primary interactive elements.

The documentation is the heart of the Tailwind experience. It uses a clean three-column layout with a searchable sidebar, readable content area, and a customization playground. Documentation pages include live code examples, interactive configuration panels, and copyable code snippets. The design prioritizes learning and experimentation — users can tweak values in the playground and see results instantly.

Tailwind's marketing site is relatively minimal compared to the documentation. The homepage focuses on the framework's value proposition with clean typography, subtle animations, and the distinctive cyan accent. The overall impression is of a tool designed by developers for developers — functional, educational, and beautifully executed.

## Colors

The cyan-slate palette is modern and highly usable. Dark mode uses deep slate backgrounds.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Brand, links, accent |
| Secondary | {secondary} | Headings, dark mode |
| Background | {background} | Light mode |
| Surface | {surface} | Cards, code examples |
| Dark BG | {dark-bg} | Dark mode |
| Dark Surface | {dark-surface} | Dark code blocks |
| Ink | {ink} | Body text |
| Ink Secondary | {ink-secondary} | Muted text |

## Typography

Inter is the sole typeface across all surfaces. Tailwind uses generous line-height (1.7) for body text, creating an airy, readable feel. The type scale is well-proportioned with 64px hero headings and clear hierarchy.

Code uses JetBrains Mono at 14px. Code examples in documentation are presented as dark blocks with the cyan accent used for Tailwind class names.

## Layout

Documentation uses a three-column layout: 280px sidebar (scrollable, categorized), fluid content (820px max), and a 240px right panel for the playground/toC. The sidebar has search functionality.

The playground is a right-panel component showing a live preview of Tailwind classes. Users can type class names and see the rendered HTML update in real-time.

Marketing uses a centered layout with full-width sections. The hero features the Tailwind logo animation and a tagline with the cyan accent.

## Components

The color palette playground is Tailwind's signature component. It shows the full Tailwind color system in a grid, with shades from 50 to 950. Each color swatch is clickable, showing the hex value and Tailwind class name.

Code blocks in documentation use a dark theme ({dark-surface}) with JetBrains Mono. Class names are highlighted in the cyan accent. The copy button appears on hover.

The search bar uses a Cmd+K trigger. The search modal shows categorized results (utilities, components, guides) with instant filtering.

Buttons use {primary} cyan fill with white text. Documentation buttons are 36px with {rounded} md (6px). The "Copy" button uses a ghost variant.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Show live code examples prominently | Use static screenshots of code |
| Keep the documentation playground interactive | Make documentation read-only |
| Use Tailwind classes throughout the site | Fight the framework's conventions |
| Make the color palette explorable | Hide color values behind interactions |
| Provide copyable code snippets | Require manual transcription |

## Responsive Behavior

Below 1024px the playground panel becomes an overlay. Below 768px the documentation sidebar becomes hamburger menu, TOC hides. Code blocks become horizontally scrollable. Color palette grid reduces columns on mobile.

## Known Gaps

Tailwind's actual documentation has extensive interactive features not captured here. The exact cyan (#06B6D4) is the current brand color. Tailwind's customizer/playground has more features than summarized. Some marketing pages may use different design patterns.