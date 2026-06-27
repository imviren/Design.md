---
name: Apple
version: beta
description: >
  Apple's design system defines modern consumer technology aesthetics. The
  minimalist approach, San Francisco typography, and human interface guidelines
  create products that feel intuitive, premium, and unmistakably Apple.
colors:
  primary: "#000000"
  secondary: "#FFFFFF"
  accent: "#007AFF"
  background: "#FFFFFF"
  surface: "#F5F5F7"
  ink: "#1D1D1F"
  ink-secondary: "#86868B"
  border: "#D2D2D7"
  success: "#30D158"
  error: "#FF453A"
  warning: "#FF9F0A"
typography:
  display-xl:
    fontFamily: "SF Pro Display"
    fontSize: 80px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.03em
  display-lg:
    fontFamily: "SF Pro Display"
    fontSize: 64px
    fontWeight: 700
    lineHeight: 1.04
    letterSpacing: -0.025em
  display:
    fontFamily: "SF Pro Display"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.08
    letterSpacing: -0.02em
  h1:
    fontFamily: "SF Pro Display"
    fontSize: 40px
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: -0.02em
  h2:
    fontFamily: "SF Pro Display"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.01em
  h3:
    fontFamily: "SF Pro Display"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  h4:
    fontFamily: "SF Pro Display"
    fontSize: 20px
    fontWeight: 500
    lineHeight: 1.25
    letterSpacing: 0em
  body-lg:
    fontFamily: "SF Pro Text"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.47
    letterSpacing: -0.02em
  body:
    fontFamily: "SF Pro Text"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.47
    letterSpacing: -0.02em
  body-sm:
    fontFamily: "SF Pro Text"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.38
    letterSpacing: -0.01em
  caption:
    fontFamily: "SF Pro Text"
    fontSize: 11px
    fontWeight: 400
    lineHeight: 1.27
    letterSpacing: 0em
  label:
    fontFamily: "SF Pro Text"
    fontSize: 13px
    fontWeight: 590
    lineHeight: 1.15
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
  xs: 2px
  sm: 4px
  md: 8px
  lg: 12px
  xl: 16px
  full: 9999px
---

## Overview

Apple's design philosophy centers on the belief that technology should be invisible. Every interface decision is guided by clarity, deference, and depth. The system uses generous whitespace, precise typography, and a restrained palette to create interfaces where content takes center stage. The result is a design language that feels both effortless and meticulously crafted.

The Human Interface Guidelines govern all Apple platforms: iOS, iPadOS, macOS, watchOS, and visionOS. While each platform has platform-specific conventions, the core design principles — clarity, hierarchy, and consistency — remain universal across Apple's ecosystem.

## Colors

Apple's palette is deliberately neutral, letting the content and product photography provide color. Black `#000000` is used for primary text and the Apple logo. The blue accent `#007AFF` is the system color for interactive elements across iOS. The system includes a full semantic palette for alerts, confirmations, and warnings. The neutral scale uses warm gray tones (`#F5F5F7` surface, `#86868B` secondary text).

## Typography

SF Pro is Apple's custom typeface family, designed specifically for Apple platforms. SF Pro Display is used for text sizes `20pt` and above with tighter letter-spacing. SF Pro Text handles smaller sizes with optimised spacing for readability. The system uses dynamic type — text sizes adjust based on user accessibility settings. The weight system includes the unique `590` medium weight for labels.

## Layout

Apple platforms use system-defined layouts with built-in margins and safe areas. iOS uses a 6-column grid on portrait and a 12-column grid on landscape. macOS uses a flexible layout system without a fixed grid. Content is organized with clear visual hierarchy using generous spacing. The system uses `20px` minimum margins on iOS and `40px` on macOS.

## Components

Core components include NavigationBar, TabBar, TableView, CollectionView, Button (system, rounded rectangle, bordered), TextField, Slider, Stepper, ActivityIndicator, and the deeply integrated GestureRecognizer system. Platform-specific components include the Dynamic Island (iOS), Digital Crown (watchOS), and Spatial containers (visionOS).

## Do's and Don'ts

Do prioritize content over chrome — let the user's data or media take center stage. Don't use visual effects gratuitously — every animation should have purpose. Do support Dark Mode with appropriate color tokens. Don't override system-provided gestures without careful consideration. Do use SF Symbols for consistent iconography across platforms. Don't create custom controls when system controls meet the need.

## Responsive Behavior

Apple's responsive approach uses Auto Layout constraints and Size Classes rather than traditional breakpoints. Regular width (iPad landscape) vs. compact width (iPhone) determine layout adaptations. macOS windows are resizable with fluid layouts. visionOS uses a volumetric layout system with spatial anchors. SwiftUI provides built-in adaptation across all platforms.

## Known Gaps

The design system documentation is comprehensive for first-party apps but less definitive for third-party developers seeking specific brand guidance. Human Interface Guidelines updates sometimes lag behind OS feature releases. Cross-platform consistency between iOS and macOS is an ongoing effort. The system's reliance on system fonts limits brand differentiation for third-party apps.
