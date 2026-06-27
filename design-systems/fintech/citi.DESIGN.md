---
name: Citi
version: beta
description: >
  Citi's design system represents the bank's global presence with a bold blue
  and red brand palette. The system serves retail, wealth, and institutional
  clients across 160+ countries with consistent digital experiences.
colors:
  primary: "#003D7A"
  secondary: "#FD0"
  accent: "#E6F0FA"
  background: "#FFFFFF"
  surface: "#F4F7FA"
  ink: "#1A1A2E"
  ink-secondary: "#5E6B79"
  border: "#D6DCE5"
  success: "#228B22"
  error: "#D32F2F"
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
    lineHeight: 1.5
    letterSpacing: 0em
  body:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.45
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

Citi's design language blends the bank's deep blue heritage with a gold accent that signals premium service. The system supports Citi's position as a truly global bank, with components designed for multi-currency, multi-language, and multi-regional deployment from the ground up.

The design system covers Citi's retail banking app, Citi credit card portals, Citi Private Bank, CitiBusiness online, and the Citi Treasury & Trade Solutions enterprise platform. It must accommodate regulatory variations across jurisdictions while maintaining consistent brand identity.

## Colors

Deep blue `#003D7A` is the primary brand color, used for navigation, headers, and primary buttons. Gold `#FD0` (yellow) provides a warm secondary for rewards, premium tiers, and promotional elements. The neutral scale uses cool undertones that complement the blue. Light blue `#E6F0FA` fills information surfaces and data backgrounds.

## Typography

Inter is the standard typeface across all digital platforms. The system uses comfortable reading sizes with `16px` body text and `1.45` line-height. The type scale is consistent across all products to maintain brand coherence. Numeric figures use tabular alignment for financial displays. Labels use `500` weight.

## Layout

A 12-column grid with `24px` gutters is standard across retail and commercial platforms. Account dashboards use a card-based layout with the primary card featured at top. Credit card management uses a visual card representation as the hero element. Content max-width is `1200px`. Multi-currency wallets use a horizontal scroll container with flag indicators.

## Components

Core components include CreditCardHero (animated card with rewards summary and actions), CitiWallet (multi-currency balance with exchange rate preview), RewardsMall (redemption catalog with points calculator), GlobalTransfer (international wire with fee and rate display), and the ThankYouPoints tracker. The FraudGuard component provides real-time transaction monitoring with push notification verification.

## Do's and Don'ts

Do display currency conversion rates before transaction confirmation. Don't use gold as a primary interactive color — reserve it for rewards and premium features. Do show global ATM fee reimbursement status in the account summary. Don't require the full 16-digit card number for account management — use tokenized references. Do support multiple languages without layout breakage. Don't use region-specific imagery that doesn't translate globally.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The mobile app uses a card-focused design with swipeable account tiles. Web banking switches from a multi-panel to single-column layout below `768px`. Credit card management uses a scrollable card carousel on mobile. The Private Bank portal uses expanded breakpoints at `1440px` for wealth management dashboards.

## Known Gaps

The Citi Treasury & Trade Solutions portal uses a separate design system with enterprise-focused components. Dark mode is not available on any Citi consumer surface. The global design system has regional variations that create inconsistency across markets. Accessibility of the credit card carousel component needs improvement for keyboard navigation.
