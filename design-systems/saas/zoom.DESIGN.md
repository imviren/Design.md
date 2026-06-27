---
name: Zoom
version: beta
description: >
  Zoom is a video conferencing platform with a clean, accessible design using a distinctive blue-white palette and meeting-focused interface patterns.
colors:
  primary: "#0B5CFF"
  secondary: "#1A1A2E"
  accent: "#0B5CFF"
  background: "#FFFFFF"
  surface: "#F5F8FF"
  ink: "#1A1A2E"
  ink-secondary: "#6B7280"
  border: "#E2E6EF"
  success: "#22C55E"
  error: "#EF4444"
  warning: "#F59E0B"
  info: "#0B5CFF"
  dark-bg: "#1A1A2E"
  dark-surface: "#2D2D45"
  dark-ink: "#E8E8F0"
  dark-ink-secondary: "#8888AA"
  dark-border: "#3D3D55"
typography:
  display-xl:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.025em
  display-lg:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  display-md:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: 30px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.015em
  display-sm:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: -0.01em
  text-xl:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-lg:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-base:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-sm:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0em
  text-xs:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0em
  mono:
    fontFamily: "SF Mono, JetBrains Mono, monospace"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.5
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

Zoom's design language is centered on the video meeting experience. The brand blue (#0B5CFF) is bright and approachable, conveying clarity and connection. The interface is intentionally simple — the primary goal is getting users into meetings with minimal friction. The pre-join screen, in-meeting toolbar, and post-meeting feedback are the three key touchpoints.

The meeting interface uses a grid of video tiles with the active speaker highlighted. The toolbar overlays at the bottom with essential controls (mute, camera, share screen, reactions, leave). The design prioritizes clarity: the active speaker's tile has a green border, muted participants show a red camera/mic icon, and the "Leave" button is prominently red.

Zoom's desktop application uses a dark theme by default, reducing eye strain during long meetings. The client window is clean with minimal chrome — the video grid fills as much space as possible. The waiting room, breakout rooms, and webinar interfaces extend the core design language with additional layout patterns.

## Colors

The blue-blue palette is clean and professional. Meeting status colors are critical to the experience.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Brand, CTAs, links |
| Background | {background} | Client windows |
| Surface | {surface} | Panels, settings |
| Ink | {ink} | Body text |
| Dark BG | {dark-bg} | Meeting UI dark theme |
| Dark Surface | {dark-surface} | Meeting controls |
| Border | {border} | Video tile borders |
| Success | {success} | Active speaker indicator |

## Typography

Inter is the preferred typeface with system font fallbacks. Zoom uses a limited type scale: participant names at 14px, meeting title at 18px, control labels at 12px. The in-meeting chat uses 14px messages.

Monospace fonts appear in the chat for code sharing but are not a primary typographic concern.

## Layout

The meeting window uses a grid layout for video tiles. The default layout is "Gallery View" — a grid that automatically adjusts columns and rows based on participant count. "Speaker View" shows the active speaker full-screen with a sidebar of thumbnails.

The pre-join screen is a centered card with: video preview, name input, mic/camera toggles, and join button. This screen uses the light theme.

The control bar is a floating overlay at the bottom center of the meeting window. Controls include: mute/unmute, start/stop video, share screen, participants, chat, reactions, and leave. Each control is a 44x44px icon button.

## Components

Video tiles show: participant video (or initials on a colored background if video is off), participant name (12px), and status indicators (muted mic, raised hand, speaking). The active speaker's tile has a {success} green border. The tile size adjusts dynamically based on the grid layout.

The in-meeting chat panel slides in from the right (360px). Messages show sender name, timestamp, and message text. File attachments appear as inline previews.

Reactions (thumbs up, clapping, heart) float up from the participant's tile when clicked. The reaction animation is a smooth 500ms float-and-fade.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Keep the meeting controls simple and accessible | Overcrowd the control bar |
| Show the active speaker prominently | Let all tiles look the same |
| Use a dark theme for the meeting UI | Use light theme (causes eye strain) |
| Make joining a meeting a single-click action | Require multiple confirmation steps |
| Provide clear audio/video status indicators | Hide mute state from other participants |

## Responsive Behavior

Below 1024px the participant list side panel becomes an overlay. Below 768px Gallery View reduces to a 2x2 grid maximum. The chat panel becomes full-screen overlay on mobile. The control bar collapses to show only essential controls. Touch targets are 44px minimum for all controls.

## Known Gaps

Zoom's exact blue (#0B5CFF) is from the brand. Dark mode meeting UI colors are approximations. The "Immersive View" and custom virtual background features have additional design elements. Zoom Events and Zoom Rooms have distinct design languages not covered here.