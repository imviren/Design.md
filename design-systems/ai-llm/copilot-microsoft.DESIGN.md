---
name: Microsoft Copilot
version: beta
description: >
  Microsoft's AI assistant woven into Windows, Office, Edge, and GitHub. Uses a purple-accented dark theme bridging enterprise gravitas with consumer accessibility.
colors:
  primary: "#0078D4"
  secondary: "#106EBE"
  accent: "#7358D6"
  background: "#1B1B1F"
  surface: "#2B2B30"
  ink: "#E0E0E0"
  ink-secondary: "#9D9DA3"
  border: "#3B3B40"
  success: "#107C10"
  error: "#E81123"
typography:
  display-xl:
    fontFamily: "Segoe UI Variable, 'Segoe UI', -apple-system, sans-serif"
    fontSize: 70px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Segoe UI Variable, 'Segoe UI', -apple-system, sans-serif"
    fontSize: 58px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.015em
  display:
    fontFamily: "Segoe UI Variable, 'Segoe UI', -apple-system, sans-serif"
    fontSize: 46px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Segoe UI Variable, 'Segoe UI', -apple-system, sans-serif"
    fontSize: 34px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Segoe UI Variable, 'Segoe UI', -apple-system, sans-serif"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.005em
  h3:
    fontFamily: "Segoe UI Variable, 'Segoe UI', -apple-system, sans-serif"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0
  h4:
    fontFamily: "Segoe UI Variable, 'Segoe UI', -apple-system, sans-serif"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: 0
  body-lg:
    fontFamily: "Segoe UI Variable, 'Segoe UI', -apple-system, sans-serif"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body:
    fontFamily: "Segoe UI Variable, 'Segoe UI', -apple-system, sans-serif"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-sm:
    fontFamily: "Segoe UI Variable, 'Segoe UI', -apple-system, sans-serif"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  caption:
    fontFamily: "Segoe UI Variable, 'Segoe UI', -apple-system, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  label:
    fontFamily: "Segoe UI Variable, 'Segoe UI', -apple-system, sans-serif"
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

Copilot represents Microsoft's bet on an AI companion that spans every surface of its ecosystem. Unlike standalone chat products, Copilot's identity shifts depending on context—it appears as a sidebar in Edge, a pane in Office, a terminal assistant in VS Code, and a full chat interface on copilot.microsoft.com.
Microsoft uses a purple accent (distinct from traditional Windows blue) to signal AI across all surfaces. The dark theme follows Windows 11's Mica material with translucent surfaces. The visual language is utilitarian and enterprise-grounded.
The Fluent 2 design system underpins every Copilot surface, ensuring consistent spacing, typography, and component behaviour whether the assistant lives in Teams, Outlook, or the standalone web app.

## Colors

Purple is the universal AI signal across Microsoft products. Primary blue retains Microsoft's identity while purple is reserved for AI surfaces. Semantic colours match Fluent 2. Backgrounds use Windows 11 Mica with subtle transparency. Borders are low-contrast for enterprise density.

## Typography

Segoe UI Variable brings modern typographic features to the Microsoft ecosystem. Display sizes use condensed letter-spacing. Body text at 15px is optimised for information-dense enterprise interfaces. Code uses Cascadia Code, Microsoft's own coding font.

## Layout

Copilot's layout is context-dependent. The standalone web app uses a split-panel layout with history left and active chat right. In embedded contexts, Copilot occupies a resizeable sidebar. The standalone app uses Fluent 2's 4px grid.

## Components

Components are drawn from Fluent 2. Unique to Copilot are progressive disclosure cards for reasoning steps, source citations, and follow-ups. Feedback is embedded in each response. Code outputs include copy and run-in integration buttons.

## Do's and Don'ts

DO use purple accent consistently to signal AI. DON'T overload the sidebar—Copilot should be compact in embedded contexts. DO follow Fluent 2 tokens precisely. DON'T block the user's primary workflow.

## Responsive Behavior

Inherits host app responsive behaviour. Standalone web uses Fluent 2 breakpoints (<640px mobile, 640-1024px tablet, >1024px desktop). Sidebar collapses to a FAB on narrow viewports. Mobile uses a bottom-sheet paradigm.

## Known Gaps

Visual identity is fragmented across products. No unified Copilot-specific design guidelines outside Fluent 2. Purple accent's meaning isn't consistently communicated. Light theme lacks polish. Motion design is inconsistent across platforms.