---
name: Tonal
version: beta
description: >
  Tonal's design system powers smart home strength training with a dark,
  data-rich interface. The system visualizes weight lifting metrics with
  precision and provides AI-powered coaching feedback.
colors:
  primary: "#000000"
  secondary: "#FFFFFF"
  accent: "#0066FF"
  background: "#000000"
  surface: "#1A1A1A"
  ink: "#FFFFFF"
  ink-secondary: "#8A8A8A"
  border: "#333333"
  success: "#30D158"
  error: "#FF453A"
  warning: "#FF9F0A"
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

Tonal's design language brings data-driven strength training to life. The dark, immersive interface displays real-time lifting metrics — weight, reps, power output, and form feedback — with the precision of a sports science lab. The blue accent adds a technology-forward feel to the strength training experience.

The design system powers the Tonal hardware touchscreen, mobile companion app, and coach dashboard. It must display complex lifting data in real-time during high-effort workouts.

## Colors

Black `#000000` provides the immersive dark background. Blue `#0066FF` accents interactive elements, representing the electromagnetic resistance technology. The palette uses high-contrast white on dark for readability during exercise. Semantic colors follow iOS conventions.

## Typography

Inter provides clean, precise readability. The system uses bold weights for real-time lifting metrics — weight, reps, and power output are displayed at larger sizes. Body text at `16px` for workout instructions. The type system is optimized for glanceable reading.

## Layout

The workout screen uses a multi-zone layout: exercise video (primary), real-time metrics (sidebar), and control panel (bottom). The home screen uses program-based navigation with recommended workouts. The mobile app uses standard mobile navigation.

## Components

Core components include LiftTracker (weight, reps, power with real-time feedback), ExerciseVideo (instructor demonstration with form cues), SmartAdjust (AI-powered weight recommendation with one-tap adjustment), RecoveryTimer (rest countdown between sets), and the PowerScore (post-workout performance rating).

## Do's and Don'ts

Do show real-time weight and rep data prominently during sets. Don't hide the rest timer — it's critical for strength training. Do support one-tap weight adjustment between sets. Don't use small touch targets during workout screens. Do display form feedback from the AI coach. Don't require precise navigation during high-intensity sets.

## Responsive Behavior

The Tonal screen is a fixed high-resolution touch display. The mobile companion app uses responsive layouts. Coach dashboards use desktop-optimized data views. The workout screen layout is fixed for the hardware.

## Known Gaps

The mobile app has less functionality than the Tonal screen interface. AI coaching feedback quality varies by exercise type. The workout program library is smaller than competing services. Integration with third-party wearables is limited.
