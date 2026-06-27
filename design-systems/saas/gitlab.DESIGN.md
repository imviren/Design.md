---
name: GitLab
version: beta
description: >
  GitLab is a DevOps platform with a clean, functional design using an orange brand color and a comprehensive, integrated tool interface.
colors:
  primary: "#FC6D26"
  secondary: "#231F20"
  accent: "#FC6D26"
  background: "#FFFFFF"
  surface: "#F8F9FA"
  ink: "#231F20"
  ink-secondary: "#6B7280"
  border: "#E2E4E8"
  success: "#22C55E"
  error: "#EF4444"
  warning: "#FC6D26"
  info: "#3B82F6"
  dark-bg: "#1E1E1E"
  dark-surface: "#2D2D2D"
  dark-ink: "#F0F0F0"
  dark-ink-secondary: "#8B8B8B"
  dark-border: "#404040"
typography:
  display-xl:
    fontFamily: "Inter"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.03em
  display-lg:
    fontFamily: "Inter"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.025em
  display-md:
    fontFamily: "Inter"
    fontSize: 30px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.02em
  display-sm:
    fontFamily: "Inter"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: -0.015em
  text-xl:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  text-lg:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  text-base:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-sm:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0em
  text-xs:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0em
  mono:
    fontFamily: "JetBrains Mono, monospace"
    fontSize: 13px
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

GitLab's design language reflects its identity as a comprehensive DevOps platform — functional, integrated, and consistent across the entire software development lifecycle. The brand orange (#FC6D26) is warm and energetic, differentiating GitLab from the blue-dominated developer tools market. The design prioritizes clarity and consistency over visual drama.

The interface follows a predictable pattern across all tools (repos, CI/CD, issues, wiki, packages): a top navigation bar, a left sidebar, and a main content area. This consistency means that once a user understands GitLab's layout, they can navigate any section without relearning the interface. The orange accent is used sparingly — primarily in the logo, the navigation "create" button, and pipeline status indicators.

GitLab's recent design evolution has moved toward cleaner, more modern aesthetics with increased whitespace and refined typography. The Pajamas design system (GitLab's internal design system) provides a comprehensive component library with accessibility baked in. Dark mode is available across the platform.

## Colors

The orange brand is supported by a warm neutral palette. The pipeline status color system is critical to the experience.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Brand, create button, links |
| Background | {background} | Light mode |
| Surface | {surface} | Cards, sidebar |
| Ink | {ink} | Body text |
| Dark BG | {dark-bg} | Dark mode |
| Border | {border} | Dividers |
| Success | {success} | Pipeline passed |
| Error | {error} | Pipeline failed |
| Warning | {warning} | Pipeline running |

## Typography

Inter is the single typeface across all of GitLab. Marketing pages use larger display sizes (56px hero). The product uses a tight scale with 14px as the UI base. Code uses JetBrains Mono at 13px.

The Pajamas design system defines a strict type scale with specific usage rules for each token. The hierarchy is clear: page titles at 22px, section headings at 16px, body at 14px, labels at 13px.

## Layout

GitLab uses a consistent layout across all sections: 56px top bar, 240px sidebar (collapsible), and fluid main content area. The sidebar has categorized navigation with expandable sections. The top bar shows breadcrumbs, the project name, and utility actions.

The merge request view uses a split layout: diff on the left (60%), discussion on the right (40%). The CI/CD pipeline view uses a horizontal flow diagram showing stages and jobs. The issue board uses a kanban-style column layout.

## Components

The pipeline status indicator is GitLab's signature component: a horizontal flow of stages (build, test, deploy), each with individual job status. Colors: passed (green), failed (red), running (orange), pending (gray), canceled (neutral).

Merge request widgets show status: pipeline status, approvals, merge conflicts, and discussion count. Each widget is a collapsible card with a colored icon.

Sidebar navigation items are 40px height with 8px padding. Active items use a {primary} orange left-border. Sub-items are indented by 16px.

Buttons use 36px height with {rounded} md (6px). The primary CTA uses {primary} orange fill. The "Create" button (new project, new MR, etc.) is consistently orange.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Keep layout consistent across all tools | Vary navigation patterns per section |
| Use orange for primary actions and pipeline running | Use orange for non-interactive elements |
| Show pipeline status prominently | Hide CI/CD results in sub-menus |
| Make merge request discussions clear | Let inline discussions get lost |
| Support dark mode consistently | Have dark mode be incomplete |

## Responsive Behavior

Below 1024px the sidebar collapses to icon-only with flyout menus. Below 768px the MR diff/ discussion split becomes single-column with toggles. The issue board switches from columns to a list view on mobile. Code blocks become horizontally scrollable.

## Known Gaps

GitLab's Pajamas design system has specific component implementations not captured here. The exact orange (#FC6D26) is the current brand color but has shifted over versions. Dark mode may not be complete across all sections. Pipeline visualization details may vary by configuration.