---
name: Height
version: beta
description: >
  Height is a project management platform with a colorful, modern design using a playful multi-color palette and AI-powered interface patterns.
colors:
  primary: "#6366F1"
  secondary: "#0F172A"
  accent: "#6366F1"
  background: "#FFFFFF"
  surface: "#F8FAFC"
  ink: "#0F172A"
  ink-secondary: "#64748B"
  border: "#E2E8F0"
  success: "#22C55E"
  error: "#EF4444"
  warning: "#F59E0B"
  info: "#6366F1"
  dark-bg: "#0F172A"
  dark-surface: "#1E293B"
  dark-ink: "#E2E8F0"
  dark-ink-secondary: "#94A3B8"
  dark-border: "#334155"
typography:
  display-xl:
    fontFamily: "Inter"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.03em
  display-lg:
    fontFamily: "Inter"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.025em
  display-md:
    fontFamily: "Inter"
    fontSize: 30px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.02em
  display-sm:
    fontFamily: "Inter"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: -0.015em
  text-xl:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-lg:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-base:
    fontFamily: "Inter"
    fontSize: 14px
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
    fontFamily: "JetBrains Mono, monospace"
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

Height's design language injects personality into the project management category. The brand indigo (#6366F1) is part of a playful multi-color system that includes coral, yellow, green, and pink accents. The design is modern and approachable, using rounded corners, soft shadows, and expressive empty states that feature custom illustrations.

The interface centers on the kanban board and list views, with an AI assistant panel that helps automate task management. The AI panel uses a chat-like interface with the brand indigo accent. The board uses horizontal columns with compact cards showing task title, assignee, and priority.

Height's design stands out in the PM space through its use of color. Lists, tags, and priority indicators use a vibrant palette that makes the interface feel energetic rather than corporate. The marketing site extends this with playful illustrations, gradient backgrounds, and animated elements.

## Colors

The multi-color palette is the defining feature. The base UI uses clean neutrals.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Brand, CTAs, AI accent |
| Background | {background} | Light mode |
| Surface | {surface} | Cards, panels |
| Ink | {ink} | Body text |
| Dark BG | {dark-bg} | Dark mode |
| Border | {border} | Dividers |
| Success | {success} | Done status |

## Typography

Inter is the sole typeface. The product uses 14px as the UI base, with task titles at 14px medium. Display sizes go up to 56px for marketing. Monospace uses JetBrains Mono at 13px.

The type scale is conventional but the application is lively through color and spacing rather than typographic drama.

## Layout

Height uses a three-panel layout: 48px icon sidebar, 280px list panel (tasks, inbox, views), and fluid main area. The kanban board uses horizontal scrollable columns. The AI panel opens as a 360px right sidebar.

The inbox view shows activity as a chronological feed, similar to Linear's approach. Each entry shows the change (task created, status changed, comment added) with the user avatar and timestamp.

## Components

The AI assistant panel uses a chat message format. Messages are 14px Inter with rounded corners. AI messages have a {primary} indigo left-border. User messages have {ink-secondary} text. The input uses a 40px text area with send button.

Task cards in kanban view show: title (14px), assignee avatar (24px), priority icon, and labels (colored pills). Cards have {surface} background, {border} stroke, and {rounded} lg (8px).

Priority labels use a four-color system: urgent (red), high (#F59E0B orange), medium (#6366F1 indigo), low (gray). These colors are more saturated than traditional project management tools.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Use the multi-color palette for energy | Make the interface feel chaotic with color |
| Keep AI assistant accessible from all views | Hide AI features behind menus |
| Use expressive empty state illustrations | Show generic empty state messages |
| Make kanban and list views equally supported | Prioritize one view exclusively |
| Use rounded corners for approachability | Use sharp, corporate corners |

## Responsive Behavior

Below 1024px the AI panel becomes a full overlay. Below 768px the kanban board stacks vertically, list view becomes primary. The sidebar collapses to a bottom tab bar on mobile.

## Known Gaps

Height's color palette has evolved since launch. The exact multi-color system labels are approximate. AI feature UI is rapidly changing. The kanban card exact dimensions may vary.