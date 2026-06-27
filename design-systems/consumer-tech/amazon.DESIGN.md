---
name: Amazon
version: beta
description: >
  Amazon's design system powers the world's largest e-commerce platform with
  a utilitarian, conversion-optimized interface. The orange-and-blue palette
  and dense information layout are purpose-built for shopping efficiency.
colors:
  primary: "#FF9900"
  secondary: "#146EB4"
  accent: "#232F3E"
  background: "#FFFFFF"
  surface: "#F5F5F5"
  ink: "#0F1111"
  ink-secondary: "#565959"
  border: "#D5D9D9"
  success: "#007600"
  error: "#B12704"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "Amazon Ember"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Amazon Ember"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Amazon Ember"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Amazon Ember"
    fontSize: 34px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Amazon Ember"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Amazon Ember"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Amazon Ember"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "Amazon Ember"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  body:
    fontFamily: "Amazon Ember"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0em
  body-sm:
    fontFamily: "Amazon Ember"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.01em
  caption:
    fontFamily: "Amazon Ember"
    fontSize: 11px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.02em
  label:
    fontFamily: "Amazon Ember"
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

Amazon's design language is ruthlessly optimized for conversion. The dense information layout, prominent add-to-cart buttons, and detailed product information serve a single goal: making it easy to buy. The design is intentionally unadorned — function trumps aesthetics at every decision point.

The design system powers Amazon.com, the Amazon Shopping app, Amazon Web Services, Kindle, Prime Video, Amazon Music, Alexa devices, and the Amazon seller platform. It is one of the most widely deployed design systems in the world.

## Colors

Orange `#FF9900` is the iconic Amazon color, used for the smile logo, "Add to Cart" buttons, and key CTAs. Blue `#146EB4` provides the secondary accent for links and informational elements. The dark navy `#232F3E` is used for the top navigation bar. The neutral palette uses cool grays.

## Typography

Amazon Ember is the custom brand typeface, designed for readability across the massive Amazon catalog. Body text at `15px` with `1.45` line-height for product descriptions. The type system uses compact sizes to fit more information on screen. Bold weights indicate prices, deals, and CTAs.

## Layout

Product pages use a multi-column layout: image gallery (left), product info (center), buy box (right). Search results use a grid with filtering sidebar. The shopping cart is a table-based layout. The mobile app uses single-column scroll. The system uses dense spacing — maximum information per viewport.

## Components

Core components include ProductCard (image, title, price, rating, prime badge), BuyBox (price, delivery date, quantity selector, add-to-cart), StarRating (filled, half, empty with review count), SearchResults (sponsored, organic, with filter sidebar), and the OneClickOrder button (1-Click ordering for registered users).

## Do's and Don'ts

Do make the "Add to Cart" button the most prominent element on every product page. Don't hide shipping costs or delivery dates — show them before the cart. Do show product ratings and review counts prominently. Don't use ambiguous pricing — always show total with tax where possible. Do use the orange color for CTAs exclusively. Don't use auto-play video on product pages.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The three-column product page collapses to single-column below `768px`. The buy box moves below the product description on mobile. Search results switch from grid to list on small screens. The mobile app uses a bottom navigation bar.

## Known Gaps

AWS uses a completely separate design system (Cloudscape). Prime Video has its own design language optimized for content browsing. Amazon Music uses a different visual identity. The seller platform has legacy components that don't match the consumer experience. Dark mode is not available on the main shopping site.
