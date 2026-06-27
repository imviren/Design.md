---
name: LinkedIn
version: beta
description: >
  LinkedIn's design system creates a professional networking experience with
  a blue-branded, clean interface. The system balances profile presentation,
  content publishing, and job seeking into a cohesive career platform.
colors:
  primary: "#0A66C2"
  secondary: "#000000"
  accent: "#E8F0FE"
  background: "#FFFFFF"
  surface: "#F3F2EF"
  ink: "#191919"
  ink-secondary: "#666666"
  border: "#E0DFDC"
  success: "#057642"
  error: "#CC1016"
  warning: "#D4A017"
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
    fontWeight: 600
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
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0em
  body-sm:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.01em
  caption:
    fontFamily: "Inter"
    fontSize: 11px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.02em
  label:
    fontFamily: "Inter"
    fontSize: 12px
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

LinkedIn's design language is built around professional identity. The clean, blue-accented interface treats every user profile as a personal brand landing page. The system balances content consumption (feed) with identity presentation (profile) and career tools (jobs, messaging).

The design system powers LinkedIn web, the LinkedIn mobile app, LinkedIn Learning, LinkedIn Recruiter, LinkedIn Sales Navigator, and LinkedIn Ads Manager. It serves professionals, employers, marketers, and content creators.

## Colors

LinkedIn blue `#0A66C2` is the signature color, used for the "in" logo, primary buttons, and links. The surface color `#F3F2EF` is a warm off-white that differentiates LinkedIn from pure white competitors. The neutral palette uses warm grays. Green `#057642` indicates premium features and open-to-work status.

## Typography

Inter is the system typeface — a clean, professional sans-serif. Body text at `15px` with `1.45` line-height for comfortable reading of long-form posts. The type system uses compact sizes for the information-dense feed. Labels use `600` weight for clarity.

## Layout

The web uses a three-column layout: left (profile card, navigation), center (feed), right (news, ads, suggestions). The mobile app uses a single-column feed with a bottom tab bar. Profile pages use a two-column layout on desktop: left for summary and experience, right for skills and education.

## Components

Core components include ProfileCard (photo, headline, location, connections with actions), FeedPost (author, content, engagement buttons, comment preview), JobListing (title, company, location, salary, skills match), ConnectionRequest (mutual connections, message preview), and the MessagingPanel (chat interface with read receipts and typing indicators).

## Do's and Don'ts

Do make the profile photo and headline the primary identifiers in every context. Don't use blue for decorative elements — reserve it for brand and interactive elements. Do show connection context (mutual connections, shared interests) in feed and search. Don't use auto-play video in the feed. Do support rich media posts (images, video, documents, polls). Don't show sensitive job-seeking activity (open to work) to current employers by default.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The three-column layout collapses to two-column below `992px` and single-column below `768px`. The messaging panel becomes a full-screen view on mobile. Recruiter and Sales Navigator use expanded layouts for data-dense tools.

## Known Gaps

LinkedIn Learning uses a different design language from the main platform. Recruiter and Sales Navigator have complex enterprise components not present in the consumer app. The mobile app lacks some profile customization features available on web. Dark mode implementation is inconsistent.
