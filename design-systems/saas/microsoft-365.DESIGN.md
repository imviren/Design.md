---
name: Microsoft 365
version: beta
description: >
  Microsoft 365 is a productivity suite with a sophisticated design system using a deep blue brand, Fluent Design principles, and feature-rich interfaces.
colors:
  primary: "#0078D4"
  secondary: "#1A1A2E"
  accent: "#0078D4"
  background: "#FFFFFF"
  surface: "#F5F5F5"
  ink: "#1A1A2E"
  ink-secondary: "#605E5C"
  border: "#E1DFDD"
  success: "#107C10"
  error: "#D13438"
  warning: "#FF8C00"
  info: "#0078D4"
  dark-bg: "#1B1B1F"
  dark-surface: "#2B2B30"
  dark-ink: "#F0F0F0"
  dark-ink-secondary: "#8B8B8B"
  dark-border: "#3B3B40"
  outlook-blue: "#0078D4"
  word-blue: "#2B579A"
  excel-green: "#217346"
  powerpoint-red: "#D04423"
  onedrive-yellow: "#FFB900"
typography:
  display-xl:
    fontFamily: "Segoe UI, -apple-system, sans-serif"
    fontSize: 52px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Segoe UI, -apple-system, sans-serif"
    fontSize: 38px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.015em
  display-md:
    fontFamily: "Segoe UI, -apple-system, sans-serif"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.01em
  display-sm:
    fontFamily: "Segoe UI, -apple-system, sans-serif"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: -0.01em
  text-xl:
    fontFamily: "Segoe UI, -apple-system, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-lg:
    fontFamily: "Segoe UI, -apple-system, sans-serif"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-base:
    fontFamily: "Segoe UI, -apple-system, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-sm:
    fontFamily: "Segoe UI, -apple-system, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0em
  text-xs:
    fontFamily: "Segoe UI, -apple-system, sans-serif"
    fontSize: 11px
    fontWeight: 400
    lineHeight: 1.35
    letterSpacing: 0em
  mono:
    fontFamily: "Consolas, Cascadia Code, monospace"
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
  xs: 1px
  sm: 2px
  md: 4px
  lg: 6px
  xl: 8px
  full: 9999px
---

## Overview

Microsoft 365's design language is governed by Fluent Design — Microsoft's design system that emphasizes light, depth, motion, and material. The brand uses a deep neutral palette with the signature Microsoft blue (#0078D4) as the primary accent. Each Office app (Word, Excel, PowerPoint, Outlook, Teams) has its own color while sharing the Fluent component system.

The Ribbon is Microsoft's most distinctive UI pattern — a tabbed toolbar that organizes commands into categorized groups. Originally introduced in Office 2007, the Ribbon has evolved into a more streamlined "Fluent Ribbon" with simplified icons, clearer labels, and contextual tabs that appear based on selection. The Ribbon uses the product color (Word blue, Excel green) as an accent.

Outlook's email interface follows the classic three-column email layout with a twist: the Ribbon is replaced with a simplified toolbar for most actions. The calendar uses a grid layout with color-coded events. Teams uses a dark sidebar with chat and channel navigation. Despite their differences, all apps share the Fluent component system, consistent typography, and the Microsoft 365 header bar.

## Colors

The product color system is the most recognizable in enterprise software. Each app has a distinct color.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Microsoft blue, links |
| Background | {background} | Content area |
| Surface | {surface} | Panels, cards |
| Ink | {ink} | Body text |
| Border | {border} | Controls |
| Word Blue | {word-blue} | Word brand |
| Excel Green | {excel-green} | Excel brand |
| PowerPoint Red | {powerpoint-red} | PowerPoint brand |

## Typography

Segoe UI is the Microsoft corporate typeface, used across all Office apps. The scale is designed for readability at multiple sizes: body text at 14px, document titles at 28px, email subjects at 16px. The font is optimized for ClearType rendering on Windows.

Monospace uses Consolas or Cascadia Code for code display in Microsoft 365 apps.

## Layout

Outlook uses a three-column layout: 48px left app bar, 320px message/calendar list, and fluid reading pane. The Ribbon can be collapsed to hide command labels, showing only icons.

Word uses a document-centric layout: Ribbon at top, ruler, and a WYSIWYG document canvas. The document area simulates a printed page with white background and shadow.

Teams uses a four-panel layout: 48px app bar, 240px chat/team list, fluid conversation area, and optional 320px right panel for tabs and details.

## Components

The Ribbon is Microsoft's signature component: a horizontal toolbar organized into tabs (Home, Insert, Draw, etc.) and groups (Clipboard, Font, Paragraph). The Ribbon height is 48px for the tab bar and 96px for the command area when expanded.

The Fluent command bar (simplified Ribbon) uses icon buttons with optional labels. Active commands show the product color. Button size is 32x32px for icons, 44px with labels.

Outlook's email list items are 48px rows showing: sender, subject, preview, date, and attachment indicator. Unread items use bold text and a blue left-border.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Use the product color consistently per app | Mix Word blue in Excel or vice versa |
| Keep the Ribbon organized by usage frequency | Arrange commands alphabetically |
| Support touch and mouse inputs equally | Design for mouse-only interaction |
| Make the Fluent command bar customizable | Force all users to have the same layout |
| Provide keyboard shortcuts for all commands | Require ribbon navigation for frequent actions |

## Responsive Behavior

Below 1024px the Ribbon collapses to icon-only. Below 768px Outlook switches to a two-panel layout. Teams on mobile uses a bottom tab bar. The document canvas in Word becomes full-width (no page shadow). Touch targets follow Fluent guidelines at 44px minimum.

## Known Gaps

Microsoft 365's product suite is vast; only major apps are covered. Fluent Design's full token set is extensive. The Ribbon exact dimensions vary by app and version. Dark mode colors are approximations. Teams design has evolved significantly and may differ.