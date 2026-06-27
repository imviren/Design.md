---
name: Chase
version: beta
description: >
  Chase's design system serves the largest US bank by assets with a blue-branded
  interface that balances digital banking convenience with the gravitas of a
  century-old financial institution.
colors:
  primary: "#117ACA"
  secondary: "#000000"
  accent: "#E1F0FA"
  background: "#FFFFFF"
  surface: "#F5F8FC"
  ink: "#1D252D"
  ink-secondary: "#5E6E7E"
  border: "#D9E2EC"
  success: "#2E8540"
  error: "#C7162E"
  warning: "#E6A817"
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

Chase's design language represents the bank's position as America's largest consumer bank. The interface design prioritizes clarity and efficiency — customers primarily use the app for balance checking, bill pay, and transaction review. The blue palette is intentionally conservative, reinforcing trust through design restraint.

The system powers the Chase mobile app, Chase.com, Chase Business banking, Chase Wealth Management, and the Chase Ink business portal. It must serve over 60 million digital banking customers with consistent, reliable experiences.

## Colors

Primary blue `#117ACA` is a bright, clean blue that feels modern while maintaining banking authority. The palette uses a comprehensive neutral scale with blue undertones. Red `#C7162E` follows Amex-style convention for error states. The system uses `#E1F0FA` for information callouts and selected states.

## Typography

Inter provides professional readability across the banking platform. The type system is broader than typical fintech, with more generous body sizes for the older demographic that skews toward traditional banking. Headings use `600` weight for clear hierarchy without excessive boldness. Labels use `500` weight with consistent capitalization.

## Layout

Account management uses a 12-column grid with `24px` gutters. The account dashboard uses a card-based layout with the primary account at the top. The bill pay center uses a table-based layout with payee grouping. Content max-width is `1200px` with generous `32px` side padding. The system uses `20px` card padding for a comfortable reading experience.

## Components

Core components include AccountCard (balance with recent transactions and quick actions like pay and transfer), BillPayHub (payee list with scheduled payments and auto-pay status), TransactionDetail (merchant, amount, date, category with receipt image), MortgageDashboard (payment schedule, escrow breakdown, and refinance options), and the FraudAlert (transaction verification with yes/no response).

## Do's and Don'ts

Do show the account balance as the primary element on every account screen. Don't use bank-branded blue for error states — use the designated semantic red. Do support QuickPay with Zelle as a prominent action from the account card. Don't require login to find branch or ATM locations. Do show pending transactions with clear visual distinction from posted ones. Don't auto-logout users without a warning timer.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The account dashboard switches from multi-column to a single-column scroll below `768px`. Bill pay grid collapses from table to card list on mobile. Mortgage calculators adjust slider sizes for touch interaction. Navigation uses a top bar on desktop and a bottom tab bar (app) or hamburger (mobile web).

## Known Gaps

The Chase Wealth Management portal uses a separate design system with different visual language. The business banking interface has navigation patterns that don't match the consumer app. Dark mode is not supported on any Chase surface. The mobile app's feature set still lags behind the website for certain functions like detailed statement search.
