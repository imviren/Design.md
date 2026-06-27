---
name: Telegram
version: beta
description: >
  Telegram's design system provides a feature-rich messaging platform with
  a distinctive blue palette. The system balances power-user features with
  clean, customizable chat interfaces.
colors:
  primary: "#0088CC"
  secondary: "#FFFFFF"
  accent: "#E8F4FD"
  background: "#FFFFFF"
  surface: "#F5F5F5"
  ink: "#1A1A1A"
  ink-secondary: "#7A7A7A"
  border: "#E0E0E0"
  success: "#2E8B57"
  error: "#FF3B30"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "Inter"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Inter"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Inter"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Inter"
    fontSize: 34px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Inter"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Inter"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "Inter"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0em
  body:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0em
  body-sm:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.35
    letterSpacing: 0em
  caption:
    fontFamily: "Inter"
    fontSize: 11px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.01em
  label:
    fontFamily: "Inter"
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

Telegram's design language provides a polished, feature-rich messaging experience. The blue-accented interface supports powerful features like channels, bots, and massive group chats while maintaining a clean, customizable appearance. The system emphasizes speed and cloud synchronization.

The design system powers Telegram mobile, Telegram Desktop, Telegram Web, and Telegram X. It serves users who want messaging features beyond the basics — from secret chats to file sharing to channel broadcasting.

## Colors

Blue `#0088CC` is the Telegram brand color, used for the paper plane icon, navigation, and primary actions. The interface uses a clean white background with light gray surfaces. The system supports extensive customization including theme colors and chat backgrounds.

## Typography

Inter is the system typeface — a clean, open-source sans-serif. Body text at `15px` for messages. The system supports rich formatted text (bold, italic, code, spoiler). Emoji support uses the Twemoji set. The type system includes monospace for code snippets.

## Layout

A clean three-panel layout on desktop: chat list (left), messages (center), profile/details (right). Mobile uses single-column with slide-in navigation. Chat bubbles use rounded rectangles with the sender's color accent. Channels use a broadcast icon to differentiate from group chats.

## Components

Core components include ChatBubble (sent/received with reactions, reply thread, edit indicator), ChannelPost (broadcast message with view count and forward button), BotInterface (inline keyboards, commands, and custom UIs), SecretChat (end-to-end encryption indicator with self-destruct timer), and the MediaGallery (grid view of shared photos and videos).

## Do's and Don'ts

Do support the full range of message types — text, media, files, polls, quizzes. Don't use blue for decorative elements — it represents the brand and interactive actions. Do display sync status clearly across devices. Don't limit file sizes unnecessarily. Do support bot keyboards as a first-class UI pattern. Don't show read receipts in secret chats.

## Responsive Behavior

Desktop uses a responsive three-panel layout that collapses to two panels. The mobile app uses a single-column layout. Telegram Web adapts between desktop and mobile layouts. The app supports both portrait and landscape orientations. Channel management uses a different layout for large broadcast audiences.

## Known Gaps

Telegram X uses a different codebase with slightly different visual rendering. Bot API interfaces have inconsistent styling — developers control their bot UIs. The desktop app has a different visual style from mobile. Theme customization can lead to accessibility issues.
