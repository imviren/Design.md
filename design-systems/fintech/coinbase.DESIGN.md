---
name: Coinbase
version: beta
description: >
  Coinbase's design system focuses on making cryptocurrency accessible and trustworthy.
  The system balances technical sophistication with approachable onboarding for new users.
colors:
  primary: "#0052FF"
  secondary: "#FFFFFF"
  accent: "#E8F0FE"
  background: "#FFFFFF"
  surface: "#F9FAFB"
  ink: "#0A0B0D"
  ink-secondary: "#5B616E"
  border: "#E5E7EB"
  success: "#12B76A"
  error: "#EF4444"
  warning: "#F59E0B"
typography:
  display-xl:
    fontFamily: "Coinbase Sans"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Coinbase Sans"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  display:
    fontFamily: "Coinbase Sans"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h1:
    fontFamily: "Coinbase Sans"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.01em
  h2:
    fontFamily: "Coinbase Sans"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h3:
    fontFamily: "Coinbase Sans"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: 0em
  h4:
    fontFamily: "Coinbase Sans"
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.35
    letterSpacing: 0em
  body-lg:
    fontFamily: "Coinbase Sans"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  body:
    fontFamily: "Coinbase Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  body-sm:
    fontFamily: "Coinbase Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0em
  caption:
    fontFamily: "Coinbase Sans"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.02em
  label:
    fontFamily: "Coinbase Sans"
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

Coinbase's design system bridges the gap between crypto-native power users and first-time buyers. The palette centers on a distinctive blue that conveys security and stability — a deliberate counter to crypto's volatile reputation. Typography is clean and neutral, letting portfolio data and price charts take visual priority.

The system covers the consumer app, Coinbase Pro trading interface, developer APIs portal, and the NFT marketplace. It is designed for extensibility across products while maintaining a unified brand feel.

## Colors

The signature blue `#0052FF` drives all primary actions and interactive elements. White `#FFFFFF` as secondary emphasizes the clean, open feel. Light blue accent `#E8F0FE` is used for hover states and selected filters. The neutral palette runs from nearly-black `#0A0B0D` through five gray stops. Green `#12B76A` and red `#EF4444` handle gain/loss states with clear semantic meaning.

## Typography

Coinbase Sans is a custom geometric sans-serif designed for the brand. Display weights use bold `700` for impact in headlines and marketing. Body text at `400` weight stays approachable for educational content. The font's open apertures improve readability of numeric data in portfolio views and transaction history.

## Layout

Dashboards use a 12-column grid with `24px` gutters and `80px` side margins. The trading view employs a three-panel layout: asset list, chart, and order book. Mobile layouts stack panels vertically with a sticky bottom tab bar. Card components use `16px` padding consistently across all surfaces.

## Components

Core components include PriceChart (interactive with time-range selector), WalletCard (balance display with token icon), OrderForm (buy/sell toggle with amount input), ActivityList (transaction history with status badges), and the PortfolioHeader (total balance with P&L indicator). The BottomSheet is the primary mobile interaction pattern for confirmations.

## Do's and Don'ts

Do use green/red exclusively for price movements, not for decorative purposes. Don't animate price changes continuously — users find it distracting. Do show fiat equivalents alongside all crypto amounts. Don't bury network fees in fine print. Do display confirmation screens for every transaction. Don't use jargon without inline explanations.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The trading view collapses from three panels to a tabbed single-panel layout below `992px`. Portfolio charts resize from full-width to compact card variants. On mobile, the navigation switches from a top bar to a bottom tab bar with five primary destinations.

## Known Gaps

Dark mode tokens are defined but not implemented across all product surfaces. The NFT marketplace uses a divergent component set that hasn't been reconciled with the main system. Data visualization color ramps for portfolio analytics need expansion. Accessibility audit coverage is limited to the consumer app only.
