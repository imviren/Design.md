---
name: Asana
version: beta
description: >
  Asana is a work management platform with a clean, colorful design using a distinctive rose-coral brand color and multi-view project layouts.
colors:
  primary: "#F06A6A"
  secondary: "#1A1A2E"
  accent: "#F06A6A"
  background: "#FFFFFF"
  surface: "#F8F9FA"
  ink: "#1A1A2E"
  ink-secondary: "#6B7280"
  border: "#E2E4EB"
  success: "#22C55E"
  error: "#EF4444"
  warning: "#F59E0B"
  info: "#F06A6A"
  dark-bg: "#1A1A2E"
  dark-surface: "#2D2D45"
  dark-ink: "#E8E8F0"
  dark-ink-secondary: "#8888AA"
  dark-border: "#3D3D55"
typography:
  display-xl:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Inter, sans-serif"
    fontSize: 52px
    fontWeight: 700
    lineHeight: 1.0
    letterSpacing: -0.025em
  display-lg:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Inter, sans-serif"
    fontSize: 38px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  display-md:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Inter, sans-serif"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.015em
  display-sm:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Inter, sans-serif"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: -0.01em
  text-xl:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Inter, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-lg:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Inter, sans-serif"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-base:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Inter, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0em
  text-sm:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Inter, sans-serif"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0em
  text-xs:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Inter, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0em
  mono:
    fontFamily: "SF Mono, JetBrains Mono, monospace"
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

Asana's design language is recognizable by its warm coral-pink brand color (#F06A6A), which stands out in the project management category dominated by blues and purples. The design is clean, optimistic, and task-focused, with a strong emphasis on clarity and progress visibility. The brand communicates "organized and moving forward."

The interface offers multiple project views: list, board (kanban), timeline (Gantt), calendar, and goals. Each view is accessible from the project header, maintaining consistency while adapting to the task at hand. The list view is the default and most polished — tasks are organized in hierarchical sections with clear indent levels, assignee avatars, due dates, and custom fields.

Asana's design emphasizes social features: task comments, project conversations, and status updates create a communication layer within the project management structure. The recently redesigned interface uses a left sidebar for navigation, a top bar for project context, and a fluid work area. The coral accent appears in the sidebar active state, progress bars, and key CTAs.

## Colors

The coral palette is warm and motivating. The interface uses clean white backgrounds with the coral accent as the primary interactive color.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Brand, CTAs, progress bars |
| Background | {background} | Main work area |
| Surface | {surface} | Sidebar, panels |
| Ink | {ink} | Task titles, body text |
| Ink Secondary | {ink-secondary} | Due dates, metadata |
| Border | {border} | Task dividers |
| Dark BG | {dark-bg} | Dark mode |

## Typography

Asana uses the system font stack with Inter as a named option. The product uses 14px as the UI base. Task titles are 14px medium, section headers are 14px bold, and metadata is 12-13px. Display headings in marketing use larger sizes up to 52px.

Monospace uses SF Mono on Apple platforms and JetBrains Mono on others. Code blocks appear in the descriptions and comments fields.

## Layout

The main layout uses a three-column structure: 240px sidebar (projects, teams, inbox), 48px project tab bar, and fluid content area. The sidebar is collapsible to icon-only. The project header shows the project name, view switcher, and key actions.

The list view organizes tasks in a single scrollable list with alternating row backgrounds. Tasks are indented to show parent-child relationships. The kanban board uses horizontal columns with compact cards.

## Components

Task rows in list view show: completion checkbox (20x20px), task title, assignee avatar (24px), due date badge, and custom field pills. Rows are 48px with 8px padding. Hover reveals a "..." menu.

The completion checkbox is Asana's signature interaction. Checking it triggers a celebratory animation — a small burst of confetti in the brand coral. The task animates to the bottom of the list with a smooth 300ms transition.

The timeline view (Gantt) shows tasks as horizontal bars on a calendar axis. Bar color defaults to {primary} coral. Dependencies are shown as connecting arrows.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Use coral for primary actions and progress | Overuse the accent on non-interactive elements |
| Show task hierarchy with indentation | Flatten all tasks to the same level |
| Provide multiple project views | Force a single view type |
| Celebrate completions with animation | Make task completion feel mundane |
| Keep navigation predictable and consistent | Change layout patterns between sections |

## Responsive Behavior

Below 1024px the sidebar collapses to icon-only. Below 768px list view becomes single-column with inline task details. Kanban columns become a horizontal scrollable strip. The timeline view simplifies to a date-only list. Touch targets increase to 44px minimum on mobile.

## Known Gaps

Asana's exact coral (#F06A6A) may vary between brand versions. The confetti celebration animation is a known feature but exact timing is estimated. Dark mode colors are approximations. Asana's recent design updates may have changed some tokens.