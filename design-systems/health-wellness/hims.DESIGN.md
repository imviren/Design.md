---
name: Hims
version: beta
description: >
  Hims' design system delivers men's healthcare and wellness products with a
  clean, direct-to-consumer interface. The dark blue palette and masculine
  typography create a confident, stigma-free healthcare experience.
colors:
  primary: "#000000"
  secondary: "#007BFF"
  accent: "#F5F5F5"
  background: "#FFFFFF"
  surface: "#F8F8F8"
  ink: "#1A1A1A"
  ink-secondary: "#7A7A7A"
  border: "#E0E0E0"
  success: "#2E8B57"
  error: "#FF3B30"
  warning: "#F5A623"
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

Hims' design language destigmatizes men's healthcare through a modern, direct-to-consumer brand. The black-and-blue palette, clean typography, and straightforward product presentation make sensitive health topics (hair loss, ED, skincare) feel approachable and normal.

The design system powers the Hims website, mobile app, and the telehealth consultation platform. It serves men seeking prescription and over-the-counter treatments for hair, skin, and sexual health.

## Colors

Black `#000000` provides the bold, masculine primary. Blue `#007BFF` accents the brand and key actions. The neutral palette uses clean whites and grays. The system avoids clinical or medical-looking colors — it's positioned as a lifestyle brand.

## Typography

Inter provides clean, modern readability. The system uses bold weights for product names and CTAs. Body text at `16px` is direct and straightforward. The tone is confident but not clinical.

## Layout

The website uses a product-focused layout with before/after imagery. The consultation flow uses a stepped questionnaire. The subscription management dashboard shows order history and delivery schedules. The app uses a clean tab-based layout.

## Components

Core components include ProductCard (before/after image, product name, price, subscription CTA), ConsultationFlow (medical questionnaire with licensed provider review), SubscriptionManager (next delivery date, pause/skip, edit products), TreatmentPlan (prescribed products with usage instructions), and the DoctorChat (secure messaging with prescribing provider).

## Do's and Don'ts

Do use real before/after imagery to show treatment effectiveness. Don't make exaggerated claims about treatment results. Do make the consultation process feel private and secure. Don't use clinical jargon that alienates potential customers. Do show subscription pricing clearly with no hidden fees. Don't auto-renew subscriptions without clear notification.

## Responsive Behavior

The website uses a responsive single-column layout. The consultation flow is stepper-based and works at all sizes. The subscription dashboard uses a card-based layout. The app uses standard mobile navigation patterns.

## Known Gaps

Treatment availability varies by state due to telemedicine regulations. The medical consultation is asynchronous (not live) which can feel impersonal. Some treatments require ongoing subscription commitment. Insurance coverage is limited — most patients pay out-of-pocket. The scientific evidence for some supplements is debated.
