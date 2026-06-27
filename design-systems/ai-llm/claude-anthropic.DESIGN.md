---
name: Claude / Anthropic
version: beta
description: >
  Anthropic's conversational AI assistant emphasizing safety, transparency, and thoughtful interaction. Its warm amber-accented design reflects the brand's human-centric values.
colors:
  primary: "#D97706"
  secondary: "#B45309"
  accent: "#F59E0B"
  background: "#1C1917"
  surface: "#292524"
  ink: "#F5F5F4"
  ink-secondary: "#A8A29E"
  border: "#44403C"
  success: "#65A30D"
  error: "#DC2626"
typography:
  display-xl:
    fontFamily: "ABC Whyte, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 76px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "ABC Whyte, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 64px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.015em
  display:
    fontFamily: "ABC Whyte, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 52px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "ABC Whyte, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 38px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "ABC Whyte, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.005em
  h3:
    fontFamily: "ABC Whyte, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0
  h4:
    fontFamily: "ABC Whyte, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: 0
  body-lg:
    fontFamily: "ABC Whyte, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body:
    fontFamily: "ABC Whyte, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-sm:
    fontFamily: "ABC Whyte, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  caption:
    fontFamily: "ABC Whyte, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 11px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  label:
    fontFamily: "ABC Whyte, -apple-system, BlinkMacSystemFont, sans-serif"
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

Claude's interface reflects Anthropic's core philosophy: AI should be transparent and steerable. The warm amber tones and slightly softer typography create a visual temperature that feels more human than the cool minimalism of competitors. Every design choice reinforces the idea of a dialogue partner rather than a search engine.
The chat surface uses subtle warmth—cream-tinged greys instead of pure neutral—to reduce the clinical feel common in AI interfaces. Message alignment and card styling follow familiar conversation patterns, but the rounded corners are softer and the shadows gentler. The impression is of a well-lit room rather than a sterile lab.
Anthropic's design system is still maturing, with visible iteration between the claude.ai web app and the API documentation. The brand deliberately avoids hype-driven visuals, favouring understatement and clarity over flashy gradients.

## Colors

Amber serves as both brand identifier and functional accent—used for the logo, active states, and focus rings without overwhelming the interface. Backgrounds lean warm-neutral rather than pure grey. Success states use a muted lime that harmonises with the warm palette. Error red is desaturated to match the overall warmth.

## Typography

ABC Whyte gives Claude a distinctive voice: humanist proportions with geometric purity. The font's open apertures improve readability at small sizes. Bold weights highlight model names and code labels. The type scale is compressed because conversation interfaces rarely need deep hierarchy.

## Layout

Claude uses a centred conversation column (~680px) with consistent 24px padding. The top bar carries the model selector without dominating. Anthropic prefers spacing over chrome—borders are thin and low-contrast. Settings are accessible through a minimal footer rather than a persistent sidebar.

## Components

Message cards use a subtle inner shadow for depth rather than a hard border. The text input includes character-level feedback. Code blocks render with a dark surface and syntax highlighting. Model behavior controls are tucked behind an expander to keep the default view clean.

## Do's and Don'ts

DO lean into warm undertones—they differentiate Claude from cooler competitors. DON'T use saturated colours that clash with the amber palette. DO keep message cards distinct through subtle background shifts rather than borders. DON'T overload the header.

## Responsive Behavior

Below 768px the conversation panel goes full-width and the top bar collapses. The model selector moves into a slide-up drawer. Code blocks switch to horizontal scroll. At 480px, the token count hides and message actions switch to long-press menus.

## Known Gaps

No publicly documented design system. Typography scale lacks a formal modular increment. No dark/light theme switching. Motion design guidelines are absent. API docs design differs from the claude.ai interface.