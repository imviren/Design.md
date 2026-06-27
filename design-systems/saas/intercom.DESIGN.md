---
name: Intercom
version: beta
description: >
  Intercom is a customer communications platform with a clean, friendly design using a distinctive light blue palette and conversational UI patterns.
colors:
  primary: "#4A8BFF"
  secondary: "#1F2D3D"
  accent: "#6C5CE7"
  background: "#FFFFFF"
  surface: "#F5F7FA"
  ink: "#1F2D3D"
  ink-secondary: "#6B7C93"
  border: "#E4E8EE"
  success: "#3ECF8E"
  error: "#FF6B6B"
  warning: "#F7B731"
  info: "#4A8BFF"
typography:
  display-xl:
    fontFamily: "Inter"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.025em
  display-lg:
    fontFamily: "Inter"
    fontSize: 42px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  display-md:
    fontFamily: "Inter"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.015em
  display-sm:
    fontFamily: "Inter"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: -0.01em
  text-xl:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  text-lg:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  text-base:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  text-sm:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.5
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
  xs: 4px
  sm: 6px
  md: 8px
  lg: 12px
  xl: 16px
  full: 9999px
---

## Overview

Intercom's design language centers on conversation as the primary interface pattern. The brand blue (#4A8BFF) is friendly and approachable — a lighter, more welcoming blue than traditional enterprise software. The entire product is built around messaging: the inbox, the chat widget, the automation builder, and the help center all derive from conversational UI patterns.

The aesthetic is clean and airy with generous whitespace, soft rounded corners, and a warm-gray surface palette. Intercom avoids the dense, data-heavy layouts common in SaaS, instead designing around focused task completion. Each screen has a clear primary action, and navigation follows a logical conversational flow rather than a traditional dashboard hierarchy.

The Intercom chat widget (the Messenger) is perhaps the most recognizable component — a circular floating button that expands into a full messenger experience. This pattern has been widely copied across the industry. The design language extends consistently from the widget to the full product, creating a seamless handoff between customer-facing and agent-facing interfaces.

## Colors

Intercom's blue is lighter and warmer than typical SaaS blues. Neutrals lean warm with a slight yellowish undertone.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Brand, links, CTAs |
| Secondary | {secondary} | Headings, text |
| Accent | {accent} | Premium features, highlights |
| Background | {background} | Page backgrounds |
| Surface | {surface} | Cards, sidebar, agent UI |
| Ink | {ink} | Primary text |
| Border | {border} | Input borders, dividers |
| Success | {success} | Online, resolved |

## Typography

Inter is the interface typeface, used at a comfortable 15px body size. The scale is generous but not extreme — the largest display size is 56px. Intercom uses font-weight 700 for all headings, creating strong hierarchy even at smaller sizes.

The Messenger widget uses a slightly different scale designed for reading comfort in the chat context: 15px message text with 1.5 line-height. Agent-facing UI uses a more compact 13-14px scale for higher density.

SF Mono is used for any code display, primarily in developer-facing features like the automation builder.

## Layout

The Intercom inbox is the primary layout: a three-column design with a 240px conversation list, a fluid message thread, and a 320px right sidebar with contact details. This is a classic email-client layout adapted for support conversations.

The marketing site uses a centered layout with full-width feature sections. Product screenshots are framed with device bezels and soft shadows. The messaging widget is shown in-situ on websites, demonstrating its contextual nature.

## Components

The Messenger is the signature component: a 60px circular FAB with {primary} background and a chat icon. On click, it expands (300ms ease-out) to a 380px-wide chat panel with message history, an input field, and optional bot responses.

Conversation bubbles use {surface} for agent messages and {primary} for customer messages. Agent bubbles are left-aligned with a small avatar, customer bubbles are right-aligned. Timestamps are {ink-secondary} at 12px.

The inbox conversation list shows a truncated preview, sender name, timestamp, and a status indicator. Unread conversations use a bold title and a {primary} blue dot.

Buttons in the agent UI use 36px height with {rounded} sm (6px). Primary actions use {primary} fill, secondary actions use outline style.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Design around conversation patterns | Use traditional dashboard hierarchies |
| Keep the agent interface clean and focused | Overcrowd with metrics and data |
| Use rounded elements for friendliness | Use sharp corners on interactive elements |
| Maintain consistent widget-to-product design | Treat the widget and product as separate designs |
| Show customer context in the sidebar | Require navigation away from the conversation |

## Responsive Behavior

Below 1024px the inbox sidebar overlays instead of sitting adjacent. Below 768px the three-column layout collapses to a single-column drill-down. The Messenger widget adapts to full-screen on mobile. Touch targets use 44px minimum for interactive elements.

## Known Gaps

The exact conversation bubble styling (max-width, border-radius on individual bubbles) is approximate. Automation builder UI components are not documented. The Intercom color palette has evolved over time; current values may differ.