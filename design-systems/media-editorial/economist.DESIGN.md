---
name: The Economist
version: beta
description: >
  The Economist's design system presents global affairs and economics with
  intellectual rigor and distinctive red-branded elegance. The system
  prioritizes dense, intelligent content in a clean reading interface.
colors:
  primary: "#E3120B"
  secondary: "#000000"
  accent: "#F5F5F5"
  background: "#FFFFFF"
  surface: "#FAFAFA"
  ink: "#1A1A1A"
  ink-secondary: "#7A7A7A"
  border: "#E0E0E0"
  success: "#2E8B57"
  error: "#E3120B"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "Eco"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Eco"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  display:
    fontFamily: "Eco"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h1:
    fontFamily: "Eco"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.01em
  h2:
    fontFamily: "Eco"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h3:
    fontFamily: "Eco"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: 0em
  h4:
    fontFamily: "Eco"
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
    fontFamily: "Eco"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  caption:
    fontFamily: "Eco"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.02em
  label:
    fontFamily: "Eco"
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

The Economist's design language reflects the publication's reputation for intellectual depth and editorial independence. The distinctive red brand color, used sparingly for the logo and section leaders, creates an unmistakable identity. The interface prioritizes dense, well-argued content with minimal visual distraction.

The design system powers economist.com, the Economist mobile app, Espresso (daily briefing app), and the Economist Podcasts platform. It must serve weekly magazine content alongside daily digital coverage and audio.

## Colors

Red `#E3120B` is the signature Economist color, used for the logo, section headers, and select accents. Black `#000000` and white `#FFFFFF` form the foundation. The palette is intentionally limited — the red is powerful precisely because it's used sparingly. Neutral surfaces keep the focus on text content.

## Typography

Eco is the custom Economist typeface, a distinctive sans-serif used for headlines and navigation. Georgia provides the serif body text for article reading. The system uses tighter line-height for the dense, information-rich content that characterizes Economist writing.

## Layout

The homepage uses a hierarchical layout with a lead story selection. Articles use a single-column layout with generous margins. The Espresso app uses a minimalist card-based interface. The podcast platform uses a player-focused layout. The system supports the signature "leaders" (editorial) section with distinctive styling.

## Components

Core components include LeaderCard (editorial with distinctive treatment), ArticleBody (serif text with charts, tables, and inline data), EspressoCard (brief daily briefing with read-more), ChartEmbed (data visualization with Economist styling), and the PodcastPlayer (episode list with speed controls and transcripts).

## Do's and Don'ts

Do use the Economist red sparingly — it's more powerful as an accent. Don't use red for non-brand text elements. Do include charts and data visualization in articles about economics and business. Don't use auto-play video. Do show article word count — Economist articles are known for being dense. Don't use the traditional "Lexington" or "Bagehot" column styling without the distinctive illustration style.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The homepage transitions from multi-section to single-scroll below `768px`. The reading view maintains optimal line length. Espresso is mobile-first. Podcast pages use a responsive player. The weekly edition digital replica uses a different layout.

## Known Gaps

The digital edition (PDF replica of the print magazine) uses a different reading interface. Espresso has a distinct design language from the main site. The podcast platform has inconsistent visual integration. Dark mode is not available on the main site.
