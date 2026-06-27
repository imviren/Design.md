---
name: Headspace
version: beta
description: >
  Headspace's design system makes meditation and mindfulness accessible with
  a warm, colorful, and friendly interface. The orange-accented palette and
  playful illustrations create a welcoming mental health experience.
colors:
  primary: "#F27405"
  secondary: "#000000"
  accent: "#F5A623"
  background: "#FFFFFF"
  surface: "#FFF8F0"
  ink: "#1A1A1A"
  ink-secondary: "#7A7A7A"
  border: "#E0E0E0"
  success: "#2E8B57"
  error: "#FF3B30"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "Headspace"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Headspace"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Headspace"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Headspace"
    fontSize: 34px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Headspace"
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

Headspace's design language is built around approachability and warmth. The signature orange color, playful custom illustrations, and rounded UI elements create a non-intimidating entry point to meditation. The system uses character-driven design (the Headspace cast of characters) to guide users through their mindfulness journey.

The design system powers the Headspace mobile app, Headspace for Work (corporate wellness), Headspace for Kids, and the Headspace website. It must serve beginners and experienced meditators.

## Colors

Orange `#F27405` is the warm, welcoming signature color — used for the logo, key actions, and the iconic Headspace character. The palette uses warm neutrals with an orange-tinted surface `#FFF8F0`. The system uses a full color palette for different characters and content categories.

## Typography

Headspace uses a custom typeface for the brand and character speech. Inter provides body text for readability. The type system is friendly and rounded, matching the illustration style. Display sizes use large, bold weights for encouragement.

## Layout

The app uses a navigation-based layout with Today as the home screen. Meditation sessions use a focused full-screen player. The content library uses a card-based layout organized by packs and singles. The profile screen shows streaks and progress.

## Components

Core components include MeditationPlayer (full-screen with animated background, guided audio, and timer), DailyCard (Today's recommended content with descriptive text), CharacterGuide (animated character providing instructions and encouragement), StreakIndicator (daily meditation streak with flame icon), and the MoodCheck (post-session emotion tracking with emoji selection).

## Do's and Don'ts

Do use the Headspace characters consistently — they're a key brand differentiator. Don't use aggressive or urgent language — Headspace is about calm. Do make the orange brand color warm and welcoming. Don't use complex navigation during a meditation session. Do support both guided and unguided meditation options. Don't gamify meditation in a way that adds stress.

## Responsive Behavior

The meditation player is full-screen on all devices. The content library uses a responsive card grid. The Today screen adapts to device size. Corporate wellness uses a separate portal with data dashboards.

## Known Gaps

The corporate wellness product (Headspace for Work) has a different interface from the consumer app. The character-driven design can feel juvenile for some adult users. Content depth for advanced meditators is less than competitors like Waking Up. Integration with Apple Health is limited.
