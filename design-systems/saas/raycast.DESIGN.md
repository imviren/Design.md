---
name: Raycast
version: beta
description: >
  Raycast is a macOS launcher and productivity tool with a translucent, blur-heavy dark interface that blends into the OS chrome.
colors:
  primary: "#2F8AF5"
  secondary: "#636366"
  accent: "#2F8AF5"
  background: "#1C1C1E"
  surface: "#2C2C2E"
  ink: "#FFFFFF"
  ink-secondary: "#98989D"
  border: "#38383A"
  success: "#30D158"
  error: "#FF453A"
  warning: "#FFD60A"
  info: "#64D2FF"
typography:
  display-xl:
    fontFamily: "Inter"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Inter"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.015em
  display-md:
    fontFamily: "Inter"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.01em
  display-sm:
    fontFamily: "Inter"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: -0.01em
  text-xl:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0em
  text-lg:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0em
  text-base:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0em
  text-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.35
    letterSpacing: 0em
  text-xs:
    fontFamily: "Inter"
    fontSize: 11px
    fontWeight: 400
    lineHeight: 1.3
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
  xs: 4px
  sm: 6px
  md: 8px
  lg: 10px
  xl: 12px
  full: 9999px
---

## Overview

Raycast's design is deeply integrated with macOS aesthetics. The window uses visual materials (NSVisualEffectView) with backdrop blur, creating translucent surfaces that show desktop content underneath. This blur-and-translucency approach, combined with rounded corners and compact typography, makes Raycast feel like a native extension of the OS rather than a third-party app.

The interface is primarily keyboard-driven with a single text input at the top and a scrolling result list below. This simplicity is deceptive — the design accommodates extensions, file actions, AI chat, and system controls all within the same search-based paradigm. The result is a tool that feels simultaneously simple and infinitely extensible.

Dark mode is the default and primary experience. Colors follow Apple's Human Interface Guidelines closely: system blues, grays from the system palette, and SF-adjacent typography. The aesthetic priority is speed: minimal DOM, no layout shifts, instant search results.

## Colors

Raycast uses Apple's system color palette. The primary interface is translucent with solid surface elements layered on top.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Selected items, links, accents |
| Background | {background} | Window base layer |
| Surface | {surface} | Cards, list items, panels |
| Ink | {ink} | Primary text, headings |
| Ink Secondary | {ink-secondary} | Subtitles, metadata |
| Border | {border} | Hairline separators |
| Success | {success} | Confirmation, installed |

## Typography

Inter is the UI typeface, closely matching SF Pro in metrics. The scale is compact: most UI text is 12-14px. List item titles are 13px medium, subtitles are 12px regular. The search input is 15px. Marketing pages use larger Inter with a traditional scale.

Code snippets in extensions use SF Mono or JetBrains Mono. The AI chat feature uses the same type scale as the main list but with distinct styling for user vs assistant messages.

## Layout

The main window is a single-column list layout. The search bar sits at the top with a 16px horizontal inset. Results scroll vertically below with 2px separator lines. The window width is fixed at 440px (configurable via extension). Modal panels for deeper actions appear as additional overlays above the main window.

Extensions can define their own layouts: forms, grids, and detail views. These follow the same spacing and token system but can vary in structure.

## Components

The search input is the primary component: 36px height, {rounded} xl (12px), {surface} background with placeholder text in {ink-secondary}. Focus state uses a {primary} blue glow ring.

List items are 44px height with an icon, title, subtitle, and optional accessory. Selected items get a {primary} blue background. Items use {rounded} md (8px) when showing hover states.

Buttons within extensions follow a standard pattern: 32px height, {rounded} sm (6px). Primary buttons use {primary} fill, secondary are text-only.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Use backdrop blur and translucency | Use opaque solid backgrounds |
| Optimize for keyboard-only interaction | Require mouse for primary flows |
| Keep the search paradigm central | Add persistent navigation bars |
| Follow Apple HIG conventions | Introduce non-native patterns |
| Show results instantly with no loading | Use spinners or skeleton screens |

## Responsive Behavior

Raycast is macOS-only with no responsive variant. The window is resizable (440px min, 800px max width). Extensions can adapt their layout within the panel. Store view uses a grid layout that wraps at smaller widths.

## Known Gaps

Exact blur intensity and material type are not confirmed. Apple HIG color values are used as approximations. Some extension UI may use custom color schemes not reflected here. The AI feature UI may have different spacing.