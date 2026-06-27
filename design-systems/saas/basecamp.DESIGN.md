---
name: Basecamp
version: beta
description: >
  Basecamp is a project management and team communication tool with a warm, distinctive design using a rustic orange-brown palette and card-based layout.
colors:
  primary: "#3D6B7A"
  secondary: "#283D4A"
  accent: "#E9B741"
  background: "#F5F0EB"
  surface: "#FFFFFF"
  ink: "#283D4A"
  ink-secondary: "#6B7B82"
  border: "#E0D8CF"
  success: "#718C62"
  error: "#C24A3D"
  warning: "#E9B741"
  info: "#3D6B7A"
typography:
  display-xl:
    fontFamily: "Basecamp Sans, Inter, sans-serif"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.01em
  display-lg:
    fontFamily: "Basecamp Sans, Inter, sans-serif"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.01em
  display-md:
    fontFamily: "Basecamp Sans, Inter, sans-serif"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0em
  display-sm:
    fontFamily: "Basecamp Sans, Inter, sans-serif"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0em
  text-xl:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  text-lg:
    fontFamily: "Inter"
    fontSize: 15px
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
    fontFamily: "SF Mono, monospace"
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

Basecamp's design language is warm, human, and distinctly non-corporate. The palette uses earth tones — teal-blue (#3D6B7A), warm white (#F5F0EB), and a signature gold accent (#E9B741). This creates a calm, approachable feel that sets Basecamp apart from the cool blues and grays of competitors like Asana and Jira.

The interface is card-based and organized around projects. Each project is a card showing recent activity, upcoming deadlines, and team members. The layout is intentionally less dense than typical PM tools — Basecamp advocates for "fewer features, better execution," and the design reflects this philosophy with generous whitespace and clear visual hierarchy.

Basecamp uses its own custom typeface, Basecamp Sans, for headings and brand text. The interface emphasizes readability and calmness, with muted colors and intentional spacing. The gold accent is used sparingly for highlights, stars, and special indicators.

## Colors

The warm, muted palette is one of the most distinctive in SaaS. Dark mode is not standard.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Brand, links, headers |
| Accent | {accent} | Starred items, highlights |
| Background | {background} | Page background (warm white) |
| Surface | {surface} | Cards, white panels |
| Ink | {ink} | Body text |
| Ink Secondary | {ink-secondary} | Dates, metadata |
| Border | {border} | Card outlines |
| Success | {success} | Completed tasks |

## Typography

Basecamp Sans is the custom display typeface, used for headings and the brand wordmark. Inter is used for body text and UI labels. The scale is moderate: 40px hero headings down to 12px metadata.

Body text is 14px at 1.5 line-height. The reading experience is comfortable without being excessively large.

## Layout

Basecamp uses a card-based project grid on the home page. Each card shows: project name, recent activity preview, and team member avatars. Clicking opens the project detail view: a two-column layout with the message board on the left and the to-do list on the right.

The to-do list is a simple vertical list with checkboxes. Each to-do shows the task name, assignee, and due date. Completed items are struck through.

## Components

The project card is the primary navigational component. Cards are {surface} with {border} stroke and {rounded} lg (8px). Cards show a preview of recent activity (last message or completed to-do). Hover reveals a subtle shadow.

The to-do checkbox is a signature component: a 20x20px square with rounded corners. Checked state shows the checkmark with {success} green. The transition is smooth at 200ms.

The message board shows threaded conversations with author avatar (36px), name, timestamp, and message preview. Replies are indented below the parent message.

Buttons use rounded corners ({rounded} sm at 4px) with {primary} teal fill. The gold accent is used for star/unstar actions.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Use warm, muted earth tones | Use cool, corporate blues |
| Keep the interface calm and uncluttered | Overwhelm with data density |
| Use cards for project organization | Use complex nested hierarchies |
| Show recent activity on the home page | Require navigation to see updates |
| Keep the gold accent for special items | Overuse accent colors |

## Responsive Behavior

Below 1024px the project grid switches from multi-column to single-column. Below 768px the project detail view stacks vertically. The message board and to-do list become tab-switched on mobile.

## Known Gaps

Basecamp Sans is a custom commercial font — exact metrics may vary. The warm background (#F5F0EB) is approximated. Basecamp 4 may have different design tokens from Basecamp 3. Dark mode is not supported.