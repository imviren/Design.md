---
name: Threads
version: beta
description: >
  Threads' design system powers Instagram's text-based conversation app with
  a clean, dark-leaning interface. The system prioritizes public discourse
  and federated social networking through the ActivityPub protocol.
colors:
  primary: "#000000"
  secondary: "#FFFFFF"
  accent: "#8A8A8E"
  background: "#FFFFFF"
  surface: "#F5F5F5"
  ink: "#1A1A1A"
  ink-secondary: "#7A7A7A"
  border: "#E0E0E0"
  success: "#00C853"
  error: "#FF3B30"
  warning: "#FFB800"
typography:
  display-xl:
    fontFamily: "Inter"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Inter"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Inter"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Inter"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Inter"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "Inter"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0em
  body:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0em
  body-sm:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.35
    letterSpacing: 0em
  caption:
    fontFamily: "Inter"
    fontSize: 11px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.01em
  label:
    fontFamily: "Inter"
    fontSize: 13px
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

Threads brings text-based public conversation to the Instagram ecosystem. The clean, minimalist interface uses a neutral palette that lets content and community take center stage. The system is designed for thoughtful discourse — threaded replies, quote controls, and federation signals are built into the core UI.

The design system powers the Threads mobile app and web version. As a newer product, the design language is still evolving alongside the ActivityPub integration and fediverse roadmap.

## Colors

Black `#000000` is the primary brand color, consistent with Instagram's parent brand. The interface uses a clean white background with standard neutrals. The palette is intentionally restrained — no signature accent color, letting user content and community profiles provide visual variety.

## Typography

Inter provides clean, readable type. Body text at `15px` for thread content. The type system is similar to Instagram's but optimized for text-forward content. Bold weight is used for usernames and headers.

## Layout

The mobile app uses a single-column feed with bottom navigation (home, search, new post, activity, profile). The web version uses a centered single-column layout. Thread detail uses a threaded reply layout with indentation. The composer uses a clean text-focused interface with minimal formatting options.

## Components

Core components include ThreadCard (author, content, media, engagement metrics with reply, repost, like, share), ReplyThread (indented replies with conversation context), RepostControl (quote with or without commentary), FediverseIndicator (federated account badge), and the ProfileGrid (threads, replies, and reposts tabs).

## Do's and Don'ts

Do prioritize text content over visual elements — Threads is a text-first platform. Don't use algorithmic recommendations aggressively — Threads emphasizes chronological following. Do show reply counts and thread depth clearly. Don't support DMs — Threads is designed for public conversation. Do show fediverse interaction (likes from Mastodon, etc.) with appropriate badges.

## Responsive Behavior

The mobile app is the primary platform. The web version uses a centered column layout. The composer is a full-screen modal on mobile and a side panel on web. Thread detail pages use consistent layout across platforms. Profile pages mirror Instagram's profile layout.

## Known Gaps

Threads is still a relatively new product with an evolving design system. Fediverse integration introduces UI complexity for cross-platform interactions. The web version lacks feature parity with the mobile app. The search and discovery features are less developed than established competitors.
