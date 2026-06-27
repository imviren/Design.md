---
name: PayPal
version: beta
description: >
  PayPal's design system serves a global payments platform with over 400 million
  active accounts. The interface balances trust signals with streamlined checkout
  flows that minimize friction.
colors:
  primary: "#003087"
  secondary: "#009CDE"
  accent: "#E2EFFF"
  background: "#FFFFFF"
  surface: "#F5F7FA"
  ink: "#1A1A1A"
  ink-secondary: "#6B7C93"
  border: "#D9E2EC"
  success: "#0F7B3E"
  error: "#C7162E"
  warning: "#E6A817"
typography:
  display-xl:
    fontFamily: "PayPal Sans"
    fontSize: 68px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "PayPal Sans"
    fontSize: 52px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "PayPal Sans"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "PayPal Sans"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "PayPal Sans"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "PayPal Sans"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "PayPal Sans"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "PayPal Sans"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  body:
    fontFamily: "PayPal Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0em
  body-sm:
    fontFamily: "PayPal Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.01em
  caption:
    fontFamily: "PayPal Sans"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.02em
  label:
    fontFamily: "PayPal Sans"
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

PayPal's design language communicates trust and ubiquity. The deep blue primary conveys security, while the light blue accent creates approachable surfaces for payment forms. The system is designed to feel familiar whether users are paying on a merchant site, sending money to family, or managing business transactions.

The design system covers the PayPal consumer app, Venmo (with distinct branding), PayPal Business, Braintree, and the PayPal Checkout SDK embedded across millions of merchant sites. Consistency across embedded contexts is a primary design constraint.

## Colors

The iconic dark blue `#003087` is the brand anchor, used for the logo and primary buttons. Light blue `#009CDE` provides a secondary accent for links and informational elements. The palette includes a warm-leaning neutral scale inspired by classic financial services. Green `#0F7B3E` and red `#C7162E` follow established semantic conventions for confirmation and error states.

## Typography

PayPal Sans is a custom typeface designed for the brand, offering geometric clarity with approachable curves. The system uses a single weight range from `400` to `700`, avoiding extremes. Body text at `16px` with `1.45` line-height balances density and readability. The typeface includes optimized numerals for financial display.

## Layout

Checkout surfaces use a single-column centered layout with maximum width of `480px` to focus attention. The app and dashboard use a 12-column grid with `16px` gutters. Content is constrained to `1024px` on desktop for readability. The system emphasizes generous padding around payment forms to reduce anxiety.

## Components

Core components include PaymentButton (branded with PayPal/Venmo/credit card options), TransactionList (grouped by date with merchant icon and amount), MoneyRequest (amount input with category selector), ActivityDetail (full transaction breakdown with dispute option), and the LoginForm (email/phone toggle with biometric support). The SnackBar provides non-disruptive confirmation for actions.

## Do's and Don'ts

Do always show both the amount and currency code on payment screens. Don't use the PayPal logo as a decorative element — it represents a payment method. Do show buyer protection badges on qualifying transactions. Don't require login to view transaction details for guest checkout users. Do support autofill for address and card fields. Don't auto-submit forms on single-field entry.

## Responsive Behavior

Breakpoints at `1024px`, `768px`, and `480px`. The checkout flow is mobile-first with responsive expansion. The app's transaction list shows more detail columns on larger screens. Embedded PayPal buttons scale to container width with a `200px` minimum. Navigation collapses from a full top bar to a hamburger menu at `768px`.

## Known Gaps

Venmo's design system is independently maintained and diverges significantly in component patterns. The merchant checkout SDK supports limited customization — brand tokens cannot be fully overridden. Dark mode exists only in the consumer app, not the business dashboard. Accessibility of the inline card form fields needs improvement for screen readers.
