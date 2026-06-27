---
name: Spotify
version: beta
description: >
  Spotify's design system powers a music streaming experience used by over 500
  million people. The system is built around rich album artwork, a dark foundation,
  and vibrant green accents that let content take center stage.
colors:
  primary: "#1DB954"
  secondary: "#191414"
  accent: "#1ED760"
  background: "#121212"
  surface: "#181818"
  surface-highlight: "#282828"
  ink: "#FFFFFF"
  ink-secondary: "#B3B3B3"
  border: "#333333"
  success: "#1DB954"
  error: "#E91429"
  warning: "#F59B23"
typography:
  display-xl:
    fontFamily: "Circular"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.03em
  display-lg:
    fontFamily: "Circular"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Circular"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  h1:
    fontFamily: "Circular"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Circular"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Circular"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Circular"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "Circular"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  body:
    fontFamily: "Circular"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0em
  body-sm:
    fontFamily: "Circular"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.01em
  caption:
    fontFamily: "Circular"
    fontSize: 11px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.02em
  label:
    fontFamily: "Circular"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.04em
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

Spotify's design language puts album art first. The dark interface recedes into the background, letting vibrant cover artwork drive the visual experience. Every component respects the primacy of the playback queue and the now-playing view, where most user attention lives. The system adapts across desktop, mobile, web player, and in-car experiences.

The design system powers the Spotify desktop app, mobile app, web player, Spotify Kids, Spotify for Artists, and the podcast creation platform Anchor. It emphasizes context-aware UI that adapts to listening mode — active browsing vs. passive playback.

## Colors

The dark background `#121212` with surfaces `#181818` and `#282828` creates depth through subtle luminance shifts rather than borders. Green `#1DB954` is the brand heartbeat, used for playback controls, active states, and the brand mark. Secondary text `#B3B3B3` provides adequate contrast for metadata. The system uses album art colors to dynamically tint UI chrome via color extraction algorithms.

## Typography

Circular is the exclusive brand typeface, used across all weights for a consistent voice. The system uses bold weights extensively — even body text at `14px` can be bold in navigation. Labels are uppercased with generous letter-spacing `0.04em` for section headers. The type scale is slightly compressed compared to editorial systems, optimized for scanning long playlists.

## Layout

The desktop app uses a three-panel layout: left sidebar (navigation), center (content), and right (now-playing or friend activity). Mobile uses a single-column scroll with a persistent mini-player bar. The grid system uses variable column counts based on viewport, from 6 columns on mobile to 18 columns on large desktop for dense album grid layouts.

## Components

Key components include PlaylistCard (cover art with play button overlay), TrackRow (number, title, artist, album, duration with context menu), NowPlayingBar (persistent playback controls with progress), SearchInput (with genre chips and recent searches), and the ContextMenu (right-click with queue, add-to-playlist, share). The VolumeSlider is uniquely horizontal with a logarithmic scale.

## Do's and Don'ts

Do let album art be the hero — never crop it non-square. Don't use green for anything other than active playback and brand elements. Do show explicit content warnings consistently. Don't auto-play video in the feed. Do support swipe gestures for queue management on mobile. Don't place multiple green buttons in the same view. Do show real-time friend activity with privacy controls.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The three-panel desktop layout collapses to two-panel below `992px` and single-panel below `768px`. The now-playing view becomes a full-screen immersive experience on mobile. Album grids reflow from 7 columns on wide desktop to 2 columns on mobile.

## Known Gaps

The podcast and music experiences use divergent component patterns, particularly in episode lists vs. track lists. The color extraction algorithm sometimes produces low-contrast UI tinting. The web player lacks feature parity with the desktop app, missing keyboard shortcuts and crossfade controls. Accessibility of the now-playing view screen reader experience needs improvement.
