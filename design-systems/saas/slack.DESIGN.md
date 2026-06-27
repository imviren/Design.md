---
name: Slack
version: beta
description: >
  Slack is a team messaging platform with a vibrant, colorful design built around channels, conversations, and a distinctive multi-accent palette.
colors:
  primary: "#4A154B"
  secondary: "#1A1D21"
  accent: "#36C5F0"
  background: "#FFFFFF"
  surface: "#F8F8F8"
  ink: "#1D1C1D"
  ink-secondary: "#696969"
  border: "#DDDDDD"
  success: "#2EB67D"
  error: "#E01E5A"
  warning: "#ECB22E"
  info: "#36C5F0"
  sidebar-bg: "#4A154B"
  sidebar-text: "#FFFFFF"
  sidebar-active: "#1164A3"
typography:
  display-xl:
    fontFamily: "Slack Circular Pro, Helvetica, sans-serif"
    fontSize: 52px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.025em
  display-lg:
    fontFamily: "Slack Circular Pro, Helvetica, sans-serif"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  display-md:
    fontFamily: "Slack Circular Pro, Helvetica, sans-serif"
    fontSize: 30px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.015em
  display-sm:
    fontFamily: "Slack Circular Pro, Helvetica, sans-serif"
    fontSize: 22px
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: -0.01em
  text-xl:
    fontFamily: "Slack Circular Pro, Helvetica, sans-serif"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-lg:
    fontFamily: "Slack Circular Pro, Helvetica, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-base:
    fontFamily: "Slack Circular Pro, Helvetica, sans-serif"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-sm:
    fontFamily: "Slack Circular Pro, Helvetica, sans-serif"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0em
  text-xs:
    fontFamily: "Slack Circular Pro, Helvetica, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.35
    letterSpacing: 0em
  mono:
    fontFamily: "'Noto Sans Mono', 'SF Mono', monospace"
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

Slack's design is iconic for a reason — the deep purple sidebar with white text, the colorful accent palette (green, yellow, red, cyan), and the channel-based conversation layout defined workplace communication design for a decade. The brand communicates energy and collaboration through a saturated, playful color system that stands apart from the muted enterprise tools that preceded it.

The core layout is a three-panel design: a 280px sidebar showing channels and DMs, a fluid conversation area, and a 320px right panel for threads, details, or apps. This layout has been widely imitated but rarely matched in polish. The sidebar uses the brand purple (#4A154B) as a persistent background, making any Slack workspace instantly recognizable.

Slack's typography uses Slack Circular Pro, a customized version of Circular by Lineto. This gives the brand a distinct, slightly quirky personality compared to the Inter-dominated SaaS landscape. The accent palette — cyan, green, yellow, red — appears in the logo, status indicators, and the sidebar "add" buttons, providing vibrant contrast to the purple.

## Colors

The purple-white-accent system is Slack's most defining visual characteristic. Dark mode inverts with a near-black sidebar.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Sidebar, brand mark |
| Accent | {accent} | Logo accent, mentions |
| Sidebar BG | {sidebar-bg} | Channel list background |
| Sidebar Text | {sidebar-text} | Channel names |
| Success | {success} | Online status, active |
| Error | {error} | Unread badge, errors |
| Warning | {warning} | Away status |

## Typography

Slack Circular Pro is the brand typeface, a customized version of Circular. It features distinctive rounded terminals and a friendly, approachable feel. Body text is 15px with comfortable line-height. Message text defaults to 15px in channels.

Monospace for code snippets uses Noto Sans Mono or SF Mono depending on the platform. The interface uses weights from 400 (body) to 700 (headings), with 700 used heavily for channel names and message headers.

## Layout

The three-panel layout is the defining structure. The sidebar contains workspace switcher, unread section, channel list, and DM list — all scrollable. The main panel shows messages in a reverse-chronological feed. Messages use 8px vertical spacing with 16px horizontal padding.

Threads panel opens on the right side (or inline on narrower views). It shows the original message and all replies, maintaining the same message styling as the main feed.

Marketing pages use a centered layout with full-width feature sections, often displaying the product UI in context.

## Components

Message bubbles are the primary component. Each message shows the sender's avatar (36px), name (bold), timestamp (13px {ink-secondary}), and the message text. Reactions appear below as small pill buttons. Attachments render as bordered cards.

Channels are listed in the sidebar as clickable items with a # prefix for public channels, lock icon for private. Unread channels use bold text with a white circle indicator. Unread mention count shows as a {error} red badge.

The compose input is a rich text area with formatting toolbar. It supports markdown-like syntax, file attachments, and slash commands. The input expands vertically up to 400px.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Use the purple sidebar as the brand anchor | Change the sidebar color per workspace |
| Keep the accent palette consistent (cyan/green/yellow/red) | Add new accent colors |
| Show unread counts prominently | Bury important notifications |
| Support threads for conversation organization | Let all replies clutter the main channel |
| Make message formatting simple and markdown-based | Require complex formatting UI |

## Responsive Behavior

Below 1280px the right panel becomes an overlay. Below 1024px the sidebar collapses to icon-only. Below 768px Slack switches to a mobile layout with bottom tab navigation (Home, DMs, Me). The compose area becomes a bottom bar with a single-line input expanding on tap.

## Known Gaps

Slack Circular Pro is a customized commercial font — exact metrics differ from standard Circular. The exact purple (#4A154B) is confirmed for the brand but sidebar shade may vary. Dark mode surface colors are approximations. Custom theme colors (workspace-level customization) are not captured.