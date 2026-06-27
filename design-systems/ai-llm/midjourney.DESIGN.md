---
name: Midjourney
version: beta
description: >
  AI image generation platform with a distinctive artistic community culture. Uses a psychedelic purple-and-green palette reflecting its creative, disco-infused brand identity.
colors:
  primary: "#7C3AED"
  secondary: "#6D28D9"
  accent: "#22C55E"
  background: "#0A0A0F"
  surface: "#14141E"
  ink: "#F0E6FF"
  ink-secondary: "#9A8CB4"
  border: "#2A2340"
  success: "#22C55E"
  error: "#EF4444"
typography:
  display-xl:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 80px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 68px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.015em
  display:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 42px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.005em
  h3:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0
  h4:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: 0
  body-lg:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-sm:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 14px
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
    fontSize: 14px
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

Midjourney's visual identity is unmistakably artistic. Born from the Discord era of AI image generation, the brand has evolved into a full web platform while keeping its community-first, creator-oriented soul. The dark purple-and-green palette references the psychedelic, dreamlike quality of Midjourney's image outputs.
The interface is minimal to keep the focus on the visual results. Image grids dominate the layout, with tools for prompting, remixing, and variations arranged as secondary surfaces. The aesthetic is less about productivity and more about exploration and play.
Midjourney's brand has a distinctive cultural vocabulary—'vibe', 'dream', 'explore'—that is reflected in the design language. The interface invites experimentation rather than task completion. The disco ball references in the logo and marketing create a party-like atmosphere that's unique in the serious AI industry.

## Colors

Purple provides the atmospheric foundation while green serves as the energetic accent for interactive elements. The palette is intentionally psychedelic, with higher saturation than most AI brands. Backgrounds have subtle purple undertones. Image generation interfaces are almost entirely dark to make output colours pop. Semantic colours are secondary to the brand palette.

## Typography

Inter provides clean readability for prompt input and description text. The type scale is generous in marketing but compressed in the creation interface. Image style names and parameter labels use a distinctive typographic treatment. The brand logo uses a custom wordmark. Output metadata (aspect ratio, style, version) uses compact labelling consistent with creative tools.

## Layout

The Midjourney web interface centres on a gallery-style image grid. Creation tools are accessible through a sidebar or bottom panel. The Discord-bot origin means many interactions still follow chat patterns—slash commands, parameter flags—which are translated into form controls in the web UI. The gallery view supports both grid and single-image detail modes.

## Components

The prompt input is the primary creation component with parameter chips and style presets. Image cards show the generated output with a contextual toolbar (variations, upscale, remix, reroll). The gallery grid supports infinite scroll with lazy loading. The remix panel shows side-by-side comparisons. Community showcase cards include prompt reveal and like buttons.

## Do's and Don'ts

DO keep the focus on image output—the UI should frame but not compete with results. DON'T make the interface feel like a productivity tool—Midjourney is for exploration. DO use the green accent for creation-oriented actions. DON'T overcomplicate the prompt input—simplicity encourages experimentation. DO embrace the community culture in microcopy.

## Responsive Behavior

The image grid adapts from 4 columns on desktop to 2 on tablet to 1 on mobile. Creation tools shift from sidebar to bottom sheet below 768px. The prompt input expands to full width on mobile. The single-image detail view switches from side-panel info to stacked layout on small screens.

## Known Gaps

No public design system. The web interface and Discord bot have fundamentally different UX patterns that can confuse users. The gallery, creation, and community sections feel like different products. No light theme. No motion design specifications. Accessibility for colour vision deficiency is not addressed by the purple-green palette.