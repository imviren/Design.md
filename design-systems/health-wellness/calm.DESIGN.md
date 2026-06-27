---
name: Calm
version: beta
description: >
  Calm's design system creates a serene, relaxing digital environment for
  sleep, meditation, and relaxation. The blue-teal palette and nature-inspired
  visuals transport users to a peaceful state of mind.
colors:
  primary: "#2D7B8A"
  secondary: "#000000"
  accent: "#D4E9ED"
  background: "#F5FAFB"
  surface: "#FFFFFF"
  ink: "#1A1A1A"
  ink-secondary: "#7A7A7A"
  border: "#E0E0E0"
  success: "#2E8B57"
  error: "#FF3B30"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "Calm"
    fontSize: 72px
    fontWeight: 300
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Calm"
    fontSize: 56px
    fontWeight: 300
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Calm"
    fontSize: 44px
    fontWeight: 300
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Calm"
    fontSize: 34px
    fontWeight: 300
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Calm"
    fontSize: 26px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Inter"
    fontSize: 20px
    fontWeight: 400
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

Calm's design language creates a digital sanctuary for mental wellness. The serene blue-teal palette, nature imagery (rain, ocean, forests), and gentle animations transport users from stress to relaxation. The system uses a restrained, minimal aesthetic — every element should feel calming.

The design system powers the Calm mobile app, Calm Business (corporate wellness), the Calm website, and the Calm Sleep Story audio experiences. It serves people struggling with stress, anxiety, and sleep.

## Colors

Teal `#2D7B8A` is the signature Calm color — serene, natural, and calming. Light teal `#D4E9ED` fills backgrounds. The palette uses cool, natural tones throughout. The system avoids warm colors (orange, red) that could be stimulating.

## Typography

Calm uses a custom typeface with light, airy characteristics — matching the brand's calming voice. Display sizes use `300` weight for a delicate, unhurried feel. Inter provides body and UI text. The type system is designed to feel spacious and calming.

## Layout

The app opens to the home screen with a nature scene background. Content is organized into Sleep, Meditate, and Music sections. The sleep section features the iconic Sleep Stories. The meditation section uses a card-based library organized by duration and topic.

## Components

Core components include SleepStory (audio player with nature imagery and the distinctive "blue dot" progress), BreatheBubble (animated breathing guide with expanding circle), DailyCalm (new daily meditation with the signature bell intro), SceneSelector (nature scenes for background visuals), and the StreakTracker (meditation streak with milestones).

## Do's and Don'ts

Do use nature imagery and cool colors to create a calming atmosphere. Don't use bright, warm, or stimulating colors. Do make the Sleep Story player distraction-free. Don't use notifications that could disturb sleep. Do support background audio for sleep stories. Don't gamify meditation in a way that creates stress. Do use the signature Calm bell sound for session starts and ends.

## Responsive Behavior

The mobile app is the primary platform. The meditation player uses a full-screen layout. The sleep timer and scene selector use overlay patterns. The website uses a marketing-focused layout. Corporate wellness uses a separate dashboard.

## Known Gaps

The Calm Business product has a different interface from the consumer app. Content for advanced meditators is limited compared to competitors. The Sleep Story library, while popular, has limited variety. Integration with Apple Health is basic. The subscription cost ($70/year) is higher than some competitors.
