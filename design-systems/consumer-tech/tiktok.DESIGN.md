---
name: TikTok
version: beta
description: >
  TikTok's design system drives the world's most engaging short-form video
  platform. The full-screen, dark-leaning interface with vibrant brand colors
  creates an immersive, addictive content consumption experience.
colors:
  primary: "#000000"
  secondary: "#FFFFFF"
  accent: "#00F2EA"
  background: "#FFFFFF"
  surface: "#F8F8F8"
  ink: "#1A1A1A"
  ink-secondary: "#7A7A7A"
  border: "#E0E0E0"
  success: "#2E8B57"
  error: "#FE2C55"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "TikTok Sans"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "TikTok Sans"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "TikTok Sans"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "TikTok Sans"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "TikTok Sans"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "TikTok Sans"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "TikTok Sans"
    fontSize: 15px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "TikTok Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0em
  body:
    fontFamily: "TikTok Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0em
  body-sm:
    fontFamily: "TikTok Sans"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.35
    letterSpacing: 0.01em
  caption:
    fontFamily: "TikTok Sans"
    fontSize: 11px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.02em
  label:
    fontFamily: "TikTok Sans"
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

TikTok's design language is built for infinite vertical video consumption. The full-screen player eliminates all distractions, using a light theme for the surrounding app and a dark-leaning video player. The cyan and coral-red brand colors create a youthful, energetic identity.

The design system powers the TikTok mobile app, TikTok web, TikTok For Business, TikTok Shop, and the creator tools. It must serve a global audience with a primarily visual, low-text interface optimized for discovery.

## Colors

Black `#000000` is the dominant brand color for the muted TikTok logo. Cyan `#00F2EA` and coral red `#FE2C55` form the iconic music note gradient. The app uses a predominantly white background with these colors as accents. The video player uses a true black backdrop for immersive viewing.

## Typography

TikTok Sans is the custom brand typeface. The system uses compact text sizes since the interface is primarily visual. Body text at `14px` for comments and descriptions. Labels use `600` weight for action buttons. The type system is minimal — most of the interface is driven by icons and visual elements.

## Layout

The app is vertical-scroll first. The For You feed is a full-screen vertical swipe. The profile, discovery, and inbox pages use more traditional layouts. The web version uses a two-column layout: full-screen video on the left, content details on the right. The camera and creation tools use a full-screen overlay.

## Components

Core components include VideoPlayer (full-screen vertical swipe with like, comment, share, save interactions), SoundDetail (audio track page with associated videos), ForYouFeed (algorithmically curated infinite scroll), CommentSheet (slide-up panel with threaded replies), and the CreationCamera (vertical capture with effects, timers, and sound selection).

## Do's and Don'ts

Do prioritize the full-screen video experience above all other UI elements. Don't interrupt the video feed with non-content elements. Do make the like, comment, and share actions easily reachable with one hand. Don't use text overlays that obscure significant portions of the video. Do support vertical video exclusively — never landscape. Don't auto-play audio — respect device audio settings.

## Responsive Behavior

The mobile app is the primary platform. The web version adapts to portrait orientation primarily. The TikTok For Business portal uses a standard desktop layout. Creator tools have a tablet-specific layout for video editing. The app uses orientation-locked portrait mode.

## Known Gaps

TikTok Shop features have a different visual density than the entertainment feed. The web version lacks many features available in the mobile app. The For Business portal uses a separate design language. Accessibility of the full-screen video overlay for screen readers is challenging.
