---
name: Confluence
version: beta
description: >
  Confluence is a team knowledge base and documentation platform with a clean, content-focused design using the Atlassian blue and rich editorial formatting.
colors:
  primary: "#0052CC"
  secondary: "#172B4D"
  accent: "#0052CC"
  background: "#FFFFFF"
  surface: "#F4F5F7"
  ink: "#172B4D"
  ink-secondary: "#6B778C"
  border: "#DFE1E6"
  success: "#36B37E"
  error: "#FF5630"
  warning: "#FFAB00"
  info: "#0052CC"
typography:
  display-xl:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: 34px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.015em
  display-md:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.01em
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
    lineHeight: 1.6
    letterSpacing: 0em
  text-sm:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-xs:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0em
  mono:
    fontFamily: "SF Mono, JetBrains Mono, monospace"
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
  xs: 2px
  sm: 4px
  md: 6px
  lg: 8px
  xl: 12px
  full: 9999px
---

## Overview

Confluence's design language is built around content creation and collaboration. As part of the Atlassian ecosystem, it shares the brand blue (#0052CC) with Jira, but the design philosophy differs significantly — where Jira is dense and structured, Confluence is airy and editorial. The interface prioritizes reading comfort and page organization.

The page editor is the heart of Confluence. It uses a WYSIWYG / slash-command editor (similar to Notion) that supports rich text, tables, images, code blocks, macros, and embedded Jira issues. The editor is designed for collaborative authoring, with real-time multiplayer editing, inline comments, and suggested edits. Pages are organized in a tree structure within spaces.

Confluence's design has evolved significantly, moving from a traditional wiki interface to a modern, Notion-inspired editor. The current design uses a clean left sidebar for space navigation, a page tree, and a reading-optimized content area. The Atlassian Design System ensures visual consistency with Jira while maintaining Confluence's unique content-focused identity.

## Colors

The Atlassian blue is shared across products. Confluence uses warmer surfaces for reading comfort.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Links, editor accents |
| Background | {background} | Page reading area |
| Surface | {surface} | Sidebar, page metadata |
| Ink | {ink} | Body text |
| Ink Secondary | {ink-secondary} | Dates, author names |
| Border | {border} | Table borders |

## Typography

Confluence uses Inter with system font fallbacks. Body text is 15px with 1.6 line-height for comfortable reading — slightly larger than Jira's UI. Page titles are 34px bold. Heading hierarchy (H2-H4) follows a modified scale at 28px, 22px, 18px.

Monospace for code blocks uses SF Mono at 14px. Code blocks are styled with a dark background and syntax highlighting.

## Layout

Confluence uses a three-column layout: 280px left sidebar (space list, page tree), fluid content area (820px max-width for reading), and optional 240px right panel for table of contents and page properties.

The page tree is an expandable/ collapsible hierarchy. Each page entry shows the page title and a contextual menu. Active page uses {primary} blue text.

## Components

The page editor uses a slash-command menu triggered by typing "/". The menu shows a categorized list of content blocks (heading, image, table, code block, Jira issue, etc.) with icons and descriptions. The editor toolbar floats above the editing area.

Page metadata shows: author avatar (24px), last updated date, and page properties (labels, watchers). This appears in a compact bar below the page title.

Labels are colored pills applied to pages for categorization. Confluence uses the same label system as Jira, with 14 default colors.

Comments appear in a thread at the bottom of the page or inline. Inline comments show a highlighted text selection with a comment indicator.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Make the reading experience comfortable | Sacrifice readability for data density |
| Keep the slash-command editor discoverable | Hide formatting options in menus |
| Organize pages in a clear tree structure | Let pages become disconnected |
| Enable inline commenting and collaboration | Restrict feedback to page-level only |
| Embed Jira issues and other content seamlessly | Force navigation between products |

## Responsive Behavior

Below 1024px the page tree sidebar becomes a hamburger menu. Below 768px the TOC rail is hidden. The editor becomes full-width (max-width removed). The slash-command menu adapts to a bottom sheet on mobile. Touch targets are 44px minimum.

## Known Gaps

Confluence's modern editor has evolved rapidly. The exact palette matches the Atlassian brand. Whiteboard (canvas) feature design is not captured. Databases feature (newer) uses different components. Dark mode colors are not included.