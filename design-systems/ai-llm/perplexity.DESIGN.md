---
name: Perplexity AI
version: beta
description: >
  AI-powered answer engine with a research-oriented interface. Uses a bold orange-and-black palette that signals speed and precision.
colors:
  primary: "#FF6B35"
  secondary: "#E55A28"
  accent: "#FF8C5A"
  background: "#1A1A1A"
  surface: "#242424"
  ink: "#F5F5F5"
  ink-secondary: "#A0A0A0"
  border: "#333333"
  success: "#10B981"
  error: "#EF4444"
typography:
  display-xl:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
    fontSize: 76px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
    fontSize: 62px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.015em
  display:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
    fontSize: 50px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
    fontSize: 38px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
    fontSize: 30px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.005em
  h3:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0
  h4:
    fontFamily: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
    fontSize: 20px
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

Perplexity's visual identity is built around the metaphor of illumination—the orange accent suggests a lightbulb moment, research, and discovery. The interface positions itself as a knowledge tool rather than a conversational partner, with a strong emphasis on source citations and follow-up inquiries.
The dark theme is a clean near-black with orange as the exclusive accent colour. The layout is more structured than typical chat interfaces: queries and responses are framed by source panels and related questions. Perplexity pioneered the AI answer engine format with inline citations rendered as numbered links.
The brand aesthetic is direct and opinionated—the orange is bold and unapologetic. Perplexity communicates speed and intelligence through its design, with a focus on getting users to answers quickly rather than engaging in lengthy dialogue.

## Colors

Orange is the sole accent colour, applied consistently to search bars, buttons, links, and active states. The near-black background provides maximum contrast for the orange prominence. Surface greys are clean and neutral—no warm or cool tinting. Semantic colours are conventional (green success, red error). The orange is never used for body text, only for interactive and brand elements.

## Typography

Perplexity uses a system font stack optimised for cross-platform readability. Body text is standard 16px with comfortable line-height for extended reading of answer content. Source citations are rendered as superscript numbered links in the primary orange. Headings are heavier and used to structure answer sections. Search results use a compressed type scale.

## Layout

The layout is three-zone: a search bar at the top, conversation history on the left (collapsible), and the answer surface as the main panel. Answers include a source sidebar for larger screens. Related questions appear at the bottom of each answer in a card grid. The search bar is proportionally larger than competitors—reflecting Perplexity's search-first orientation.

## Components

The search bar is the hero component—large, centred, with integrated media type toggles (text, video, image). Source citations are rendered as inline numbered links with hover preview cards. The answer surface includes a collapsible sources panel, related questions grid, and sharing actions. The library component saves threaded research collections.

## Do's and Don'ts

DO make the search bar the dominant interface element. DON'T hide sources—transparency is Perplexity's value proposition. DO use the orange accent for all interactive states. DON'T let answer surfaces become cluttered—sources should be accessible but not dominant. DO maintain the knowledge-tool framing rather than chat framing.

## Responsive Behavior

At 1024px the source panel moves from side to bottom position. At 768px the history panel becomes a drawer. At 480px the search bar reduces in size and media toggles become icons. The related questions grid goes from four columns to two columns to single stack as viewport shrinks.

## Known Gaps

No public design system. The Pro and free tiers have visual differences that aren't systematically documented. Mobile and web experiences have different navigation patterns. No light theme alternative. No animation or transition specifications. The source citation system breaks down on very long answers.