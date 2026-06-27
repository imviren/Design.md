---
name: Stripe
version: beta
description: >
  Stripe is a payment infrastructure platform with a distinctive, high-end design system using a deep blue gradient brand, custom illustration, and meticulous typography.
colors:
  primary: "#635BFF"
  secondary: "#0A2540"
  accent: "#635BFF"
  background: "#FFFFFF"
  surface: "#F6F9FC"
  ink: "#0A2540"
  ink-secondary: "#425466"
  border: "#E6EBF1"
  success: "#24B47E"
  error: "#EF5350"
  warning: "#F6A623"
  info: "#635BFF"
  dark-bg: "#0A2540"
  dark-surface: "#1A3A5C"
  dark-ink: "#F0F5FA"
  dark-ink-secondary: "#8899AA"
  dark-border: "#2D4A6E"
typography:
  display-xl:
    fontFamily: "Inter"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 0.95
    letterSpacing: -0.035em
  display-lg:
    fontFamily: "Inter"
    fontSize: 52px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.03em
  display-md:
    fontFamily: "Inter"
    fontSize: 38px
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: -0.025em
  display-sm:
    fontFamily: "Inter"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.02em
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
    fontFamily: "SF Mono, JetBrains Mono, monospace"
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
  xxl: 64px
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

Stripe's design is widely considered among the best in SaaS. The deep indigo-to-blue gradient (#635BFF merging into deep navy #0A2540) is instantly recognizable, conveying trust, financial security, and premium quality. The design system — built as a custom component library — is meticulous: every button, input, and card is crafted with obsessive attention to detail.

The marketing site uses dramatic typography (72px hero headings), generous whitespace (64px sections), and custom illustration — bold, abstract geometric compositions with gradient color fields. The code examples are beautiful: syntax-highlighted with the brand indigo, presented in clean cards that make APIs feel approachable. The Stripe brand extends to every touchpoint, from email receipts to the Stripe Dashboard.

The Dashboard is the product interface. It uses a dark sidebar with the brand gradient, a clean data area with well-organized tables, and detailed pages for charges, customers, and payouts. The design philosophy is "make complex financial data simple" — charts are clean, numbers are formatted with care, and navigation is predictable.

## Colors

The indigo-blue gradient is the brand signature. The dark navy secondary anchors the brand.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Brand gradient start, CTAs |
| Secondary | {secondary} | Headings, dark mode |
| Background | {background} | Dashboard, marketing |
| Surface | {surface} | Cards, code bg |
| Ink | {ink} | Body text |
| Border | {border} | Light dividers |
| Success | {success} | Payments succeeded |

## Typography

Inter is the sole typeface. Stripe uses an aggressive display scale: 72px hero with -0.035em letter-spacing and 0.95 line-height. The weight is heavy (700), creating impact. Body text is 16px with 1.6 line-height.

Code uses SF Mono or JetBrains Mono. Stripe's API documentation is famously well-written, with code examples in multiple languages, each consistently formatted.

## Layout

Marketing uses a centered layout at 1200px max-width with full-width gradient hero sections. Feature sections frequently use split layouts with illustration on one side and text on the other.

The Dashboard uses a dark sidebar (240px) with light main area. The sidebar collapses to icon-only. The main area uses full-width tables with compact rows (48px). The layout is designed for scanning large amounts of transaction data.

## Components

Buttons use {primary} indigo fill with white text at 44px height. The button has a subtle gradient background. Hover state shifts the gradient slightly. The border-radius is 8px.

Input fields use a clean bordered style with rounded corners. Focus state shows a {primary} blue ring. Placeholder text is {ink-secondary}. Input height is 44px.

Cards in the Dashboard display transaction data: charge amount (large, bold), status badge, customer name, and timestamp. Cards use white backgrounds with {border} stroke.

The Connect onboarding flow is a multi-step form with a progress indicator. Each step is visually distinct with a branded header and clean form fields.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Use the indigo gradient for brand moments | Overuse the gradient in data UI |
| Keep typography bold and generous | Use cramped font sizes |
| Show code examples in multiple languages | Show single-language examples |
| Make financial data scannable and clear | Hide important transaction details |
| Use custom illustration for marketing | Use stock photography |

## Responsive Behavior

Below 1024px the Dashboard sidebar collapses. Below 768px marketing layouts stack. The Connect onboarding becomes a single-column form. Transaction tables become card lists on mobile. Touch targets are 44px minimum.

## Known Gaps

Stripe's exact gradient values have changed across brand iterations. The exact indigo (#635BFF) is the current primary. Dashboard and marketing use slightly different palettes. The illustration style guidelines are extensive and not captured here.