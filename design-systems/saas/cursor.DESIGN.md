---
name: Cursor
version: beta
description: >
  Cursor is an AI-first code editor built on VS Code with a distinctive dark-purple brand and editor-first design philosophy.
colors:
  primary: "#D4A0FF"
  secondary: "#7C3AED"
  accent: "#6EE7B7"
  background: "#0D0D0D"
  surface: "#1A1A2E"
  ink: "#EDEDEF"
  ink-secondary: "#8B8B9E"
  border: "#2D2D3F"
  success: "#6EE7B7"
  error: "#FC8181"
  warning: "#F6AD55"
  info: "#90CDF4"
typography:
  display-xl:
    fontFamily: "Inter"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.03em
  display-lg:
    fontFamily: "Inter"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  display-md:
    fontFamily: "Inter"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.015em
  display-sm:
    fontFamily: "Inter"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: -0.01em
  text-xl:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-lg:
    fontFamily: "Inter"
    fontSize: 16px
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
    lineHeight: 1.5
    letterSpacing: 0em
  text-xs:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0em
  mono:
    fontFamily: "JetBrains Mono, Fira Code, monospace"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.6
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

Cursor inherits the VS Code DNA but distinguishes itself through a dark, purple-tinged design language that signals "AI-augmented." The interface is nearly black (#0D0D0D) with subtle purple undertones in surfaces (#1A1A2E) and a lilac accent (#D4A0FF) for AI-generated content, suggestions, and the Cursor brand mark. This color choice visually separates AI interactions from traditional code editing.

The design prioritizes the AI chat and command interfaces as first-class UI elements. A persistent chat panel lives alongside the editor, styled distinctly with purple-tinted message bubbles and a dedicated input. The Cmd+K command bar uses a floating modal pattern with a glowing purple border on focus. These AI surfaces are visually differentiated from the standard editor chrome.

Despite the AI focus, Cursor retains VS Code's power-user density. The activity bar, status bar, and panel system are all present. The design challenge Cursor solves is integrating AI without disrupting the existing editor workflow — solved through color coding and consistent interaction patterns.

## Colors

The palette is dark and purple-leaning. Editor surfaces use cool undertones to contrast with AI surfaces.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | AI text, brand mark, hover states |
| Secondary | {secondary} | Deeper purple accents, backgrounds |
| Accent | {accent} | Success states, AI confirmations |
| Background | {background} | Editor chrome, sidebar |
| Surface | {surface} | Chat panel, command bar |
| Ink | {ink} | Editor text, labels |
| Border | {border} | Panel dividers |

## Typography

Inter is the UI font. The editor text and terminal default to JetBrains Mono at 13px. The AI chat panel uses Inter at 14px for messages and 13px for metadata timestamps. Code blocks within AI responses render in JetBrains Mono with syntax highlighting.

Cursor does not use large display typography in-product; marketing pages use standard Inter at larger sizes.

## Layout

Cursor follows VS Code's layout: activity bar (48px), sidebar (260px collapsible), editor area (fluid), and optional bottom panel (variable height). The AI chat panel replaces or sits alongside the sidebar, typically at 320px width. The Cmd+K command bar is a 600px-wide centered modal with a search-like input and results below.

## Components

The AI chat component is a custom panel with purple-tinted message styling. User messages are on the right, AI responses on the left with a {primary} purple left-border. The chat input is a multi-line text area with a send button.

The Cmd+K command bar is a floating modal with 12px border-radius and a {surface} background. The input shows a glowing purple ring on focus. Results appear in a scrolling list below with {border} separators.

Tab headers follow VS Code convention with modified styling: active tabs get a {primary} purple bottom-border. The status bar shows AI model info with a purple dot indicator.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Use purple to differentiate AI surfaces | Apply purple to standard editor UI |
| Keep VS Code keyboard shortcuts native | Remap common editing keys |
| Show AI confidence in UI | Make AI suggestions look like code |
| Integrate chat as a persistent panel | Open AI in a separate window |
| Use terminal-like code blocks in chat | Render AI code without syntax highlighting |

## Responsive Behavior

Cursor is a desktop editor (macOS/Windows/Linux). Window resizing follows standard IDE behavior. Below 800px width the sidebar auto-collapses. The chat panel becomes a separate window below 600px. Touch bar support on MacBook Pro.

## Known Gaps

Exact purple hex values may differ across versions. Dark theme is default but a light theme exists (not documented here). Syntax highlighting theme colors are not captured. The AI model selector UI details are omitted.