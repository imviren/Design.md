---
name: Axios
version: beta
description: >
  Axios' design system delivers smart, efficient news through a distinctive
  bullet-point format. The clean, minimal interface and newsletter-first
  approach create a model for modern digital journalism.
colors:
  primary: "#000000"
  secondary: "#FFFFFF"
  accent: "#4A4A4A"
  background: "#FFFFFF"
  surface: "#F8F8F8"
  ink: "#121212"
  ink-secondary: "#757575"
  border: "#E0E0E0"
  success: "#2E8B57"
  error: "#C62828"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "Axios"
    fontSize: 64px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Axios"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Axios"
    fontSize: 38px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Axios"
    fontSize: 30px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Axios"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Axios"
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Axios"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "Georgia"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  body:
    fontFamily: "Georgia"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0.01em
  body-sm:
    fontFamily: "Axios"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.01em
  caption:
    fontFamily: "Axios"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.02em
  label:
    fontFamily: "Axios"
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

Axios' design language was built around a simple insight: busy professionals want news in an efficient format. The signature bullet-point format (the "Axios style") structures every story as a series of scannable bullets with clear context. The minimalist interface lets this format shine.

The design system powers axios.com, the Axios newsletter suite (Axios AM, Axios PM, Generate, Vitals), the Axios app, and the HBO Axios program companion site. It serves time-pressed professionals who want smart, efficient news.

## Colors

Black `#000000` and white `#FFFFFF` form the clean, almost austere palette. The system uses no strong signature color — the Axios logo in black is sufficient brand identifier. Gray `#4A4A4A` provides subtle UI accents. The intentional lack of color reflects the brand's focus on content efficiency over decoration.

## Typography

Axios uses a custom typeface for the logo and headlines. Georgia provides body text for articles. The type system is efficient — the bullet-point format means less text formatting complexity. Display sizes are slightly smaller than traditional news sites.

## Layout

The homepage uses a clean list format rather than a complex grid. Articles use the signature bullet-point structure: context, what's new, why it matters, the big picture. The newsletter layout is email-optimized with the same bullet structure. The app uses a conversational card-based interface.

## Components

Core components include StoryCard (headline, bullet preview, timestamp), BulletDeck (numbered or bulleted narrative with bold lead-ins), WhyItMatters (callout box highlighting significance), SmartBreif (one-sentence executive summary), and the NewsletterGate (email collection with preview).

## Do's and Don'ts

Do use the bullet-point format for every story — it's the Axios signature. Don't use color or decoration that distracts from the efficient reading format. Do include "Why it Matters" in every story. Don't use long-form narrative for daily news — save it for special features. Do support the newsletter format as a primary content channel. Don't auto-play video or audio.

## Responsive Behavior

Breakpoints at `1024px`, `768px`, and `480px`. The list-based homepage works well at all sizes with minimal reflow. Articles maintain consistent bullet format across viewports. Newsletters are email-responsive. The mobile app uses a card-based interface.

## Known Gaps

The Axios app uses a different design language (chat-based interface) from the website. The HBO show companion site has unique media components. Newsletter rendering varies across email clients. Dark mode is not supported.
