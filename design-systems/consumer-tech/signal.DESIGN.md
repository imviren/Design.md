---
name: Signal
version: beta
description: >
  Signal's design system delivers private, encrypted communication with a
  clean blue-white interface. The system prioritizes security, simplicity,
  and accessibility over feature proliferation.
colors:
  primary: "#3A76F0"
  secondary: "#000000"
  accent: "#E8F0FE"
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

Signal's design language reflects its mission: private communication for everyone. The clean, straightforward interface avoids unnecessary features or decoration, focusing instead on security indicators, privacy controls, and reliable messaging. Every design decision prioritizes the user's privacy.

The design system powers Signal mobile (iOS and Android), Signal Desktop, and the Signal protocol used by other apps. The interface is deliberately minimal to avoid creating confusion about what data is collected and stored.

## Colors

Blue `#3A76F0` is the Signal brand color, used for the logo, safety numbers, and primary actions. The interface uses a clean white background. Privacy-related indicators use specific colors — green for secure, red for potentially compromised. The palette avoids decorative color.

## Typography

Inter provides clean, professional type across platforms. Body text at `15px` for messages. The system uses standard system fonts on each platform. Message text supports basic formatting (bold, italic, code). The type system is intentionally simple.

## Layout

Signal uses a standard messaging layout: chat list and chat view. The desktop uses a two-panel layout. The mobile app uses single-column with a slide-out drawer for navigation. The calling screen uses full-screen with privacy indicators. The system avoids non-essential UI elements.

## Components

Core components include SafetyNumber (numeric verification with QR code), DisappearingMessage (timer indicator with countdown), ChatBubble (sent/received with privacy timestamp), CallingUI (privacy-first call screen with blur background option), and the NoteToSelf (personal notes with full encryption).

## Do's and Don'ts

Do display safety number verification prominently — it's Signal's trust mechanism. Don't collect or display any analytics that could compromise privacy. Do show disappearing message status on every message. Don't make privacy controls hard to find. Do support blurred backgrounds in video calls. Don't show typing indicators for users who have disabled them.

## Responsive Behavior

The mobile app uses a standard portrait-first layout. Desktop uses resizable windows. The chat list adapts to available width. Video calls default to portrait but support landscape. The onboarding flow is single-column at all sizes.

## Known Gaps

Signal Desktop lags behind mobile in features. The iPad app was only recently introduced. The calling UI is less polished than WhatsApp or FaceTime. Some advanced privacy features (sealed sender, contact discovery) have complex configuration interfaces.
