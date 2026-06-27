---
name: NPR
version: beta
description: >
  NPR's design system brings public radio journalism to digital audiences
  with a warm, accessible interface. The system supports audio-first content
  with clean article presentation and podcast integration.
colors:
  primary: "#000000"
  secondary: "#FFFFFF"
  accent: "#4A4A4A"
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
    fontFamily: "NPR Sans"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "NPR Sans"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  display:
    fontFamily: "NPR Sans"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h1:
    fontFamily: "NPR Sans"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.01em
  h2:
    fontFamily: "NPR Sans"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h3:
    fontFamily: "NPR Sans"
    fontSize: 22px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0em
  h4:
    fontFamily: "NPR Sans"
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
    fontFamily: "NPR Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  caption:
    fontFamily: "NPR Sans"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.02em
  label:
    fontFamily: "NPR Sans"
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

NPR's design system brings the warmth and intelligence of public radio to digital platforms. The clean, accessible interface centers on audio content while providing full-text articles for readers. The system prioritizes public service values — accessibility, clarity, and non-commercial design.

The design system powers NPR.org, the NPR mobile app, NPR One, and member station digital tools. It must serve both audio-first consumers and text readers with equal quality.

## Colors

Black `#000000` and white `#FFFFFF` form the restrained palette. The system uses no signature brand color — a deliberate choice reflecting NPR's non-commercial, public service mission. Gray `#4A4A4A` provides subtle accents for navigation and UI elements. The palette is intentionally neutral.

## Typography

NPR Sans is the custom typeface, a clean sans-serif used for headlines and UI. Georgia provides serif body text for articles. The system uses generous line-height for readability. Audio player controls use larger type for at-a-glance interaction.

## Layout

The homepage uses a modular layout with a featured story hero. Article pages include a prominent audio player at the top. The system supports multimedia stories that blend text, audio, images, and video. Member station pages use a customizable template within NPR's design constraints.

## Components

Core components include AudioPlayer (play/pause, progress, speed control, download), StoryCard (image, headline, audio duration indicator), PodcastEpisode (series title, episode number, publish date, play button), LiveStream (NPR Now live feed with current show information), and the StationFinder (member station locator with frequency and stream).

## Do's and Don'ts

Do place the audio player prominently on every story that has audio — it's the primary content format. Don't use commercial advertising or promotional color schemes. Do show audio duration alongside articles. Don't auto-play audio — respect user choice. Do support transcripts for every audio story. Don't use third-party tracking or analytics that compromise user privacy.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The audio player adapts from a full-width bar (desktop) to a floating mini-player (mobile). The homepage grid collapses from multi-column to single-column. The NPR One app uses a unique swipeable card interface.

## Known Gaps

NPR One uses a different design language from the main NPR app and website. Member station sites have varying degrees of design consistency. The podcast platform uses different components from the news article system. Dark mode is not consistently implemented across all platforms.
