---
name: MyFitnessPal
version: beta
description: >
  MyFitnessPal's design system powers the world's largest nutrition and food
  tracking platform. The blue-and-white interface prioritizes calorie logging,
  nutrient tracking, and goal-based meal planning.
colors:
  primary: "#000000"
  secondary: "#0066FF"
  accent: "#E8F0FE"
  background: "#FFFFFF"
  surface: "#F8F8F8"
  ink: "#1A1A1A"
  ink-secondary: "#7A7A7A"
  border: "#E0E0E0"
  success: "#2E8B57"
  error: "#FF3B30"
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
    fontWeight: 600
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

MyFitnessPal's design language makes calorie and nutrition tracking efficient. The blue-accented, data-dense interface is built for speed — users need to log food in seconds. The system supports the world's largest food database with barcode scanning, recipe import, and meal planning.

The design system powers the MyFitnessPal mobile app, web dashboard, and food database API. It serves people tracking weight loss, muscle gain, sports nutrition, and general health.

## Colors

Black `#000000` anchors the brand. Blue `#0066FF` provides the primary accent for the logo and key actions. The neutral palette uses clean whites and grays. The system uses color coding for macronutrient targets (carbs, protein, fat) and calorie budget tracking.

## Typography

Inter provides clean, efficient readability. The system uses compact text sizes for the data-dense food log. Calorie and macronutrient numbers use large, bold type. Body text at `16px` for food descriptions.

## Layout

The app uses a food diary layout with breakfast, lunch, dinner, and snacks sections. The dashboard shows calorie remaining with macronutrient breakdown. The search interface is optimized for speed with recent/frequent foods. Barcode scanning is a primary input method.

## Components

Core components include FoodDiary (daily log with meal sections and calorie totals), CalorieRing (remaining calorie visualization with color coding), MacrosBar (carb/protein/fat breakdown with grams and percentages), BarcodeScanner (instant food lookup), and the RecipeImporter (URL-based recipe parsing with nutrition calculation).

## Do's and Don'ts

Do make food logging as fast as possible — every extra tap reduces adherence. Don't show calorie data without macronutrient context. Do support barcode scanning as a primary input method. Don't shame users for exceeding calorie goals. Do show trends over time, not just daily snapshots. Don't make the food database search slow — speed is critical.

## Responsive Behavior

The mobile app is the primary platform. The web dashboard provides expanded reports and insights. The food diary uses a consistent single-column layout. Data charts adapt to screen width. Barcode scanning is mobile-only.

## Known Gaps

The food database quality varies — user-submitted entries can be inaccurate. Premium subscription is required for micronutrient tracking and advanced insights. Exercise calorie calculations can be unreliable. Integration with other health apps (Apple Health, Google Fit) has inconsistent data sync.
