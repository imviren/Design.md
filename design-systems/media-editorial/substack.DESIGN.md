---
name: Substack
version: beta
description: >
  Substack's design system powers independent publishing with a clean,
  writer-focused interface. The orange-accented platform prioritizes email
  subscriptions and direct writer-reader relationships.
colors:
  primary: "#000000"
  secondary: "#FF6719"
  accent: "#F5F5F5"
  background: "#FFFFFF"
  surface: "#FAFAFA"
  ink: "#121212"
  ink-secondary: "#757575"
  border: "#E0E0E0"
  success: "#2E8B57"
  error: "#FF6719"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "Substack Sans"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Substack Sans"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Substack Sans"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Substack Sans"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Substack Sans"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Substack Sans"
    fontSize: 22px
    fontWeight: 400
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Substack Sans"
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.3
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
    fontFamily: "Substack Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  caption:
    fontFamily: "Substack Sans"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.02em
  label:
    fontFamily: "Substack Sans"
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

Substack's design system puts writers and readers first. The clean, minimal interface with the signature orange accent creates a reading experience that feels personal and direct. The system is built around email — the publication, subscription, and reading experience all center on the inbox.

The design system powers the Substack web reader, mobile app, the Notes social layer, and the writer dashboard. It must serve both independent writers and their subscribers with a seamless email-plus-web experience.

## Colors

Black `#000000` anchors the brand. Orange `#FF6719` is the signature Substack accent, used for the logo, subscribe buttons, and brand elements. The palette is intentionally simple — the orange provides warmth and energy against the clean black-and-white foundation.

## Typography

Substack Sans is the custom typeface, a clean geometric sans-serif used for headers and UI. Georgia provides serif body text for newsletters and articles. The type system is designed for comfortable long-form reading with generous line-height and measure.

## Layout

The web reader uses a clean, centered single-column layout for articles. The inbox (Substack home) uses a chronological feed of subscribed publications. Notes uses a Twitter-like card layout. The writer dashboard uses a data-driven layout with subscriber analytics.

## Components

Core components include ArticleView (clean centered reading layout with author header), SubscribeButton (orange CTA with free/paid tier selection), NotesCard (author post with like, comment, repost), ReaderInbox (chronological feed of new posts from subscriptions), and the WriterDashboard (subscriber count, revenue, open rates).

## Do's and Don'ts

Do use the orange subscribe button as a prominent CTA on every publication page. Don't use orange for non-interactive elements. Do support both free and paid subscription tiers clearly. Don't make the signup flow complex — email is the primary format. Do show reader metrics (likes, comments) to encourage engagement. Don't auto-play video or audio in the reading view.

## Responsive Behavior

The web reader is single-column at all sizes. The mobile app uses a bottom navigation bar. Notes adapts from multi-column (desktop) to single-column (mobile). The writer dashboard uses a responsive data layout. Email newsletters are responsive by design.

## Known Gaps

Notes (the social feature) has a different interaction model from the main reading experience. The writer dashboard and reader experience have different design languages. Video and podcast hosting features are newer and less integrated. Dark mode is available but inconsistent across all surfaces.
