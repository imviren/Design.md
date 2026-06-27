---
name: American Express
version: beta
description: >
  American Express's design system reflects the brand's premium positioning
  in the payments industry. The blue palette and refined typography serve
  card members across personal, business, and corporate products.
colors:
  primary: "#2E77BC"
  secondary: "#000000"
  accent: "#E8F0FE"
  background: "#FFFFFF"
  surface: "#F5F7FA"
  ink: "#1A1A2E"
  ink-secondary: "#5E6B79"
  border: "#D9E1E8"
  success: "#1E8E3E"
  error: "#D93025"
  warning: "#F5A623"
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
    lineHeight: 1.55
    letterSpacing: 0em
  body:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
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

Amex's design system conveys the prestige and service excellence associated with the brand. The blue-centered palette is intentionally restrained, with design choices that emphasize premium simplicity over flashy decoration. Every interface aims to make card members feel valued through personalized service touches.

The system covers the Amex mobile app, online account management, Travel & Lifestyle services, Membership Rewards portal, and the Amex Merchant dashboard. It must serve both consumer platinum/gold cardholders and corporate account managers.

## Colors

Primary blue `#2E77BC` is a warm, approachable blue that distinguishes Amex from competitors' cooler blues. The palette uses black `#000000` as secondary for dramatic contrast in headers and the iconic card design. Light blue `#E8F0FE` fills information surfaces. The neutral scale uses warm grays that feel premium rather than clinical.

## Typography

Inter provides clean, legible type across all surfaces. The system uses generous line-height (`1.5`) for body text to enhance readability of lengthy terms, benefits descriptions, and travel content. Labels use `500` weight with subtle indent for hierarchy. The system uses slightly smaller body text (`16px`) to accommodate richer card member data on screen.

## Layout

Account management uses a 12-column grid with `32px` gutters — wider than typical fintech for a more premium feel. The dashboard features a prominent card image at the top with account actions below. Content is constrained to `1120px` max-width. Travel booking flows use a progressive disclosure pattern with a persistent trip summary panel.

## Components

Key components include CardHero (animated card image with account status and quick actions), MembershipRewards (points balance with earning rate and redemption categories), TravelSearch (multi-field with destination inspiration), BenefitCard (personalized perk display with enrollment status), and the StatementView (transaction list with category breakdown and filters).

## Do's and Don'ts

Do feature the card design prominently in the account dashboard. Don't use blue for non-interactive decorative elements — reserve it for the brand and CTAs. Do show Membership Rewards points value consistently across all interfaces. Don't hide annual fee information — display it in the account summary. Do personalize benefits based on card product. Don't use generic stock photography of travelers.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The account dashboard displays the card image at full size on desktop and compact on mobile. Travel search collapses from side-by-side fields to stacked. The statement view uses a responsive table that simplifies to a card list below `768px`. Navigation uses a full top bar on desktop, hamburger on mobile.

## Known Gaps

The corporate card management portal uses an older design system that doesn't match the consumer experience. Dark mode is not supported on any Amex surface. The Travel & Lifestyle services portal has inconsistent component usage with the main app. Accessibility of the interactive card image needs improvement for non-visual users.
