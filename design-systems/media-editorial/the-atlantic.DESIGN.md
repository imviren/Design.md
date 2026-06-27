---
name: The Atlantic
version: beta
description: >
  The Atlantic's design system presents long-form journalism and cultural
  commentary with intellectual sophistication. The red-accented palette
  and refined typography reflect the magazine's 160-year legacy.
colors:
  primary: "#000000"
  secondary: "#D4213D"
  accent: "#F5F5F5"
  background: "#FFFFFF"
  surface: "#FAFAFA"
  ink: "#121212"
  ink-secondary: "#757575"
  border: "#E0E0E0"
  success: "#2E8B57"
  error: "#D4213D"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "Atlantic"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Atlantic"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  display:
    fontFamily: "Atlantic"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h1:
    fontFamily: "Atlantic"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.01em
  h2:
    fontFamily: "Atlantic"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h3:
    fontFamily: "Graphik"
    fontSize: 22px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0em
  h4:
    fontFamily: "Graphik"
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
    fontFamily: "Graphik"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  caption:
    fontFamily: "Graphik"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.02em
  label:
    fontFamily: "Graphik"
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

The Atlantic's design language reflects the magazine's position as a home for long-form, deeply-reported journalism. The red secondary color (referencing the magazine's famous masthead) provides a restrained accent. The system prioritizes the reading experience — generous line-height, comfortable measure, and minimal distraction.

The design system powers theatlantic.com, the Atlantic mobile app, and the Atlantic subscription platform. It must serve daily news coverage alongside the magazine's marquee long-form features.

## Colors

Black `#000000` anchors the brand. Red `#D4213D` is the signature Atlantic color, used for the masthead logo, select links, and the "subscribe" call-to-action. The palette is restrained — clean whites and warm grays support long-form reading. The red is used with calculated restraint.

## Typography

Atlantic is the custom headline typeface (a refined serif), used for article titles and section headers. Graphik provides a clean sans-serif for navigation and metadata. Georgia provides the serif body text for article reading. This combination creates a sophisticated, intellectual voice.

## Layout

The homepage uses a story grid with a mix of lead stories and section cards. Article pages use a generous single-column layout with wide margins. Long-form features use enhanced typography with pull quotes, drop caps, and section breaks. The system uses the signature "Atlantic" red line as a visual divider.

## Components

Core components include FeatureStory (large image, headline, deck, byline with reading time), ArticleBody (serif text with drop caps, pull quotes, inline images), IdeaCard (shorter opinion and analysis pieces), AudioPlayer (article narration with speed controls), and the SubscriptionGate (metered paywall with preview).

## Do's and Don'ts

Do use the Atlantic red for the masthead and select accents only. Don't use red for body text or non-brand elements. Do support article narration with high-quality audio. Don't use auto-play video. Do show reading time for every article. Don't use low-resolution or poorly sourced images — The Atlantic's photography standards are high. Do respect the metered paywall — show preview content before the gate.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The homepage grid collapses from multi-column to single-column below `768px`. Article pages maintain optimal reading width across sizes. The audio player adapts from a sidebar (desktop) to a bottom bar (mobile).

## Known Gaps

The Atlantic's mobile app has a different codebase from the website, leading to component drift. The podcast platform (The Atlantic Daily, etc.) uses a separate design language. The subscription platform has complex component requirements for promotions and gift subscriptions. Dark mode has been requested but not fully implemented.
