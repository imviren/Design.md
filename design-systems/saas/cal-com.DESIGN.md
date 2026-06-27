---
name: Cal.com
version: beta
description: >
  Cal.com is an open-source scheduling platform with a clean, accessible design using a warm orange brand color and calendar-first UI patterns.
colors:
  primary: "#F97316"
  secondary: "#292929"
  accent: "#F97316"
  background: "#FFFFFF"
  surface: "#F9F9F9"
  ink: "#111111"
  ink-secondary: "#6B7280"
  border: "#E5E7EB"
  success: "#22C55E"
  error: "#EF4444"
  warning: "#F97316"
  info: "#3B82F6"
  dark-bg: "#121212"
  dark-surface: "#1E1E1E"
  dark-ink: "#F5F5F5"
  dark-ink-secondary: "#9CA3AF"
  dark-border: "#2D2D2D"
typography:
  display-xl:
    fontFamily: "Cal Sans"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.025em
  display-lg:
    fontFamily: "Cal Sans"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display-md:
    fontFamily: "Cal Sans"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.015em
  display-sm:
    fontFamily: "Cal Sans"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.01em
  text-xl:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  text-lg:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  text-base:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  text-sm:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-xs:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0em
  mono:
    fontFamily: "JetBrains Mono, monospace"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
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
  md: 6px
  lg: 8px
  xl: 12px
  full: 9999px
---

## Overview

Cal.com's design language is built around the calendar metaphor — date grids, time slots, and scheduling flows are the primary visual vocabulary. The brand orange (#F97316) is warm and energetic, distinguishing Cal.com from the blue-dominated scheduling space. The design is open-source in aesthetic: clean, utilitarian, and transparent, with a strong emphasis on accessibility.

The scheduling flow is the core design challenge. Cal.com handles the complex state of availability, timezone conversion, event types, and booking confirmation within a streamlined multi-step interface. The design succeeds by clearly separating the booking form into distinct steps: event type selection, date/time picker, and confirmation — each with clear progress indication.

Cal.com also uses their own open-source font, Cal Sans, for headings. This custom typeface gives the brand a distinctive, modern voice. The rest of the interface uses Inter for readability. Both light and dark modes are fully supported, with the dark mode being thoughtfully implemented with the orange accent popping against dark surfaces.

## Colors

The warm orange palette is backed by neutral grays. Dark mode inverts cleanly.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | CTAs, links, brand elements |
| Background | {background} | Light mode pages |
| Surface | {surface} | Cards, sidebar, date cells |
| Ink | {ink} | Headings, body text |
| Dark BG | {dark-bg} | Dark mode page |
| Dark Surface | {dark-surface} | Dark mode cards |
| Success | {success} | Available slots, confirmed |

## Typography

The dual-font system is Cal Sans for headings and Inter for body. Cal Sans is an open-source geometric sans-serif created by Cal.com, featuring distinctive vertical proportions and moderate contrast. It's used at sizes from 24px to 56px for headings.

Body text uses Inter at 15px with 1.6 line-height for comfortable reading. The booking flow uses 14px for slot labels and availability text. Code snippets use JetBrains Mono.

The type scale is moderate (no hero sizes above 56px), reflecting Cal.com's focus on functional UI rather than marketing drama.

## Layout

The booking flow is a centered single-column layout with a 480px max-width. The date picker sits at the top, available time slots below. Event type pages use a two-column layout with the form on the left and a booking preview on the right.

The dashboard uses a sidebar-main layout with a 240px sidebar. The main area shows upcoming bookings in a list or calendar view. Settings span a three-column layout with navigation, form, and preview.

## Components

The date picker is the signature component: a grid of dates with availability indicators. Available dates show a {success} dot, unavailable dates are dimmed. Selected date uses {primary} orange background. Time slots are 44px buttons with {border} outline, turning {primary} on selection.

Buttons use {primary} orange fill for primary CTAs with {rounded} md (6px). The "Book" button is prominent at 44px height. Secondary buttons are outline style with {border} stroke.

Event type cards show the event name, duration, and a "Book" CTA. Cards are {surface} with {border} stroke and {rounded} lg (8px). Hover state lifts with a subtle shadow.

The availability preview shows a weekly grid with colored blocks for available times. Available slots are {primary} with 30% opacity, selected slots are full {primary}.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Use orange as the primary interactive color | Use blue (too similar to competitors) |
| Show clear timezone context | Ignore timezone differences |
| Make the date picker responsive and touchable | Use tiny date cells on mobile |
| Show availability at a glance | Require clicking each date to check |
| Keep the booking flow focused and linear | Add unrelated navigation |

## Responsive Behavior

Below 768px the booking flow becomes full-width (max-width removed). The date picker switches to a horizontal scrollable week view. Time slots stack in two columns. The dashboard sidebar collapses to a top nav. Touch targets are 44px minimum throughout.

## Known Gaps

Cal Sans exact weight mapping to CSS weights may vary. The dark mode palette is an approximation. Embeddable booking widget styles are not documented. Mobile app design tokens may differ from web.