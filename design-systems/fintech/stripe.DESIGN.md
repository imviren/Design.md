---
name: Stripe
version: beta
description: >
  Stripe's design system prioritizes trust, precision, and developer clarity. Every token
  supports a payment infrastructure used by millions of businesses globally.
colors:
  primary: "#635BFF"
  secondary: "#00D4AA"
  accent: "#80B4FF"
  background: "#FFFFFF"
  surface: "#F6F9FC"
  ink: "#0A2540"
  ink-secondary: "#425466"
  border: "#E6EBF1"
  success: "#00D4AA"
  error: "#EB1C48"
  warning: "#F6A623"
typography:
  display-xl:
    fontFamily: "Circular"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Circular"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  display:
    fontFamily: "Circular"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h1:
    fontFamily: "Circular"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.01em
  h2:
    fontFamily: "Circular"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: -0.01em
  h3:
    fontFamily: "Circular"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: 0em
  h4:
    fontFamily: "Circular"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.35
    letterSpacing: 0em
  body-lg:
    fontFamily: "Circular"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  body:
    fontFamily: "Circular"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  body-sm:
    fontFamily: "Circular"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0em
  caption:
    fontFamily: "Circular"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.01em
  label:
    fontFamily: "Circular"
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

Stripe's design language centers on trust and clarity for financial interfaces. The system uses generous whitespace, a restrained purple-primary palette, and precise typography to make complex payment flows feel approachable. Every component is built to be accessible, responsive, and globally localised.

The design system powers Stripe's Dashboard, Checkout, Payment Element, and Connect platforms. It emphasizes developer ergonomics — tokens map directly to code constants, and all spacing follows a 4px grid to ensure pixel perfection across breakpoints.

## Colors

The primary purple `#635BFF` anchors the brand and is used sparingly for key actions and links. The teal secondary `#00D4AA` signals success states. Surface grays create hierarchy without relying on heavy borders. On dark surfaces, the purple tint shifts to `#80B4FF` for adequate contrast. Red `#EB1C48` is reserved exclusively for destructive actions and validation errors.

## Typography

Circular is the sole font family, used across all weights and sizes for consistency. Display sizes tighten letter spacing progressively as scale increases. Body text remains at `16px` with comfortable `1.5` line-height for long-form reading in documentation and dashboards. Labels use `500` weight for scannability in forms and navigation.

## Layout

A strict 4px baseline grid governs all spacing decisions. Layouts use 12-column grids with `24px` gutter width on desktop, collapsing to 4 columns at `768px` and a single column at `480px`. Content max-width is `1200px` for dashboards and `720px` for focused flows like checkout.

## Components

Core components include Button (primary, secondary, ghost, destructive), Input (text, select, card number with icon prepend), Modal (centered, slide-in from right for settings), Toast (success, error, warning with auto-dismiss), and DataTable (sortable, filterable, with sticky headers). The Card component serves as the fundamental surface container for dashboard widgets.

## Do's and Don'ts

Do use primary purple sparingly for one action per view. Don't apply red for informational states — reserve it for errors only. Do align all elements to the 4px grid. Don't nest cards more than two levels deep. Do use surface colors to establish hierarchy without borders. Don't italicize financial amounts.

## Responsive Behavior

Breakpoints set at `1200px` (wide), `992px` (desktop), `768px` (tablet), and `480px` (mobile). Dashboard layouts switch from multi-column to stacked cards below `768px`. Navigation collapses from a top bar to a slide-out hamburger. Data tables horizontally scroll rather than reflow on small screens.

## Known Gaps

Dark mode tokens exist but are not consistently applied across all dashboard surfaces. Print stylesheets are incomplete for receipts and invoices. The system lacks dedicated data-visualization color ramps for charts. Focus-visible ring styles vary across browser implementations.
