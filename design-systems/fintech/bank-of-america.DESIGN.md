---
name: Bank of America
version: beta
description: >
  Bank of America's design system balances traditional banking confidence with
  digital innovation. The navy-and-red palette communicates stability while
  modern components support features like Erica virtual assistant.
colors:
  primary: "#012169"
  secondary: "#E31C24"
  accent: "#E8ECF0"
  background: "#FFFFFF"
  surface: "#F4F6F9"
  ink: "#121212"
  ink-secondary: "#5E6B79"
  border: "#D6DCE5"
  success: "#228B22"
  error: "#E31C24"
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

BofA's design system is built around the bank's powerful dual-brand identity: deep navy for trust and red for energy. The digital experience balances comprehensive banking features (deposits, credit cards, mortgages, investments) with emerging AI capabilities through the Erica virtual assistant. The interface prioritizes task completion with clear information hierarchy.

The design system covers the BofA mobile app, online banking portal, Merrill Edge investment platform, and the Global Wealth & Investment Management portal. It must serve both retail consumers and high-net-worth clients.

## Colors

Deep navy `#012169` anchors the brand and is used for headers, navigation, and primary actions. Red `#E31C24` provides a bold secondary accent for promotional elements and alerts. The neutral palette `#F4F6F9` to `#5E6B79` uses cool tones that complement the navy. The system uses red for both brand energy and error states, which requires careful contextual differentiation.

## Typography

Inter is used across the platform for consistent readability. The type scale favors slightly larger sizes for accessibility — the customer base includes older demographics. Body text at `16px` with `1.45` line-height. The system uses `600` weight for headings and `500` for navigation labels. Button text uses `600` weight for clear action visibility.

## Layout

Online banking uses a 12-column grid with `24px` gutters. The account dashboard prioritizes the Erica assistant with a persistent chat button. Account summaries use left-aligned balance with transaction history below. Content max-width is `1170px`. Mortgage and lending applications use a multi-step form with progress tracking.

## Components

Core components include AccountSummary (balance, APY, account number with masking toggle), EricaAssistant (chat interface with suggested actions and quick replies), TransactionAlert (fraud detection with location and amount verification), BillPaySchedule (upcoming payments with calendar view), and the CreditScoreCard (FICO score with factors and improvement tips).

## Do's and Don'ts

Do position Erica as a persistent assistant available from any screen. Don't use red for both promotion and errors in the same view. Do show check images alongside transaction entries. Don't require the full debit card number for mobile check deposit. Do display available and current balance separately. Don't hide the "forgot password" flow behind multiple navigation steps.

## Responsive Behavior

Breakpoints at `1200px`, `1024px`, `768px`, and `480px`. The mobile app is the primary digital channel with responsive web as secondary. The account dashboard collapses from a two-column layout to single-column below `768px`. Erica's chat panel switches from a side panel (desktop) to a full-screen overlay (mobile). Mortgage applications use a single-column layout at all sizes.

## Known Gaps

The Merrill Edge platform uses a different design system from the main BofA app — the brand connection is primarily through the logo. Dark mode is not supported. The Erica assistant component has inconsistent visual styling across platforms. Accessibility of the chat interface for screen reader users needs improvement.
