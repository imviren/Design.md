---
name: Lovable
version: beta
description: >
  Lovable is an AI-powered web app builder with a warm, approachable design using a coral-pink brand color and friendly, human-centered visuals.
colors:
  primary: "#FF6B6B"
  secondary: "#2D2D3F"
  accent: "#FF6B6B"
  background: "#FFFFFF"
  surface: "#F8F7FA"
  ink: "#2D2D3F"
  ink-secondary: "#7C7C8F"
  border: "#E8E7ED"
  success: "#22C55E"
  error: "#FF4757"
  warning: "#FFA502"
  info: "#5352ED"
  dark-bg: "#1A1A2E"
  dark-surface: "#25253D"
  dark-ink: "#F0F0F5"
  dark-ink-secondary: "#9494AA"
  dark-border: "#353555"
typography:
  display-xl:
    fontFamily: "Inter"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.03em
  display-lg:
    fontFamily: "Inter"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.025em
  display-md:
    fontFamily: "Inter"
    fontSize: 30px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.02em
  display-sm:
    fontFamily: "Inter"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: -0.015em
  text-xl:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  text-lg:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  text-base:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  text-sm:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-xs:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0em
  mono:
    fontFamily: "JetBrains Mono, monospace"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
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
  xs: 4px
  sm: 6px
  md: 8px
  lg: 12px
  xl: 16px
  full: 9999px
---

## Overview

Lovable (formerly GPT Engineer) brings an AI-first approach to web app creation, and its design language reflects this with a warm, approachable aesthetic. The coral-pink brand color (#FF6B6B) is friendly and energetic, signaling creativity rather than technical coldness. The design is intentionally human-centered, with rounded corners, soft shadows, and conversational UI patterns throughout.

The product interface is centered around the AI chat interaction. Users describe what they want to build in natural language, and the app is generated in real-time. The chat UI uses message bubbles with clear user/assistant distinction, typing indicators, and the signature Lovable pink accent on AI messages. The generated preview appears alongside the chat, updating as the conversation progresses.

The marketing site uses warm gradients (pink to purple), friendly illustrations featuring diverse characters, and approachable copy. The design targets a broad audience — not just developers but designers, founders, and product builders — so the visual language avoids technical intimidation in favor of warmth and possibility.

## Colors

The pink-coral palette is warm and distinctive. Dark mode uses complementary purples.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Brand, AI messages, CTAs |
| Secondary | {secondary} | Text, dark elements |
| Background | {background} | Marketing, light UI |
| Surface | {surface} | Cards, chat backgrounds |
| Ink | {ink} | Primary text |
| Border | {border} | Input borders, dividers |
| Dark BG | {dark-bg} | Dark mode app |

## Typography

Inter is the single typeface across all surfaces. The scale is generous for marketing (56px hero) and compact for the product UI (14-15px body). The AI chat uses 15px messages with 1.6 line-height.

Code blocks use JetBrains Mono at 14px. Generated code previews within the chat are syntax-highlighted with a dark background.

## Layout

The product uses a split-panel layout: the AI chat on the left (400px fixed) and the live preview on the right. The chat panel is scrollable with message history. The preview renders the generated app in an iframe, updating as changes are made.

The marketing site uses a centered layout with full-width sections. The hero typically features an animated preview of the product in action. Feature sections use alternating image-text layouts with a consistent gradient background treatment.

## Components

Chat messages use {rounded} lg (12px) for AI messages, {rounded} xl (16px) for user messages. AI messages have a {primary} pink left-border indicator. Each message shows a small avatar and timestamp.

The preview panel is a full-height iframe with a device frame overlay showing viewport size. A toolbar above the preview allows switching between desktop, tablet, and mobile views.

Buttons use {primary} pink fill with white text. Button height is 44px with {rounded} lg (12px) — slightly more rounded than most SaaS. The pink is also used for the "Generate" button, loading spinners, and progress indicators.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Use the coral-pink as the primary brand color | Use cold blues or grays as primary |
| Keep the AI chat central to the experience | Hide the chat behind menus |
| Make the interface feel warm and approachable | Use sterile, corporate design patterns |
| Show live preview alongside the chat | Separate chat and preview into different views |
| Use friendly illustrations and human imagery | Use abstract geometric shapes only |

## Responsive Behavior

Below 1024px the chat panel becomes a bottom drawer with the preview taking full height. Below 768px the chat takes full screen with the preview accessible via a toggle. Marketing site collapses to single-column. Touch targets are 44px minimum throughout.

## Known Gaps

Lovable's design is rapidly evolving. The exact pink (#FF6B6B) may differ in the product vs marketing. Illustration style guidelines are not captured. The AI response streaming UI pattern is not detailed. Some UI components may have changed since capture.