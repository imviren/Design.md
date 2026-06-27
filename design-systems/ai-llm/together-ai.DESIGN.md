---
name: Together AI
version: beta
description: >
  Cloud platform for training and serving open-source AI models. Uses a deep indigo palette that conveys technical sophistication and reliability.
colors:
  primary: "#6366F1"
  secondary: "#4F46E5"
  accent: "#818CF8"
  background: "#0B0D17"
  surface: "#151729"
  ink: "#E2E4F0"
  ink-secondary: "#888DAB"
  border: "#262A40"
  success: "#22C55E"
  error: "#EF4444"
typography:
  display-xl:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 74px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 60px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.015em
  display:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 38px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 30px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.005em
  h3:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0
  h4:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 20px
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

Together AI's design language is refined and understated—a deliberate departure from the hype-heavy visual culture of AI. The indigo palette conveys depth and reliability, appropriate for a company providing infrastructure for serious AI development. The aesthetic is closer to a cloud platform like AWS or GCP than a consumer AI product.
The interface centres on the API playground and model explorer, with a developer-first layout that prioritises code, configuration, and metrics over marketing copy. Cards, tables, and parameter controls dominate. The design favours information density over whitespace, reflecting the technical audience.
Together AI's brand communicates seriousness without stuffiness. The indigo is vibrant enough to be memorable but restrained enough for enterprise comfort. The overall impression is of a company that takes AI infrastructure seriously.

## Colors

Indigo serves as both brand identifier and interactive accent. The dark theme uses deep navy backgrounds. Surface cards have subtle indigo undertones. The accent indigo-light provides readable contrast for links and active states. Semantic colours are conventional but desaturated to match the restrained palette. Gradients are not used—the brand prefers flat, clean colour application.

## Typography

Inter provides clean, neutral readability suitable for technical interfaces. The type scale is conventional with a slight compression for dashboard density. Code blocks use a monospace stack with language-agnostic syntax highlighting. Parameter labels and data headers use a heavier weight for clear hierarchy. Display sizes are used only in marketing contexts.

## Layout

The Together AI dashboard uses a top-level navigation bar with a content grid below. The API playground uses a two-column layout: parameters and configuration on the left, results preview on the right. Model cards are compact with name, description, and performance badges. Documentation uses a three-column layout similar to Stripe or Vercel.

## Components

Model cards display rapid inference badges, context window size, and pricing per token. The API playground has structured parameter inputs (temperature, max tokens, top-p) with real-time response preview. The chat completion interface shows streaming responses with timing metrics. Cost estimator components are embedded throughout. Documentation code samples have language tabs.

## Do's and Don'ts

DO maintain developer-focused information density. DON'T add consumer-oriented UI patterns. DO provide clear pricing and performance metrics on every model card. DON'T use the indigo for decorative purposes—it should signal interactivity. DO make the API playground the hero experience. DON'T oversimplify technical configuration options.

## Responsive Behavior

At 1024px the dashboard navigation collapses to a sidebar or hamburger. The API playground two-column layout stacks at 768px. Model card grids reduce columns. Documentation three-column layout degrades to two-column at 900px and single-column at 640px. The chat interface goes full-width on mobile.

## Known Gaps

No public design system. The primary website, dashboard, and documentation use inconsistent component styling. No light theme. The chat and playground experiences feel like different products. No motion design specifications. Loading and error states are not systematically documented.