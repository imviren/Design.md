---
name: Meta AI
version: beta
description: >
  Meta's AI assistant integrated across Facebook, Instagram, WhatsApp, and Messenger. Uses Meta's signature blue in a social-first dark interface.
colors:
  primary: "#0064FF"
  secondary: "#0052CC"
  accent: "#1877F2"
  background: "#1A1A1A"
  surface: "#252525"
  ink: "#E4E6EB"
  ink-secondary: "#8A8D91"
  border: "#3E4042"
  success: "#2D8830"
  error: "#E41E3F"
typography:
  display-xl:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif"
    fontSize: 60px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.015em
  display:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif"
    fontSize: 30px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.005em
  h3:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0
  h4:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: 0
  body-lg:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-sm:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  caption:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  label:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif"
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

Meta AI is a social-first assistant embedded in the world's largest communication platforms. Unlike productivity-focused competitors, Meta AI's visual identity prioritises casual interaction—borrowing from Messenger's chat aesthetic with rounded bubbles, playful animations, and a lighter visual weight.
The dark theme matches Meta's existing app dark modes using warm greys aligned with social media. Meta blue appears in the logo, active indicators, and suggested prompt chips. The design deliberately minimizes the AI feeling—no token counters or model selectors visible to end users.
The assistant appears differently across surfaces: as a chat contact in Messenger, a search enhancement in Facebook, a sticker generator in Instagram. This ambient integration demands flexibility while maintaining coherent AI identity.

## Colors

Meta Blue doubles as brand identifier and interaction signal. The palette is more saturated than enterprise competitors. Surface greys are warm-leaning to match Messenger/Facebook. The accent blue-light provides link colour. The blue-to-cyan gradient is reserved for brand contexts.

## Typography

Meta's system font stack ensures native readability across platforms. Body text at 15px matches Facebook's reading size. The type scale is informal—headings are less prominent than in productivity tools. Display sizes appear only in marketing, not in-product.

## Layout

In Messenger, Meta AI appears as a contact in the chat list. The layout is indistinguishable from a human chat. In Facebook and Instagram, AI surfaces through search, comments, and story creation flows. The standalone web uses a centred column with Meta's rounded input bar.

## Components

The AI contact avatar uses a blue-to-cyan gradient to distinguish from human contacts. Suggested prompts are rounded pills matching Messenger quick-reply patterns. Image generation results render inline with a reimagine button. The input supports text, voice, and image attachments.

## Do's and Don'ts

DO make AI feel like natural conversation—avoid exposing technical controls. DON'T use chat patterns differing from the host app. DO keep the AI contact visually distinct through the gradient avatar. DON'T add AI-specific chrome absent from normal Messenger.

## Responsive Behavior

Inherits host app behaviour. Messenger mobile is a standard thread. Facebook mobile uses a bottom-sheet overlay from search. Standalone web collapses to single-column at 768px. Desktop Messenger uses the standard three-column layout.

## Known Gaps

No standalone Meta AI design system—borrows from host apps inconsistently. AI contact metaphor breaks down at scale. No dark/light documentation is public. Web and in-app experiences diverge significantly. Motion guidelines absent.