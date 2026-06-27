---
name: Mirror
version: beta
description: >
  Mirror's design system powers the home fitness mirror with a minimalist,
  dark-themed interface. The system prioritizes at-a-glance workout metrics
  and seamless integration with live and on-demand classes.
colors:
  primary: "#000000"
  secondary: "#FFFFFF"
  accent: "#4A4A4A"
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

Mirror's design language is defined by the hardware itself — a reflective surface that transforms into a workout display. The interface uses a dark theme with high-contrast text that's readable during exercise. The system prioritizes glanceability: heart rate, time remaining, and calories are the most prominent elements.

The design system powers the Mirror hardware touchscreen UI, the Mirror mobile companion app, and the instructor dashboard. It must be functional during sweaty, high-intensity workouts where readability is critical.

## Colors

True black `#000000` provides the foundation — the Mirror screen needs to blend into the reflective surface when not in use. White `#FFFFFF` text provides maximum contrast. The accent gray `#4A4A4A` provides subtle hierarchy. There are no strong brand colors — the focus is on usability during exercise.

## Typography

Inter provides clean readability at a glance. The system uses bold weights extensively for workout metrics. Body text sizes are larger than typical interfaces — `16px` as the minimum for readable workout instructions.

## Layout

The workout screen uses a single-focused layout: instructor video (main), metrics overlay (bottom or side), and class controls (overlay). The home screen uses a content grid for class browsing. The app uses standard mobile navigation.

## Components

Core components include WorkoutView (instructor video with real-time metrics), MetricTile (heart rate, calories, duration with color-coded zones), ClassCard (instructor photo, class type, duration, difficulty), MusicNowPlaying (track info with skip), and the PostWorkoutSummary (achievement badges, metrics comparison, share).

## Do's and Don'ts

Do use large, bold metrics that are readable during movement. Don't use small touch targets — users may be sweating. Do support heart rate integration from Apple Watch and other devices. Don't hide the time remaining — it's the most-watched metric. Do use high-contrast text at all times. Don't use complex navigation during a workout.

## Responsive Behavior

The Mirror screen is a fixed 1080p display. The mobile companion app uses standard responsive patterns. The instructor dashboard uses a desktop layout. The system must work on the Mirror's custom Android-based hardware.

## Known Gaps

As a Lululemon-owned brand integrating with the broader fitness ecosystem, Mirror's design language is in transition. The mobile app has independent development from the Mirror hardware UI. Music integration has licensing limitations. Dark mode is inherent (the screen is black) but not configurable.
