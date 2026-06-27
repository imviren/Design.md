---
name: DoorDash
version: beta
description: >
  DoorDash's design system powers food delivery with a bold red-and-white
  interface. The system prioritizes restaurant discovery, order tracking,
  and reliable delivery logistics.
colors:
  primary: "#FF3008"
  secondary: "#000000"
  accent: "#F5F5F5"
  background: "#FFFFFF"
  surface: "#F9F9F9"
  ink: "#1A1A1A"
  ink-secondary: "#7A7A7A"
  border: "#E0E0E0"
  success: "#2E8B57"
  error: "#FF3008"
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
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Inter"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Inter"
    fontSize: 34px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Inter"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Inter"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.3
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
    fontWeight: 600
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

DoorDash's design language brings restaurant-quality meals to your door with a bold, energy-driven interface. The signature red color dominates the experience, from the logo to the delivery tracking. The system balances restaurant discovery (browse, search, filter) with reliable order management (tracking, communication, delivery).

The design system powers the DoorDash consumer app, DoorDash for Drivers (Dasher app), DoorDash for Merchants (Store Manager), DoorDash Drive (white-label delivery), and the DoorDash Caviar brand. It serves consumers, drivers, and restaurants across thousands of cities.

## Colors

Red `#FF3008` is the signature DoorDash color — bold, energetic, and hunger-inducing. It's used for the logo, primary CTAs, and the delivery progress indicator. The palette is clean and simple with white backgrounds and gray surfaces. The system uses high-contrast elements for outdoor readability.

## Typography

Inter is the system typeface. Body text at `16px` for menu items and restaurant names. The system uses `600` weight for prices and order status. The type system is designed for quick scanning of restaurant listings and menus.

## Layout

The app uses a card-based feed for restaurant discovery. Menu browsing uses a category-based layout with item cards. The order tracking screen is full-screen with a progress stepper. The Dasher app uses a map-centric layout optimized for navigation.

## Components

Core components include RestaurantCard (photo, cuisine, rating, delivery time, fee), MenuItem (name, description, price, dietary badges, customization), OrderTracker (real-time progress: placed, confirmed, prepared, picked up, delivered with map), DasherLocation (driver avatar with ETA countdown), and the GroupOrder (shared cart with friends).

## Do's and Don'ts

Do use red consistently for the brand and primary actions. Don't use red for non-interactive decorative elements. Do show delivery fees and estimated times before selecting a restaurant. Don't hide minimum order amounts. Do support Dasher tipping before and after delivery. Don't use generic stock food photography — use actual restaurant photos. Do show estimated delivery time with Dasher assignment updates.

## Responsive Behavior

The consumer app is mobile-first. Caviar uses a premium, darker design language. The Dasher app is optimized for driving use with large touch targets. The merchant portal uses a web dashboard. DoorDash Drive uses a white-label interface.

## Known Gaps

Caviar maintains a separate, premium brand identity within DoorDash. The Dasher app has a different visual language from the consumer app. The merchant portal has less design polish. Dark mode is not available. The web ordering experience differs from the app.
