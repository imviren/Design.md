---
name: Visa
version: beta
description: >
  Visa's design system powers the world's largest retail electronic payments
  network. The blue-gold palette communicates trust, security, and premium
  service across consumer and business payment experiences.
colors:
  primary: "#1A1F71"
  secondary: "#F7B600"
  accent: "#E8EAF6"
  background: "#FFFFFF"
  surface: "#F4F5F8"
  ink: "#1A1A2E"
  ink-secondary: "#5E6E8A"
  border: "#D6DCE5"
  success: "#2E7D32"
  error: "#C62828"
  warning: "#F9A825"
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
    lineHeight: 1.1
    letterSpacing: -0.02em
  display:
    fontFamily: "Inter"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h1:
    fontFamily: "Inter"
    fontSize: 34px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.01em
  h2:
    fontFamily: "Inter"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h3:
    fontFamily: "Inter"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: 0em
  h4:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.35
    letterSpacing: 0em
  body-lg:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  body:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0em
  body-sm:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.01em
  caption:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.02em
  label:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 500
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

Visa's design language centers on the deep navy blue that has represented the brand for decades. The gold accent adds a premium feel, used sparingly for rewards and premium product indications. The system prioritizes security signals — padlock icons, tokenization badges, and verified-by-Visa checkmarks are prominent in every payment flow.

The design system covers Visa's consumer-facing digital products, Visa Direct money movement, Visa Developer APIs, the B2B Connect platform, and the Visa CyberSource payments management dashboard. It must work across issuing bank partners' interfaces while maintaining Visa's brand presence.

## Colors

Navy `#1A1F71` is the primary brand color, conveying stability and institutional trust. Gold `#F7B600` adds a premium accent for rewards, concierge services, and infinite product branding. The neutral scale has a blue undertone that harmonizes with the primary. Light blue `#E8EAF6` fills information cards and data backgrounds.

## Typography

Inter is used for its professional, clean appearance across all Visa digital products. The type system favors slightly larger reading sizes for financial disclosures and terms. Bold weights are reserved for actionable elements and monetary values. The font stack includes optimized numeric glyphs for card number and routing displays.

## Layout

Payment flows center on a single-column `480px` layout for focus. Dashboards use a 12-column grid with `20px` gutters. The system uses `24px` card padding consistently. Security verification steps use a full-screen modal pattern to prevent context switching. The transaction feed uses a timeline layout with chronological grouping.

## Components

Core components include CardPaymentForm (tokenized input with brand detection), TransactionFeed (searchable history with merchant details and map), SecurityVerification (3D Secure flow with biometric option), RewardsDashboard (points balance with redemption catalog), and the MoneyMovementForm (send/receive with speed options). The NetworkBadge shows the Visa brand with product tier.

## Do's and Don'ts

Do display the Visa logo on all checkout interfaces using Visa network. Don't use the gold color for generic UI elements — reserve it for premium features. Do show tokenization indicators on stored payment methods. Don't ask for full card numbers on voice or chat interfaces. Do support multiple authentication methods (biometric, OTP, passkey). Don't truncate transaction descriptions.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The main website uses a full-width hero with overlapped content sections. Payment flows remain single-column at all breakpoints. The developer portal switches from a three-column to single-column layout below `992px`. Transaction tables become horizontally scrollable on mobile.

## Known Gaps

The B2B Connect platform uses a separate design language from the consumer products. Dark mode is implemented only in the Visa Developer portal. The Cybersource management dashboard has legacy components that predate the current design system. Accessibility of the 3D Secure verification flow needs improvement for screen readers.
