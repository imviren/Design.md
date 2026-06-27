---
name: The Verge
version: beta
description: >
  The Verge's design system presents tech and consumer electronics news with
  a clean, modern interface. The black-and-white foundation with signature
  visual design creates a distinctive digital publishing experience.
colors:
  primary: "#000000"
  secondary: "#FFFFFF"
  accent: "#D0D0D0"
  background: "#FFFFFF"
  surface: "#FAFAFA"
  ink: "#1A1A1A"
  ink-secondary: "#7A7A7A"
  border: "#E0E0E0"
  success: "#2E8B57"
  error: "#FF3B30"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "Verge"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Verge"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  display:
    fontFamily: "Verge"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h1:
    fontFamily: "Verge"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.01em
  h2:
    fontFamily: "Verge"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.25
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
    fontWeight: 400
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
    fontFamily: "Verge"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  caption:
    fontFamily: "Verge"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.02em
  label:
    fontFamily: "Verge"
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

The Verge's design language has evolved through several iterations, always centered on clean, readable tech journalism. The current system uses a custom headline typeface with a serif body for long-form reading. The interface is intentionally restrained — black, white, and gray — letting product photography and review content shine.

The design system powers The Verge website, app, individual review pages, and the Decoder podcast hub. It must serve daily news coverage alongside in-depth product reviews and features.

## Colors

Black `#000000` anchors the brand. The palette is almost entirely achromatic — white backgrounds, gray surfaces, and black text. This neutrality ensures that product images, review photos, and video content are the primary visual elements. The system uses color sparingly for specific content types (e.g., green for "Verge Recommends" badges).

## Typography

Verge is the custom headline typeface, a bold geometric sans-serif used for article titles and section headers. Georgia provides the serif body text for long-form reading. This combination creates a distinctive voice — contemporary headlines lead into classic, readable long-form content.

## Layout

The homepage uses a story stack layout with a featured hero. Article pages use a single-column layout with generous side margins. Review pages include structured specs tables and rating summaries. The system uses full-bleed images for hero shots and inline images for body content.

## Components

Core components include StoryCard (image, headline, author, timestamp, comment count), ReviewBox (score, pros/cons list, specs table, verdict), VergeBadge (recommended product indicator), PodcastPlayer (episode list with inline audio player), and the VideoPlayer (product review-focused video with chapters).

## Do's and Don'ts

Do use the Verge headline font for all article titles and section headers. Don't use color arbitrarily — the palette should remain primarily achromatic. Do include clear rating scores at the top of every review. Don't use auto-play video. Do support dark mode for the reading experience. Don't clutter article pages with excessive sidebar widgets.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The homepage story stack collapses from multi-column to single-column below `768px`. Article pages maintain reading width across sizes. Video content uses a responsive player. Navigation uses a top bar with a search-focused identity.

## Known Gaps

The Verge's multiple redesigns have created some legacy component inconsistencies. The app experience differs from the website. The Decoder podcast hub has unique UI patterns not shared with articles. Dark mode was added post-launch and some components still have contrast issues.
