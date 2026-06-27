---
name: Jira
version: beta
description: >
  Jira is an issue and project tracking platform with a mature, enterprise-oriented design using a deep blue brand and dense, information-rich interfaces.
colors:
  primary: "#0052CC"
  secondary: "#172B4D"
  accent: "#0052CC"
  background: "#FFFFFF"
  surface: "#F4F5F7"
  ink: "#172B4D"
  ink-secondary: "#6B778C"
  border: "#DFE1E6"
  success: "#36B37E"
  error: "#FF5630"
  warning: "#FFAB00"
  info: "#0052CC"
  dark-bg: "#1A2634"
  dark-surface: "#2A3A4E"
  dark-ink: "#E6EDF5"
  dark-ink-secondary: "#8CA1B8"
  dark-border: "#3D5068"
typography:
  display-xl:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.015em
  display-md:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.01em
  display-sm:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: -0.01em
  text-xl:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-lg:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-base:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-sm:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0em
  text-xs:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: 11px
    fontWeight: 400
    lineHeight: 1.35
    letterSpacing: 0em
  mono:
    fontFamily: "SF Mono, JetBrains Mono, monospace"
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

Jira's design language reflects its position as enterprise-grade project management software. The brand blue (#0052CC) is professional and familiar, and the interface is information-dense, designed for power users managing complex workflows. The design prioritizes functionality over beauty, with extensive configuration options, custom fields, and workflow states.

The interface centers on the issue (ticket) as the atomic unit. Issues are displayed in a list or board (kanban/scrum) view, with a rich detail panel showing description, comments, attachments, linked issues, and workflow transitions. The issue detail view is a two-column layout: left for description and comments, right for fields (status, assignee, priority, story points, sprint).

Jira's complexity is its defining design challenge. The interface must accommodate custom workflows, permissions, screens, and fields while remaining navigable. The Atlassian Design System provides the component foundation, shared across Jira, Confluence, and other Atlassian products. This consistency means users moving between products find familiar patterns.

## Colors

The blue palette is institutional and professional. Issue priority colors are red (highest), orange (high), yellow (medium), green (low), gray (none).

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Links, active nav, CTAs |
| Background | {background} | Main content |
| Surface | {surface} | Sidebar, issue backgrounds |
| Ink | {ink} | Headings, body text |
| Border | {border} | Table dividers |
| Success | {success} | Done status |
| Error | {error} | Highest priority, blocked |

## Typography

Jira uses Inter as a preferred font with system font fallbacks. The UI uses a compressed scale: issue titles at 15px, field labels at 12px, metadata at 11px. This density is necessary for the complex data displays. Marketing uses larger display sizes.

Monospace uses SF Mono on Apple platforms. Code appears in issue descriptions and code review contexts.

## Layout

Jira uses a sidebar-main layout: 240px sidebar (projects, filters, boards) and fluid main area. The project page shows the board or list view with a project header bar. The issue detail page uses a two-column layout with the main content on the left and issue metadata on the right.

The kanban board uses horizontal columns (To Do, In Progress, Done) with issue cards that can be dragged between columns. Scrum boards include a backlog panel on the left.

## Components

Issue cards on the board show: issue key (12px gray), summary (14px), priority icon, assignee avatar (24px), and status badge. Cards have {surface} background, {border} stroke, 8px padding, and {rounded} md (6px).

The workflow transition component shows available transitions as buttons (e.g., "Start Progress," "Done"). Transitions are styled as compact buttons with the status color.

Priority indicators: highest (red square), high (orange diamond), medium (yellow triangle), low (green circle), none (gray dot). These shapes aid colorblind users.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Keep issue detail scannable with clear sections | Make issue pages feel overwhelming |
| Use priority shapes and colors consistently | Rely on color alone for priority |
| Support customizable workflows | Force a rigid workflow structure |
| Provide both list and board views | Restrict to a single view |
| Make configuration accessible but organized | Hide settings or make them too complex |

## Responsive Behavior

Below 1280px issue detail switches to single-column. Below 1024px sidebar collapses. Below 768px kanban boards become a list view. The backlog panel becomes a separate tab on mobile.

## Known Gaps

Jira's extensive customization means many visual details vary by instance. The exact blue (#0052CC) is the Atlassian brand blue. Dark mode (Jira Dark) colors are approximations. The Atlassian Design System (ADS) has more comprehensive documentation.