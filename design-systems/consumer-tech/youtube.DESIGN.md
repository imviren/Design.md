---
name: YouTube
version: beta
description: >
  YouTube's design system serves the world's largest video platform with a
  clean, accessible interface. The iconic red play button and dark theme
  options create a focused viewing experience.
colors:
  primary: "#FF0000"
  secondary: "#000000"
  accent: "#282828"
  background: "#FFFFFF"
  surface: "#F9F9F9"
  ink: "#0F0F0F"
  ink-secondary: "#606060"
  border: "#E5E5E5"
  success: "#2E8B57"
  error: "#FF0000"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "Roboto"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Roboto"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Roboto"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Roboto"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: 0em
  h2:
    fontFamily: "Roboto"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Roboto"
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Roboto"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "Roboto"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  body:
    fontFamily: "Roboto"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0em
  body-sm:
    fontFamily: "Roboto"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.01em
  caption:
    fontFamily: "Roboto"
    fontSize: 11px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.02em
  label:
    fontFamily: "Roboto"
    fontSize: 12px
    fontWeight: 500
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

YouTube's design system is built for an unlimited library of video content. The interface prioritizes thumbnails and video metadata, using the iconic red play button as the brand anchor. The system supports both a light and dark theme, with the dark theme being preferred for extended viewing sessions.

The design system powers YouTube web, mobile app, YouTube TV, YouTube Music, YouTube Kids, YouTube Studio (creator dashboard), and YouTube Shorts. It must serve viewers, creators, and advertisers with vastly different needs.

## Colors

Red `#FF0000` is the iconic YouTube color, used for the play button, progress bar, and brand elements. The neutral palette uses cool grays (`#F9F9F9` surface, `#606060` secondary text). Dark theme uses `#0F0F0F` background with `#282828` surfaces. The system uses a full semantic palette for live status, member badges, and content warnings.

## Typography

Roboto is the system typeface — a versatile, open-source sans-serif with excellent readability. The system uses compact body sizes (`14px`) for efficient browsing of video titles and descriptions. Headings use `600` weight for section headers. The type system is designed for international character support.

## Layout

The web layout uses a two-column structure: main video (with related videos in a right sidebar on desktop, below on mobile). The home page uses a vertical feed of video recommendations with horizontal row sections. The subscription feed uses a chronological vertical layout.

## Components

Core components include VideoThumbnail (with overlay: duration, watch status, quality badge), VideoPlayer (HTML5 player with controls overlay), CommentThread (user avatar, text, likes, replies), SubscriptionButton (with notification bell for channel), and the ShortsViewer (vertical swipeable short-form video player).

## Do's and Don'ts

Do use the red play button as the primary brand identifier. Don't use red for UI elements when the user is watching a video — keep the focus on content. Do show video duration and upload date prominently. Don't auto-play videos with sound by default. Do support picture-in-picture mode on supported platforms. Don't hide the skip-ad button.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `656px`, and `480px`. The two-column watch page collapses to single-column below `992px`. The sidebar navigation collapses to a compact icon bar at `656px` and a bottom navigation bar on mobile. The studio dashboard uses a dense multi-column layout on desktop.

## Known Gaps

YouTube Music and YouTube Kids use separate design languages from the main YouTube app. YouTube Studio's creator dashboard has complex components not present in the consumer experience. Dark mode has inconsistent contrast ratios in some sub-pages. The Shorts player uses a unique full-screen vertical interaction pattern.
