---
name: Warp
version: beta
description: >
  Warp is a modern Rust-based terminal with a clean, developer-friendly design using a dark theme, blur effects, and intelligent command UI.
colors:
  primary: "#00E5BF"
  secondary: "#1A1A2E"
  accent: "#00E5BF"
  background: "#0F0F1A"
  surface: "#1A1A2E"
  ink: "#E8E8F0"
  ink-secondary: "#7C7C9A"
  border: "#2A2A45"
  success: "#00E5BF"
  error: "#FF5555"
  warning: "#FFB86C"
  info: "#8BE9FD"
typography:
  display-xl:
    fontFamily: "Inter"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.025em
  display-lg:
    fontFamily: "Inter"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  display-md:
    fontFamily: "Inter"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.015em
  display-sm:
    fontFamily: "Inter"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: -0.01em
  text-xl:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-lg:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-base:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-sm:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0em
  text-xs:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.35
    letterSpacing: 0em
  mono:
    fontFamily: "Hack, JetBrains Mono, monospace"
    fontSize: 14px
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

Warp is a reimagining of the terminal — a tool that has remained visually unchanged for decades — with a modern, developer-focused design. The interface uses a dark, semi-transparent theme with backdrop blur that blends into the desktop. The brand teal (#00E5BF) is used for prompts, links, and syntax highlighting, providing a fresh, modern accent against the dark background.

Warp's design innovations include: an input editor that behaves like a modern IDE (multi-line editing, syntax highlighting in the prompt), command completion displayed inline, AI-powered command search, and a block-based output model where each command and its output are grouped into visually distinct blocks. These blocks are the core design pattern, replacing the endless scroll of traditional terminals.

The design prioritizes developer ergonomics: font rendering uses sub-pixel anti-aliasing at 14px, the color scheme is carefully calibrated for long sessions, and the UI chrome is minimal — no title bar clutter, no status bar noise. The window controls use the brand teal accent for hover states.

## Colors

Warp uses a warm dark palette with teal accents, reminiscent of popular IDE themes.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Prompt, links, active indicators |
| Background | {background} | Terminal background |
| Surface | {surface} | Block backgrounds, sidebars |
| Ink | {ink} | Command output |
| Ink Secondary | {ink-secondary} | Dimmed text, timestamps |
| Border | {border} | Block dividers |
| Success | {success} | Exit code 0 indicator |

## Typography

Hack is the default monospace font, with JetBrains Mono as fallback. Terminal text renders at 14px with 1.5 line-height. The font is carefully hinted for rendering at small sizes on high-DPI displays.

UI text (settings, command palette, navigation) uses Inter at 13-14px, following the standard developer tool convention. The combination of Hack for terminal content and Inter for UI is seamless.

## Layout

Warp uses a single-panel layout with a floating command input at the bottom. Command output appears above in scrollable blocks. Each block is a card-like container with 4px internal padding and 2px left border in {primary} teal.

The command palette (Cmd+P) opens as an overlay at the top of the window. Settings and navigation use a 280px left panel with a dark background. The AI command panel opens as a right sidebar.

## Components

The input editor is the primary component: a multi-line text area at the bottom of the window with syntax highlighting. Commands are typed here and executed with Enter. The input has a {primary} teal left-border and shows the current directory as a prompt prefix.

Command blocks are Warp's signature pattern. Each executed command and its output are grouped into a block with a subtle {border} separator. Blocks can be collapsed, copied, or shared. The block header shows the exit code (green 0 or red non-zero) and execution time.

The AI command search panel uses a chat-like interface where developers describe what they want and Warp suggests commands. The panel uses {surface} background with {primary} accent.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Use block-based output grouping | Show continuous terminal scroll |
| Provide syntax highlighting in the input editor | Use a plain single-line input |
| Make the terminal background slightly translucent | Use a fully opaque black |
| Show exit codes and timing for each command | Hide execution context |
| Integrate AI as a command suggestion tool | Make AI responses look like terminal output |

## Responsive Behavior

Warp is a desktop application (macOS, Windows, Linux). The window is resizable with a minimum width of 640px. The command palette adapts to window width. AI panel becomes a full overlay below 800px width.

## Known Gaps

Warp themes are user-customizable; colors here reflect the default "Warp" theme. The exact teal (#00E5BF) may vary. Block spacing values are estimated. The AI feature UI is rapidly evolving. Some Terminal features (GPU acceleration, window chrome) are platform-specific.