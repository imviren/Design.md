---
name: Framer
version: beta
description: >
  Framer is a design-to-code tool with a vibrant, playful brand expressed through gradients, bold typography, and fluid motion.
colors:
  primary: "#0057FF"
  secondary: "#7C3AED"
  accent: "#FF3366"
  background: "#FFFFFF"
  surface: "#F8F8F8"
  ink: "#0D0D0D"
  ink-secondary: "#6B6B6B"
  border: "#E6E6E6"
  success: "#00C853"
  error: "#FF1744"
  warning: "#FF9100"
  info: "#0057FF"
typography:
  display-xl:
    fontFamily: "Playfair Display"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Playfair Display"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.015em
  display-md:
    fontFamily: "Inter"
    fontSize: 40px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.02em
  display-sm:
    fontFamily: "Inter"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: -0.015em
  text-xl:
    fontFamily: "Inter"
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  text-lg:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  text-base:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  text-sm:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-xs:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  mono:
    fontFamily: "JetBrains Mono, monospace"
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
  xxl: 64px
rounded:
  none: 0px
  xs: 4px
  sm: 6px
  md: 8px
  lg: 12px
  xl: 16px
  full: 9999px
---

## Overview

Framer's design identity is one of the most expressive in the developer tools space. Where most competitors opt for sterile minimalism, Framer embraces color gradients, serif display typography, and animated illustrations. The brand communicates creativity and polish — it's a tool for designers, designed by designers, and it shows in every pixel.

The marketing site is particularly distinctive. It uses a split between Playfair Display for hero headings (a serif face rarely seen in SaaS) and Inter for body text. Gradients sweep across sections with blues melting into purples and occasional pinks. Mockups are presented as floating cards with soft shadows, often tilting slightly to convey a sense of tangibility.

The editor itself is more restrained than the marketing site. The canvas area is clean and white, with tool panels in compact gray. This deliberate contrast between exuberant marketing and calm tooling ensures the user's work is never competing with the chrome.

## Colors

Framer uses a broad, expressive palette on marketing surfaces but simplifies to a single blue primary in the editor.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | CTAs, interactive states |
| Secondary | {secondary} | Gradients, secondary elements |
| Accent | {accent} | Special highlights, brand moments |
| Background | {background} | Default page background |
| Surface | {surface} | Editor panels, cards |
| Ink | {ink} | Primary text |
| Border | {border} | Dividers, component borders |

## Typography

The dual-typeface system is Framer's most distinctive typographic choice. Playfair Display is reserved for major marketing headings (72px and 56px), bringing elegance and editorial feel. All other text is Inter, ensuring readability at small sizes. The editor uses only Inter at 14px base.

Framer also uses expressive type animations: letter-spacing shifts on scroll, staggered text reveals, and weight transitions. These are marketing-only; the editor is static.

## Layout

Marketing sections alternate between full-width color blocks and centered 1200px content containers. Split layouts are common, with device mockups on one side and text on the other. The editor uses the standard tool-canvas-panel layout with a 48px top bar, 56px left tool palette, and 260px right property panel.

## Components

Buttons use large border-radius ({rounded} lg at 12px) on marketing, smaller in-editor. Primary buttons use the {primary} blue with white text. Ghost buttons are border-only with {ink-secondary} text.

Cards in marketing use white backgrounds, 16px padding, {rounded} xl (16px), and soft box-shadows (0 4px 24px rgba(0,0,0,0.08)). Editor panels are flat with {border} strokes.

The component editor's property panel uses collapsible labeled sections with tight 4px internal spacing. Color swatches show hex values inline.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Use Playfair Display for hero sections | Use the serif face for UI labels |
| Apply gradients to brand moments | Overuse color in the editor |
| Float mockups with shadow depth | Use flat, static device frames |
| Animate on scroll in marketing | Animate editor chrome |
| Use rounded cards with generous padding | Crowd the canvas with panels |

## Responsive Behavior

Below 1024px marketing switches to single-column layouts with stacked mockups. The editor shows a simplified mobile prototype view below 768px. The component panel collapses to a bottom drawer. Touch targets are 44px minimum. Animated sections degrade gracefully to static content.

## Known Gaps

The exact gradient stops used in brand sections are not documented. Playfair Display weights used (700 assumed) may vary. Editor icon set specifications are omitted. Dark mode palette (if any) is not captured.