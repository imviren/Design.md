---
name: Ideogram
version: beta
description: >
  AI image generation platform excelling at text rendering within images. Uses a distinctive red-and-black palette that stands apart from the purple/green/blue AI norm.
colors:
  primary: "#EF4444"
  secondary: "#DC2626"
  accent: "#F87171"
  background: "#0A0A0A"
  surface: "#161616"
  ink: "#F5F5F5"
  ink-secondary: "#9E9E9E"
  border: "#2E2E2E"
  success: "#22C55E"
  error: "#EF4444"
typography:
  display-xl:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 78px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 64px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.015em
  display:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 52px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 40px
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

Ideogram makes a bold visual statement with its red-and-black palette—an intentionally provocative choice in an AI industry dominated by cool blues and purples. The red communicates passion, creativity, and confidence, aligning with the brand's focus on design quality and text generation accuracy.
The interface is gallery-first, with generated images displayed in a clean, Pinterest-inspired grid. Creation tools are accessible but not dominant—Ideogram positions itself as a platform for discovering and sharing AI-generated design as much as creating it.
The brand has a distinctly design-oriented character. The red palette suggests editorial and advertising contexts—appropriate for a tool that excels at generating images with embedded text for marketing and social media use. The aesthetic is confident, even brash.

## Colors

Red is the unmistakable brand signal, used for the logo, buttons, and active states. The near-black background provides maximum drama for the red accent. Surfaces are clean neutral greys. The red variant palette provides hover and pressed states. Success and error colours are de-emphasised to not compete with the brand red. The palette is deliberately polarising.

## Typography

Inter provides clean, modern readability. The type scale is conventional for a creative tool. Display sizes in marketing use the red accent to dramatic effect. Image prompt display uses a distinct typographic treatment. Generated text within images is the product focus, so the UI typography steps back to let image content speak.

## Layout

The Ideogram gallery uses a responsive grid with square or slightly vertical card proportions. Creation is accessed through a floating action button or top bar. The single-image view shows the result with prompt, settings, and remix options. The explore page uses a Pinterest-style masonry layout. User profiles use a grid portfolio layout.

## Components

Image cards include prompt reveal, like, remix, and download actions on hover. The prompt input has a style selector (with text rendering mode prominent), aspect ratio picker, and generate button. The remix panel shows the original and new output side-by-side. Magic prompt (auto-enhance) is a toggle component. The text rendering badge indicates successful text generation.

## Do's and Don'ts

DO use the red accent confidently—it's the brand differentiator. DON'T overuse red to the point of visual fatigue. DO make the gallery the hero—images are the product. DON'T let creation tools dominate the browsing experience. DO highlight text-rendering accuracy as a feature. DON'T use the red palette in a way that suggests error or danger.

## Responsive Behavior

The gallery grid adapts from 4 columns to 2 to 1. Creation panels shift from sidebar to modal on mobile. The single-image view stacks information below the image on narrow screens. The prompt input expands to full width. Touch targets increase for mobile creation flows.

## Known Gaps

No public design system. The gallery and creation experiences have different design quality. Red as a primary brand colour can create subconscious alarm responses. No light theme. No motion design specifications. The web and hypothetical native apps are not documented. Accessibility for red-green colour blindness needs attention.