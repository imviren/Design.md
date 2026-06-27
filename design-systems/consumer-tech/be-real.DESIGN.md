---
name: BeReal
version: beta
description: >
  BeReal's design system champions authentic, unfiltered social sharing with
  a unique notification-driven daily ritual. The minimalist interface with
  retro-inspired design elements rejects polished social media conventions.
colors:
  primary: "#000000"
  secondary: "#FFFFFF"
  accent: "#FFD800"
  background: "#FFFFFF"
  surface: "#F5F5F5"
  ink: "#1A1A1A"
  ink-secondary: "#7A7A7A"
  border: "#E0E0E0"
  success: "#2E8B57"
  error: "#FF3B30"
  warning: "#FFD800"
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
    fontSize: 34px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Inter"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Inter"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  body:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0em
  body-sm:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.01em
  caption:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.02em
  label:
    fontFamily: "Inter"
    fontSize: 14px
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

BeReal's design language is built around the concept of authentic, unfiltered moments. The app's signature feature — a daily simultaneous notification to capture a two-camera photo within 2 minutes — drives a unique interaction pattern. The interface uses retro-inspired typography and a minimalist layout that rejects the polished aesthetic of traditional social media.

The design system powers the BeReal mobile app. As a relatively focused product, the interface is deliberately simple — there are no filters, no editing tools, and no permanent photo storage.

## Colors

Black `#000000` is the primary brand color, used for the logo and bold text elements. Yellow `#FFD800` provides a retro-inspired accent for the notification badge and key actions. The neutral palette is standard white and grays. The palette is intentionally small — no decorative colors.

## Typography

The system uses system fonts with a retro-inspired approach. Headlines use bold weights with tight tracking for a distinctive look. Body text is standard sans-serif. The famous "BeReal" logo uses a custom wordmark with distinctive letter spacing.

## Layout

The daily flow is the core interaction: notification arrives, you open the app, you capture simultaneously with front and back cameras, you see your friends' posts. The feed is a simple chronological list of dual-photo posts. The Discovery section shows global BeReals. The profile is a simple grid.

## Components

Core components include DualCameraView (simultaneous front/back capture with 2-minute timer), BeRealPost (dual photo with caption and reaction options), FriendFeed (chronological list of friends' BeReals with time-posted indicator), RealMojis (reactions using your own face instead of emojis), and the LatePostBadge (indicator showing you posted after the 2-minute window).

## Do's and Don'ts

Do make the dual-camera capture the center of the experience. Don't allow filters or editing — authenticity is the value proposition. Do show the time delay between the notification and the post. Don't support permanent photo galleries — posts are ephemeral. Do use the double-tap to react with a RealMoji. Don't show follower counts or like counts — they're counter to the authenticity mission.

## Responsive Behavior

The app is exclusively mobile. Portrait orientation is required for the camera and feed views. The dual-camera view uses a picture-in-picture layout. The feed is single-column scroll. Discovery uses a larger grid.

## Known Gaps

BeReal is a rapidly evolving product with a design system still in development. The Android app has visual inconsistencies with iOS. The web presence is minimal. The app's anti-addiction design (no infinite scroll, no notifications beyond the daily alert) limits engagement metrics but is intentional. Accessibility of the dual-camera interface needs improvement.
