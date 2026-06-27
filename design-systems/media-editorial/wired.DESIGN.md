---
name: WIRED
version: beta
description: >
  WIRED's design system presents technology and culture journalism with a
  bold, magazine-inspired interface. The black-and-hot-pink palette creates
  a distinctive, modern aesthetic for digital reading.
colors:
  primary: "#000000"
  secondary: "#FF0090"
  accent: "#F5F5F5"
  background: "#FFFFFF"
  surface: "#F8F8F8"
  ink: "#121212"
  ink-secondary: "#757575"
  border: "#E0E0E0"
  success: "#2E8B57"
  error: "#FF0090"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "GT America Extended"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "GT America Extended"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  display:
    fontFamily: "GT America Extended"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h1:
    fontFamily: "GT America Extended"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.01em
  h2:
    fontFamily: "Tiempos Text"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h3:
    fontFamily: "Tiempos Text"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: 0em
  h4:
    fontFamily: "Tiempos Text"
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.35
    letterSpacing: 0em
  body-lg:
    fontFamily: "Tiempos Text"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  body:
    fontFamily: "Tiempos Text"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0.01em
  body-sm:
    fontFamily: "GT America"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  caption:
    fontFamily: "GT America"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.02em
  label:
    fontFamily: "GT America"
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

WIRED's design language channels the energy of the print magazine while embracing digital-native storytelling. The bold black-and-hot-pink palette is unmistakable, used for striking headlines, section headers, and navigational elements. The system combines a display sans-serif for headlines with a reading serif for body text.

The design system powers WIRED.com, the WIRED app, individual article pages, and section fronts. It must serve daily technology news coverage alongside long-form features and print-magazine content.

## Colors

Black `#000000` provides the bold foundation. Hot pink `#FF0090` is the signature WIRED accent — used for the logo, links, and highlights. The neutral palette is clean and minimal. The system uses bold color blocks for section differentiation (e.g., black for business, different treatments for science).

## Typography

WIRED uses a dual-typeface system: GT America Extended for headlines (a wide, bold geometric sans-serif), and Tiempos Text for body content (a refined serif). This creates a distinctive magazine voice — bold headlines draw readers in, while the serif body text provides a comfortable long-form reading experience.

## Layout

The homepage uses a bold, modular grid with a hero story and story cards. Article pages use a single-column layout with generous margins. The system supports full-bleed images, embedded media, and pull quotes. Section fronts use consistent grid patterns.

## Components

Core components include StoryCard (image, headline, author, topic tag, reading time), ArticleBody (serif text with pull quotes, inline images, embedded video), TopicTag (pink or black label for content categorization), AuthorByliner (name, photo, bio, social links), and the StickyHeader (magazine-style top bar with section navigation).

## Do's and Don'ts

Do use the hot pink as a consistent accent for links and brand elements. Don't use pink for body text — it's for accents only. Do use pull quotes and bold typography to break up long articles. Don't overcrowd the homepage — let stories breathe. Do support a "read later" feature. Don't use auto-play video in article pages.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The homepage grid collapses from multi-column to single-column below `768px`. Article pages maintain their reading width at all sizes. The navigation collapses from a full top bar to a hamburger menu. Image treatments adapt from full-bleed to inline.

## Known Gaps

The WIRED app has feature parity issues with the website. Video content uses a different player component than articles. The print magazine's digital edition uses a separate reading interface. Dark mode is available but not fully consistent across all article types.
