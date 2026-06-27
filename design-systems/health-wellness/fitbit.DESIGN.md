---
name: Fitbit
version: beta
description: >
  Fitbit's design system translates health data into actionable insights with
  a friendly, green-accented interface. The system prioritizes daily activity
  tracking, sleep analysis, and habit formation.
colors:
  primary: "#00B0B9"
  secondary: "#000000"
  accent: "#E6F7F8"
  background: "#FFFFFF"
  surface: "#F8F8F8"
  ink: "#1A1A1A"
  ink-secondary: "#7A7A7A"
  border: "#E0E0E0"
  success: "#00B0B9"
  error: "#FF3B30"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "Fitbit"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Fitbit"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Fitbit"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Fitbit"
    fontSize: 34px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Fitbit"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Fitbit"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Fitbit"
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

Fitbit's design language makes health tracking friendly and accessible. The teal-green primary color and clean, card-based interface present daily activity, sleep, and nutrition data in an encouraging way. The system emphasizes progress tracking and goal achievement.

The design system powers the Fitbit mobile app, Fitbit.com dashboard, the Fitbit OS on devices, and the Fitbit Studio developer tools. It must serve everyone from casual step-counters to serious fitness enthusiasts.

## Colors

Teal `#00B0B9` is the signature Fitbit color — friendly, energetic, and health-associated. It's used for the logo, activity rings, and positive metrics. The neutral palette uses clean whites and warm grays. The palette is designed to be motivational without being aggressive.

## Typography

Fitbit uses a custom typeface for the brand and headlines. Inter provides body text for readability. The type system uses friendly, rounded characteristics. Body text at `16px` for comfortable reading of health insights. Labels use `500` weight.

## Layout

The app uses a dashboard layout with the daily stats summary at the top. The Today view shows steps, heart rate, sleep, and calories in card format. The Discover tab shows challenges, workouts, and articles. The device screen shows Fitbit device status and controls.

## Components

Core components include ActivityRing (daily progress visualization for steps, exercise, stand), SleepStage (sleep cycle visualization with awake/light/deep/REM), HeartRateZone (intensity graph with fat burn/cardio/peak zones), FoodLog (calorie tracking with barcode scanner), and the ChallengeCard (friendly competition with friends).

## Do's and Don'ts

Do use the activity rings as the primary daily progress indicator. Don't use red for "incomplete" goals — use encouraging language. Do show heart rate data in easy-to-understand zones. Don't overwhelm users with all data at once — prioritize the most actionable metrics. Do support social challenges and encouragement. Don't shame users for missed goals.

## Responsive Behavior

The mobile app is the primary platform. The web dashboard provides expanded data views. The Fitbit OS on devices uses a simplified interface optimized for small screens. The app uses a bottom tab bar for navigation.

## Known Gaps

As a Google-owned brand (since 2021), Fitbit's design system is in transition. Google account integration has caused UX friction. The Fitbit OS on older devices uses a different design language. Sleep tracking accuracy varies by device. The food database has coverage gaps.
