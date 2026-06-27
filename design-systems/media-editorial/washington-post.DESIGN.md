---
name: The Washington Post
version: beta
description: >
  The Washington Post's design system delivers award-winning journalism with
  a clean, modern interface. The blue-accented palette and typographic
  hierarchy support democratic mission and digital innovation.
colors:
  primary: "#000000"
  secondary: "#1955A5"
  accent: "#E8F0FE"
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
    fontFamily: "Postoni"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Postoni"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  display:
    fontFamily: "Postoni"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h1:
    fontFamily: "Postoni"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.01em
  h2:
    fontFamily: "Postoni"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h3:
    fontFamily: "Franklin Gothic"
    fontSize: 22px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0em
  h4:
    fontFamily: "Franklin Gothic"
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
    fontFamily: "Franklin Gothic"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  caption:
    fontFamily: "Franklin Gothic"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.02em
  label:
    fontFamily: "Franklin Gothic"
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

The Washington Post's design system balances the newspaper's legacy of serious journalism with digital innovation through Arc Publishing. The interface uses a refined type system and restrained blue accents to create an authoritative but approachable reading experience.

The design system powers washingtonpost.com, the WaPo mobile app, Arc Publishing tools, and the Washington Post Live events platform. It must serve daily news, investigative journalism, opinion, and lifestyle coverage.

## Colors

Black `#000000` anchors the brand. Blue `#1955A5` provides an institutional secondary color used for links, navigation accents, and the brand mark. The neutral palette uses clean whites and warm grays. The palette is conservative, letting journalism take visual priority.

## Typography

Postoni is the primary headline typeface — a bold serif with traditional character. Franklin Gothic handles smaller text elements. Georgia provides the body type for long-form reading. This combination balances the newspaper's heritage with modern digital readability.

## Layout

The homepage uses a hierarchical grid with a dominant lead story. Article pages use a single-column layout with generous white space. The system uses the signature "Washington Post" typographic logo as a consistent brand anchor. Opinion pages use a distinct layout with column branding.

## Components

Core components include LeadStory (large image with headline and deck), ArticleCard (image, headline, author, timestamp), OpinionCard (columnist photo, headline, excerpt), StyleCard (lifestyle-focused image-forward card), and the LiveBlog (minute-by-minute updates for breaking news and sports).

## Do's and Don'ts

Do use Postoni for the most important headlines. Don't use blue for body text — reserve it for links and navigation. Do maintain clear story hierarchies on section fronts. Don't use auto-play video. Do show bylines and publish dates prominently. Don't hide the opinion section's distinct identity within the main navigation.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The homepage grid collapses from multi-column to single-column below `768px`. Article reading width adjusts to viewport. Live blogs use a single-column timeline format at all sizes.

## Known Gaps

Arc Publishing tools have a separate design system from the consumer site. The mobile app varies in feature completeness. The Live events platform has unique components not reconciled with the main system. Dark mode is inconsistently implemented.
