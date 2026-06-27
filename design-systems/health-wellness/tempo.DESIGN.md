---
name: Tempo
version: beta
description: >
  Tempo's design system powers home strength training with AI-powered form
  feedback and personalized programming. The teal-accented, clean interface
  makes weightlifting accessible with real-time motion tracking.
colors:
  primary: "#000000"
  secondary: "#00C4CC"
  accent: "#F5F5F5"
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

Tempo's design language brings AI-powered personal training to home workouts. The teal-accented interface uses real-time motion tracking to provide form feedback, count reps, and suggest weight adjustments. The system blends fitness coaching with computer vision technology.

The design system powers the Tempo Studio hardware touchscreen, the Tempo mobile app, and the AI training platform. It serves people who want the feedback of a personal trainer with the convenience of home workouts.

## Colors

Black `#000000` anchors the dark hardware display. Teal `#00C4CC` provides a technology-forward accent representing the AI tracking system. The palette uses high-contrast white on dark for readability during exercise. The teal is used for active tracking indicators and positive form feedback.

## Typography

Inter provides clean readability during workouts. The system uses large, bold metrics for rep counts, weight, and set tracking. Body text is instructional and encouraging. The type system prioritizes glanceability during movement.

## Layout

The workout screen uses a three-zone layout: trainer video (primary), AI tracking overlay (with form feedback), and metrics (reps, weight, sets). The home screen provides program recommendations and workout history. The mobile app uses standard navigation for scheduling and progress.

## Components

Core components include AIFormTracker (real-time skeleton overlay with form correction cues), RepCounter (automatic rep tracking with concentric/eccentric phase detection), SetTimer (rest period countdown between sets), WeightRecommendation (AI-suggested weight increase based on performance), and the ProgressSummary (strength gains visualization over time).

## Do's and Don'ts

Do make the AI form feedback the primary differentiator — it's Tempo's core technology. Don't overwhelm users with too many form corrections at once. Do show rep counting prominently in real-time. Don't use incorrect form detection that undermines trust in the AI. Do recommend weight increases based on performance data. Don't encourage lifting beyond safe form.

## Responsive Behavior

The Tempo Studio screen is a fixed 42-inch touch display. The mobile companion app uses standard responsive patterns. The workout view is optimized for the large touchscreen. The app uses a secondary role for scheduling and tracking.

## Known Gaps

The AI form accuracy varies by exercise type and camera angle. The hardware cost ($2,495+) is significantly higher than app-only competitors. The equipment (weights, barbell) is included but adds to the footprint. The workout library is growing but smaller than established competitors. The subscription ($39/month) adds ongoing cost.
