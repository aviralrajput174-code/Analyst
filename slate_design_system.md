---
name: "Slate"
description: "Instrument-panel light-mode design system for SquadPulse with Inter and JetBrains Mono typography, hairline grids, dense tables, and a single vivid cobalt accent."
---

## Overview

Slate is an instrument-panel design system built for SquadPulse, an engineering team analytics dashboard. It pairs crisp, high-density data presentation with calm, understated surfaces so engineering leads and developers can scan velocity, sprint schedules, PR throughput, and blockers without visual noise.

The aesthetic is **Corporate / Modern** with an **Instrument Panel** discipline: light-mode neutral surfaces (`#FAFBFD` canvas, `#FFFFFF` cards, `#F4F5F8` inset panels), 1px `#DEE1E6` hairline borders, tabular monospace figures in `JetBrains Mono`, and a single vivid cobalt primary (`#2D67E4`) reserved for active navigation, primary actions, and key metrics.

## Colors

Slate uses a restrained light-mode palette anchored by neutral slate surfaces and high-contrast ink. Semantic colors (`success`, `warning`, `danger`) are reserved strictly for status indicators, trend deltas, and health badges—never decorative fills.

- **Primary (`#2D67E4`):** Active navigation item, primary CTA buttons, selected filter chips, and key metric highlights.
- **Primary Soft (`#ECF3FF`):** Tinted chip fills, active sidebar item background, and subtle selected row highlights.
- **Secondary (`#2D3137`):** Secondary actions, dark neutral badges, and structural accents.
- **Tertiary (`#C7714D`):** Warm terracotta accent for secondary chart series, category tags, and timeline markers.
- **Surfaces (`#FAFBFD`, `#FFFFFF`, `#F4F5F8`):** Three-step light-mode hierarchy from page canvas to elevated card to inset field or table header.
- **Ink (`#1E2229`, `#62666D`):** High-contrast primary text and muted secondary metadata.

```yaml
colors:
  primary: "#2D67E4"
  on-primary: "#FFFFFF"
  primary-soft: "#ECF3FF"
  on-primary-soft: "#1E2229"
  secondary: "#2D3137"
  on-secondary: "#FFFFFF"
  tertiary: "#C7714D"
  on-tertiary: "#1E2128"
  background: "#FAFBFD"
  on-background: "#1E2229"
  surface: "#FFFFFF"
  on-surface: "#1E2229"
  surface-2: "#F4F5F8"
  on-surface-2: "#1E2229"
  ink: "#1E2229"
  ink-2: "#62666D"
  line: "#DEE1E6"
  inverse: "#22262D"
  on-inverse: "#FFFFFF"
  success: "#217B44"
  on-success: "#FFFFFF"
  success-soft: "#EAF6EE"
  warning: "#AB6C00"
  on-warning: "#0D0D0D"
  warning-soft: "#FDF4E3"
  danger: "#BE423F"
  on-danger: "#FFFFFF"
  danger-soft: "#FDECEC"
```

## Typography

Slate pairs **Inter** for UI headings, navigation, and body copy with **JetBrains Mono** for numerical KPIs, commit hashes, PR IDs, timestamps, and tabular figures. All numerical metrics use `tabular-nums` so columns and stat tiles align vertically.

```yaml
typography:
  headline-lg:
    fontFamily: "Inter"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.5px
  headline-md:
    fontFamily: "Inter"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.3px
  headline-sm:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: -0.15px
  body-lg:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
  label-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.1px
  mono-lg:
    fontFamily: "JetBrains Mono"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: -0.5px
  mono-md:
    fontFamily: "JetBrains Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "JetBrains Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

Desktop screens use a persistent 240px left sidebar (`#FFFFFF` with a 1px `#DEE1E6` right border) paired with a fluid main content area (`#FAFBFD` background) capped at `max-w-7xl` with `24px` page padding. Sections stack on a strict `4px` / `8px` grid with `24px` vertical rhythm between major blocks and `16px` gutters between sibling cards.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 24px
  page-margin: 24px
```

## Elevation & Depth

Slate relies on **Low-contrast outlines** and **Tonal layers** rather than heavy drop shadows:

- Page background sits at `#FAFBFD`.
- Primary cards, tables, and the sidebar sit on `#FFFFFF` with a crisp `1px solid #DEE1E6` hairline border and `shadow-sm` only for subtle lift on interactive cards or dropdown menus.
- Inset surfaces—such as search fields, table headers, inactive filter chips, and code/commit metadata strips—sit on `#F4F5F8`.
- Hairline dividers (`1px solid #DEE1E6`) separate table rows, list items, and card headers cleanly.

## Shapes

Corners are crisp and technical—never overly pillowy—using `6px` (`DEFAULT`) for buttons and inputs, `8px` (`md`) for cards and panels, and `full` (`9999px`) for filter chips, status pills, and user avatars.

```yaml
rounded:
  sm: 4px
  DEFAULT: 6px
  md: 8px
  lg: 12px
  xl: 16px
  full: 9999px
```

## Motion & Micro-interaction

Interactions are immediate and mechanical. Hover and focus transitions on buttons, chips, and table rows resolve in `100ms` with `ease-out`. Nothing loops, bounces, or animates purely for decoration.

```yaml
motion:
  state-change:
    duration: 100ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

Copy is direct, technical, and concise—written for engineering managers and staff engineers.

- **Tone:** Instrument-grade, factual, and calm. Never use marketing fluff or exclamation marks.
- **Capitalisation:** Title Case for page titles, navigation items, and section headings; Sentence case for descriptions, empty states, and timeline events.
- **Numbers & Units:** Always use `tabular-nums` with explicit units (`42 pts`, `88%`, `18.4 hrs`, `+4 pts`, `2h ago`).
- **Actions:** Verb-object labels (`Apply Schedule`, `Export CSV`, `Connect Repository`, `Edit Profile`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
