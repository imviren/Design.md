---
name: Dropbox
version: beta
description: >
  Dropbox is a cloud storage and collaboration platform with a clean, approachable design using a distinctive blue brand color and file-focused interface.
colors:
  primary: "#0061FF"
  secondary: "#1D1D1D"
  accent: "#0061FF"
  background: "#FFFFFF"
  surface: "#F7F9FC"
  ink: "#1D1D1D"
  ink-secondary: "#6B7280"
  border: "#E2E6EF"
  success: "#22C55E"
  error: "#EF4444"
  warning: "#F59E0B"
  info: "#0061FF"
  dark-bg: "#1A1A2E"
  dark-surface: "#2D2D45"
  dark-ink: "#E8E8F0"
  dark-ink-secondary: "#8888AA"
  dark-border: "#3D3D55"
typography:
  display-xl:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.025em
  display-lg:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  display-md:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: 30px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.015em
  display-sm:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: -0.01em
  text-xl:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  text-lg:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  text-base:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-sm:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0em
  text-xs:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0em
  mono:
    fontFamily: "SF Mono, JetBrains Mono, monospace"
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
  md: 6px
  lg: 8px
  xl: 12px
  full: 9999px
---

## Overview

Dropbox's design language has evolved from a simple file-sync utility to a comprehensive collaboration platform. The brand blue (#0061FF) is clean and trustworthy, and the design emphasizes clarity, simplicity, and the "it just works" philosophy that made Dropbox famous. The interface uses generous whitespace, clear typography, and a file-management paradigm that feels familiar to anyone who's used a desktop OS.

The file browser is the core interface — a list or grid of files and folders with previews, sharing status, and action menus. Dropbox pioneered the "sync icon" pattern (green checkmark = synced, blue = syncing, red = error) that has become industry standard. The file preview system supports hundreds of file types, rendering them inline without requiring native applications.

Dropbox's recent redesign modernized the interface with a cleaner sidebar, improved search, and better integration with Paper (documents), Capture (video messages), and Replay (video review). The design language is consistent across web, desktop, and mobile, with platform-specific adaptations for each.

## Colors

The Dropbox blue is supported by a clean, neutral palette. File sync status uses a green/blue/red system.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Brand, CTAs, links |
| Background | {background} | File browser |
| Surface | {surface} | Sidebar, preview pane |
| Ink | {ink} | File names, body text |
| Ink Secondary | {ink-secondary} | File sizes, dates |
| Border | {border} | File dividers |
| Success | {success} | Synced status |

## Typography

Dropbox uses Inter with system font fallbacks. The file browser uses 15px for file names and 13px for metadata. Page titles are 22px. The reading area for Paper documents uses 16px body with 1.6 line-height.

Monospace uses SF Mono on Apple platforms for code files and developer-facing features.

## Layout

The Dropbox web interface uses a sidebar-main layout: 280px sidebar (file navigation, shortcuts, tags) and a fluid file listing area. The top bar shows the current folder path, view toggle (grid/list), and search. A right preview panel (320px) shows file details, sharing options, and activity.

The file list uses a table layout with: file icon, name, modified date, size, sharing status, and action menu. Grid view shows thumbnails in a responsive grid.

## Components

File rows show: file type icon (24x24px), name (15px), last modified (13px), and sharing badge. Rows are 52px with hover background. File icons are color-coded by type (blue for folders, yellow for Paper docs, etc.).

The sharing dialog is a modal with: email input, permission selector (can edit/view), and a "Copy link" button. The dialog uses the brand blue for the primary share action.

The file preview viewer renders files inline. Documents show in a browser-like viewer with page controls. Images show at full resolution with zoom. Videos play in a custom player with the brand blue controls.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Show sync status clearly with icon indicators | Hide file sync state |
| Provide both grid and list views | Force a single file arrangement |
| Use the preview panel for quick file inspection | Require opening files to see content |
| Make sharing accessible from every file | Bury sharing options in menus |
| Keep the file browser fast and responsive | Show loading states for file listings |

## Responsive Behavior

Below 1024px the preview panel becomes an overlay. Below 768px the sidebar collapses to icon-only. The file browser switches from table to card list. Grid view reduces columns on mobile. Touch targets are 44px minimum.

## Known Gaps

Dropbox's brand blue (#0061FF) is the current primary. Paper document design tokens are not fully captured. Capture and Replay products have distinct design languages. Desktop app (file explorer integration) uses OS-native patterns. Dark mode colors are approximations.