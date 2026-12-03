---
name: "ADITYA-X1 Aerospace Editorial"
description: "Dark-first aerospace mission design system pairing Midnight Black and Deep Charcoal surfaces with restrained Rocket Orange and Warm Amber accents."
---

## Overview

ADITYA-X1 — Aerospace Editorial is built for an educational rocket mission by UNIZS Private Limited. The visual language pairs deep night-sky neutrality with the warm, high-energy glow of rocket imagery and student training photography. Rocket imagery is illustrative and does not document a completed ADITYA-X1 launch.

The interface follows a **High-Contrast Editorial & Technical** style. It avoids decorative gradients, neon glows, and unnecessary glassmorphism in favor of crisp typographic hierarchy, disciplined 1px structural dividers, tabular telemetry figures, and generous negative space around genuine photography.

## Colors

The palette is anchored in Midnight Black (`#101014`) and Deep Charcoal (`#25201D`) to let the hero launch photography and student training imagery stand out without visual noise. Rocket Orange (`#F47724`) and Warm Amber (`#F4C16B`) are reserved strictly for meaningful accents: primary actions, mission status indicators, section rules, and key telemetry highlights.

- **Midnight Black (`#101014`):** Primary canvas and deepest background surface.
- **Deep Charcoal (`#25201D`):** Elevated section bands, technical cards, and structural panels.
- **Rocket Orange (`#F47724`):** Primary accent for main CTAs, active states, and mission-critical callouts.
- **Warm Amber (`#F4C16B`):** Secondary warm highlight for countdown telemetry, schedule markers, and subtle borders.
- **Primary Text (`#FFFFFF`) & Secondary Text (`#B8B8B8`):** High-legibility foreground hierarchy on dark surfaces.

```yaml
colors:
  midnight-black: "#101014"
  deep-charcoal: "#25201D"
  rocket-orange: "#F47724"
  warm-amber: "#F4C16B"
  primary-text: "#FFFFFF"
  secondary-text: "#B8B8B8"
  primary: "#F47724"
  on-primary: "#101014"
  primary-container: "#542100"
  on-primary-container: "#FFDBCA"
  secondary: "#F4C16B"
  on-secondary: "#101014"
  secondary-container: "#3B2E27"
  on-secondary-container: "#F4C16B"
  background: "#101014"
  on-background: "#FFFFFF"
  surface: "#101014"
  surface-container-low: "#181617"
  surface-container: "#25201D"
  surface-container-high: "#312A26"
  surface-container-highest: "#3E3530"
  on-surface: "#FFFFFF"
  on-surface-variant: "#B8B8B8"
  outline: "#8B7E77"
  outline-variant: "#3E3530"
  error: "#FFB4AB"
  on-error: "#690005"
  success: "#6DD58C"
  on-success: "#0A3818"
  scrim: "#000000"
```

## Typography

A three-family technical-editorial hierarchy: **Wix Madefor Display** delivers sharp geometric authority for mission titles and section headers; **Instrument Sans** provides clean, open legibility for editorial copy and form controls; **Spline Sans Mono** anchors countdown timers, mission IDs, coordinates, and technical diagrams with `tabular-nums`.

```yaml
typography:
  display-lg:
    fontFamily: "Wix Madefor Display"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 62px
    letterSpacing: -1px
  display-lg-mobile:
    fontFamily: "Wix Madefor Display"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.5px
  display-md:
    fontFamily: "Wix Madefor Display"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 46px
    letterSpacing: -0.5px
  display-md-mobile:
    fontFamily: "Wix Madefor Display"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Wix Madefor Display"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 38px
    letterSpacing: -0.25px
  headline-lg-mobile:
    fontFamily: "Wix Madefor Display"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: 0px
  headline-md:
    fontFamily: "Wix Madefor Display"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Wix Madefor Display"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Instrument Sans"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Instrument Sans"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.5px
  label-md:
    fontFamily: "Spline Sans Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.75px
  label-sm:
    fontFamily: "Spline Sans Mono"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.75px
```

## Layout & Spacing

Desktop layouts use a **12-column Fixed-Max-Width Grid** (`1280px` max container with `32px` page margins and `24px` column gutters). Mobile layouts collapse cleanly to a **Fluid Single-Column Grid** (`16px`–`24px` page margins) while keeping the hero rocket launch centerpiece visible and centered. An 8px base rhythm governs all section padding and card internals.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy is established through **Tonal Layers and Low-Contrast Outlines** rather than drop shadows or blur effects. Alternating bands of `surface` (`#101014`) and `surface-container` (`#25201D`) separate major mission chapters, while `1px` `outline-variant` (`#3E3530`) hairlines define technical specification tables, diagram frames, and interactive cards.

## Shapes

Sharp, precision-machined corners reflect aerospace engineering hardware. Avoid oversized rounded cards; keep radii restrained across buttons, panels, and photographic frames.

```yaml
rounded:
  none: 0px
  sm: 2px
  DEFAULT: 4px
  md: 6px
  lg: 8px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are crisp, mechanical, and restrained. Interactive controls respond within `150ms` using `ease-out`; accordion and panel disclosures settle within `220ms`. No decorative floating loops, pulsing dots, or layout-shifting animations are used.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

Copy is **authoritative, factual, and inspiring without hype**. Mission dates, schedules, and organization information are stated plainly and accurately:

- **Capitalisation:** All-caps for primary mission identity (`ADITYA-X1 STUDENTS' ROCKET MISSION`), button labels (`EXPLORE THE MISSION`, `EVENT DETAILS`), and monospace telemetry eyebrows; sentence case for editorial headings and body copy.
- **Authenticity:** Never invent launch specifications, altitudes, partnerships, or achievements. Label conceptual rocket and payload diagrams clearly as conceptual engineering architectures.
- **Numbers & Dates:** Format dates as `19 December 2026`, times in `IST`, and use `tabular-nums` on all countdown digits and schedule timestamps.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Accordion** → `@components/accordion.html` — `accordion-single`, `accordion-group`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
