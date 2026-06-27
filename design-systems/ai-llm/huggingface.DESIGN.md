---
name: Hugging Face
version: beta
description: >
  The leading open-source AI community and model hub. Uses a cheerful yellow-and-blue palette reflecting its friendly, community-driven character.
colors:
  primary: "#FFD21E"
  secondary: "#FFC107"
  accent: "#FFE066"
  background: "#1A1D23"
  surface: "#242830"
  ink: "#F0F0F0"
  ink-secondary: "#8B8FA0"
  border: "#2D323B"
  success: "#34D399"
  error: "#F87171"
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
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-sm:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  caption:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
    fontSize: 11px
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

Hugging Face stands apart from the AI industry's serious branding with a genuinely playful visual identity. The bright yellow—unusual for enterprise software—signals approachability and community spirit. The face emoji logo reinforces the human-centered, friendly character that has made Hugging Face the central hub for open-source AI.
The interface balances community features (model sharing, discussions, spaces) with technical infrastructure (model cards, inference APIs, training dashboards). The yellow accent unifies these diverse surfaces, appearing in navigation, buttons, and badges. The design is information-dense—model hubs, leaderboards, and documentation coexist in a busy but organised layout.
Hugging Face's brand thrives on contrast: serious technical infrastructure wrapped in a playful, approachable package. The yellow is a strategic choice—it makes the platform instantly recognisable in a sea of blue-and-green tech brands.

## Colors

Yellow is the signature brand colour, used prominently for the logo, primary buttons, navigation accents, and badges. The dark theme uses blue-grey backgrounds that complement rather than compete with the warm yellow. Surface cards have subtle borders with hover elevation. Yellow is never used for body text—only for interactive and brand elements. The palette feels energetic but not aggressive.

## Typography

System font stack ensures fast loading and native readability. Body text is 15px for information density on model hub pages. Code typography uses system monospace with inline syntax highlighting. Model names, dataset IDs, and technical identifiers use a monospace or code-styled treatment. The type scale is conventional for a documentation-heavy platform.

## Layout

The Hugging Face hub uses a familiar two-column layout: a left sidebar for navigation and a main content area. Model and dataset pages have a structured layout: header with metadata, tabs for overview/usage/files, and sidebars for related resources. Spaces (deployed apps) get a full-width viewer. The layout prioritises scanning and navigation over reading immersion.

## Components

Model cards include tags, download counts, library badges, and a 'use this model' button. The Spaces viewer embeds live demos with a full-screen mode. The inference widget provides an inline playground for testing models. Code snippet components support multiple frameworks (PyTorch, TensorFlow, Transformers). Discussion threads use a standard forum layout.

## Do's and Don'ts

DO use yellow confidently—it's the brand's strongest asset. DON'T let the interface feel purely technical—maintain personality through microcopy and emoji. DO make model cards scannable with consistent metadata layout. DON'T bury the 'use this model' action. DO maintain the community feel alongside the technical infrastructure.

## Responsive Behavior

At 1024px the sidebar collapses to icons and then to a hamburger menu. Model card grids reduce from 4 to 2 columns at 768px. Spaces viewer switches to responsive scaling. At 480px the tabs layout becomes a horizontal scroll or dropdown. The inference widget adapts to mobile touch input.

## Known Gaps

No formal published design system. The website, Spaces, and documentation have inconsistent component behaviours. Yellow accessibility on dark backgrounds can fail WCAG contrast at small sizes. The brand identity is fragmented between 'hub' and 'enterprise' product lines. No light theme specification.