---
name: POLITICO
version: beta
description: >
  POLITICO's design system delivers political and policy news with insider
  authority. The blue-accented, clean interface serves Washington power
  readers with scoops, analysis, and morning briefing newsletters.
colors:
  primary: "#000000"
  secondary: "#3090D0"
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
    fontFamily: "Poli"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Poli"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Poli"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Poli"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Poli"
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
    fontFamily: "Poli"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  caption:
    fontFamily: "Poli"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.02em
  label:
    fontFamily: "Poli"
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

POLITICO's design system reflects its insider position in Washington and Brussels political coverage. The system uses the custom Poli typeface and a blue accent color to create an authoritative, professional reading experience. Newsletters (Playbook, Pulse) are first-class products within the design.

The design system powers politico.com, the POLITICO mobile app, Playbook and other newsletters, POLITICO Pro (subscription policy intelligence), and EU coverage from POLITICO Europe.

## Colors

Black `#000000` anchors the brand. Blue `#3090D0` provides the primary brand accent, used for the logo, links, and navigation. The palette uses clean whites and warm grays. The blue is bright and recognizable — it stands out in the dark-horse political news landscape.

## Typography

Poli is the custom headline typeface, a clean sans-serif designed for the brand. Georgia provides body text for articles. The type system uses compact sizes for the news feed and comfortable sizes for feature stories. Newsletter formatting uses a distinct email-optimized layout.

## Layout

The homepage uses a lead story with a multi-column story grid. Article pages use a single-column layout with "more from POLITICO" widgets. The Pro subscription platform uses a data-rich layout with policy tracking. Newsletters use a clean, minimalist email format.

## Components

Core components include StoryCard (image, headline, author, timestamp), PlaybookCard (morning briefing format with named sections), ProDashboard (policy tracking with alerts and document viewer), Scorecard (political race tracking with polling data), and the Huddle (congressional news feed with insider focus).

## Do's and Don'ts

Do use the POLITICO blue for the brand and primary navigation. Don't use blue for non-brand interactive elements. Do make newsletter signup prominent — newsletters are a core product. Don't use jargon without explanation for non-insider readers. Do show author expertise (beat, years covering the topic) on stories. Don't auto-play video.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The story grid collapses from multi-column to single-column below `768px`. The Pro dashboard uses a responsive data layout. Newsletter templates are email-responsive. The mobile app uses a bottom navigation bar.

## Known Gaps

POLITICO Pro has a complex, feature-rich interface distinct from the main news site. POLITICO Europe has design variations from the US edition. The newsletter platform uses different rendering than the web. Dark mode is not implemented.
