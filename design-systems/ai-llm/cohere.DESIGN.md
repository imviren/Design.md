---
name: Cohere
version: beta
description: >
  Enterprise-focused AI platform specialising in retrieval-augmented generation and embedding models. Its design uses a teal-and-blue palette conveying trust and technical sophistication.
colors:
  primary: "#395F6B"
  secondary: "#2C4D57"
  accent: "#5BC0BE"
  background: "#0F171A"
  surface: "#1A2529"
  ink: "#E2E8F0"
  ink-secondary: "#8FA3AD"
  border: "#2A3A40"
  success: "#3ECF8E"
  error: "#EF4444"
typography:
  display-xl:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif"
    fontSize: 60px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.015em
  display:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.005em
  h3:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0
  h4:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: 0
  body-lg:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-sm:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  caption:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  label:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif"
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

Cohere's design language reflects its enterprise positioning: trustworthy, understated, and technically precise. The teal-and-blue palette evokes depth and reliability—appropriate for a company selling AI infrastructure to businesses rather than consumers. The aesthetic is closer to a cloud platform than a chat product.
The interface prioritises clarity for technical users. Dashboards, API playgrounds, and documentation surfaces use clean grids with ample whitespace. The product suite includes Coral (chat), Command (generation), and Embed (retrieval)—each with slightly different interfaces but united by the same visual language.
Cohere's brand avoids the hype and mystique common in AI marketing. The design is pragmatic and functional: tools for engineers to build better search, classification, and generation systems. There's an almost Scandinavian restraint to the visual choices.

## Colors

Teal serves as both primary brand colour and interactive accent. The palette is intentionally low-saturation for enterprise contexts where screens are viewed for long periods. Backgrounds are deep blue-greys. The accent teal provides clear interactive signals without the urgency of yellow or orange. Semantic colours are muted to match the subdued overall palette.

## Typography

Cohere uses a system font stack for maximum cross-platform reliability in enterprise environments. Body text is slightly smaller (15px) to accommodate information-dense dashboards. Line-height is generous for readability during extended use. Code typography uses system monospace with language-appropriate syntax highlighting. Headings use a heavier weight for clear hierarchy.

## Layout

The Cohere dashboard uses a left-aligned navigation rail with a content area that adapts to the active section. The Coral chat interface uses a centred column but with a wider maximum width than consumer chat—accommodating structured data responses. API documentation uses a three-column layout: navigation, content, and code samples.

## Components



## Do's and Don'ts

DO maintain the low-saturation palette for enterprise comfort. DON'T make the interface feel playful or consumer-oriented. DO use cards with clear elevation for structured data outputs. DON'T crowd the dashboard with unnecessary metrics. DO provide clear API response visualization. DON'T use bright accent colours that fatigue the eyes.

## Responsive Behavior

The dashboard navigation collapses from a rail to a hamburger menu at 1024px. The API documentation three-column layout becomes two-column at 900px and single-column at 640px. Chat surfaces go full-width on mobile. Data tables switch to horizontal scroll or card view on small screens.

## Known Gaps

No publicly documented design system. The consumer Coral chat and developer dashboard have inconsistent interaction patterns. No dark/light theme documentation. Motion design is minimal and not specified as a system. Component demos in the API docs are not responsive.