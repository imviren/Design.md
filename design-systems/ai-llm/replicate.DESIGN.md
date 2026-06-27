---
name: Replicate
version: beta
description: >
  Cloud platform for running and fine-tuning open-source AI models via API. Uses a stark black-and-white palette with a vibrant pink accent mirroring its developer-focused, creative positioning.
colors:
  primary: "#D5006D"
  secondary: "#B0005C"
  accent: "#FF4081"
  background: "#0D0D0D"
  surface: "#1A1A1A"
  ink: "#FFFFFF"
  ink-secondary: "#888888"
  border: "#2E2E2E"
  success: "#00C853"
  error: "#FF1744"
typography:
  display-xl:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
    fontSize: 60px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.015em
  display:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.005em
  h3:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0
  h4:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: 0
  body-lg:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-sm:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  caption:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  label:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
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

Replicate's design is brutally minimal: black, white, and hot pink. This stark palette reflects the company's positioning as a no-fuss infrastructure provider for AI models. Unlike consumer AI brands that wrap their technology in warm, approachable interfaces, Replicate presents itself as a developer tool—clean, fast, and uncompromising.
The pink accent is deliberately jarring against the monochrome canvas, functioning as a visual exclamation mark for interactive elements. The interface is information-dense, with model cards, code snippets, and API responses competing for attention in a structured grid.
Replicate's brand communicates raw creative energy. The pink suggests artistic communities (think Glitch, Dribbble, or early web cultures) while the black-and-white foundation maintains technical seriousness. It's a design that appeals to developers who also consider themselves creators.

## Colors

The palette is intentionally restricted: black background, white text, pink for interaction. This extreme simplicity creates a strong brand recall. Pink is reserved exclusively for interactive elements, links, and brand marks. Surface differentiation is achieved through subtle grey shades rather than coloured backgrounds. Error and success states introduce red and green but are desaturated to not compete with the pink brand accent.

## Typography

Replicate uses a system font stack—appropriate for a developer tool where loading performance matters. The type scale is utilitarian with minimal heading hierarchy. Code typography uses the system monospace stack for API responses. Body text is dense and compact. Model names use a monospace treatment. The type communicates engineering precision over editorial flourish.

## Layout

The Replicate dashboard is grid-based with model cards arranged in a responsive gallery. Each card shows a model thumbnail, name, owner, and runtime badge. The API playground uses a two-panel layout: configuration on the left, results on the right. The explore page uses a masonry-like grid optimised for visual model outputs (images, video).

## Components

Model cards are the primary component—compact thumbnails with overlay information. The code snippet component includes language tabs (Python, JavaScript, cURL) and a one-click copy button. The API playground has structured parameter inputs with real-time preview. The model detail page includes an interactive demo, code examples, and usage statistics.

## Do's and Don'ts

DO embrace the minimal palette—it's the brand identity. DON'T introduce additional colours beyond pink, black, white, and grey. DO use pink consistently for all interactive elements. DON'T create complex visual hierarchy—developer tools benefit from flat information density. DO prioritise performance and loading speed in component design. DON'T use decorative illustrations or gradients.

## Responsive Behavior

The model card grid resizes from 4 columns on desktop to 2 on tablet to 1 on mobile. The API playground two-column layout stacks at 900px. Code snippets gain a horizontal scroll on narrow viewports. The explore page masonry layout switches to a single-column list below 600px. Navigation collapses from horizontal to hamburger at 768px.

## Known Gaps

No published design system. The pink-on-black colour combination poses accessibility challenges at small sizes. Light theme does not exist. The developer API docs and the main website have different visual styles. No motion design guidelines. The brand identity between Replicate and open-source models hosted on the platform is unclear.