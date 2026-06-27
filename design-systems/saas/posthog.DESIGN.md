---
name: PostHog
version: beta
description: >
  PostHog is an open-source product analytics platform with a playful, illustration-heavy design that belies its powerful data analysis capabilities.
colors:
  primary: "#DC446B"
  secondary: "#1D1821"
  accent: "#F54E6D"
  background: "#FFFFFF"
  surface: "#F8F6FA"
  ink: "#1D1821"
  ink-secondary: "#7C7484"
  border: "#E8E3ED"
  success: "#2EAA6E"
  error: "#DC446B"
  warning: "#E8A838"
  info: "#4267B7"
  dark-bg: "#0D0A11"
  dark-surface: "#1A1523"
  dark-ink: "#F0EEF2"
  dark-ink-secondary: "#8E8699"
  dark-border: "#2D2638"
typography:
  display-xl:
    fontFamily: "Matter"
    fontSize: 64px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.025em
  display-lg:
    fontFamily: "Matter"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display-md:
    fontFamily: "Matter"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: -0.015em
  display-sm:
    fontFamily: "Matter"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.01em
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
    fontSize: 15px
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

PostHog's design is refreshingly unconventional for an analytics platform. Where competitors tend toward sterile, corporate interfaces, PostHog embraces personality: hand-drawn style illustrations, a distinct pink-and-plum color palette, and witty microcopy throughout the product. The aesthetic signals that the company is developer-built, independent, and doesn't take itself too seriously.

The product dashboard balances data density with approachability. Charts use a clean, minimal style with the brand pink as the default line color. The funnel and trend analysis views are the core interaction patterns, each designed to make complex SQL-free analysis feel intuitive. Empty states are particularly well-crafted — they use custom illustrations and helpful guidance instead of generic "no data" messages.

PostHog uses Matter (a commercial geometric sans-serif) for display headings, giving the marketing site a distinctive, premium feel. The product interface uses Inter for readability at small sizes. Both light and dark modes are fully supported, with the dark mode being the preferred default for many users.

## Colors

The pink-plum palette is distinctive in the analytics space. Dark mode uses deep purple-black backgrounds.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Charts, links, active states |
| Background | {background} | Light mode page |
| Surface | {surface} | Cards, panels |
| Ink | {ink} | Headings, body text |
| Dark BG | {dark-bg} | Dark mode page |
| Dark Surface | {dark-surface} | Dark mode cards |
| Success | {success} | Growth metrics |

## Typography

The dual-typeface system is one of PostHog's most distinctive choices. Matter is used exclusively for marketing and display headings (64px down to 28px), bringing a geometric, modern feel. All body text and UI uses Inter at 15px for comfort reading.

The type scale is generous: the hero heading at 64px uses zero line-height effectively. Body text at 15px with 1.6 line-height is above average for analytics tools, prioritizing readability over data density. Code uses JetBrains Mono.

## Layout

The PostHog dashboard uses a fluid layout with a top navigation bar (56px) and collapsible left panel. The main content area uses card-based grids with 16px gaps. Dashboard sections like Trends, Funnels, and Retention each have dedicated layout templates.

The marketing site uses a centered 12-column grid at 1200px max-width. Sections alternate between full-width illustration spreads and text-focused columns.

## Components

Charts are the signature component. Line charts default to {primary} pink with subtle grid lines. Bar charts support multiple colors from the palette. All charts include hover tooltips with formatted numbers.

Buttons use 40px height with {rounded} md (6px). Primary buttons use {primary} pink fill. The brand pink is used liberally in the UI, not sparingly — a deliberate choice that differentiates PostHog.

Cards use {surface} backgrounds with {border} strokes and {rounded} lg (8px). Dashboard cards show a metric title, large number, and optional sparkline. No shadows.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Use the brand pink for charts and graphs | Use corporate blues or grays |
| Include playful illustrations in empty states | Show generic empty state messages |
| Use Matter for marketing headings | Use Matter in the product UI |
| Support both light and dark modes | Force either mode as only option |
| Show witty, personality-filled copy | Write dry, corporate microcopy |

## Responsive Behavior

Below 1024px the sidebar collapses to icon-only. Below 768px chart grids switch to single-column. Trend exploration uses a bottom drawer instead of right panel. Touch targets are 44px minimum on mobile. The marketing site stacks sections vertically.

## Known Gaps

Matter is a commercial font — exact weights and styles may vary. The illustration style is difficult to capture in tokens. Session recording UI colors are not documented. Hedgehog mascot usage guidelines are omitted.