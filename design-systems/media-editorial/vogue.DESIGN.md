---
name: Vogue
version: beta
description: >
  Vogue's design system sets the standard for fashion media with a luxurious,
  image-first interface. The elegant typography and full-bleed photography
  create a digital experience worthy of the world's most influential fashion
  magazine.
colors:
  primary: "#000000"
  secondary: "#FFFFFF"
  accent: "#C0C0C0"
  background: "#FFFFFF"
  surface: "#FAFAFA"
  ink: "#121212"
  ink-secondary: "#757575"
  border: "#E0E0E0"
  success: "#2E8B57"
  error: "#C62828"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "Vogue Didot"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Vogue Didot"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Vogue Didot"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Vogue Didot"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Vogue Didot"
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
    fontFamily: "Vogue Didot"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  caption:
    fontFamily: "Vogue Didot"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.02em
  label:
    fontFamily: "Vogue Didot"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.04em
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

Vogue's design language sets the benchmark for luxury fashion media. The iconic Vogue Didot typeface, with its distinctive hairlines and bracketed serifs, creates an unmistakable brand identity. The interface centers on high-resolution, full-bleed fashion photography with minimal UI chrome.

The design system powers vogue.com, the Vogue mobile app, the Runway show calendar, and the Vogue Archive. It must serve daily fashion coverage, seasonal collections, and the legendary September Issue.

## Colors

Black `#000000` and white `#FFFFFF` form the foundation, with the focus on letting fashion imagery provide the color. Silver/white `#C0C0C0` provides subtle accent. The palette is intentionally minimal — everything serves the photography.

## Typography

Vogue Didot is one of the most distinctive magazine typefaces in the world, used for the masthead and headlines. It features extreme contrast between thick and thin strokes. Georgia provides body text for articles. The Didot typeface is used sparingly — its impact comes from restraint.

## Layout

The homepage uses a full-bleed image grid. Fashion shows use a dedicated layout with look-by-look navigation. Article pages are image-forward with text playing a supporting role. The Runway section uses a high-density grid of collection images. The Archive uses a searchable catalog layout.

## Components

Core components include LookCard (full-bleed runway image with designer and collection name), RunwayNav (look-by-look image progression), GalleryView (full-screen high-resolution viewer for editorial spreads), ShopButton (integrated commerce for featured items), and the SubscriberExclusive (locked content with preview).

## Do's and Don'ts

Do use Vogue Didot for the masthead and primary headlines. Don't use Didot at small sizes — its thin strokes become illegible below 18px. Do display fashion images at the highest resolution possible. Don't crop model images in layouts that truncate the silhouette. Do support full-screen gallery views for editorial spreads. Don't auto-play video or animation.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The Runway gallery adapts from multi-column to single-image scroll below `768px`. Article pages maintain reading width. The Archive uses a responsive grid for historical covers. Images use responsive resolution based on connection and device.

## Known Gaps

The Vogue Archive (all covers and articles) uses a separate interface. Runway show coverage has unique real-time publishing needs. The shopping integration (Vogue x Farfetch) has different design requirements. Dark mode is not compatible with the image-first design philosophy.
