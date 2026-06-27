---
name: Expo
version: beta
description: >
  Expo is a React Native development platform with a clean, modern design using a deep blue brand color and mobile-first visual language.
colors:
  primary: "#000020"
  secondary: "#4630EB"
  accent: "#4630EB"
  background: "#FFFFFF"
  surface: "#F8F9FB"
  ink: "#000020"
  ink-secondary: "#6B7280"
  border: "#E2E4EB"
  success: "#22C55E"
  error: "#EF4444"
  warning: "#F59E0B"
  info: "#4630EB"
  dark-bg: "#000011"
  dark-surface: "#0A0A2E"
  dark-ink: "#E8E8F0"
  dark-ink-secondary: "#7C7CA0"
  dark-border: "#1A1A44"
typography:
  display-xl:
    fontFamily: "Inter"
    fontSize: 64px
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
  xs: 4px
  sm: 6px
  md: 8px
  lg: 12px
  xl: 16px
  full: 9999px
---

## Overview

Expo's design language bridges the gap between developer tooling and mobile UI. The brand uses a deep near-black (#000020) paired with a vibrant purple-blue (#4630EB), creating a sophisticated, premium feel. The design is clean and modern, influenced by Apple's design principles, which aligns with Expo's mission of making mobile development accessible.

The documentation and website lead with code examples and interactive previews. The Snack embed — an online React Native editor — allows live code editing with real-time previews on device simulators. This interactive component is the centerpiece of the design, demonstrating Expo's value proposition of rapid iteration.

Expo's product suite (Expo Go, EAS Build, Expo Orbit) each extend the brand with their own subtle variations. The web interface for EAS uses a dashboard with build status indicators, deployment pipelines, and project management — all styled in the brand's deep purple-blue palette. The design consistently emphasizes clarity and developer productivity over decoration.

## Colors

The deep blue-purple palette is sophisticated and developer-appropriate. Dark mode is fully supported.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Text, brand wordmark |
| Secondary | {secondary} | Links, accents, CTAs |
| Background | {background} | Marketing pages |
| Surface | {surface} | Cards, code blocks bg |
| Dark BG | {dark-bg} | Dark mode background |
| Dark Surface | {dark-surface} | Dark mode cards |
| Ink | {ink} | Body text |
| Border | {border} | Dividers |

## Typography

Inter is the sole typeface across all surfaces. The type scale is generous (64px hero) for marketing, with a standard UI scale for documentation (16px body, 14px code). Code uses JetBrains Mono at 14px.

Documentation code blocks are particularly well-styled: dark background with syntax highlighting in the brand purple-blue. Inline code uses a tinted background matching the brand.

## Layout

Documentation uses a three-column layout: 280px sidebar, fluid content (820px max-width), and 240px right TOC. The sidebar has categorized navigation with search. Snack embeds appear as full-width interactive blocks within documentation pages.

The EAS dashboard uses a sidebar-main layout with build pipelines and project cards. Mobile device previews appear frequently, framed with phone bezels.

Marketing pages use a centered layout at 1280px max-width with full-width feature sections. The hero frequently shows a phone mockup running an Expo app.

## Components

The Snack embed is Expo's signature component: a code editor (left, 50%) and live preview (right, 50%) in a single panel. The editor supports JavaScript/TypeScript with syntax highlighting. The preview renders on a phone mockup frame. A toolbar at the top allows device switching and code sharing.

Build status cards show the build pipeline: queued, building, completed/failed. Each step is a node in a horizontal flow. Colors indicate status: {secondary} purple for queued, {warning} for building, {success} for completed, {error} for failed.

Buttons use 40px height with {rounded} md (6px). Primary buttons use {secondary} purple fill. Documentation links use {secondary} purple text.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Show live code previews prominently | Use static code screenshots |
| Lead with the mobile device mockup frame | Show web-only previews |
| Use purple-blue as the interactive accent | Use generic blue for links |
| Keep documentation code-focused | Over-explain with prose |
| Make the developer workflow visible | Hide build and deploy processes |

## Responsive Behavior

Below 1024px documentation sidebar becomes overlay, TOC hides. Below 768px Snack editor becomes single-column (code on top, preview below). Marketing layouts stack. Device mockups scale down proportionally. Code blocks become horizontally scrollable below 640px.

## Known Gaps

Exact brand colors may vary between Expo Go, EAS, and marketing. The Snack embed exact dimensions are approximate. Documentation theme colors (syntax highlighting) are not documented. Some Expo tool interfaces use platform-native design patterns not captured here.