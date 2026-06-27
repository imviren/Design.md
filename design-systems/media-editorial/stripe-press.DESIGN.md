---
name: Stripe Press
version: beta
description: >
  Stripe Press's design system presents business and technology books with
  the same clarity and precision that Stripe brings to payments. The system
  uses elegant typography and generous whitespace for serious reading.
colors:
  primary: "#635BFF"
  secondary: "#000000"
  accent: "#F6F9FC"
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
    fontFamily: "Tiempos Text"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Tiempos Text"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  display:
    fontFamily: "Tiempos Text"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h1:
    fontFamily: "Tiempos Text"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.01em
  h2:
    fontFamily: "Tiempos Text"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h3:
    fontFamily: "Circular"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: 0em
  h4:
    fontFamily: "Circular"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.35
    letterSpacing: 0em
  body-lg:
    fontFamily: "Tiempos Text"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  body:
    fontFamily: "Tiempos Text"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0.01em
  body-sm:
    fontFamily: "Circular"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  caption:
    fontFamily: "Circular"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.02em
  label:
    fontFamily: "Circular"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: 0.03em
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

Stripe Press publishes books about business, economics, and technology that embody Stripe's intellectual rigor. The design system uses a dual-typeface approach — Tiempos Text for long-form reading (a refined serif) and Circular for UI elements (matching the parent brand). Generous line-height and measure create a comfortable reading experience.

The system powers the Stripe Press website, individual book pages, the online reading interface, and marketing materials. The design emphasizes the written word — books are the product, and the interface should disappear during reading.

## Colors

The palette mirrors Stripe's design system with the signature purple `#635BFF` used sparingly for accents and links. The primary text color is a dark navy `#0A2540` rather than pure black, reducing eye strain during extended reading. Surfaces use the lightest purple-gray `#F6F9FC` for a subtle brand connection.

## Typography

Tiempos Text is a refined serif typeface designed for extended reading, used for book titles and body content. Circular handles UI elements, matching the Stripe brand. Body text at `16px` with generous `1.55` line-height and `75-85` character lines for optimal readability. The serif font signals the editorial, long-form nature of the content.

## Layout

Book pages use a centered single-column layout with a maximum measure of `750px` for reading. The catalog page uses a clean grid of book covers with minimal metadata. The online reader uses a distraction-free full-screen layout with typographic controls (font size, line height, theme). Content is generously padded.

## Components

Core components include BookCard (cover image, title, author, short description), ReaderView (full-screen reading interface with typography controls), AuthorProfile (photo, bio, book list), NewsletterSignup (inline with minimal fields), and the SampleReader (free chapter preview with the full reading experience).

## Do's and Don'ts

Do use the serif typeface for all long-form reading content. Don't overcrowd book pages — let the cover design breathe. Do provide a generous free sample chapter before purchase. Don't use the Stripe purple as a primary background color — reserve it for accents. Do support dark mode for the reading interface. Don't add non-book content (ads, promotions) to the reading view.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The book catalog grid collapses from 4 columns to 2 below `768px`. The reading view is single-column at all sizes with adjustable width controls. Book detail pages use a consistent single-column layout across breakpoints.

## Known Gaps

The online reader is a relatively simple implementation compared to dedicated reading platforms like Kindle. Audio book support is not available. The catalog is still small — the design system has room to grow with more titles. Accessibility of the reading interface for screen reader users is functional but could be improved.
