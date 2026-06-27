---
name: The New York Times
version: beta
description: >
  The New York Times design system powers the world's most prestigious news
  organization with a typographically-rich, authoritative interface. The
  system balances breaking news delivery with deep investigative features.
colors:
  primary: "#000000"
  secondary: "#6288A5"
  accent: "#E0E0E0"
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
    fontFamily: "Cheltenham"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Cheltenham"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  display:
    fontFamily: "Cheltenham"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h1:
    fontFamily: "Cheltenham"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.01em
  h2:
    fontFamily: "Cheltenham"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h3:
    fontFamily: "Cheltenham"
    fontSize: 22px
    fontWeight: 600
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
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  body:
    fontFamily: "Georgia"
    fontSize: 17px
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

The New York Times design system is built on a foundation of trust and authority established over 170 years. The interface uses a refined serif typeface (Cheltenham) for headlines and Georgia for body text, creating a reading experience that feels both traditional and digitally native. The system prioritizes readability, information hierarchy, and journalistic integrity.

The design system powers nytimes.com, the NYT mobile app, NYT Audio app, NYT Games, NYT Cooking, Wirecutter, and The Athletic. It must serve breaking news, in-depth features, opinion, and lifestyle content across the newspaper of record.

## Colors

Black `#000000` on white is the foundational combination. Blue `#6288A5` provides a restrained secondary accent used for links and interactive elements. The neutral scale uses warm grays. The palette is intentionally conservative — the authority of the news content should not be undermined by decorative color.

## Typography

Cheltenham is the primary headline typeface — a distinctive serif with authority and gravitas. Franklin Gothic handles smaller text (captions, labels, navigation). Georgia provides the body text for article reading. This three-typeface system is one of the most sophisticated in digital publishing.

## Layout

The homepage uses a modular grid with clearly defined story hierarchy — a lead story followed by secondary stories in a multi-column layout. Article pages use a single-column layout with `600px` reading width. The system uses the "billboard" for major breaking news with prominent placement.

## Components

Core components include StoryCard (image, headline, summary, timestamp), ArticleBody (serif text with pull quotes, images, embeds), TimesWire (live news feed for breaking stories), InteractiveGraphic (embedded data visualization), and the SavedStories (reading list with cross-device sync).

## Do's and Don'ts

Do use Cheltenham for all major headlines — it's the voice of the Times. Don't use blue for non-interactive elements. Do maintain the traditional newspaper hierarchy in story placement. Don't use auto-play video or audio. Do show word count and reading time on feature articles. Don't use decorative illustrations for serious news content.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The homepage grid reflows from multi-column to single-column below `768px`. Article reading width remains consistent. Interactive graphics adapt to viewport. The navigation collapses from a full top bar to a hamburger menu.

## Known Gaps

Wirecutter and The Athletic maintain separate design systems within the NYT family. The NYT Audio app uses a different design language. The cooking site has unique recipe-focused components. Cross-platform feature parity between web and mobile apps varies.
