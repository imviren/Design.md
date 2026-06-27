---
name: Discord
version: beta
description: >
  Discord's design system powers communication for millions of gaming and
  interest-based communities. The dark-first interface with purple accents
  creates an immersive, customizable chat experience.
colors:
  primary: "#5865F2"
  secondary: "#000000"
  accent: "#EB459E"
  background: "#313338"
  surface: "#2B2D31"
  surface-alt: "#1E1F22"
  ink: "#F2F3F5"
  ink-secondary: "#B5BAC1"
  border: "#3F4147"
  success: "#3BA55D"
  error: "#ED4245"
  warning: "#FEE75C"
typography:
  display-xl:
    fontFamily: "Ginto"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Ginto"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Ginto"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Ginto"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Ginto"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Ginto"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Ginto"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "Whitney"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  body:
    fontFamily: "Whitney"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0em
  body-sm:
    fontFamily: "Whitney"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0em
  caption:
    fontFamily: "Whitney"
    fontSize: 11px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.01em
  label:
    fontFamily: "Whitney"
    fontSize: 12px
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

Discord's design language is built around community and real-time communication. The dark interface reduces eye strain during extended chats, while the purple-accented palette creates a distinctive gaming-adjacent identity. The system prioritizes information density — fitting channel lists, member lists, and message content on screen simultaneously.

The design system covers the Discord desktop app, mobile app, web client, developer portal, and server settings interfaces. It must scale from small friend groups to massive communities with thousands of members.

## Colors

Blurple `#5865F2` is the signature Discord color, used for the logo, primary buttons, and brand elements. The dark theme is the default with `#313338` background and `#2B2D31` surfaces. Pink `#EB459E` accents server boosting and premium features. The system supports a light theme as the alternative.

## Typography

Discord uses a two-typeface system: Ginto for headlines and display text (a geometric sans-serif with distinctive character), and Whitney for body text and UI (a humanist sans-serif optimized for screen readability). Body text at `15px` for comfortable chat reading. Labels use `600` weight with uppercase styling.

## Layout

The desktop layout uses a three-panel structure: server list (left gutter), channel list (sidebar), and message area (main). Mobile uses a single-panel view with navigation overlays. The system uses dense spacing — `8px` gaps between channel items and `4px` between messages.

## Components

Core components include ServerIcon (cropped circle with server initial or custom icon), ChannelItem (text or voice channel with unread indicator and mention badge), MessageContainer (author, timestamp, content with reply and reaction support), VoiceChannel (participant tiles with speaking indicator and mute controls), and the ReactionPicker (emoji selector with animated reactions).

## Do's and Don'ts

Do use the dark interface as the default theme. Don't use the Blurple color for non-interactive decorative elements. Do support rich message formatting (markdown, code blocks, embeds). Don't auto-play media files — require user interaction. Do show typing indicators for real-time awareness. Don't use notification badges that can't be cleared by the user. Do support custom emoji and server-specific reactions.

## Responsive Behavior

The three-panel desktop layout collapses to a single-panel view below `768px` where panels are accessed via gestures and navigation. On mobile, the server list becomes a slide-out drawer accessed from the left edge. Voice channels use a compact view on mobile with participant count rather than individual tiles.

## Known Gaps

The developer portal has a significantly different design language from the main app. Server settings interfaces have inconsistent component usage. The light theme is less refined than the dark theme. Accessibility of the channel list for screen reader navigation is an ongoing challenge.
