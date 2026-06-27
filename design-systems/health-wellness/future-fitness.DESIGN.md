---
name: Future Fitness
version: beta
description: >
  Future's design system powers personal training through a dedicated coach
  relationship. The clean, motivational interface connects clients with
  expert trainers who design custom workout programs.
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

Future's design language centers on the coach-client relationship. The clean, motivational interface makes it easy for clients to follow their personalized workout programs, communicate with their coach, and track progress. The system prioritizes adherence and accountability.

The design system powers the Future mobile app (client and coach versions) and the coach matching platform. It serves individuals who want a dedicated personal trainer but prefer working out independently.

## Colors

Black `#000000` and white `#FFFFFF` form the clean foundation. The palette uses no strong brand color — the focus is on the coach-client relationship, not brand decoration. Neutral grays provide hierarchy. The system uses subtle color accents for achievement and progress.

## Typography

Inter provides clean, readable type. The type system uses motivational language. Workout instructions use larger, bold text for readability during exercise. The tone is encouraging and personal.

## Layout

The app home screen shows the daily workout with coach notes. The workout player guides through exercises with video demonstrations. The messaging interface provides coach communication. Progress tracking shows trends over time.

## Components

Core components include WorkoutView (exercise list with sets, reps, rest timer, video demo), CoachMessage (personalized daily note from trainer), ProgressChart (strength, cardio, consistency trends over time), ExerciseDemo (video demonstration with form cues), and the ScheduleView (weekly workout calendar with completed workouts).

## Do's and Don'ts

Do make the coach's daily message the first thing the client sees — it drives engagement. Don't replace the coach relationship with automated content. Do provide video demonstrations for every exercise. Don't use confusing exercise names without demonstration. Do show progress consistently to maintain motivation. Don't make clients feel guilty for missed workouts.

## Responsive Behavior

The mobile app is the primary platform. The workout player uses a full-screen focused layout. The coach messaging interface uses a chat layout. Progress charts adapt to screen size.

## Known Gaps

The coach matching process is critical but can feel like a black box. The service cost ($199/month) is significantly higher than app-only fitness solutions. Coach quality and responsiveness vary. The workout library, while curated, is smaller than app-only competitors. Integration with Apple Watch is supported but limited.
