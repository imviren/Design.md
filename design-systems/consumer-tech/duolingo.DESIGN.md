---
name: Duolingo
version: beta
description: >
  Duolingo's design system makes language learning addictive through vibrant
  colors, playful illustrations, and game-like mechanics. The green mascot
  and character-driven interface keep millions of users coming back daily.
colors:
  primary: "#58CC02"
  secondary: "#1CB0F6"
  accent: "#FF9600"
  background: "#FFFFFF"
  surface: "#F0F8F0"
  ink: "#3C3C3C"
  ink-secondary: "#777777"
  border: "#E5E5E5"
  success: "#58CC02"
  error: "#FF4B4B"
  warning: "#FF9600"
typography:
  display-xl:
    fontFamily: "Feijoa"
    fontSize: 64px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Feijoa"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  display:
    fontFamily: "DIN Next"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h1:
    fontFamily: "DIN Next"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0em
  h2:
    fontFamily: "DIN Next"
    fontSize: 26px
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: 0em
  h3:
    fontFamily: "DIN Next"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: 0em
  h4:
    fontFamily: "DIN Next"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.35
    letterSpacing: 0em
  body-lg:
    fontFamily: "DIN Next"
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0em
  body:
    fontFamily: "DIN Next"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.35
    letterSpacing: 0em
  body-sm:
    fontFamily: "DIN Next"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0em
  caption:
    fontFamily: "DIN Next"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.25
    letterSpacing: 0.01em
  label:
    fontFamily: "DIN Next"
    fontSize: 14px
    fontWeight: 700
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

Duolingo's design system is built around habit formation and motivation. Bright, saturated colors, playful character illustrations (Duo the owl, Lily, and friends), and satisfying micro-interactions transform the difficult task of language learning into an engaging daily game. Every UI element is designed to reduce friction and maximize completion rates.

The system powers the Duolingo mobile app, Duolingo Max, Duolingo ABC (literacy for kids), Duolingo English Test, and the Duolingo for Schools platform. The design must appeal to both casual learners and dedicated students.

## Colors

Bright green `#58CC02` is the hero color — associated with Duo the owl and correct answers. Blue `#1CB0F6` provides a friendly secondary for navigation and informational elements. Orange `#FF9600` adds warmth for streak counts and achievements. The palette uses saturated, playful colors that energize the learning experience.

## Typography

The system uses a unique dual-typeface approach: Feijoa, a warm serif typeface, for the brand logo and special headlines (adding personality), and DIN Next, a clean sans-serif, for the UI and system text. This combination creates a friendly but legible reading experience. Most body text uses `500` weight for improved readability at small sizes.

## Layout

The app uses a single-column mobile-first layout. The home screen features the skill tree (path) with progress indicators. The lesson screen uses a full-screen focused layout with the character mascot. The system avoids traditional navigation bars — the primary interaction is scrolling through the skill path.

## Components

Core components include SkillNode (lesson icon with progress state and crown), LessonCard (exercise type indicator with instructions), CharacterReaction (mascot animation for correct/incorrect answers), StreakFlame (daily streak counter with freeze option), and the Leaderboard (league table with promotion/relegation). The ProgressBar is a signature component for skill mastery tracking.

## Do's and Don'ts

Do use the green color for correct answers and positive feedback — never for errors. Don't make wrong answers feel punishing — use encouraging language from the characters. Do celebrate streaks and achievements with animation. Don't interrupt the learning flow with non-educational content. Do support both roman and non-roman scripts equally. Don't use text-heavy layouts — prioritize visual learning.

## Responsive Behavior

The app is primarily mobile-first with a responsive web version. The skill tree reflows from a vertical scroll (mobile) to a wider horizontal layout (tablet). Lesson screens use the same layout at all sizes. The web version uses a sidebar for navigation that the app replaces with gestures.

## Known Gaps

The Duolingo English Test uses a separate, more formal design language. Duolingo ABC for kids uses different visual language for younger audiences. The School platform has less character integration than the consumer app. Accessibility of the character reactions for screen reader users needs improvement.
