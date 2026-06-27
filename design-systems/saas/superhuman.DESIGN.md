---
name: Superhuman
version: beta
description: >
  Superhuman is a premium email client with an exclusive, minimalist design focused on speed, keyboard shortcuts, and a distinctive gold accent.
colors:
  primary: "#1A1A2E"
  secondary: "#FFD700"
  accent: "#FFD700"
  background: "#FFFFFF"
  surface: "#F8F8FA"
  ink: "#1A1A2E"
  ink-secondary: "#8B8B9E"
  border: "#E2E2EE"
  success: "#22C55E"
  error: "#EF4444"
  warning: "#FFD700"
  info: "#3B82F6"
  gold: "#FFD700"
  sidebar-bg: "#1A1A2E"
  sidebar-text: "#FFFFFF"
  sidebar-active: "#2A2A4E"
typography:
  display-xl:
    fontFamily: "Inter"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Inter"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.015em
  display-md:
    fontFamily: "Inter"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.01em
  display-sm:
    fontFamily: "Inter"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: -0.01em
  text-xl:
    fontFamily: "Inter"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: -0.01em
  text-lg:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-base:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-sm:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0em
  text-xs:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0em
  mono:
    fontFamily: "SF Mono, monospace"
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

Superhuman's design language is built around the concept of "premium minimalism." The email client strips away everything except the essentials, creating an interface that feels fast, focused, and exclusive. The dark navy sidebar with gold accents is the signature visual — a color combination that communicates luxury and status in the productivity space.

The interface is keyboard-first by design. Every action has a keyboard shortcut, and the onboarding process teaches these shortcuts through a split-flap animation sequence that has become iconic. The search bar is the primary navigation tool — Superhuman encourages searching over browsing. The Split + Cmd+K paradigm lets users perform any action without touching the mouse.

Superhuman's visual density is low in the chrome but high in the content. Emails are displayed in a compact list with sender, subject, and preview text — just enough information for triage. The reading pane uses generous whitespace and the user's preferred font (customizable) for comfortable reading of longer emails.

## Colors

The navy-gold palette is distinctive in the email client space, where blue and white dominate.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Sidebar, brand identity |
| Secondary | {secondary} | Accents, active indicators |
| Gold | {gold} | Premium accents, pro features |
| Background | {background} | Reading pane |
| Surface | {surface} | Cards, secondary UI |
| Ink | {ink} | Primary text |
| Border | {border} | List dividers |

## Typography

Inter is the UI typeface. Email list uses 15px for subject lines and 13px for preview text. The reading pane lets users choose their preferred font from a curated selection. Display headings are kept small (40px max) — Superhuman doesn't do large-scale marketing typography.

The split-flap shortcut teaching animation uses a custom monospace-like display for key combinations, rendered in the gold accent.

## Layout

Superhuman uses a three-column inbox layout: a 48px icon toolbar on the far left, a 360px message list, and a fluid reading pane. This is the classic email client layout, refined with tighter spacing, better typography, and the dark navy sidebar.

The toolbar uses icon-only buttons with tooltips. The message list shows: sender avatar (32px), sender name, subject, preview text, timestamp, and a star/unread indicator. The reading pane shows the full email with sender details and message body.

## Components

The split-flap animation is Superhuman's signature onboarding component. Keyboard shortcut sequences are displayed as individual character cards that flip to reveal the assigned key — a tribute to airport departure boards. The animation uses a 3D CSS transform with a gold accent.

The search bar is the primary navigation tool. It supports natural language queries like "emails from Sarah last week" and displays results in the inline list view. The Cmd+K command palette shows categorized actions.

Email list items are 52px height (compact) with hover actions: archive, snooze, mark done. The "done" action (archive) is the primary paradigm — designed for inbox zero workflow.

Buttons are minimal — mostly text-based or icon-only. The primary CTA in onboarding uses {secondary} gold accent.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Lead with keyboard shortcuts in the UI | Rely on mouse interactions for primary actions |
| Use the navy-gold combo for premium feel | Use generic blue corporate colors |
| Default to archived (inbox zero) workflow | Default to keeping all emails visible |
| Make search the primary navigation | Force browsing through folders |
| Show the split-flap animation for shortcuts | Use plain text shortcut hints |

## Responsive Behavior

Superhuman is primarily a desktop app (macOS, Windows). Below 1024px the toolbar collapses to a single row. The message list and reading pane can be toggled (not side-by-side) below 768px. Mobile apps use platform-native navigation patterns while maintaining the brand colors.

## Known Gaps

Superhuman's exact UI is kept intentionally secretive (exclusive access). Colors here are derived from public screenshots. The gold (#FFD700) is an approximation. The split-flap animation timing and easing are estimated. The actual email list density settings are user-configurable.