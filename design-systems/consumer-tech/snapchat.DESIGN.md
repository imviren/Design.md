---
name: Snapchat
version: beta
description: >
  Snapchat's design system powers ephemeral visual communication with a
  distinctive yellow-first brand identity. The camera-centric interface
  and playful AR experiences define a unique social media paradigm.
colors:
  primary: "#FFFC00"
  secondary: "#000000"
  accent: "#FFFFFF"
  background: "#FFFFFF"
  surface: "#F5F5F5"
  ink: "#1A1A1A"
  ink-secondary: "#7A7A7A"
  border: "#E0E0E0"
  success: "#2E8B57"
  error: "#FF0000"
  warning: "#FFFC00"
typography:
  display-xl:
    fontFamily: "Snapchat"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Snapchat"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Snapchat"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Snapchat"
    fontSize: 34px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Snapchat"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Snapchat"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Snapchat"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "Snapchat"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  body:
    fontFamily: "Snapchat"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0em
  body-sm:
    fontFamily: "Snapchat"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.01em
  caption:
    fontFamily: "Snapchat"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.02em
  label:
    fontFamily: "Snapchat"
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

Snapchat's design language is defined by the yellow ghost — one of the most distinctive brand color choices in technology. The camera-first interface opens directly to the capture screen, reinforcing the app's core purpose: ephemeral visual communication. The system prioritizes playful, creative self-expression over polished content.

The design system powers the Snapchat camera app, Snap Map, Snapchat Spotlight, Bitmoji integration, Snap Spectacles hardware interface, and the Snapchat Ads Manager. It must appeal to a younger demographic while remaining intuitive.

## Colors

Snapchat yellow `#FFFC00` is the signature brand color — bright, energetic, and impossible to ignore. It's used for the ghost logo, key UI elements, and the capture button. Black `#000000` provides high contrast. The palette is intentionally simple — yellow and black are the brand's primary expression.

## Typography

Snapchat uses a custom brand typeface for the logo and selected UI elements. The system uses bold weights extensively for headlines and action labels. Body text is standard sans-serif at `16px`. The type system is minimal compared to content-heavy apps — Snapchat is primarily a camera and visual communication tool.

## Layout

The app opens directly to the camera — a unique design choice. Swipe left for Chat (friends list), swipe right for Stories (Discover and Spotlight). The top bar contains the search and profile icons. The bottom bar has memories, capture, and lenses. The Snap Map uses a full-screen map with friend location stories.

## Components

Core components include CameraView (full-screen viewfinder with capture button and lens carousel), ChatBubble (ephemeral message with timer indicator and screenshot notification), StoryRing (friend story with view status indicator), LensCarousel (horizontal scroll of AR face filters), and the SnapMap (map with heatmap of public stories and friend locations).

## Do's and Don'ts

Do open to the camera — it's the core of the Snapchat experience. Don't use the yellow color for text readability — it's only for brand and accent elements. Do design for ephemerality — avoid permanent storage cues. Don't mimic traditional social media feeds — Snapchat is a different paradigm. Do support AR and creative tools as primary features. Don't show view counts publicly by default.

## Responsive Behavior

Snapchat is primarily a mobile app with limited web presence. The camera always opens in portrait mode. Video capture is vertical by default. The Snap Map uses full-screen on mobile. Spectacles hardware uses a separate interface design. The Ads Manager is the only web-first product with standard responsive layouts.

## Known Gaps

Spotlight (the TikTok competitor) uses different interaction patterns than the main Snapchat experience. The web version is limited to Snapchat Web for chat only. Bitmoji integration has inconsistent sizing across platforms. Accessibility of AR lenses for visually impaired users is not addressed.
