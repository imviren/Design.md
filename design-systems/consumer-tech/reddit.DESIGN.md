---
name: Reddit
version: beta
description: >
  Reddit's design system serves the front page of the internet with a
  community-first interface. The orange-accented platform balances content
  density with modern readability across millions of communities.
colors:
  primary: "#FF4500"
  secondary: "#000000"
  accent: "#D3D3D3"
  background: "#FFFFFF"
  surface: "#F6F7F8"
  ink: "#1A1A1B"
  ink-secondary: "#787C7E"
  border: "#EDEFF1"
  success: "#46D160"
  error: "#FF4500"
  warning: "#FFB800"
typography:
  display-xl:
    fontFamily: "Reddit Sans"
    fontSize: 72px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Reddit Sans"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  display:
    fontFamily: "Reddit Sans"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  h1:
    fontFamily: "Reddit Sans"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  h2:
    fontFamily: "Reddit Sans"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  h3:
    fontFamily: "Reddit Sans"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  h4:
    fontFamily: "Reddit Sans"
    fontSize: 15px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0em
  body-lg:
    fontFamily: "Reddit Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  body:
    fontFamily: "Reddit Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0em
  body-sm:
    fontFamily: "Reddit Sans"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.01em
  caption:
    fontFamily: "Reddit Sans"
    fontSize: 11px
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: 0.02em
  label:
    fontFamily: "Reddit Sans"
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

Reddit's design language has evolved from a text-heavy legacy interface to a modern, card-based content platform. The signature orange-red Snoo mascot and community-specific theming create a unique identity. The system balances the needs of text-focused discussion communities with image and video content.

The design system powers Reddit web (new Reddit), the Reddit mobile app, Reddit Mod Tools, Reddit Advertising, Reddit Premium, and the developer API. It must accommodate the radical diversity of communities — from r/science to r/aww — while maintaining consistent navigation.

## Colors

Orange-red `#FF4500` is the iconic Reddit color, used for the Snoo mascot, upvote button, and brand elements. The neutral palette uses light grays for cards and surfaces. Upvote/downvote use distinct orange and blue colors. The system supports community-specific theming through custom banner colors and icons.

## Typography

Reddit Sans is the brand's custom typeface, introduced in the 2023 rebrand. The system uses compact sizes for information-dense feeds. Body text at `14px` for post content. Headlines use `700` weight. The type system is designed for high-density scanning.

## Layout

The web uses a two-column layout: content feed (main) and sidebar (community info, rules, moderators). The mobile app uses a single-column feed. Posts use a card-based layout with vote buttons, title, content preview, and comment count. The comment section uses a threaded indented layout.

## Components

Core components include PostCard (title, content preview, vote buttons, comment count, community badge), VoteButton (upvote/downvote with count animation), CommentTree (indented threaded replies with collapse), CommunityHeader (banner, icon, member count, rules), and the AwardBadge (premium awards with animation).

## Do's and Don'ts

Do make voting the most accessible action on every post and comment. Don't hide the subreddit name or community context from feed posts. Do support both card and classic (compact) view modes. Don't auto-play video without user scrolling to it. Do show comment count and allow collapsing threads. Don't use infinite scroll without load-more fallbacks. Do support community-specific styling without breaking core UX.

## Responsive Behavior

Breakpoints at `1200px`, `992px`, `768px`, and `480px`. The two-column web layout collapses to single-column below `992px`. The sidebar becomes a drawer or bottom section. The mobile app uses a bottom tab bar. Comment trees use increased indentation on wider screens.

## Known Gaps

Old Reddit (the legacy interface) is still maintained and uses a completely different design language. The moderator tools have inconsistent UI patterns. Community-specific theming can create accessibility issues. The chat feature uses a different design system from the main feed.
