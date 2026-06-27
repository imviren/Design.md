---
name: HashiCorp
version: beta
description: >
  HashiCorp is a cloud infrastructure automation company with a corporate, trustworthy design using a distinctive blue-gray palette and geometric branding.
colors:
  primary: "#5C4EE5"
  secondary: "#1C1C2E"
  accent: "#5C4EE5"
  background: "#FFFFFF"
  surface: "#F8F9FB"
  ink: "#1C1C2E"
  ink-secondary: "#6B7280"
  border: "#E2E4EB"
  success: "#22C55E"
  error: "#EF4444"
  warning: "#F59E0B"
  info: "#5C4EE5"
  dark-bg: "#0B0B15"
  dark-surface: "#16162A"
  dark-ink: "#E8E8F0"
  dark-ink-secondary: "#8B8BA0"
  dark-border: "#2A2A45"
  terraform: "#7B42BC"
  vault: "#FFBE00"
  consul: "#CA2171"
  nomad: "#00CA8E"
  packer: "#00ACDD"
typography:
  display-xl:
    fontFamily: "Inter"
    fontSize: 60px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.03em
  display-lg:
    fontFamily: "Inter"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.025em
  display-md:
    fontFamily: "Inter"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.02em
  display-sm:
    fontFamily: "Inter"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.25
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
    fontSize: 13px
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

HashiCorp's design language reflects its position as enterprise infrastructure software. The brand purple-blue (#5C4EE5) is professional and trustworthy, avoiding the aggressive reds or playful oranges of consumer tools. The design is polished and corporate but not stuffy — geometric shapes, clean typography, and a consistent product color system give each HashiCorp tool (Terraform, Vault, Consul, Nomad, Packer) its own identity while maintaining brand cohesion.

The most distinctive design element is the product color system. Each HashiCorp product has its own brand color: Terraform purple, Vault yellow, Consul magenta, Nomad green, Packer blue. These colors appear in the documentation headers, product logos, and CLI output, making each tool visually distinct while the shared layout and typography maintain consistency.

The website and documentation use a clean, readable layout with generous whitespace. The HashiCorp cloud platform (HCP) uses a dark sidebar with the product color appearing in the navigation. The design emphasizes clarity over decoration — every element serves the goal of making infrastructure configuration comprehensible.

## Colors

The multiproduct color system is HashiCorp's most distinctive feature. The shared UI uses a neutral blue-purple primary.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Brand, shared CTAs |
| Background | {background} | Marketing pages |
| Surface | {surface} | Cards, documentation panels |
| Ink | {ink} | Body text |
| Terraform | {terraform} | Terraform product identity |
| Vault | {vault} | Vault product identity |
| Consul | {consul} | Consul product identity |
| Nomad | {nomad} | Nomad product identity |
| Packer | {packer} | Packer product identity |

## Typography

Inter is the single typeface across all HashiCorp surfaces. The scale is moderate: 60px hero headings down to 13px UI labels. Documentation uses 16px body text with 1.6 line-height for comfortable reading.

Code uses JetBrains Mono at 14px. The product CLIs use monospaced output that mirrors the web documentation styling. Terminal output in documentation uses a dark background with the relevant product color as the prompt accent.

## Layout

Documentation uses a two-column layout: 280px sidebar and fluid content area (820px max-width). The sidebar has categorized navigation with search. Product docs use the product color in the sidebar header.

The marketing site uses a centered layout with full-width feature grids. Product landing pages use the product color as the hero background with white text overlay.

HCP (cloud platform) uses a three-panel layout: 240px sidebar, fluid main area, and optional 320px detail panel. The sidebar uses {dark-bg} with the active product's color as the accent.

## Components

Product cards are the key marketing component: 1/3-width cards with the product icon, name, description, and a "Learn more" link in the product color. Cards use {border} stroke with {rounded} lg (8px).

Documentation code blocks use {surface} background in light mode, {dark-surface} in dark mode. The code block header shows the filename or command with the product color.

The navigation megamenu on the marketing site uses a grid layout with product icons and descriptions. Each product gets its color as the icon background.

Buttons use 40px height with {rounded} md (6px). Primary buttons use {primary} fill. Product-specific CTAs use the product's color.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Use distinct colors per product | Make all products look identical |
| Keep enterprise polish without being stuffy | Use overly playful or casual design |
| Lead with documentation quality | Sacrifice docs for marketing flash |
| Use the product color system consistently | Mix product colors incorrectly |
| Maintain readable body text in docs | Use dense, cramped documentation layouts |

## Responsive Behavior

Below 1024px documentation sidebar becomes overlay. Below 768px product card grids stack to single-column. HCP sidebar collapses to icon-only. Documentation images scale down with the viewport. Code blocks become horizontally scrollable below 640px.

## Known Gaps

Exact product colors have varied slightly across HashiCorp branding iterations. HCP cloud platform colors may not match marketing exactly. Some HashiCorp products (Waypoint, Boundary, Vagrant) colors are omitted. The HashiCorp brand has evolved; newer designs may differ.