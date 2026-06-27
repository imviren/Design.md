---
name: ChatGPT / OpenAI
version: beta
description: >
  The conversational AI interface that popularized large language models. Known for its minimalist dark UI and signature green accent.
colors:
  primary: "#10A37F"
  secondary: "#1A7F64"
  accent: "#19C37D"
  background: "#212121"
  surface: "#343541"
  ink: "#ECECF1"
  ink-secondary: "#ACACBE"
  border: "#4A4A5A"
  success: "#19C37D"
  error: "#EF4146"
typography:
  display-xl:
    fontFamily: "OpenAI Sans, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "OpenAI Sans, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 60px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.015em
  display:
    fontFamily: "OpenAI Sans, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "OpenAI Sans, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "OpenAI Sans, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 30px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.005em
  h3:
    fontFamily: "OpenAI Sans, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0
  h4:
    fontFamily: "OpenAI Sans, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: 0
  body-lg:
    fontFamily: "OpenAI Sans, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body:
    fontFamily: "OpenAI Sans, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  body-sm:
    fontFamily: "OpenAI Sans, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  caption:
    fontFamily: "OpenAI Sans, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0
  label:
    fontFamily: "OpenAI Sans, -apple-system, BlinkMacSystemFont, sans-serif"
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

ChatGPT's visual identity is defined by radical simplicity. The interface strips away everything non-essential, presenting a single text input as the primary interaction point. The signature green accent provides the only chromatic relief against a dark grey canvas, creating a focused environment that keeps attention on the conversation.
The design language prioritizes readability and friction-free interaction. Messages flow vertically in alternating alignment, with the model's responses rendered on subtly tinted surface cards. The overall effect is one of calm utility—a tool that gets out of the way rather than announcing itself.
OpenAI's recent design evolution has introduced a more sophisticated type system and refined spacing, moving from a utilitarian prototype feel toward a polished product identity. The brand communicates intelligence through restraint, letting the quality of the AI responses speak louder than the UI that frames them.

## Colors

The palette is deliberately restrained. The primary green is used sparingly—for the send button, online indicator, and brand marks. Surface colours differentiate user messages (no background) from assistant messages (grey card), establishing clear information hierarchy without relying on heavy borders. Error states use a clean red with no gradient or embellishment.

## Typography

OpenAI Sans, a custom geometric typeface, carries the brand's minimalist ethos. Generous body line-height (1.5) ensures readability for multi-turn conversations. The type scale is compressed relative to traditional web design—headings appear infrequently. Code blocks use a monospace variant to distinguish system output from natural language.

## Layout

The layout follows a single-column centred structure with the conversation panel constrained to ~720px. Input sits pinned at the bottom. Sidebars for history and settings slide in from the left. Padding scales consistently: 12px for message cards, 24px for section gaps.

## Components

The message bubble is the atomic unit. User messages are left-aligned without a container; assistant messages sit in a rounded surface card. Buttons are text-only or icon-only. The input compositor supports multi-line expansion and file uploads through a minimal toolbar that appears on focus.

## Do's and Don'ts

DO use the green accent sparingly. DON'T add decorative illustrations to the chat surface. DO maintain generous whitespace around messages. DON'T use filled buttons for primary actions. DO let the text be the hero.

## Responsive Behavior

The single-column layout collapses natively. On mobile, messages go full-bleed and the sidebar becomes a drawer overlay. The input bar gains a larger tap target below 480px. Typography does not scale down.

## Known Gaps

No public light theme. Contrast for ink-secondary on surface falls below WCAG AA at small sizes. The component library is not publicly documented. No animation system is defined. Loading states differ between web and native apps.