---
name: Peloton
version: beta
description: >
  Peloton's design system brings high-energy fitness to a premium hardware and
  digital experience. The system uses bold typography, vibrant gradients, and
  motion-driven interfaces to motivate and track performance.
colors:
  primary: "#161616"
  secondary: "#FFFFFF"
  accent: "#EA0A8E"
  background: "#000000"
  surface: "#1A1A1A"
  ink: "#FFFFFF"
  ink-secondary: "#8A8A8E"
  border: "#333333"
  success: "#30D158"
  error: "#FF453A"
  warning: "#FF9F0A"
typography:
  display-xl:
    fontFamily: "Peloton"
    fontSize: 80px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.03em
  display-lg:
    fontFamily: "Peloton"
    fontSize: 60px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Peloton"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  h1:
    fontFamily: "Peloton"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Peloton"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Peloton"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Peloton"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "Peloton"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  body:
    fontFamily: "Peloton"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0.01em
  body-sm:
    fontFamily: "Peloton"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.01em
  caption:
    fontFamily: "Peloton"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.02em
  label:
    fontFamily: "Peloton"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.03em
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

Peloton's design language fuses high-performance athletic branding with consumer technology polish. The system uses a dark backdrop punctuated by the signature magenta-pink accent and dynamic data visualizations that make workout metrics feel alive. Every interface is designed to be read at a glance during high-intensity exercise, with large type and high-contrast elements.

The design system powers the Bike and Tread touchscreens, the Peloton mobile app, the website, and the Apple Watch companion. It spans pre-workout browsing, real-time class participation, and post-workout analytics.

## Colors

The dark foundation `#000000` with `#161616` primary creates deep backgrounds that reduce glare during workouts. The signature magenta `#EA0A8E` energizes the brand and highlights key metrics. Success green `#30D158` marks PR achievements and completed milestones. The system uses dynamic color shifts — leaderboard positions, heart rate zones, and resistance targets each have dedicated color ramps.

## Typography

Peloton uses a custom brand font family with strong geometric forms. Display sizes are larger than typical systems (headlines at `80px`) to be readable from exercise equipment distance. Bold weights dominate the system — even body text trends heavy. The uppercase label style with `0.03em` tracking is used for metric labels and stat headers.

## Layout

The Bike and Tread touchscreens use a landscape-optimized layout with left-aligned content hierarchy. The main class screen splits into video (primary), metrics (right rail), and leaderboard (overlay). Mobile uses portrait single-column with a bottom navigation bar. The system uses generous `48px` touch targets for sweaty-finger usability.

## Components

Key components include ClassCard (instructor photo, class type, difficulty, duration), Leaderboard (real-time rank with percentile visualization), MetricTile (output, resistance, cadence with color-coded progress), HeartRateZone (five-zone ring visualization), and AchievementBadge (animated milestone unlock). The CountdownOverlay is critical for class transitions and cool-down periods.

## Do's and Don'ts

Do use large type for all real-time metrics — users read them mid-exercise. Don't hide key metrics behind taps or scrolls during a class. Do provide haptic feedback for milestone achievements. Don't use animations that could trigger motion sensitivity. Do show leaderboard position changes with subtle animation. Don't require precise taps during high-intensity intervals.

## Responsive Behavior

Breakpoints at `1280px`, `1024px`, `768px`, and `480px`. The Bike touchscreen is fixed landscape at `1280x720`. The mobile app shifts from a tab-based layout to a streamlined player during active classes. The leaderboard overlay is full-screen on mobile and a side panel on tablet. Pre-class browsing uses a card grid that collapses from 4 columns to 2.

## Known Gaps

The Apple Watch companion uses a completely separate design language not reconciled with the main system. The website still uses a legacy light theme while the app is dark-only — no unified theming strategy exists. Accessibility of real-time leaderboard data for screen reader users is inconsistent. The font license for Peloton custom typeface limits web use.
