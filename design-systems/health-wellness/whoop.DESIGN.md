---
name: Whoop
version: beta
description: >
  Whoop's design system delivers 24/7 performance optimization through a
  dark, data-visualization-first interface. The system prioritizes strain,
  recovery, and sleep metrics for serious athletes.
colors:
  primary: "#000000"
  secondary: "#FFFFFF"
  accent: "#00B2FF"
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

Whoop's design language is built around the three pillars of performance: strain, recovery, and sleep. The dark interface with the signature Whoop metric visualization (the colored ring) provides instant feedback on the body's current state. The system is designed for 24/7 wear and always-on data collection.

The design system powers the Whoop mobile app, the Whoop Coach AI, and the Whoop web dashboard. It serves athletes and fitness enthusiasts who want deep physiological insights.

## Colors

Black `#000000` provides the default dark interface. Blue `#00B2FF` accents the Whoop brand and active metrics. The system uses a distinctive colored ring system — green (high recovery), yellow (moderate), red (low) — that provides instant physiological status at a glance.

## Typography

Inter provides clean readability. The system uses large, bold numbers for key metrics — heart rate, HRV, respiratory rate. Body text sizes are standard. The type system is optimized for data visualization with clear labeling.

## Layout

The app home screen centers on the recovery/strain/sleep ring display. Daily metrics are presented as a vertical scroll of data cards. The Coach feed provides actionable insights. The web dashboard provides historical data analysis with deeper charting.

## Components

Core components include WhoopRing (strain, recovery, sleep summary with color-coded status), DailyMetric (heart rate, HRV, respiratory rate, blood oxygen), StrainCalculator (activity strain with real-time tracking), SleepPerformance (sleep stages, disturbances, efficiency), and the CoachInsight (AI-generated daily recommendation based on recovery).

## Do's and Don'ts

Do use the Whoop ring as the primary status indicator on the home screen. Don't overwhelm users with all data at once — highlight the most actionable metric. Do show trends over time, not just current values. Don't use green for unhealthy readings. Do support the Whoop Coach for personalized recommendations. Don't display data without context about what it means.

## Responsive Behavior

The mobile app is the primary interface. The web dashboard provides expanded analytics. The app uses a bottom tab bar. The ring visualization works at all sizes. Data cards stack vertically on smaller screens.

## Known Gaps

Whoop's hardware accuracy varies by activity type. The Whoop Coach AI is still maturing in its recommendations. The app lacks integration with many third-party fitness platforms. The web dashboard is less feature-rich than the app. The subscription model ($30/month) limits accessibility.
