---
name: The New Yorker
version: beta
description: >
  The New Yorker's design system embodies the magazine's wit, sophistication,
  and literary tradition. The elegant type system and iconic cover art create
  a digital experience worthy of the Eustace Tilley top hat.
colors:
  primary: "#000000"
  secondary: "#FFFFFF"
  accent: "#4A4A4A"
  background: "#FFFFFF"
  surface: "#FAFAFA"
  ink: "#121212"
  ink-secondary: "#757575"
  border: "#E0E0E0"
  success: "#2E8B57"
  error: "#C62828"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "Irvin"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Irvin"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  display:
    fontFamily: "Irvin"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h1:
    fontFamily: "Irvin"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.01em
  h2:
    fontFamily: "Irvin"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h3:
    fontFamily: "Adobe Caslon"
    fontSize: 22px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0em
  h4:
    fontFamily: "Adobe Caslon"
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.35
    letterSpacing: 0em
  body-lg:
    fontFamily: "Adobe Caslon"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  body:
    fontFamily: "Adobe Caslon"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0.01em
  body-sm:
    fontFamily: "Adobe Caslon"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  caption:
    fontFamily: "Adobe Caslon"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.02em
  label:
    fontFamily: "Adobe Caslon"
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

The New Yorker's digital design language translates the print magazine's distinctive voice to screens. The system uses the iconic Irvin typeface (the same one used in the print masthead) for headlines, paired with Adobe Caslon for body text. The interface is deliberately restrained — the content is the star.

The design system powers newyorker.com, the New Yorker mobile app, and the Goings On About Town events platform. It must serve weekly print features, daily web-only content, fiction, poetry, and criticism.

## Colors

Black `#000000` and white `#FFFFFF` are the foundation — the New Yorker is famously black and white. The palette uses warm off-whites and elegant grays. The system uses no strong brand accent color — the iconic Irvin masthead and Eustace Tilley illustration are the primary brand identifiers.

## Typography

Irvin is the signature New Yorker typeface — a distinctive display serif used for the masthead and article headlines. Adobe Caslon provides the body text, a classic book face that matches the print edition's reading experience. The system uses generous line-height and measure, reflecting the unhurried pace of New Yorker journalism.

## Layout

Article pages use a generous single-column layout with wide margins. The homepage uses a story-list format with featured articles. Fiction and poetry receive enhanced typographic treatment. The system uses the "Goings On" layout for events and listings. Cartoons are displayed prominently.

## Components

Core components include StoryCard (illustration, headline, author, section), ArticleBody (Caslon text with pull quotes, illustrations, and embedded cartoons), FictionLayout (enhanced typography for short stories and poetry), CartoonDisplay (full-width cartoon with caption and artist credit), and the DailyNews (shorter topical pieces with distinct styling).

## Do's and Don'ts

Do use Irvin for all headlines — it's the voice of The New Yorker. Don't use color for decorative purposes — The New Yorker is predominantly black and white. Do display cartoons at an appropriate size — they're a signature feature. Don't use auto-play video. Do treat fiction and poetry with special typographic respect. Don't use generic stock photography — The New Yorker uses distinctive illustrations.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. Article pages maintain reading width across sizes. The Goings On listings use a responsive grid. Cartoons scale to viewport width. The app uses adapted layouts for mobile reading.

## Known Gaps

The New Yorker's digital archive (all issues back to 1925) uses a different reading interface. The mobile app has feature gaps compared to the website. The Goings On platform has unique component needs for event listings and venue information. Dark mode was implemented but has complexity with the magazine's illustration-heavy content.
