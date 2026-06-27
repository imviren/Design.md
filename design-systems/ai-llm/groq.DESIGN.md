---
name: Groq
version: beta
description: >
  AI inference company known for blazing-fast hardware-accelerated LPU technology. Uses a vibrant green-on-black palette signalling speed, energy, and technical innovation.
colors:
  primary: "#00FF7E"
  secondary: "#00CC66"
  accent: "#33FF99"
  background: "#0A0A0A"
  surface: "#141414"
  ink: "#F0F0F0"
  ink-secondary: "#8A8A8A"
  border: "#2A2A2A"
  success: "#00FF7E"
  error: "#FF3355"
typography:
  display-xl:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif"
    fontSize: 76px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif"
    fontSize: 64px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.015em
  display:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif"
    fontSize: 52px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif"
    fontSize: 40px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.005em
  h3:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0
  h4:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: 0
  body-lg:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-sm:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  caption:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  label:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif"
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

Groq's design identity is built around speed. The electric green accent against a black backdrop communicates velocity, efficiency, and technical performance—directly reflecting the company's LPU (Language Processing Unit) value proposition. The aesthetic is unapologetically tech-forward, appealing to developers who care about latency benchmarks.
The interface is minimal, almost Spartan, with the green accent appearing primarily in data visualizations, speed indicators, and interactive states. The chat interface emphasises real-time streaming with visible token generation speed. Performance metrics (tokens per second, time to first token) are displayed prominently.
Groq's brand communicates engineering intensity. There is no softness, no warmth—just raw performance communicated through the starkest possible palette. This honesty is itself a differentiator in a market full of polished abstractions.

## Colors

Green is the singular accent colour, used for brand marks, speed indicators, active states, and data visualizations. The near-black background provides maximum contrast for the bright green. Surface differentiation is minimal—the design embraces flatness. Semantic colours add red for errors only. The green acts as both functional indicator and brand identifier.

## Typography

Inter provides clean, technical readability. The type scale is conventional for a developer tool. Performance metrics use a monospace or tabular-numeric treatment to emphasise the quantitative nature of the product. Body text is dense. Speed benchmarks and latency figures receive prominent typographic emphasis. Code typography uses standard system monospace.

## Layout

Groq's chat interface is a centred column with a distinctive speed display at the top of each response. The API playground uses a single-column layout with configuration expanded inline. The developer dashboard uses a card-based grid for model selection and benchmarking. The layout is intentionally sparse—whitespace communicates speed by reducing visual clutter.

## Components

The speed indicator is the signature component—a live token-per-second counter that updates during streaming responses. Model cards prominently display performance benchmarks (tokens/sec, latency). The API playground has structured parameter controls with real-time streaming preview. Console-style log output for debugging. The benchmark chart component compares models on speed metrics.

## Do's and Don'ts

DO make speed metrics visible and prominent—they're the product's differentiator. DON'T use multiple accent colours that dilute the green brand signal. DO keep the interface minimal to reinforce the speed perception. DON'T add decorative elements that slow perceived loading. DO provide real-time streaming feedback on all generation tasks.

## Responsive Behavior

The centred chat column becomes full-width below 768px. The dashboard card grid reduces from 3 to 2 to 1 columns. Speed indicators switch from horizontal to vertical layout on narrow screens. The API playground collapses parameter controls into an accordion on mobile (<640px).

## Known Gaps

No public design system. The chat and API playground interfaces have different visual languages. Light theme does not exist and would undermine the brand. No accessibility documentation for the green-on-black contrast. The brand identity for enterprise vs developer audiences is not visually distinguished. No motion guidelines.