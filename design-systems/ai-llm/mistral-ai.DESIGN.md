---
name: Mistral AI
version: beta
description: >
  European AI company known for efficient open-weight language models. Its design uses a bold yellow-and-blue palette reflecting the brand's French origins and technical precision.
colors:
  primary: "#0066FF"
  secondary: "#0044CC"
  accent: "#FFCD00"
  background: "#0A0E1A"
  surface: "#141829"
  ink: "#EAECF0"
  ink-secondary: "#8A8FA0"
  border: "#2A2E3D"
  success: "#00CC88"
  error: "#FF3355"
typography:
  display-xl:
    fontFamily: "Mistral Sans, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 78px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Mistral Sans, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 64px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.015em
  display:
    fontFamily: "Mistral Sans, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 50px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Mistral Sans, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 38px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Mistral Sans, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 30px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.005em
  h3:
    fontFamily: "Mistral Sans, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0
  h4:
    fontFamily: "Mistral Sans, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: 0
  body-lg:
    fontFamily: "Mistral Sans, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body:
    fontFamily: "Mistral Sans, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-sm:
    fontFamily: "Mistral Sans, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  caption:
    fontFamily: "Mistral Sans, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  label:
    fontFamily: "Mistral Sans, -apple-system, BlinkMacSystemFont, sans-serif"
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

Mistral AI's visual identity combines French sophistication with AI technical edge. The signature yellow-and-blue palette—drawn from the French tricolor—sets it apart from the sea of green-and-purple AI brands. Mistral's design language is deliberately European: restrained, typographically refined, and less overtly commercial than American competitors.
The dark theme uses deep navy-toned backgrounds rather than neutral greys, giving the interface a distinct maritime character. Yellow serves as a high-energy accent for calls to action and active states, while blue provides stability for chrome and navigation.
Mistral's brand communicates technical excellence without theatrics. The interfaces are clean and developer-oriented, with a focus on code readability and API clarity. There is an underlying sense of precision—every pixel has a purpose.

## Colors

Blue anchors the interface as the primary structural colour. Yellow is the high-voltage accent reserved for interactive elements, brand marks, and attention-seeking signals. The deep navy background creates a distinct atmosphere. Semantic colours are desaturated to maintain the sophisticated palette. The yellow is never used for text—only for interactive and decorative elements.

## Typography

Mistral Sans (or its system fallback) has slightly condensed proportions suited to code-heavy interfaces. The type scale is conservative—Mistral avoids oversized display text even in marketing. Code blocks use a dedicated monospace face with high colour contrast. Body line-height is generous to improve readability in technical documentation and chat.

## Layout

The Mistral interface uses a compact layout optimised for developer workflows. The conversation panel is narrower (~640px) than consumer AI products. Side panels for model configuration, API keys, and usage metrics are always accessible. The layout prioritises information density over whitespace, reflecting the developer audience.

## Components

Model selector is a dropdown with version numbers and parameter counts prominently displayed. Code blocks include token count, model attribution, and one-click copy. The API playground component has structured input fields for parameters (temperature, top-p, max tokens). Chat messages show token usage per response. Documentation components use a split-panel layout.

## Do's and Don'ts

DO use the yellow accent sparingly—it's powerful. DON'T let the navy background make the interface feel cold—balance with warm accent. DO optimise for code readability with proper syntax highlighting. DON'T add consumer-oriented features like avatars or emoji reactions. DO surface technical details (model, tokens, latency) transparently.

## Responsive Behavior

Desktop-first design with responsive behaviour at 1024px and 768px. The split-panel documentation layout collapses to stacked on tablet. Code blocks switch to horizontal scroll below 600px. The API playground moves parameter controls into a collapsible sidebar on mobile.

## Known Gaps

No public design system documentation. The developer and consumer experiences use different visual languages. Light theme is not publicly available. The yellow-on-blue colour combination can fail accessibility contrast checks at small sizes. No motion design guidelines documented.