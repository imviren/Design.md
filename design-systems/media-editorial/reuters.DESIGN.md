---
name: Reuters
version: beta
description: >
  Reuters' design system delivers trusted, fact-based news to a global
  audience. The orange-accented palette and clean typography support the
  wire service's reputation for speed and accuracy.
colors:
  primary: "#FF8000"
  secondary: "#000000"
  accent: "#F5F5F5"
  background: "#FFFFFF"
  surface: "#FAFAFA"
  ink: "#1A1A1A"
  ink-secondary: "#757575"
  border: "#E0E0E0"
  success: "#2E8B57"
  error: "#C62828"
  warning: "#FF8000"
typography:
  display-xl:
    fontFamily: "Reuters Sans"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Reuters Sans"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  display:
    fontFamily: "Reuters Sans"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h1:
    fontFamily: "Reuters Sans"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.01em
  h2:
    fontFamily: "Reuters Sans"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h3:
    fontFamily: "Reuters Sans"
    fontSize: 22px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0em
  h4:
    fontFamily: "Reuters Sans"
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
    fontFamily: "Reuters Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  caption:
    fontFamily: "Reuters Sans"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.02em
  label:
    fontFamily: "Reuters Sans"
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

Reuters' design language reflects the wire service's core values: speed, accuracy, and independence. The distinctive orange brand color provides a warm, energetic accent. The interface prioritizes breaking news delivery with clear story hierarchies and real-time updates.

The design system powers Reuters.com, the Reuters mobile app, the Reuters TV platform, and the Reuters Connect content distribution platform. It serves both direct consumers and the media organizations that license Reuters content.

## Colors

Orange `#FF8000` is the distinctive Reuters color, used for the logo, breaking news banners, and select accents. Black `#000000` and white `#FFFFFF` form the foundation. The palette uses clean neutrals. The system uses color sparingly, letting the authority of the reporting carry the visual experience.

## Typography

Reuters Sans is the custom headline typeface, a clean sans-serif designed for the brand. Georgia provides serif body text for articles. The type system is efficient — Reuters content is often consumed quickly by time-pressed professionals.

## Layout

The homepage uses a breaking news-first layout with a prominent hero story. Article pages use a single-column layout. The system supports the wire service's "snap" format for urgent short-form updates. The TV platform uses a video-first layout with accompanying text.

## Components

Core components include BreakingNews (prominent top-of-page banner with siren-style animation), StoryCard (image, headline, dateline, summary), WireSnap (short urgent update with minute-by-minute timing), VideoPlayer (news video with transcript), and the TopicHub (collection of stories on a major theme).

## Do's and Don'ts

Do use the Reuters orange for breaking news indicators and the brand mark. Don't use orange for body text — it's for accents and urgency signals. Do show datelines and timestamps prominently — Reuters is a wire service. Don't use opinionated or editorial language in headlines. Do attribute all sources clearly. Don't use auto-play video on article pages.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The homepage transitions from multi-column to single-column below `768px`. Article pages maintain consistent reading width. The TV platform adapts video size to viewport. Reuters Connect uses a different layout optimized for content licensing.

## Known Gaps

The Reuters TV platform has a different design language from the main site. Reuters Connect is a B2B product with a separate interface. The mobile app has inconsistent feature parity. Dark mode is not available.
