---
name: ElevenLabs
version: beta
description: >
  AI voice synthesis platform with a dark cinematic UI. Uses a dramatic purple-to-black gradient palette reflecting its focus on audio and narrative.
colors:
  primary: "#8257E6"
  secondary: "#6B3FA0"
  accent: "#A78BFA"
  background: "#0A0A0F"
  surface: "#14141F"
  ink: "#ECECF1"
  ink-secondary: "#8B8B9E"
  border: "#2A2A3E"
  success: "#22C55E"
  error: "#EF4444"
typography:
  display-xl:
    fontFamily: "ABC Whyte, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 80px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "ABC Whyte, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 68px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.015em
  display:
    fontFamily: "ABC Whyte, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "ABC Whyte, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 42px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "ABC Whyte, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.005em
  h3:
    fontFamily: "ABC Whyte, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0
  h4:
    fontFamily: "ABC Whyte, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: 0
  body-lg:
    fontFamily: "ABC Whyte, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body:
    fontFamily: "ABC Whyte, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-sm:
    fontFamily: "ABC Whyte, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  caption:
    fontFamily: "ABC Whyte, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  label:
    fontFamily: "ABC Whyte, -apple-system, BlinkMacSystemFont, sans-serif"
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

ElevenLabs crafts one of the most distinctive visual identities in AI: a dark, moody, cinematic aesthetic that mirrors the emotional quality of voice. The deep purple-to-black backgrounds evoke studio lighting and stage drama, setting the stage for a product that generates human-quality speech and sound effects.
The interface treats audio as a visual element—waveforms, play buttons, and audio cards are primary UI components ratherafter than text. The design feels luxurious and premium, with generous spacing, subtle glassmorphism, and smooth transitions that suggest high production value.
ElevenLabs' brand communicates artistry and technical sophistication simultaneously. The purple palette carries creative connotations while the clean typography and layout maintain professional credibility. Sound effects generation and voice design tools share the same dramatic visual language, creating a cohesive ecosystem.

## Colors

Purple is the hero colour, used for branding, active states, and creative signals. The background shifts from near-black to subtle purple-black, creating depth without distraction. Glassmorphism effects (backdrop blur, semi-transparency) add a premium surface layer. Semantic colours are saturated for clarity against the dark background. The purple gradient is used boldly in marketing and sparingly in-product.

## Typography

ABC Whyte provides a contemporary, creative-adjacent typeface that matches the brand's artistic positioning. Display sizes are generous—ElevenLabs uses larger headings than most AI tools, supporting the cinematic feel. Body text is conventional. Voice-style names use an expressive typographic treatment. Waveforms and audio visualizations are treated as typographic elements in the layout.

## Layout

The ElevenLabs interface uses asymmetrical layouts with visual interest—audio cards float on the surface with shadow depth. The voice library uses a card-based grid with large waveform previews. The text-to-speech interface centres on a composition area with voice selection, text input, and audio preview arranged in a task-oriented flow. The design embraces empty space as a premium signal.

## Components

The audio player component is the signature UI element—a stylised waveform with playback controls, timestamps, and download options. Voice cards include a preview play button, voice characteristic tags, and a favourite heart. The text-to-speech editor has a multi-line input with SSML tag support and real-time character count. Sound effect generation uses a prompt input with category filters.

## Do's and Don'ts

DO maintain the cinematic dark aesthetic—it's the brand's strongest differentiator. DON'T use bright, flat colours that break the mood. DO treat audio waveforms as visual design elements. DON'T overuse glassmorphism—apply selectively for premium surfaces. DO use generous spacing to reinforce the premium positioning. DON'T make the interface feel technical or developer-focused.

## Responsive Behavior

At 1024px the multi-panel layout collapses from side-by-side to stacked. The voice library card grid reduces columns from four to two. At 768px the audio editor becomes a single-column form. The waveform component scales proportionally. At 480px voice cards become full-width and audio controls simplify.

## Known Gaps

No public design system. Light theme is absent and would fundamentally change the brand character. The marketing site and product UI use different design languages. No accessibility documentation for the cinematic colour contrast. Responsive behaviour is inconsistent between the sound effects and voice products.