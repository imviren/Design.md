---
name: Pinterest
version: beta
description: >
  Pinterest's design system enables visual discovery with a pinboard-inspired
  interface. The red-accented, clean layout makes browsing and saving ideas
  feel personal and aspirational.
colors:
  primary: "#E60023"
  secondary: "#000000"
  accent: "#F5F5F5"
  background: "#FFFFFF"
  surface: "#FAFAFA"
  ink: "#211922"
  ink-secondary: "#767676"
  border: "#DADADA"
  success: "#2E8B57"
  error: "#E60023"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "Pinterest Sans"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Pinterest Sans"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Pinterest Sans"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Pinterest Sans"
    fontSize: 34px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Pinterest Sans"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Pinterest Sans"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Pinterest Sans"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "Pinterest Sans"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  body:
    fontFamily: "Pinterest Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0em
  body-sm:
    fontFamily: "Pinterest Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.01em
  caption:
    fontFamily: "Pinterest Sans"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.02em
  label:
    fontFamily: "Pinterest Sans"
    fontSize: 14px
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

Pinterest's design system recreates the experience of pinning ideas on a physical bulletin board. The masonry grid layout is the defining design element — a waterfall of vertically-variable content that encourages endless browsing. The red accent color energizes the otherwise clean, approachable interface.

The design system powers the Pinterest mobile app, website, the Lens camera search tool, the Pinterest business platform, and the ads manager. It serves both casual browsers and professional creators.

## Colors

Pinterest red `#E60023` is one of the most recognizable brand colors in social media, used for the logo, save button, and key actions. The neutral palette uses a warm off-white `#FAFAFA` surface. The ink color `#211922` is a unique dark purplish-black. Secondary text `#767676` keeps metadata readable but subordinate.

## Typography

Pinterest Sans is a custom typeface designed for the brand. The system uses `700` weight for headlines and the signature "Pinterest" wordmark. Body text sizes are standard (`16px`). The type system is designed for scannability — most Pinterest content is image-based with titles serving as secondary information.

## Layout

The hallmark layout is the masonry pin grid — images of varying heights arranged in columns. The home feed is a vertical scroll of these grids. Pin detail uses a two-column layout: full-width image on the left, metadata and related pins on the right. Search results use a similar masonry grid.

## Components

Core components include PinCard (image with title, domain, and save button overlay), MasonryGrid (algorithmic column layout with variable-height pins), SaveButton (iconic red button that animates to "saved" state), BoardCover (collage thumbnail for curated collections), and the LensCamera (visual search with object recognition).

## Do's and Don'ts

Do use the masonry grid layout as the primary content presentation. Don't crop or resize pinned images non-proportionally. Do make the save button prominent on every pin — it's the core action. Don't show watermarks or image sources that obscure the visual content. Do support rich pin types (recipes, products, articles) with appropriate metadata. Don't use auto-play video in the feed without user consent.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The masonry grid column count adjusts from 5 columns (wide desktop) to 2 columns (mobile). Pin detail shifts from side-by-side to single-column below `768px`. The business platform uses a standard dashboard layout.

## Known Gaps

The Pinterest business and ads platforms use different component libraries than the consumer experience. The Lens camera tool has a unique interface that stands apart from the main app. Dark mode support is limited. The platform's internationalization for right-to-left languages needs improvement.
