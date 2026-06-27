---
name: Opus Clip
version: beta
description: >
  AI platform for clipping long-form content into short social media videos. Uses a deep purple palette reflecting its creative, social-media-native positioning.
colors:
  primary: "#8B5CF6"
  secondary: "#7C3AED"
  accent: "#A78BFA"
  background: "#0A0A10"
  surface: "#151520"
  ink: "#EAE8F5"
  ink-secondary: "#8885A0"
  border: "#282540"
  success: "#22C55E"
  error: "#EF4444"
typography:
  display-xl:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 58px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.015em
  display:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 46px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 34px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.005em
  h3:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0
  h4:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: 0
  body-lg:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-sm:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  caption:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  label:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 13px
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

Opus Clip serves the creator economy with AI-powered video repurposing. The visual identity is modern, purple-accented, and social-media-native. The interface is designed for speed—upload a long video and get multiple short clips optimised for TikTok, Reels, and Shorts with minimal friction.
The product is a utility for busy creators, and the design reflects that: minimal onboarding, clear progress states, and straightforward output management. The aesthetic is clean and modern with enough personality to appeal to the creator audience.
Opus Clip's brand communicates that content repurposing should be effortless. The design philosophy is that the AI does the heavy lifting so the creator doesn't have to learn complex editing tools. The interface celebrates speed and volume.

## Colors

Purple is the brand colour, applied to buttons, brand elements, and progress indicators. The palette is restrained—purple does most of the heavy lifting. Backgrounds are near-black with subtle purple undertones. Surface cards use minimal distinction. Success states and clip-ready indicators use a contrasting green. The palette supports the speed-and-volume product positioning.

## Typography

Inter provides clean readability. The type scale is compact—optimised for dashboard density where multiple clips and projects are displayed. Clip titles and timestamps use a clear visual hierarchy. Processing status labels use weight and colour for quick scanning. Social platform badges (TikTok, YouTube, Instagram) use platform-specific typography cues.

## Layout

The Opus Clip dashboard shows projects in a list or grid with processing status prominently displayed. The clip detail view shows the generated clip with preview, editing options, and export actions. The upload flow is minimal—select source, choose settings, start processing. The layout prioritises throughput: upload, process, export, repeat.

## Components

The processing queue component shows real-time progress for each clip being generated. Clip cards show duration, platform optimisation badge, and preview thumbnail. The clip editor supports trimming, caption style changes, and aspect ratio adjustment. The export panel offers direct-to-platform publishing options. The transcript viewer highlights clip boundaries for review.

## Do's and Don'ts

DO make the upload and processing flow as fast as possible—speed is the value proposition. DON'T require manual configuration for every clip—smart defaults are critical. DO show clear processing progress with estimated time remaining. DON'T force users to watch full processing—background processing is expected. DO provide batch export options for multiple clips.

## Responsive Behavior

The dashboard grid switches from multi-column to single-column below 768px. Clip preview and editor use a responsive layout that stacks controls below the video. Upload flow becomes full-screen on mobile. The processing queue collapses to a compact status bar on small screens.

## Known Gaps

No public design system. The dashboard and clip editor have different interaction patterns. No light theme. The purple palette has accessibility limitations at small sizes. Mobile editing features are limited. No motion design specifications. The brand identity for Opus Clip within the broader Opus ecosystem is unclear.