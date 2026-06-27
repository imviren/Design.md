---
name: Instagram
version: beta
description: >
  Instagram's design system centers visual storytelling through photos and
  videos. The gradient sunset palette and clean white interface let user
  content shine while providing seamless sharing and discovery tools.
colors:
  primary: "#E4405F"
  secondary: "#000000"
  accent: "#833AB4"
  background: "#FFFFFF"
  surface: "#FAFAFA"
  ink: "#262626"
  ink-secondary: "#8E8E8E"
  border: "#DBDBDB"
  success: "#00C853"
  error: "#ED4956"
  warning: "#F5A623"
typography:
  display-xl:
    fontFamily: "Instagram Sans"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Instagram Sans"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Instagram Sans"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Instagram Sans"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Instagram Sans"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Instagram Sans"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Instagram Sans"
    fontSize: 15px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "Instagram Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  body:
    fontFamily: "Instagram Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0em
  body-sm:
    fontFamily: "Instagram Sans"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.01em
  caption:
    fontFamily: "Instagram Sans"
    fontSize: 11px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.02em
  label:
    fontFamily: "Instagram Sans"
    fontSize: 12px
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

Instagram's design language is built around visual content. The clean, minimal interface provides a stage for photos and videos, with the signature gradient (pink to purple to orange) used primarily for the app icon and Stories ring. The system prioritizes immersive, full-screen visual experiences over textual information.

The design system powers the Instagram mobile app, web browser version, Instagram Stories, Reels, IGTV, Shopping, and Threads (as a separate but related app). It must serve creators, businesses, and casual users across different interaction modes.

## Colors

The signature coral-pink `#E4405F` and purple `#833AB4` form the famous gradient. The feed uses a clean white background with `#262626` text. Secondary text `#8E8E8E` is used for metadata. The gradient is reserved for the app icon and Stories ring — not applied broadly across the UI.

## Typography

Instagram Sans is a custom typeface designed for the brand. The system uses compact body sizes (`14px`) since the visual content is the primary focus. Bold weights are used for usernames and action labels. The typeface is designed with social media readability in mind.

## Layout

The mobile app uses a single-column feed layout with a bottom tab bar (home, search, reels, shop, profile). The camera/gallery is accessed via a top action. Stories appear as a horizontal row above the feed. The web version uses a two-column layout with the feed on the left and suggestions on the right.

## Components

Core components include StoryRing (gradient circle with user avatar), FeedPost (image/video with user header, caption, like/comment/share actions), ExploreGrid (photocentric multi-size grid layout), ReelsPlayer (full-screen vertical video with interaction sidebar), and the ProfileGrid (photo thumbnail grid with bio and stats).

## Do's and Don'ts

Do let user content be the hero — minimize UI chrome. Don't use the gradient broadly in the UI — reserve it for the app icon and Stories. Do support dark mode with appropriate re-skinning. Don't use text-heavy layouts — keep descriptions secondary to visuals. Do support pinch-to-zoom on images. Don't interrupt the feed with non-content elements.

## Responsive Behavior

The mobile app is the primary platform with the web version as a secondary experience. The feed is single-column at all sizes. The explore page uses a multi-size grid that reflows based on viewport width. Stories are always full-screen vertical. The web version adds sidebar navigation that the mobile version replaces with tab bar navigation.

## Known Gaps

Threads uses a separate design language (text-first, decentralized). IGTV has been integrated into the main app but retains some unique UI patterns. Creator tools (insights, promotions) have different visual density than the main feed. Accessibility of Stories for screen reader users needs improvement.
