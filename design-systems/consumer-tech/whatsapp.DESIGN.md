---
name: WhatsApp
version: beta
description: >
  WhatsApp's design system provides end-to-end encrypted messaging with a
  clean, green-accented interface. The system prioritizes reliability and
  simplicity for over 2 billion users worldwide.
colors:
  primary: "#25D366"
  secondary: "#075E54"
  accent: "#DCF8C6"
  background: "#FFFFFF"
  surface: "#F0F2F5"
  ink: "#1A1A1A"
  ink-secondary: "#667781"
  border: "#D9DDE3"
  success: "#25D366"
  error: "#FF3B30"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "Helvetica Neue"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Helvetica Neue"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Helvetica Neue"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Helvetica Neue"
    fontSize: 34px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Helvetica Neue"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Helvetica Neue"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Helvetica Neue"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "Helvetica Neue"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0em
  body:
    fontFamily: "Helvetica Neue"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0em
  body-sm:
    fontFamily: "Helvetica Neue"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.35
    letterSpacing: 0em
  caption:
    fontFamily: "Helvetica Neue"
    fontSize: 11px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.01em
  label:
    fontFamily: "Helvetica Neue"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.02em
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

WhatsApp's design language is intentionally minimal — the interface disappears so conversations can take center stage. The signature green accent is used sparingly, primarily for the brand and sent message indicators. The system prioritizes reliability, speed, and end-to-end encryption over visual decoration.

The design system powers WhatsApp mobile app, WhatsApp Web, WhatsApp Business, WhatsApp Cloud API, and WhatsApp Pay. It must work reliably on low-end devices and poor network connections across the developing world.

## Colors

Green `#25D366` is the WhatsApp brand color, used for the app icon, sent messages, and key actions. Teal `#075E54` provides a darker secondary for headers and navigation. The chat bubble uses light green `#DCF8C6` for sent messages. The neutral palette uses light grays for the chat list and contact surfaces.

## Typography

Helvetica Neue is the system typeface — a universally available, clean sans-serif. Body text at `15px` for chat messages. Emoji and sticker support is a first-class typographic concern. The system uses compact line-height for dense chat views.

## Layout

The app uses a single-column layout with a top navigation bar (camera, search, menu) and bottom chat input. The chat list shows contact avatar, name, message preview, and timestamp. The chat view uses alternating bubble colors for sent/received messages. Status updates use a Stories-like horizontal row.

## Components

Core components include ChatBubble (sent/received with tail, timestamp, read receipt), MessageInput (text field with attachment, camera, voice note buttons), ContactList (avatar, name, status with swipe actions), VoiceNote (waveform visualization with play/pause), and the CallingUI (full-screen call with mute, speaker, video, end).

## Do's and Don'ts

Do use green only for WhatsApp-branded elements and sent messages. Don't use green for received messages — use gray. Do show end-to-end encryption indicators in every chat. Don't use read receipts as a pressure mechanism — support privacy settings. Do support voice messages as a native, first-class communication method. Don't require internet connectivity for previously loaded messages.

## Responsive Behavior

WhatsApp Web mirrors the mobile layout in a mid-width column. The mobile app is portrait-only. WhatsApp Business uses the same layout with additional profile tools. The calling UI adapts to landscape for video calls. The status view is always full-screen vertical swipe.

## Known Gaps

WhatsApp Business has additional features (catalog, quick replies) that use different UI patterns. The desktop app (macOS/Windows) has inconsistent feature parity with mobile. Dark mode is implemented but has contrast issues in chat bubbles. The payment feature is only available in select markets.
