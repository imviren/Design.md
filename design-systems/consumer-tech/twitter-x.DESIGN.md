---
name: Twitter / X
version: beta
description: >
  X's design system serves the global town square with a bold black-and-white
  rebrand. The minimalist interface puts short-form text content at the center
  of real-time public conversation.
colors:
  primary: "#000000"
  secondary: "#FFFFFF"
  accent: "#1D9BF0"
  background: "#000000"
  surface: "#16181C"
  ink: "#E7E9EA"
  ink-secondary: "#71767B"
  border: "#2F3336"
  success: "#00BA7C"
  error: "#F4212E"
  warning: "#FFD400"
typography:
  display-xl:
    fontFamily: "Inter"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Inter"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Inter"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Inter"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Inter"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "Inter"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0em
  body:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0em
  body-sm:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.35
    letterSpacing: 0em
  caption:
    fontFamily: "Inter"
    fontSize: 11px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.01em
  label:
    fontFamily: "Inter"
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

X's design language underwent a radical transformation with the 2023 rebrand from Twitter. The black-first interface and clean typography reflect owner Elon Musk's "digital town square" vision. The platform prioritizes real-time text content, with the signature blue accent retained from the Twitter era for links and verified accounts.

The design system powers X web, mobile app, X Premium, X Ads, X Analytics, and the developer API. It serves public conversation, news dissemination, and community building.

## Colors

Black `#000000` is the primary brand color in the post-Twitter era, used for backgrounds and the X logo. The dark theme uses `#16181C` for surfaces. Blue `#1D9BF0` provides the link and accent color retained from Twitter. Gold `#FFD400` indicates Premium verified accounts.

## Typography

Inter is the system typeface — clean and versatile. Body text at `15px` for tweets with `17px` for the timeline. The character limit (25K for Premium) influences typographic layout. The type system uses compact sizes for the information-dense timeline.

## Layout

The web uses a three-column layout: left (navigation), center (timeline), right (trends, suggestions). Mobile uses a single-column feed with bottom tab bar. Tweet detail uses a centered single-column layout. The explore page uses a tabbed layout with trends, news, and media tabs.

## Components

Core components include TweetCard (avatar, name, handle, content, media, engagement metrics), Timeline (chronological or algorithmic feed of tweets), ComposeBox (character counter with media, poll, emoji, schedule), TrendingTopic (ranked list with tweet volume), and the SpacesUI (live audio room with speaker grid and listener count).

## Do's and Don'ts

Do use the blue verification checkmark for verified accounts only. Don't use blue for platform UI elements — reserve it for links and verified badges. Do show view counts on all tweets as a default metric. Don't auto-play video in the timeline. Do support threaded tweet compositions. Don't show sensitive content without a warning and click-to-reveal.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The three-column web layout collapses to two-column below `992px` and single-column below `768px`. The navigation becomes a bottom tab bar on mobile. Spaces uses a full-screen interface on mobile and a sidebar panel on desktop.

## Known Gaps

The rebrand from Twitter to X is still in progress — some surfaces retain legacy Twitter branding. The Premium subscription features have inconsistent UI integration. The API platform uses a different design language. Dark mode is default but light mode has contrast issues in some components.
