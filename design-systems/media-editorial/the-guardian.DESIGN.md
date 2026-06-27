---
name: The Guardian
version: beta
description: >
  The Guardian's design system delivers progressive journalism with a
  distinctive blue-accented palette. The clean, modern interface and
  reader-funded model create a unique digital news experience.
colors:
  primary: "#052962"
  secondary: "#FFFFFF"
  accent: "#F5F5F5"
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
    fontFamily: "Guardian Egyptian"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Guardian Egyptian"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Guardian Egyptian"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Guardian Egyptian"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Guardian Egyptian"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Guardian Text Egyptian"
    fontSize: 22px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0em
  h4:
    fontFamily: "Guardian Text Sans"
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.35
    letterSpacing: 0em
  body-lg:
    fontFamily: "Guardian Text Egyptian"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  body:
    fontFamily: "Guardian Text Egyptian"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0.01em
  body-sm:
    fontFamily: "Guardian Text Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  caption:
    fontFamily: "Guardian Text Sans"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.02em
  label:
    fontFamily: "Guardian Text Sans"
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

The Guardian's design system is built around the distinctive Guardian Egyptian headline typeface and the deep blue brand color. The reader-funded model influences the design — support prompts, contributions, and membership elements are integrated throughout the experience.

The design system powers theguardian.com, the Guardian mobile app, Guardian Australia, Guardian US, and the Guardian Weekly. It must serve breaking news, long-form features, opinion, and sport across multiple time zones.

## Colors

Deep blue `#052962` is the unmistakable Guardian color, used for the logo, navigation, section headers, and key interactive elements. The palette uses warm whites and clean grays. The Guardian's blue is dark and authoritative — it anchors one of the most recognized newspaper brands in the world.

## Typography

Guardian Egyptian is the distinctive headline typeface — a slab serif with strong character. Guardian Text Egyptian handles body copy and extended reading. Guardian Text Sans provides a clean sans-serif for smaller text elements. This three-typeface system is one of the most sophisticated in digital journalism.

## Layout

The homepage uses a modular grid with a dominant lead story. Article pages use a single-column layout with generous margins. The system uses the "pillar" system (News, Opinion, Sport, Culture, Lifestyle) with distinct color coding. Section fronts use consistent grid patterns.

## Components

Core components include LeadStory (large image, headline, trail text, pillar accent), ArticleCard (image, headline, pillar indicator), PillarNav (primary section navigation with color coding), SupportBanner (reader contribution prompt with progress), and the LiveBlog (minute-by-minute updates for breaking news and sport).

## Do's and Don'ts

Do use Guardian Egyptian for all headlines — it's the most distinctive brand asset. Don't use blue for non-brand elements. Do use the pillar colors consistently for section identification. Don't hide the support prompts — they're essential to the reader-funded model. Do show pillar color indicators on every story card. Don't use auto-play video.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The homepage grid collapses from multi-column to single-column below `768px`. Article pages maintain reading width. Live blogs use a single-column timeline. The navigation collapses from a full pillar bar to a hamburger menu.

## Known Gaps

Guardian Australia and Guardian US have minor design variations. The Guardian Weekly (digital edition) uses a different layout. The live blog component has performance issues during high-traffic events. Dark mode is available but has inconsistent pillar color rendering.
