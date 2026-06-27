---
name: Docker
version: beta
description: >
  Docker is a container platform with a clean, modern design using a deep blue brand color and a focus on developer workflow visualization.
colors:
  primary: "#0DB7ED"
  secondary: "#384D54"
  accent: "#0DB7ED"
  background: "#FFFFFF"
  surface: "#F5F7F8"
  ink: "#2C3E50"
  ink-secondary: "#7F8C8D"
  border: "#E0E6E8"
  success: "#22C55E"
  error: "#E74C3C"
  warning: "#F39C12"
  info: "#0DB7ED"
  dark-bg: "#1A242B"
  dark-surface: "#243137"
  dark-ink: "#E8EEF0"
  dark-ink-secondary: "#8BA0A8"
  dark-border: "#35454D"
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

Docker's design language centers on the container metaphor — building, shipping, and running applications as standardized units. The brand blue (#0DB7ED) is bright and approachable, a cyan-leaning blue that stands out against the darker developer tool landscape. The Docker logo (the container ship carrying stacked boxes) is one of the most recognizable in tech.

Docker Desktop is the primary product interface, providing a visual dashboard for managing containers, images, volumes, and networks. The design uses a sidebar-main layout with container status indicators, resource usage graphs, and log viewers. Each container is shown as a card with status (running/stopped), port mappings, and resource consumption.

Docker Hub and the Docker documentation use a shared design language. The Hub uses a search-first layout for finding images, with cards showing pull counts, stars, and OS/architecture support. The documentation uses the same sidebar-content layout with a code-focused presentation.

## Colors

The cyan-blue palette is friendly and technical. Dark mode is available across Docker products.

| Token | Value | Usage |
|-------|-------|-------|
| Primary | {primary} | Brand, running state, links |
| Secondary | {secondary} | Text, navigation |
| Background | {background} | Marketing, docs |
| Surface | {surface} | Cards, panels |
| Dark BG | {dark-bg} | Docker Desktop dark mode |
| Ink | {ink} | Body text |
| Border | {border} | Dividers |
| Success | {success} | Container running |

## Typography

Inter is the interface typeface across all Docker surfaces. The scale is conventional: 56px hero headings down to 12px labels. Docker Desktop uses 14px for most UI text.

Code uses JetBrains Mono at 13px. Dockerfiles and compose files are syntax-highlighted with the brand blue for keywords.

## Layout

Docker Desktop uses a sidebar-main layout with a 240px sidebar. The sidebar shows container list, images, volumes, and networks. The main area shows details for the selected resource.

The container detail view shows: status header, logs (scrollable), stats (CPU, memory, network), and terminal access. Logs use monospaced rendering with timestamps.

Docker Hub uses a search-centered layout with an image grid. Each result card shows the image name, description, pull count, and badges (official, verified).

## Components

Container cards show the container name, image, status badge, and port mappings. Running containers have a {primary} green dot, stopped containers show a gray dot. Cards are 56px height with 12px padding.

The log viewer is a virtualized monospaced list with timestamps. Log colors follow standard conventions: white for info, yellow for warnings, red for errors.

The terminal tab provides an in-browser shell into the container. It uses a dark background with green prompt.

Buttons use 36px height with {rounded} md (6px). Primary actions use {primary} blue fill. The "Run" button and "Pull" button use the brand blue.

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Show container status clearly | Use ambiguous status indicators |
| Make logs readable and searchable | Show raw log output without formatting |
| Display resource usage graphically | Use only raw number displays |
| Keep the container list scannable | Overcrowd with too many columns |
| Provide terminal access in the UI | Force CLI-only interaction |

## Responsive Behavior

Docker Desktop is a desktop application (macOS, Windows, Linux). Window resizing collapses the sidebar to icon-only below 1024px. Container stats become single-column below 768px. Docker Hub responsive at 768px breakpoint.

## Known Gaps

Docker Desktop UI is platform-specific in many details. The exact blue (#0DB7ED) is the Docker brand color. Docker Hub and Docker Desktop may use slightly different palettes. The Compose UI (Docker Desktop feature) uses additional visual patterns not captured here.