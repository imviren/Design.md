---
name: Oura Ring
version: beta
description: >
  Oura's design system translates sleep and readiness data into actionable
  insights with a clean, minimalist interface. The system prioritizes sleep
  tracking, readiness scores, and personalized daily recommendations.
colors:
  primary: "#000000"
  secondary: "#FFFFFF"
  accent: "#4A4A4A"
  background: "#FFFFFF"
  surface: "#F8F8F8"
  ink: "#1A1A1A"
  ink-secondary: "#7A7A7A"
  border: "#E0E0E0"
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

Oura's design language centers on the ring as a wellness advisor. The clean, minimalist interface presents a daily readiness score, sleep analysis, and personalized recommendations with a calm, unhurried tone. The system is designed for the bedside table as much as the gym.

The design system powers the Oura mobile app (iOS and Android) and the Oura on-the-go dashboard. It serves health-conscious consumers who prioritize sleep and recovery optimization.

## Colors

Black `#000000` and white `#FFFFFF` form the clean foundation. Neutral grays provide subtle hierarchy. The palette uses no strong brand color — the Oura ring itself (available in silver, black, stealth, and gold) is the primary visual identifier. The system uses iOS-native semantic colors for alerts.

## Typography

Inter provides clean, accessible readability. The system uses large, bold scores for readiness, sleep, and activity — these are the primary metrics. Body text is standard. The type system is calm and unhurried, avoiding the aggressive athletic tone of competitors.

## Layout

The app home screen centers on the daily readiness score with sleep and activity scores below. Tapping each score reveals detailed data. The timeline view shows heart rate, HRV, temperature, and movement throughout the day/night. The Discover tab provides educational content and guided programs.

## Components

Core components include ReadinessScore (0-100 rating with color-coded ring), SleepStage (hypnogram with awake/light/deep/REM distribution), HRVChart (overnight heart rate variability trend), BodyTemperature (relative temperature deviation), and the DailyRecommendation (personalized activity and rest guidance based on readiness).

## Do's and Don'ts

Do make the readiness score the primary metric on the home screen. Don't display data without actionable recommendations. Do show trends over time, not just single-night snapshots. Don't use alarmist language for low readiness scores. Do support tags (caffeine, alcohol, stress) for context. Don't display heart rate data without explaining what it means for recovery.

## Responsive Behavior

The app uses standard iOS and Android navigation patterns. The home screen is a single-column scroll. Data charts adapt to screen width. The timeline view uses a horizontal scroll with pinch-to-zoom. The Discover section uses card-based layouts.

## Known Gaps

Oura's accuracy for menstrual cycle tracking is debated. The app lacks integration with many fitness apps and wearables. The subscription (Oura Membership) adds cost beyond the hardware. Sleep staging accuracy varies compared to lab-grade EEG. Activity tracking is less comprehensive than dedicated fitness wearables.
