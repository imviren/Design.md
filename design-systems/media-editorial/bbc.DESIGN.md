---
name: BBC
version: beta
description: >
  The BBC's design system delivers trusted news and entertainment to global
  audiences. The clean, accessible interface uses a restrained palette and
  consistent typography across the BBC's vast content ecosystem.
colors:
  primary: "#000000"
  secondary: "#FFFFFF"
  accent: "#404040"
  background: "#FFFFFF"
  surface: "#F5F5F5"
  ink: "#1A1A1A"
  ink-secondary: "#757575"
  border: "#E0E0E0"
  success: "#2E8B57"
  error: "#C62828"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "BBC Reith"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "BBC Reith"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  display:
    fontFamily: "BBC Reith"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h1:
    fontFamily: "BBC Reith"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.01em
  h2:
    fontFamily: "BBC Reith"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h3:
    fontFamily: "BBC Reith"
    fontSize: 22px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0em
  h4:
    fontFamily: "BBC Reith"
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.35
    letterSpacing: 0em
  body-lg:
    fontFamily: "BBC Reith"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  body:
    fontFamily: "BBC Reith"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0.01em
  body-sm:
    fontFamily: "BBC Reith"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  caption:
    fontFamily: "BBC Reith"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.02em
  label:
    fontFamily: "BBC Reith"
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

The BBC's design system is built for the world's largest public service broadcaster. The interface uses the custom BBC Reith typeface and a clean, accessible palette to deliver news, sport, and entertainment across 40+ languages. The design prioritizes clarity, impartiality, and universal access.

The design system powers BBC News, BBC Sport, BBC iPlayer, BBC Sounds, BBC Bitesize, and the BBC Weather service. It must serve diverse audiences from breaking news readers to children using educational content.

## Colors

Black `#000000` and white `#FFFFFF` form the foundation. The system uses no strong brand color — the BBC logo (three white boxes on black) is the primary visual identifier. Gray `#404040` provides subtle accents. The palette prioritizes accessibility — high contrast and clear hierarchy are built into every component.

## Typography

BBC Reith is the exclusive corporate typeface, named after the BBC's founder Lord Reith. It's a clean, highly readable sans-serif designed for both broadcast and digital use. The single-typeface system reduces complexity across the BBC's vast content operation.

## Layout

The news homepage uses a hierarchical grid with a dominant lead story and secondary story cards. Article pages use a single-column layout. Sport uses score-driven layouts with live updates. iPlayer uses an image-led grid for content discovery. The system is designed for modularity — components can be arranged in different patterns for different sections.

## Components

Core components include StoryCard (image, headline, timestamp, section label), iPlayerCard (program image, title, available until, play button), LiveIndicator (red ON-AIR badge for live content), ScoreCard (team, score, match time for sports), and the LanguageSelector (40+ language navigation).

## Do's and Don'ts

Do use the BBC Reith typeface consistently across all products. Don't use red for non-live-branded content — red means LIVE. Do show recency indicators (minutes ago, hours ago) on news stories. Don't use commercial advertising language — the BBC is funded by the license fee. Do support high-contrast and accessibility modes. Don't use auto-play video on news articles.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The news grid collapses from multi-column to single-column below `768px`. iPlayer uses a responsive card grid that adapts column count. Sport score tables become horizontally scrollable on mobile. The navigation system uses a top bar on desktop and a hamburger menu on mobile.

## Known Gaps

BBC iPlayer, BBC Sounds, and BBC News use somewhat different component implementations despite sharing the design system. The Global News service (BBC World Service) has unique requirements for low-bandwidth delivery. Red button interactive TV uses a different design language. The BBC's size means design consistency across all products is an ongoing challenge.
