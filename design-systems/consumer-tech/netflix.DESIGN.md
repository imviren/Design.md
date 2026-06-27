---
name: Netflix
version: beta
description: >
  Netflix's design system creates a cinematic browsing experience that
  disappears into the background, letting content previews drive discovery.
  The dark interface and red accents are purpose-built for endless browsing.
colors:
  primary: "#E50914"
  secondary: "#221F1F"
  accent: "#FFFFFF"
  background: "#141414"
  surface: "#1F1F1F"
  ink: "#FFFFFF"
  ink-secondary: "#B3B3B3"
  border: "#333333"
  success: "#46D369"
  error: "#E50914"
  warning: "#FFB800"
typography:
  display-xl:
    fontFamily: "Netflix Sans"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Netflix Sans"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Netflix Sans"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Netflix Sans"
    fontSize: 34px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Netflix Sans"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Netflix Sans"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Netflix Sans"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "Netflix Sans"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0em
  body:
    fontFamily: "Netflix Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0em
  body-sm:
    fontFamily: "Netflix Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.35
    letterSpacing: 0em
  caption:
    fontFamily: "Netflix Sans"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.01em
  label:
    fontFamily: "Netflix Sans"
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

Netflix's design language is all about content discovery. The dark interface is a deliberate choice — it creates a cinema-like atmosphere where video artwork and trailers provide all the visual stimulation. The system uses horizontal scrolling rows as its primary navigation pattern, optimized for endless browsing across thousands of titles.

The design system powers the Netflix TV app, mobile app, web browser player, and the DVD.com legacy service. It must work on hundreds of device types from smart TVs to game consoles to phones.

## Colors

The infamous Netflix red `#E50914` is used sparingly — primarily the logo, primary CTAs, and the progress bar. The dark background `#141414` with surface `#1F1F1F` creates deep, immersive screens. Secondary text `#B3B3B3` provides adequate contrast for metadata. The system uses dynamic artwork colors for contextual theming.

## Typography

Netflix Sans is a custom typeface designed to reduce licensing costs and create a consistent brand voice. The system uses `700` weight for title names and `600` for section headers. Body text sizes are compact (`14-16px`) for efficient content browsing. The typeface is optimized for small screen readability.

## Layout

The hallmark layout is horizontal rows of content tiles grouped by genre or mood. The hero section features a single featured title with full-bleed artwork. In-player UI uses an overlay pattern with minimal chrome. The TV app uses a 10-foot interface design with larger targets and clear focus states.

## Components

Key components include TitleCard (artwork with hover/title/focus state), HeroBillboard (featured content with auto-playing trailer and title metadata), TopTenRow (numbered ranking with trending content), MyList (personalized saved content with remove-from-list), and the ProfilePicker (avatar selection with kid's profile lock).

## Do's and Don'ts

Do use the dark theme exclusively — Netflix does not have a light mode. Don't use red for non-interactive elements — save it for the brand and CTAs. Do auto-play title previews with sound off by default. Don't show ratings or reviews prominently — Netflix prioritizes personalized algorithmic recommendations. Do use the signature "ta-dum" audio in the app startup. Don't use generic icons for content maturity ratings.

## Responsive Behavior

The horizontal row layout adapts tile sizes based on viewport. On TV, the system uses 6-8 tiles per row with large art. On mobile, 2-3 tiles per row. The hero billboard reduces to a compact header on mobile. The TV app uses directional pad navigation with visible focus rings.

## Known Gaps

The DVD.com service uses a completely separate design language. The TV app and mobile app have divergent component implementations due to platform teams. The 10-foot UI pattern library is not fully documented. Download management UI is less refined than streaming UI.
