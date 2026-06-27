---
name: Charles Schwab
version: beta
description: >
  Charles Schwab's design system blends traditional brokerage authority with
  modern digital experience. The blue palette and clean layouts serve both
  self-directed investors and wealth management clients.
colors:
  primary: "#00A3E0"
  secondary: "#000000"
  accent: "#E6F4FA"
  background: "#FFFFFF"
  surface: "#F5F8FA"
  ink: "#1D252D"
  ink-secondary: "#5E6E7E"
  border: "#D9E1E8"
  success: "#2E8540"
  error: "#CD2026"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "Inter"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Inter"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  display:
    fontFamily: "Inter"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h1:
    fontFamily: "Inter"
    fontSize: 34px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.01em
  h2:
    fontFamily: "Inter"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h3:
    fontFamily: "Inter"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: 0em
  h4:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.35
    letterSpacing: 0em
  body-lg:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0em
  body:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  body-sm:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.01em
  caption:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.02em
  label:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: 0.02em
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
  md: 8px
  lg: 12px
  xl: 16px
  full: 9999px
---

## Overview

Schwab's design system bridges the gap between traditional and modern brokerage. The blue primary color conveys trust and stability, while clean white backgrounds and generous typography make financial information feel less intimidating. The system is designed for Schwab's diverse client base — from first-time investors to high-net-worth managed account clients.

The design system powers Schwab's retail brokerage, Schwab Intelligent Portfolios (robo-advisor), Schwab.com, mobile app, and the StreetSmart Edge trading platform. It must accommodate both simple account management and complex trading workflows.

## Colors

Primary blue `#00A3E0` is fresh and modern, used for primary CTAs, links, and brand elements. The palette includes a comprehensive neutral scale with cool undertones that complement the blue. Red `#CD2026` is muted compared to competitors, reflecting Schwab's conservative approach. Green `#2E8540` signals positive returns without being overly vibrant.

## Typography

Inter provides professional readability across all surfaces. The system uses slightly larger body text (`16px` with `1.5` line-height) for improved accessibility. Headings use `600` weight for clear hierarchy. The type scale is designed to accommodate long-form financial content — research reports, market commentary, and educational articles.

## Layout

A standard 12-column grid with `24px` gutters across the main site. Account dashboards use a widget-based layout with customizable card positions. The trading interface uses a three-panel layout: account summary (left), chart (center), and order entry (right). Content max-width is `1200px` with `40px` side gutters for a spacious feel.

## Components

Key components include AccountCard (balance with positions summary and quick actions), TradeTicket (order entry with all order types and extended hours toggle), ResearchReport (full document with table of contents and PDF export), GoalTracker (retirement progress with age-based milestones), and the AdvisorContact widget for wealth management clients.

## Do's and Don'ts

Do use blue consistently for all primary actions across the platform. Don't use red for market losses in the portfolio summary — use parentheses notation instead. Do show cost basis information alongside current values. Don't require login to access research reports and market commentary. Do display margin interest rates prominently. Don't use investing jargon without clear explanation.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The dashboard switches from multi-column to single-column below `768px`. Trading interface collapses to a single-panel tabbed layout on mobile. Research reports reflow to single-column with collapsible sections. Navigation uses a full top-bar on desktop and a hamburger menu with bottom tab bar on mobile.

## Known Gaps

The StreetSmart Edge desktop application uses a legacy design system with Windows Forms-based components that don't match the web design language. Dark mode is not available on any Schwab surface. The mobile app lacks several features available on the web platform (e.g., options trading). Accessibility remediation for third-party research report integrations is incomplete.
