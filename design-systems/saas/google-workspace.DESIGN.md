---
name: Google Workspace
version: beta
description: >
  Google Workspace is a suite of productivity tools with Google's signature Material Design, using a multi-color brand palette and clean, card-based interfaces.
colors:
  primary: "#1A73E8"
  secondary: "#202124"
  accent: "#1A73E8"
  background: "#FFFFFF"
  surface: "#F8F9FA"
  ink: "#202124"
  ink-secondary: "#5F6368"
  border: "#DADCE0"
  success: "#188038"
  error: "#D93025"
  warning: "#F9AB00"
  info: "#1A73E8"
  gmail-red: "#D93025"
  calendar-blue: "#4285F4"
  docs-blue: "#4285F4"
  sheets-green: "#0F9D58"
  slides-yellow: "#F4B400"
typography:
  display-xl:
    fontFamily: "Google Sans, Inter, sans-serif"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Google Sans, Inter, sans-serif"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.015em
  display-md:
    fontFamily: "Google Sans, Inter, sans-serif"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.01em
  display-sm:
    fontFamily: "Google Sans, Inter, sans-serif"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: -0.01em
  text-xl:
    fontFamily: "Google Sans, Inter, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-lg:
    fontFamily: "Google Sans, Inter, sans-serif"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-base:
    fontFamily: "Google Sans, Inter, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-sm:
    fontFamily: "Google Sans, Inter, sans-serif"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0em
  text-xs:
    fontFamily: "Google Sans, Inter, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0em
  mono:
    fontFamily: "JetBrains Mono, Google Sans Mono, monospace"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.5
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

Google Workspace's design language is defined by Material Design — Google's comprehensive design system that emphasizes clean surfaces, meaningful motion, and adaptive layouts. The brand uses the iconic Google multi-color palette (blue, red, yellow, green) across apps like Gmail, Calendar, Drive, Docs, Sheets, and Slides, while each product maintains its own dominant color.

Gmail's design is the most widely used example: a three-column layout with a 56px left navigation, a message list, and a reading pane. The interface is information-dense but organized, with labels, stars, and categories for inbox management. Material Design's "elevation" system is visible in the card-based email items and the floating compose button (FAB).

Google Workspace products share a common header and navigation structure: a top bar with the product name and search, a left sidebar for navigation, and a main content area. The product color appears in the active navigation state and key accents. The design prioritizes consistency across apps so users can switch between Gmail, Calendar, and Drive without relearning the interface.

## Colors

Each Workspace product has a signature color while sharing the Google Material palette.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Google Blue, links, CTAs |
| Background | {background} | Content area |
| Surface | {surface} | Cards, sidebar |
| Ink | {ink} | Body text |
| Ink Secondary | {ink-secondary} | Metadata |
| Border | {border} | Card borders |
| Gmail Red | {gmail-red} | Gmail brand |
| Calendar Blue | {calendar-blue} | Calendar brand |

## Typography

Google Sans is the brand typeface for Google Workspace, used for headings and product names. Inter is the system font for body text. The scale follows Material Design type scale conventions.

Body text is 14px in most apps (Gmail, Drive) with comfortable line-height. Email content renders at 16px in the reading pane.

## Layout

Gmail uses a three-column layout: 56px left nav (mail, chat, spaces), 320px message list, and fluid reading pane. The message list is a vertical stack of email cards showing sender, subject, preview, and date.

Calendar uses a grid-based layout with week and month views. The day view is a vertical timeline with events as colored blocks.

Drive uses a file browser layout: 240px sidebar, fluid file grid. Files can be viewed as a grid or list.

## Components

The FAB (Floating Action Button) is a Material Design signature: a 56px circular button with {primary} blue background and a white icon (pencil for Gmail, plus for Drive). It floats above the content and animates on scroll.

Email cards in Gmail show: sender avatar, subject (bold for unread), preview text, date, and attachment indicator. Cards are {surface} with {border} bottom separator. Unread cards have bold subject and a blue left-border.

The search bar in Google Workspace is a persistent 48px input in the top bar. It supports natural language queries, file search, and product-specific filters.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Use Material Design elevation consistently | Use random shadow depths |
| Keep the product color as the primary accent | Mix product colors within an app |
| Use the FAB for primary actions | Hide primary actions in menus |
| Make navigation consistent across products | Vary layout between apps |
| Support rapid switching between apps | Isolate products without sharing context |

## Responsive Behavior

Below 1024px Gmail switches to a two-panel layout (list + overlay preview). Below 768px the navigation becomes a bottom bar. Calendar switches to a simplified agenda view. Drive uses a card list instead of grid. Touch targets are 48px minimum per Material guidelines.

## Known Gaps

Google Workspace encompasses many products; each has unique design elements. Material Design 3 (Material You) has updated some tokens not reflected here. Dark mode colors are not fully captured. The exact Google Sans license and availability is not documented.