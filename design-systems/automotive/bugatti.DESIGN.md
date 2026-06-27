---
name: Bugatti
version: beta
description: >
  Bugatti's design system embodies the pinnacle of automotive luxury and
  engineering. The dark blue and gold palette creates a digital experience
  befitting the marque's exclusive, ultra-high-end positioning.
colors:
  primary: "#001F3F"
  secondary: "#D4AF37"
  accent: "#1A1A1A"
  background: "#0A0A0A"
  surface: "#1A1A1A"
  ink: "#FFFFFF"
  ink-secondary: "#8A8A8A"
  border: "#2A2A2A"
  success: "#2E8B57"
  error: "#C62828"
  warning: "#D4AF37"
typography:
  display-xl:
    fontFamily: "Bugatti"
    fontSize: 80px
    fontWeight: 300
    lineHeight: 1.0
    letterSpacing: -0.03em
  display-lg:
    fontFamily: "Bugatti"
    fontSize: 60px
    fontWeight: 300
    lineHeight: 1.05
    letterSpacing: -0.03em
  display:
    fontFamily: "Bugatti"
    fontSize: 48px
    fontWeight: 300
    lineHeight: 1.1
    letterSpacing: -0.02em
  h1:
    fontFamily: "Bugatti"
    fontSize: 36px
    fontWeight: 400
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Bugatti"
    fontSize: 28px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Bugatti"
    fontSize: 22px
    fontWeight: 400
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Bugatti"
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "Bugatti"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0.01em
  body:
    fontFamily: "Bugatti"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  body-sm:
    fontFamily: "Bugatti"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.01em
  caption:
    fontFamily: "Bugatti"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.02em
  label:
    fontFamily: "Bugatti"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: 0.04em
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

Bugatti's digital design language reflects the marque's philosophy of "art, form, technique." The dark backdrop with gold accents creates an atmosphere of understated luxury — the digital equivalent of a Bugatti's interior. Every interaction is deliberate, unhurried, and crafted to the highest standard.

The system covers Bugatti.com, the Bugatti home page and model microsites, and the exclusive customer portal. As an ultra-low-volume manufacturer (under 100 cars per year), Bugatti's digital presence focuses on brand storytelling and clienteling rather than broad retail functionality.

## Colors

Deep navy `#001F3F` is the signature Bugatti color, evoking the French racing blue heritage. Gold `#D4AF37` provides a noble accent used for the elephant badge, select typographic highlights, and the distinctive Bugatti line. The dark background `#0A0A0A` creates a theater-like setting for vehicle imagery.

## Typography

Bugatti uses a bespoke typeface that blends elegance with legibility. Display sizes use a refined `300` weight for an airy, sophisticated feel. Body text uses generous `1.6` line-height for editorial quality. The type system is intentionally restrained — no bold weights until `h4`, avoiding visual aggression.

## Layout

The website uses a full-screen, theater-like layout where vehicle imagery takes center stage. Content is centered and generously padded — minimum `48px` from all edges. The layout avoids dense information displays; each page focuses on a single narrative. Horsepower figures and speed specifications are presented heroically.

## Components

Core components include the ChironHero (full-screen vehicle reveal with the signature Bugatti line), EngineSpecs (W16 powertrain visualization with horsepower curve), ConfigurationAtelier (bespoke customization with every material sample), HeritageTimeline (interactive brand history from Ettore to the present), and the ExclusiveBadge (limited edition indicator with production number).

## Do's and Don'ts

Do feature the elephant badge as the primary brand identifier on every page. Don't use gold for interactive elements — reserve it for brand reverence. Do show the top speed and horsepower figures as heroic typography. Don't use photography that doesn't match the exacting Bugatti visual standards. Do emphasize exclusivity — use language like "coachbuilding" and "atelier." Don't compare the brand to other automotive manufacturers.

## Responsive Behavior

Breakpoints at `1280px`, `1024px`, `768px`, and `480px`. The website uses a minimal navigation approach — often just the elephant badge and a menu toggle. Vehicle hero images scale proportionally without cropping on mobile. The configuration atelier uses full-screen imagery with overlay text. Content layout is single-column by design at all sizes — never multi-column grids.

## Known Gaps

The Bugatti digital ecosystem is minimal compared to volume manufacturers — the design system covers only a handful of interfaces. The customer portal is not accessible to the general public, reducing the need for broad UX testing. Digital component documentation is limited. Accessibility for non-English speakers is addressed on a case-by-case basis for individual clients.
