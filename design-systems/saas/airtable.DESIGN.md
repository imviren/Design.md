---
name: Airtable
version: beta
description: >
  Airtable combines spreadsheet functionality with database power, using a clean, colorful design with a distinctive blue primary and rich interface colors.
colors:
  primary: "#2B7FF5"
  secondary: "#111827"
  accent: "#7C3AED"
  background: "#FFFFFF"
  surface: "#F9FAFB"
  ink: "#111827"
  ink-secondary: "#6B7280"
  border: "#E5E7EB"
  success: "#10B981"
  error: "#EF4444"
  warning: "#F59E0B"
  info: "#2B7FF5"
  record-blue: "#EFF6FF"
  record-green: "#ECFDF5"
  record-red: "#FEF2F2"
  record-yellow: "#FFFBEB"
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

Airtable's design language bridges the gap between the familiarity of spreadsheets and the power of databases. The grid view is the primary interface — rows (records) and columns (fields) in a scrollable table that feels instantly familiar to spreadsheet users. But Airtable layers rich formatting options, color-coded records, linked records, and rich field types (attachments, checkboxes, dropdowns, barcodes) that go far beyond traditional spreadsheets.

The interface is clean and approachable, using white backgrounds and subtle borders to define the grid. The brand blue (#2B7FF5) appears in toolbars, buttons, and selection states. The real visual richness comes from user content: color-coded records, attachment thumbnails, and the field type selector palette give each base (database) a personalized look.

Airtable's design excels at progressive disclosure. The simple grid surface hides powerful features behind right-click menus, drag-and-drop interactions, and the field customization panel. This approach makes the tool accessible to spreadsheet users while providing database-level power to those who seek it.

## Colors

The interface palette is restrained, but user-facing colors cover a wide spectrum for record grouping and field types.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Toolbar, buttons, links |
| Background | {background} | Grid area, page |
| Surface | {surface} | Sidebar, panels |
| Ink | {ink} | Cell text, headings |
| Border | {border} | Grid lines, cell borders |
| Record Blue | {record-blue} | User-applied record color |
| Record Green | {record-green} | User-applied record color |

## Typography

Inter is the UI typeface across all surfaces. The grid uses a compact 13-14px for cell content. Field names are 13px medium, record data is 14px regular. The toolbar uses 14px for buttons and labels.

Display headings on the marketing site use larger Inter with bold weights. The Airtable brand also features a distinctive wordmark with a custom 'A' ligature, but this is limited to the logo.

## Layout

The Airtable grid is the signature layout: a horizontally and vertically scrollable table with frozen columns on the left (typically the primary field). The toolbar sits above the grid with view switcher, field controls, and sharing options. The left sidebar shows table names and the right panel (optional) shows field configuration.

Views (Grid, Calendar, Gallery, Kanban, Form) each have their own layout optimized for the data type. The view switcher is a persistent tab bar, allowing users to toggle between representations of the same data.

## Components

The grid cell is the atomic component. Editable cells show a border on hover, a text cursor on click. Field types determine cell rendering: checkbox cells are centered toggles, attachment cells show thumbnails, select cells show colored pills.

Records can be color-coded with a left-border stripe. The color picker shows the full Airtable palette: blue, green, red, yellow, purple, cyan, orange, and pink. Each with a light tint applied to the full row.

Field headers support sorting, filtering, and grouping via dropdown menus. The field type icon system uses distinct 16px icons for each field type (text, number, select, date, attachment, etc.).

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Keep the grid as the primary interface | Hide data behind complex views |
| Show field types with clear icons | Use generic text labels for field types |
| Support color-coding for records | Overload with color in the interface chrome |
| Use progressive disclosure for advanced features | Show all features at once |
| Make grids responsive and scrollable | Constrain data to a fixed layout |

## Responsive Behavior

Below 1024px the right panel becomes an overlay. Below 768px the grid becomes full-width with horizontal scroll. The toolbar collapses to icon-only. On mobile, Airtable switches to a form view or gallery view by default, since the grid is impractical on small screens.

## Known Gaps

The exact record color values are approximations of the Airtable palette. Field type icon set details are not documented. Interface Builder (custom UI) tokens are omitted. Dark mode palette is not captured (Airtable dark mode availability varies).