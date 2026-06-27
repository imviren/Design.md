---
name: GitHub
version: beta
description: >
  GitHub is the world's largest code hosting platform with a clean, utilitarian design using a deep blue-black brand and developer-first interface patterns.
colors:
  primary: "#24292F"
  secondary: "#0969DA"
  accent: "#0969DA"
  background: "#FFFFFF"
  surface: "#F6F8FA"
  ink: "#24292F"
  ink-secondary: "#656D76"
  border: "#D0D7DE"
  success: "#1A7F37"
  error: "#CF222E"
  warning: "#9A6700"
  info: "#0969DA"
  dark-bg: "#0D1117"
  dark-surface: "#161B22"
  dark-ink: "#E6EDF3"
  dark-ink-secondary: "#8B949E"
  dark-border: "#30363D"
  dark-success: "#3FB950"
  dark-error: "#F85149"
  dark-warning: "#D29922"
typography:
  display-xl:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.03em
  display-lg:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.025em
  display-md:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: 30px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.02em
  display-sm:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: -0.015em
  text-xl:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Noto Sans, Helvetica, Arial, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-lg:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Noto Sans, Helvetica, Arial, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-base:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Noto Sans, Helvetica, Arial, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-sm:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Noto Sans, Helvetica, Arial, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-xs:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Noto Sans, Helvetica, Arial, sans-serif"
    fontSize: 10px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0em
  mono:
    fontFamily: "SFMono-Regular, SF Mono, Menlo, Consolas, monospace"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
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
  md: 6px
  lg: 8px
  xl: 12px
  full: 9999px
---

## Overview

GitHub's design language is utilitarian and durable. The interface has evolved over nearly two decades but retains its core DNA: a code-focused layout, a strong typographic hierarchy, and a neutral color palette that puts the content (code, issues, PRs) front and center. The dark mode (GitHub Dark) has become the default for many developers, using a deep navy-black palette (#0D1117) with warm gray tones.

The repository view is the core layout pattern: a top bar with repo metadata (stars, forks, watchers), a tab navigation (Code, Issues, Pull Requests, etc.), and the file listing or code view. This pattern has been stable for years and is instantly recognizable. The code view uses syntax highlighting across hundreds of languages, with line numbers and blame annotations.

GitHub's design extends far beyond code hosting: the issue tracker, pull request interface, actions workflows, discussions, and project boards each have their own layout patterns while sharing the consistent header and sidebar structure. The Primer design system provides the component foundation.

## Colors

The neutral palette is intentional — code provides the visual interest. The blue accent signals interactivity.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Header, text, brand |
| Accent | {accent} | Links, active states |
| Background | {background} | Light mode |
| Surface | {surface} | Cards, sidebar |
| Dark BG | {dark-bg} | Dark mode (growing default) |
| Dark Surface | {dark-surface} | Dark mode cards |
| Border | {border} | Code line dividers |
| Dark Success | {dark-success} | Merged PR, passed checks |

## Typography

GitHub uses the system font stack (-apple-system, BlinkMacSystemFont, Segoe UI, Noto Sans, Helvetica, Arial) for UI text, ensuring native rendering on every platform. Body text is 14px — smaller than most SaaS — fitting more information on screen. Code uses SF Mono on Apple platforms and Consolas on Windows, at 12px.

This system font approach is unusual among SaaS brands but works because GitHub's audience values familiarity and performance over brand-specific typography.

## Layout

The repository page is the signature layout: 56px header, 48px repo nav bar, and a fluid content area. The file listing shows files as a table with name, message, and timestamp. The code view shows the file content with line numbers in a scrollable pane.

The pull request view uses a split layout with diff on the left (70%) and conversation on the right (30%). The diff shows file changes with green/red line highlighting.

The issue list uses a table layout with title, labels, milestone, and assignee. Each row is 48px with compact padding.

## Components

The diff view is GitHub's most detailed component. Changed lines show with {success} green background for additions and {error} red background for deletions. Inline comments appear as cards attached to specific lines with indentation.

Labels are small colored pills used to categorize issues and PRs. Label colors are user-configurable but default to a 14-color palette.

The merge button shows status: green "Merge pull request" when ready, gray when blocked, red when conflicts exist. The button text updates contextually.

Profile avatars are 20px (inline), 40px (list items), or 80px (profile page). Avatars are rounded to full circles.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Keep the code view as the primary focus | Hide code behind UI chrome |
| Use system fonts for native performance | Use custom fonts that delay rendering |
| Show diff context clearly with colors | Make changes hard to distinguish |
| Use labels and milestones for organization | Let issues lack categorization |
| Keep the PR conversation inline with the diff | Separate discussion from code |

## Responsive Behavior

Below 1024px the repository sidebar moves below the content. Below 768px the PR diff/conversation split stacks vertically. The code view becomes horizontally scrollable on small screens. The mobile experience uses a bottom tab bar (Home, Issues, PRs, Profile).

## Known Gaps

GitHub's Primer design system has extensive documentation not captured here. The exact system fonts vary by OS. Dark mode colors are from the Primer Dark palette. Copilot and Codespaces UI components are not documented. Some newer GitHub features may use different design patterns.