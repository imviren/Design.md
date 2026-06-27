---
name: Rivian
version: beta
description: >
  Rivian's design system represents a new generation of automotive brand built
  for the electric adventure era. The forest-green palette and outdoor-inspired
  aesthetic communicate sustainability and capability.
colors:
  primary: "#3DC06E"
  secondary: "#1A1A1A"
  accent: "#E6F7EC"
  background: "#FFFFFF"
  surface: "#F7FAF8"
  ink: "#1A1A1A"
  ink-secondary: "#6B7C93"
  border: "#DCE5E0"
  success: "#3DC06E"
  error: "#E34F4F"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "Rivian Sans"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Rivian Sans"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Rivian Sans"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Rivian Sans"
    fontSize: 34px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Rivian Sans"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Rivian Sans"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Rivian Sans"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "Rivian Sans"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0.01em
  body:
    fontFamily: "Rivian Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.01em
  body-sm:
    fontFamily: "Rivian Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.01em
  caption:
    fontFamily: "Rivian Sans"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.02em
  label:
    fontFamily: "Rivian Sans"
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

Rivian's design language is built from the ground up for an electric adventure brand. The distinctive forest green, clean typography, and outdoor-inspired visual system communicate a mission-driven company that builds vehicles for exploration. The interface is as thoughtful and sustainable as the vehicles themselves.

The system powers Rivian.com, the Rivian mobile app, the Rivian infotainment interface, the R1T and R1S configurator, and the Adventure Network charging portal. Every pixel works to build trust in a new automotive brand.

## Colors

Rivian green `#3DC06E` is the signature brand color — fresh, sustainable, and distinctive in an automotive landscape dominated by blue and red. Dark gray `#1A1A1A` provides contrast for navigation and technical UI. The palette uses warm, earthy neutrals (`#F7FAF8`) that reinforce the outdoor adventure positioning.

## Typography

Rivian Sans is a custom typeface designed to feel modern, approachable, and outdoorsy. The system uses `700` weight for headlines, `600` for subheadings, and `400` for body text. Body text uses generous `1.5` line-height for a comfortable, editorial feel. The type system avoids aggressive styling — even the bold weights feel friendly.

## Layout

A 12-column grid with `32px` gutters — slightly wider than typical for a premium feel. Vehicle pages feature the truck or SUV in dramatic outdoor settings. The configurator uses a full-bleed image layout with a bottom bar for options. Content max-width is `1200px`. The system uses generous whitespace, particularly around sustainability and capability data.

## Components

Key components include the AdventureHero (Rivian vehicle in outdoor setting with elevation and GPS coordinates overlay), GearGuard (vehicle security camera feed with motion alerts), TeslaSuperchargerAccess (charging network integration with adapter status), TripPlanner (route with charging stops and elevation profile), and the RivianApp (vehicle status, climate control, and camp mode controls).

## Do's and Don'ts

Do use the Rivian green as the primary brand color on every interface. Don't show the vehicle in urban settings — Rivian is an adventure brand. Do feature the gear tunnel and frunk storage prominently. Don't use fossil fuel imagery or language. Do show the quad-motor torque vectoring visualization. Don't compare directly to other automakers — let the product speak for itself. Do support camp mode and pet mode features in the app.

## Responsive Behavior

Breakpoints at `1280px`, `1024px`, `768px`, and `480px`. The configurator switches from full-bleed layout with bottom bar (desktop) to full-screen image with floating controls (mobile). The mobile app is the primary owner touchpoint. Vehicle galleries shift from grid to full-screen immersive swipe on mobile. The trip planner is responsive with map and elevation profile adapting.

## Known Gaps

As a newer brand, the design system is still maturing — component documentation is less comprehensive than established automakers. The infotainment system software is rapidly evolving, with UI changes arriving via OTA updates. Dark mode is implemented in the app but not on the website. Accessibility patterns are still being standardized across products.
