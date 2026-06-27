---
name: ELLE
version: beta
description: >
  ELLE's design system delivers fashion, beauty, and culture with a chic,
  red-accented interface. The bold typography and striking imagery create
  a digital experience that's both sophisticated and accessible.
colors:
  primary: "#000000"
  secondary: "#E40046"
  accent: "#F5F5F5"
  background: "#FFFFFF"
  surface: "#FAFAFA"
  ink: "#121212"
  ink-secondary: "#757575"
  border: "#E0E0E0"
  success: "#2E8B57"
  error: "#E40046"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "ELLE"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "ELLE"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "ELLE"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "ELLE"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "ELLE"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Georgia"
    fontSize: 22px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0em
  h4:
    fontFamily: "Georgia"
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.35
    letterSpacing: 0em
  body-lg:
    fontFamily: "Georgia"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  body:
    fontFamily: "Georgia"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0.01em
  body-sm:
    fontFamily: "ELLE"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  caption:
    fontFamily: "ELLE"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.02em
  label:
    fontFamily: "ELLE"
    fontSize: 14px
    fontWeight: 600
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

ELLE's design language combines French sophistication with accessible fashion and beauty content. The distinctive red logo and bold black typography create a strong visual identity. The interface balances high-fashion photography with practical, service-oriented content.

The design system powers elle.com, the ELLE mobile app, and the ELLE Decor platform. It serves fashion, beauty, health, and culture content across 40+ international editions.

## Colors

Black `#000000` anchors the brand. Red `#E40046` is the signature ELLE color, used for the logo and select accents. The neutral palette uses clean whites and warm grays. The red is more vibrant and modern than traditional fashion magazine reds.

## Typography

ELLE uses a custom headline typeface based on the distinctive masthead lettering. Georgia provides serif body text. The display faces have a strong, bold character that matches the brand's confident voice. The type system uses larger display sizes for fashion and beauty features.

## Layout

The homepage uses an image-forward grid with a mix of fashion, beauty, and culture stories. Article pages use a single-column layout. Fashion galleries use full-screen image views. The beauty section uses a product-focused layout with review cards.

## Components

Core components include FashionCard (full-bleed image with trend label), BeautyProduct (product image, brand, price, rating, buy link), TrendReport (category-based trend roundup with image collage), Horoscope (daily/weekly/monthly astrology with sign selector), and the VideoPlayer (fashion show coverage and tutorials).

## Do's and Don'ts

Do use the ELLE red for the logo and brand accents. Don't use red for body text. Do show product details and prices in beauty and fashion posts. Don't compress fashion images — quality is essential. Do support street style galleries with location and outfit details. Don't auto-play video content.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The fashion gallery adapts from grid to single-image scroll. Beauty product layouts use a responsive card grid. Article pages maintain reading width. Horoscope uses a consistent single-column layout.

## Known Gaps

International editions maintain their own design variations from the global system. ELLE Decor has a different visual identity from the main ELLE brand. The video platform uses different components from editorial pages. Dark mode is not implemented.
