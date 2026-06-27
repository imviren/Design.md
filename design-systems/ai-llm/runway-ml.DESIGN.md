---
name: Runway ML
version: beta
description: >
  Creative AI platform for video, image, and 3D generation. Uses a vibrant futuristic purple aesthetic reflecting its position at the intersection of AI and filmmaking.
colors:
  primary: "#7C3AED"
  secondary: "#6D28D9"
  accent: "#A78BFA"
  background: "#09090B"
  surface: "#18181B"
  ink: "#FAFAFA"
  ink-secondary: "#A1A1AA"
  border: "#27272A"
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
    fontSize: 32px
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

Runway's visual identity is shaped by the film industry context. The deep purple palette evokes creativity, futurism, and cinematic night scenes. The interface is designed around a timeline-based video editor aesthetic—layers, keyframes, and preview windows are the primary visual language rather than chat bubbles.
The product is a professional creative tool, and the interface reflects that with more complexity than consumer AI apps. Panels for model selection, parameter adjustment, and output preview coexist in a workspace-style layout. The aesthetic is functional but dramatic—a production studio for AI filmmaking.
Runway's brand communicates that AI is a new creative medium, not just a productivity tool. The visual language borrows from both traditional video editing software (timelines, bins, previews) and futuristic sci-fi interfaces (glowing accents, dark backgrounds).

## Colors

Purple is the unmistakable brand signal—used for chrome, active states, and the logo. Backgrounds are near-black with subtle blue-purple undertones. Surface cards use layered transparency to create depth. The accent purple-lighter provides readable contrast for links and highlights. Green success and red error are standard but muted to maintain the dramatic palette. Gradient treatments are used sparingly for emphasis.

## Typography

Inter provides excellent legibility at small sizes for information-dense creative tools. The type scale supports both editorial headings (in marketing) and compact UI labels (in the editor). Monospace is used for technical parameters and code-like model configuration. Display sizes appear in marketing and splash screens but not in the editor workspace.

## Layout

The Runway editor is a multi-panel workspace: timeline at the bottom, preview centre, tool panels on the right, and layer list on the left. This complex layout follows video editing conventions rather than web standards. The app is full-screen and immersive. Marketing pages use a more conventional centred layout with large product showcases.

## Components

The timeline is the core component—track-based with clip segments, keyframe markers, and scrub controls. Model cards show preview thumbnails with one-click apply. The preview window supports real-time playback of generated content. Prompt input includes negative prompt, seed, and parameter controls. Export dialogs offer format, resolution, and quality options.

## Do's and Don'ts

DO design for the professional creative user—the interface should feel powerful, not simplified. DON'T use chat-based interaction patterns. DO follow video editing software conventions for timeline and playback controls. DON'T make the interface feel like a web form—it's a creative workspace. DO use keyboard shortcuts as first-class interaction.

## Responsive Behavior

The editor workspace does not responsively resize for mobile—it's a desktop-only experience. The marketing site uses standard responsive breakpoints. The model browser and asset library adapt from grid to list view at 1024px. Preview panels collapse to overlay on smaller laptop screens (1366px).

## Known Gaps

No public design system. The editor and marketing site use different design languages. Mobile version is absent. Accessibility for low-vision users is challenging with the dark dramatic palette. The undo/redo system is not visually documented. No consistent loading state pattern across the product.