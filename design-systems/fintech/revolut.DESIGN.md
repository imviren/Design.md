---
name: Revolut
version: beta
description: >
  Revolut's design system powers a global financial super-app with banking,
  trading, crypto, and lifestyle features. The dark-themed interface prioritizes
  speed, clarity, and mobile-first interactions.
colors:
  primary: "#191C1F"
  secondary: "#FFFFFF"
  accent: "#4B9EFF"
  background: "#0D0F12"
  surface: "#1A1D21"
  ink: "#FFFFFF"
  ink-secondary: "#8E949A"
  border: "#2B2F33"
  success: "#36B37E"
  error: "#FF5630"
  warning: "#FFAB00"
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
    letterSpacing: -0.02em
  display:
    fontFamily: "Inter"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  h1:
    fontFamily: "Inter"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Inter"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Inter"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Inter"
    fontSize: 17px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "Inter"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  body:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0em
  body-sm:
    fontFamily: "Inter"
    fontSize: 13px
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
    fontSize: 13px
    fontWeight: 600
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

Revolut's design language embraces a dark-first aesthetic that feels premium and modern. The interface uses deep charcoal backgrounds with blue accents to create a sophisticated banking experience that rivals neobank competitors. Motion and micro-interactions are central to the experience, with subtle transitions that make financial actions feel responsive and tangible.

The system covers the Revolut mobile app (iOS and Android), Revolut Business, Revolut Junior, and the Revolut web dashboard. It is designed for thumb-friendly navigation on mobile, with consistent gesture patterns across all products.

## Colors

The dark background `#0D0F12` with surface `#1A1D21` creates deep, immersive screens that make content pop. Blue `#4B9EFF` serves as the primary accent for CTAs and interactive elements. Semantic colors follow the Atlassian palette conventions — green `#36B37E`, red `#FF5630`, yellow `#FFAB00`. The neutral gray scale provides five stops for hierarchy without relying on color alone.

## Typography

Inter is optimized for screen readability at small sizes — essential for the mobile-first experience. Body text at `15px` balances reading comfort with information density. Labels use `600` weight for scannable navigation items. The system uses tighter line-height than editorial systems to fit more content in mobile viewports.

## Layout

Mobile layouts follow a single-column scroll with `16px` horizontal margins. Cards are the primary content container with `12px` internal padding. The dashboard uses a widget-based layout where users can reorder modules (balance, recent transactions, crypto portfolio). Web layouts use a 12-column grid with `24px` gutters.

## Components

Key components include BalanceCard (account selector with eye-toggle for privacy), TransactionRow (merchant icon, amount, category with swipe actions), BudgetRing (circular progress with category breakdown), CryptoList (token price with portfolio allocation), and the CardDesigner (custom card visual with color/material picker). The BottomSheet is the primary interaction pattern for all secondary actions.

## Do's and Don'ts

Do use the dark theme as default — never show a light interface without explicit user preference. Don't use red for declined transactions without explanatory context. Do show real-time exchange rates during currency conversion. Don't hide fees behind tooltips — display them inline. Do support haptic feedback for all financial confirmations. Don't autoplay video content in the feed.

## Responsive Behavior

Breakpoints at `1024px` (tablet), `768px` (small tablet), and `480px` (mobile). The app is mobile-first with the web dashboard being a responsive expansion. The widget-based dashboard on mobile converts to a multi-column grid on tablet. Navigation switches from bottom tab bar (mobile) to a left sidebar (desktop) for the business product.

## Known Gaps

The crypto trading interface uses a separate component library that doesn't fully align with the main design system. Accessibility contrast ratios on some dark-surface combinations need improvement. The system lacks comprehensive loading state components for all data types. Print and PDF receipt styles are inconsistent across markets.
