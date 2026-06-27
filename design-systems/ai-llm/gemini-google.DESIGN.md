---
name: Gemini / Google DeepMind
version: beta
description: >
  Google's multimodal AI platform with a Material Design-inspired interface. Uses Google Blue as the primary anchor across a clean dark theme.
colors:
  primary: "#4285F4"
  secondary: "#1A73E8"
  accent: "#8AB4F8"
  background: "#1F1F1F"
  surface: "#2D2D2D"
  ink: "#E8EAED"
  ink-secondary: "#9AA0A6"
  border: "#3C4043"
  success: "#34A853"
  error: "#EA4335"
typography:
  display-xl:
    fontFamily: "Google Sans, 'Google Sans Text', -apple-system, sans-serif"
    fontSize: 74px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Google Sans, 'Google Sans Text', -apple-system, sans-serif"
    fontSize: 62px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.015em
  display:
    fontFamily: "Google Sans, 'Google Sans Text', -apple-system, sans-serif"
    fontSize: 50px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Google Sans, 'Google Sans Text', -apple-system, sans-serif"
    fontSize: 40px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Google Sans, 'Google Sans Text', -apple-system, sans-serif"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.005em
  h3:
    fontFamily: "Google Sans, 'Google Sans Text', -apple-system, sans-serif"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0
  h4:
    fontFamily: "Google Sans, 'Google Sans Text', -apple-system, sans-serif"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: 0
  body-lg:
    fontFamily: "Google Sans, 'Google Sans Text', -apple-system, sans-serif"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body:
    fontFamily: "Google Sans, 'Google Sans Text', -apple-system, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-sm:
    fontFamily: "Google Sans, 'Google Sans Text', -apple-system, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  caption:
    fontFamily: "Google Sans, 'Google Sans Text', -apple-system, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  label:
    fontFamily: "Google Sans, 'Google Sans Text', -apple-system, sans-serif"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0.01em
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

Gemini's interface inherits Google's Material Design DNA but adapts it for conversational AI. The hallmark Google Blue serves as both navigation accent and brand anchor. Unlike many AI interfaces that foreground the chat alone, Gemini embeds assistant capabilities into Google's ecosystem—Gmail, Docs, Search—creating a distributed rather than centralised AI experience.
The dark theme uses cooler greys than ChatGPT or Claude, aligning with Google's product-wide dark mode. Icons follow the familiar Material rounded style. The result feels less like a standalone AI product and more like an AI layer over everything Google.
Gemini balances Google's playful heritage (the four-color logo persists) with the serious tone demanded by advanced AI. The interface avoids excessive ornamentation but isn't as stripped-down as ChatGPT.

## Colors

The palette centres on Google Blue with derived secondary and accent tones. Success green and error red match Google's cross-product semantic colours. Surfaces use cool-grey tones. The accent blue-light provides readable contrast on dark surfaces for links. The four Google logo colours are reserved for brand representation only.

## Typography

Google Sans provides a friendly foundation with optical sizing that works at display and body sizes. The type scale is generous—headings are larger than most chat UIs because responses include structured data alongside conversation. Letter-spacing follows Material guidelines: tighter at display sizes, normal for body.

## Layout

Gemini's layout is more complex than single-column chat. Responses can include cards, image galleries, and Google Workspace previews. The conversation panel adapts its grid to accommodate multi-column results. Side panels use standard Material navigation drawers with familiar Google interaction patterns.

## Components

The input includes attachment chips for images and files—following Google's chip pattern. Response cards use Material elevation with hover states. Extension integrations render as embedded mini-apps. The model selector uses a segmented control pattern. Code blocks include copy and run buttons.

## Do's and Don'ts

DO extend Gemini into existing Google products consistently. DON'T introduce patterns that conflict with Material Design. DO use accent blue for all interactive elements. DON'T apply the multi-color logo as a UI accent—it's a brand mark only.

## Responsive Behavior

Gemini inherits Material breakpoints: phone (0-599px), tablet (600-904px), desktop (905px+). Multi-column layouts collapse to single-column on mobile. Extensions become a bottom sheet on small screens. Input gains expanded touch targets.

## Known Gaps

Dark theme is well-implemented but light theme accessibility needs improvement. Extension UI consistency varies. Motion guidelines exist within Material but aren't specific to Gemini. Desktop and web have subtle behavioural differences.