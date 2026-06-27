---
name: Capital One
version: beta
description: >
  Capital One's design system reflects the bank's technology-first approach to
  banking. The blue-and-red palette, clean typography, and card-centered design
  serve over 50 million customers across banking and credit card products.
colors:
  primary: "#004977"
  secondary: "#F04E23"
  accent: "#E8F0FE"
  background: "#FFFFFF"
  surface: "#F5F8FC"
  ink: "#1D252D"
  ink-secondary: "#5E6B79"
  border: "#D9E2EC"
  success: "#228B22"
  error: "#D32F2F"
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

Capital One's design language positions the bank as a technology company that happens to be a bank. The clean, modern interface centers on the credit card as a design object, with prominent card imagery and straightforward account management. The orange accent adds energy to an otherwise conservative blue palette.

The design system covers the Capital One mobile app, online banking, Capital One Business, Capital One Investing, and the CreditWise credit monitoring tool. The system is designed around the "banking reimagined" philosophy — simple, transparent, and digitally native.

## Colors

Deep blue `#004977` provides the stable foundation used for navigation and primary actions. Orange `#F04E23` is the distinctive secondary that energizes the brand and highlights promotional offers and rewards. The neutral palette uses cool grays that complement the blue. Light blue `#E8F0FE` fills information callouts and selection states.

## Typography

Inter provides clean, technology-focused type across all surfaces. The system uses `16px` body text with `1.45` line-height for readability. Headings use `600` weight. The type scale is efficient — fewer steps than traditional brand systems, reflecting the tech-forward approach. Labels use `500` weight for form fields and navigation.

## Layout

The banking dashboard uses a 12-column grid with `24px` gutters. The card management view prominently features a high-resolution card image as the hero element with available credit and payment actions below. Content max-width is `1120px`. Savings and checking accounts use consistent card-based layouts. The Eno assistant is accessible from any screen via a floating action button.

## Components

Key components include CardHero (high-detail card image with design customization preview), EnoAssistant (browser extension and in-app chat with natural language banking), CreditWiseDashboard (VantageScore with factors, alerts, and simulator), AutoNavigator (car shopping with financing pre-approval), and the PurchaseEraser (points-based purchase cancellation for Venture cardholders).

## Do's and Don'ts

Do feature the physical card design prominently in the account dashboard. Don't use orange for non-promotional UI — reserve it for offers and the brand accent. Do display the credit score on every account dashboard for cardholders. Don't bury the payment due date and minimum payment — show them prominently. Do support card design customization with real-time preview. Don't use the Eno character for security-critical confirmations.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The mobile app uses a card-carousel on the home screen with swipe access to all accounts. Web banking collapses from multi-column to single-column below `768px`. The auto navigator shifts from a side-by-side comparison layout to a vertical stack on mobile. CreditWise remains single-column at all sizes.

## Known Gaps

The Capital One Investing platform uses a different design language from the main banking app. The Eno assistant has inconsistent visual presentation between the mobile app and browser extension. Dark mode is not supported on any Capital One surface. The credit card carousel component has accessibility issues with screen reader announcements.
