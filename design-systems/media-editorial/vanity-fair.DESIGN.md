---
name: Vanity Fair
version: beta
description: >
  Vanity Fair's design system presents celebrity, culture, and politics with
  glossy magazine sophistication. The bold typography and striking imagery
  create a digital experience worthy of Hollywood royalty.
colors:
  primary: "#000000"
  secondary: "#FFFFFF"
  accent: "#C0C0C0"
  background: "#FFFFFF"
  surface: "#F8F8F8"
  ink: "#121212"
  ink-secondary: "#757575"
  border: "#E0E0E0"
  success: "#2E8B57"
  error: "#C62828"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "Vanity Fair"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Vanity Fair"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Vanity Fair"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Vanity Fair"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Vanity Fair"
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
    fontFamily: "Vanity Fair"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  caption:
    fontFamily: "Vanity Fair"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.02em
  label:
    fontFamily: "Vanity Fair"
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

Vanity Fair's design language brings the magazine's signature blend of glamour and substance to digital. Bold headlines, striking celebrity photography, and a sophisticated black-white-silver palette create an interface that feels as polished as the print edition. The system balances Hollywood coverage with serious investigative journalism.

The design system powers vanityfair.com, the Vanity Fair mobile app, and the Hollywood Issue microsite. It serves celebrity features, political reporting, photography portfolios, and cultural criticism.

## Colors

Black `#000000` and white `#FFFFFF` form the elegant foundation. Silver `#C0C0C0` provides a subtle accent, referencing the magazine's sophisticated aesthetic. The palette is intentionally restrained — photography and design carry the visual impact.

## Typography

Vanity Fair uses a custom headline typeface for article titles and the iconic masthead. Georgia provides serif body text for reading. The type system uses bold, dramatic display sizes for features and cleaner sizes for daily content. The masthead's distinctive letter spacing is preserved in digital.

## Layout

The homepage uses a hero-driven layout with stunning photography. Feature articles use full-bleed image headers with overlaid titles. The Hollywood Issue gets special treatment with a dedicated microsite. Photo portfolios use full-screen gallery layouts.

## Components

Core components include FeatureHero (full-bleed celebrity portrait with title overlay), ArticleBody (serif type with embedded pull quotes and images), PhotoGallery (full-screen image sequence with captions), RedCarpet (event gallery with look-by-look coverage), and the VFAccess (subscription gate with exclusive content preview).

## Do's and Don'ts

Do use large, striking photography as the primary visual element. Don't crop celebrity portraits in layouts that distort the image. Do use the Vanity Fair masthead styling in the logo consistently. Don't use generic stock photography for feature articles. Do support full-screen photo galleries for fashion and red carpet coverage. Don't auto-play video or audio.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The feature hero image scales proportionally across sizes. Photo galleries use a responsive full-screen viewer. Article pages maintain reading width. The Hollywood Issue microsite uses a dedicated responsive design.

## Known Gaps

The Hollywood Issue microsite uses unique components not reconciled with the main system. The mobile app has different photo gallery implementations. Dark mode doesn't align well with the photography-heavy content strategy. The print edition's complex layouts don't always translate cleanly to digital.
