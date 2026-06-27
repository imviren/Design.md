---
name: Garmin
version: beta
description: >
  Garmin's design system powers premium fitness and navigation devices with a
  data-dense, professional interface. The system prioritizes accuracy, battery
  efficiency, and outdoor-readability for athletes and adventurers.
colors:
  primary: "#000000"
  secondary: "#00B2FF"
  accent: "#F5F5F5"
  background: "#FFFFFF"
  surface: "#F8F8F8"
  ink: "#1A1A1A"
  ink-secondary: "#7A7A7A"
  border: "#E0E0E0"
  success: "#2E8B57"
  error: "#C62828"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "Garmin"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Garmin"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Garmin"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Garmin"
    fontSize: 34px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Garmin"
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

Garmin's design language reflects its engineering-driven brand. The interface prioritizes data density and customization — users can configure their device screens to show exactly the metrics they want. The system must work across watches, cycling computers, aviation displays, and marine chartplotters.

The design system powers Garmin Connect (mobile app and web), Garmin wearable OS, and the various Garmin device interfaces. It serves athletes, outdoor adventurers, pilots, and mariners.

## Colors

Black `#000000` dominates the always-on display interface for battery efficiency. Blue `#00B2FF` provides a bright accent for GPS signal, Bluetooth, and active indicators. The palette uses high-contrast combinations for outdoor readability in bright sunlight.

## Typography

Garmin uses a custom typeface for device screens, optimized for small, pixel-packed displays. Inter provides the web and app typography. The type system includes specialized numeric fonts for GPS coordinates, altitude, and pace/ speed data.

## Layout

The Garmin Connect app uses a dashboard with activity cards. Device watch faces are customizable with user-selectable data fields. The web dashboard provides expanded data analysis. Activity detail pages use a multi-section layout with maps, charts, and splits.

## Components

Core components include DataField (user-customizable metric display for any activity), ActivitySummary (route map, time, distance, pace, heart rate, elevation), GPSMap (route visualization with waypoints), TrainingPlan (structured workout with intervals), and the BodyBattery (energy level visualization for readiness).

## Do's and Don'ts

Do allow maximum data field customization — it's Garmin's core value proposition. Don't use battery-draining animations on always-on displays. Do support outdoor-readable brightness levels and high-contrast modes. Don't sacrifice GPS accuracy for interface aesthetics. Do show elevation data alongside pace/distance. Don't auto-sync data over cellular without user preference.

## Responsive Behavior

Device screens use fixed resolutions optimized for specific hardware. The Connect app uses responsive mobile layouts. The web dashboard uses desktop-optimized data views. Activity data pages adapt from multi-column (desktop) to single-column (mobile).

## Known Gaps

The Garmin ecosystem includes dozens of devices with different screen sizes and capabilities — design consistency is an ongoing challenge. The Connect app has feature parity issues between iOS and Android. Watch face customization is complex for casual users. The web dashboard is less polished than the mobile app.
