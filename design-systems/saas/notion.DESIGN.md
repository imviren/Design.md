---
name: Notion
version: beta
description: >
  Notion's design is a block-based, infinitely flexible canvas that balances playful illustration with serious productivity tooling.
colors:
  primary: "#2383E2"
  secondary: "#EB5757"
  accent: "#2383E2"
  background: "#FFFFFF"
  surface: "#F7F6F3"
  ink: "#2D2D2D"
  ink-secondary: "#6B6B6B"
  border: "#E9E9E7"
  success: "#0BA05B"
  error: "#EB5757"
  warning: "#E6A700"
  info: "#2383E2"
  page: "#FFFFFF"
  page-yellow: "#FBF3DB"
  page-green: "#DDEDEA"
  page-blue: "#DDEBF1"
  page-purple: "#EAE4F2"
  page-pink: "#F4E4E8"
  page-orange: "#FAEBDD"
typography:
  display-xl:
    fontFamily: "Inter"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Inter"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: -0.015em
  display-md:
    fontFamily: "Inter"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: -0.01em
  display-sm:
    fontFamily: "Inter"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.35
    letterSpacing: -0.01em
  text-xl:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-lg:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  text-base:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  text-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-xs:
    fontFamily: "Inter"
    fontSize: 11px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0em
  mono:
    fontFamily: "SF Mono, Monaco, monospace"
    fontSize: 13px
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

Notion's design language is built around the "blank canvas" philosophy — an open, flexible workspace that adapts to the user rather than imposing structure. The interface is notably spare: toolbars are minimal, menus are compact, and the content area is almost entirely negative space. This intentional emptiness invites creation. The brand's personality comes through in hand-drawn illustrations, a custom emoji set, and playful empty states that soften the productivity tool stereotype.

The block-based editor is the core design pattern. Every piece of content — text, image, database, embed — is a block that can be dragged, converted, or rearranged. This imposes a uniform structure on what would otherwise be chaotic, creating consistency across wildly different page types. The block handle (a six-dot gripper) appears on hover, a pattern that balances clean defaults with discoverable power.

Color is used sparingly in the interface but extensively in user content through page covers, icon backgrounds, and highlight colors. The six page color presets (yellow, green, blue, purple, pink, orange) allow personalization without overwhelming the core palette.

## Colors

Notion's own interface uses a warm-off-white palette. The primary blue is reserved for interactive elements and links. User-content colors cover six distinct hues.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Links, buttons, selection |
| Background | {background} | Main page area |
| Surface | {surface} | Sidebar, card backgrounds |
| Ink | {ink} | Headings, body text |
| Ink Secondary | {ink-secondary} | Property labels, dates |
| Border | {border} | Dividers, block outlines |
| Page Yellow | {page-yellow} | User page background |
| Page Blue | {page-blue} | User page background |

## Typography

Inter is the interface typeface across all platforms. Notion uses a compressed scale compared to marketing-heavy sites: the largest heading is 40px, and most UI text is 14px. The default body is 16px in content areas (configurable by the user). Line height defaults to 1.6 for readability.

SF Mono is used for inline code and code blocks. Notion also supports LaTeX rendering for mathematical notation, which uses the KaTeX font stack.

## Layout

Notion uses a two-panel layout: a 240px sidebar (collapsible) and a fluid content area. Content is constrained to a max-width of ~900px for readability, though database views can extend wider. Sidebar sections are separated by 4px of spacing. Page content uses top-level padding of 96px, decreasing to 48px on mobile.

The database view system (table, board, timeline, calendar, gallery, list) is a defining layout feature — each view type has distinct spacing and density characteristics while sharing a consistent header and filtering UI.

## Components

Buttons in Notion are text-based or minimal icon buttons. The primary CTA uses {primary} blue fill with {rounded} md (6px). Secondary buttons are ghost-style with text only. Button density is low — there are rarely more than 2-3 buttons visible at once.

Blocks are the atomic component. Each block has a hover state that reveals the drag handle and block-type icon. Block spacing is 2px vertical. Selected blocks show a {primary} blue left-border indicator.

Database rows use alternating {surface} backgrounds for scanability. Property cells are {rounded} xs (2px) on hover. The property type selector is a custom dropdown with colored dot indicators.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Keep the canvas clean and open | Overload with toolbars |
| Use page colors for user personalization | Use saturated colors in the chrome |
| Reveal controls on hover | Show all controls at once |
| Support drag-and-drop for all blocks | Restrict content reordering |
| Use playful empty states | Use generic loading spinners |

## Responsive Behavior

Below 768px the sidebar becomes a bottom sheet overlay. The content area collapses to full width (max-width removed). Database views switch from horizontal-scroll tables to stacked card layouts. The block toolbar floats at the bottom of the screen. Touch targets for block handles increase to 44x44px.

## Known Gaps

Notion's custom page color values are approximate recreations. The exact font stack for Korean/Japanese/CJK text is not documented. Property type custom colors and their hex values are not captured. Dark mode colors were not included (dark mode is a newer addition and palette may vary).