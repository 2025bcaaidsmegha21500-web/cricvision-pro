---
name: "CricVision Pro — Broadcast Telemetry"
description: "Dark-theme enterprise cricket video analysis design system built for multi-camera frame review, live hotkey tagging, and spatial delivery analytics."
---

## Overview

CricVision Pro is an enterprise broadcast-grade cricket video analysis platform designed for performance analysts, coaching staff, and broadcast directors working in darkened video rooms and press boxes. The aesthetic is precision-engineered, calm under live match pressure, and relentlessly data-first: deep slate-navy surfaces prevent halation during long review sessions while emerald, broadcast cyan, amber, and wicket-red telemetry accents carry immediate operational meaning.

## Colors

The color system is anchored by deep navy-slate surfaces (`#081425` base, stepping up to `#2A3548` for active interactive containers) so video feeds and spatial pitch/field plots remain the brightest focal points on screen.

- **Primary (Turf Emerald):** Signals active playback, live sync state, primary export actions, and good-length / scoring highlights.
- **Secondary (Broadcast Cyan):** Marks seam movement, trajectory overlays, camera selection, and secondary data series.
- **Tertiary (Boundary Amber):** Highlights sixes, powerplay markers, and key partnership milestones.
- **Error (Wicket Crimson):** Reserved strictly for wickets, dismissal events, and destructive or alert states.

```yaml
colors:
  light:
    primary: "#006C49"
    on-primary: "#FFFFFF"
    primary-container: "#10B981"
    on-primary-container: "#00422B"
    secondary: "#00668A"
    on-secondary: "#FFFFFF"
    secondary-container: "#40C2FD"
    on-secondary-container: "#004D6A"
    tertiary: "#855300"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#E29100"
    on-tertiary-container: "#523200"
    error: "#B91A24"
    on-error: "#FFFFFF"
    error-container: "#FFDAD7"
    on-error-container: "#930013"
    background: "#F9F9FF"
    on-background: "#111C2D"
    surface: "#F9F9FF"
    surface-dim: "#CFDAF2"
    surface-bright: "#F9F9FF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F0F3FF"
    surface-container: "#E7EEFF"
    surface-container-high: "#DEE8FF"
    surface-container-highest: "#D8E3FB"
    on-surface: "#111C2D"
    surface-variant: "#D7E6DB"
    on-surface-variant: "#3C4A42"
    outline: "#6C7A71"
    outline-variant: "#BBCABF"
    inverse-surface: "#263143"
    inverse-on-surface: "#ECF1FF"
    inverse-primary: "#4EDEA3"
    shadow: "#000000"
    scrim: "#000000"
  dark:
    primary: "#4EDEA3"
    on-primary: "#003824"
    primary-container: "#10B981"
    on-primary-container: "#00422B"
    secondary: "#7BD0FF"
    on-secondary: "#00354A"
    secondary-container: "#00A6E0"
    on-secondary-container: "#00374D"
    tertiary: "#FFB95F"
    on-tertiary: "#472A00"
    tertiary-container: "#E29100"
    on-tertiary-container: "#523200"
    error: "#FFB3AD"
    on-error: "#68000A"
    error-container: "#930013"
    on-error-container: "#FFDAD7"
    background: "#081425"
    on-background: "#D8E3FB"
    surface: "#081425"
    surface-dim: "#081425"
    surface-bright: "#2F3A4C"
    surface-container-lowest: "#040E1F"
    surface-container-low: "#111C2D"
    surface-container: "#152031"
    surface-container-high: "#1F2A3C"
    surface-container-highest: "#2A3548"
    on-surface: "#D8E3FB"
    surface-variant: "#3C4A42"
    on-surface-variant: "#BBCABF"
    outline: "#86948A"
    outline-variant: "#3C4A42"
    inverse-surface: "#D8E3FB"
    inverse-on-surface: "#263143"
    inverse-primary: "#006C49"
    shadow: "#000000"
    scrim: "#000000"
```

## Typography

A technical sans-serif triad pairs **Red Hat Text** for structural headings, **Radio Canada Big** for high-legibility operational controls and labels, and **Red Hat Mono** for timecodes, frame counters, speeds, run rates, and keyboard shortcut badges (`tabular-nums` throughout).

```yaml
typography:
  display-lg:
    fontFamily: "Red Hat Text"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Red Hat Text"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Red Hat Text"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 30px
    letterSpacing: -0.25px
  headline-sm:
    fontFamily: "Red Hat Text"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Radio Canada Big"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  title-md:
    fontFamily: "Radio Canada Big"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  title-sm:
    fontFamily: "Radio Canada Big"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.1px
  body-md:
    fontFamily: "Radio Canada Big"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Radio Canada Big"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Radio Canada Big"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Radio Canada Big"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.3px
  label-sm:
    fontFamily: "Radio Canada Big"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 12px
    letterSpacing: 0.4px
  mono-md:
    fontFamily: "Red Hat Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "Red Hat Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 14px
    letterSpacing: 0.2px
```

## Layout & Spacing

Desktop-first multi-pane broadcast workstation (`1280px+`) built on CSS Grid with docked resizable-feel panes: top match/session header bar, central multi-camera video stage + jog-wheel transport + interactive event tagging dock, bottom/mid split broadcast analytics (Wagon Wheel + Pitch Map), and a persistent right telemetry & export sidebar. A tight 4px/8px grid keeps dense controls scannable without crowding.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 32px
  page-margin: 16px
```

## Elevation & Depth

Tonal layering replaces heavy drop shadows. The root canvas sits at `surface-container-lowest` (`#040E1F`), primary docked panels sit at `surface-container-low` (`#111C2D`), nested cards and telemetry modules sit at `surface-container` (`#152031`), and interactive controls or active states step up to `surface-container-high` (`#1F2A3C`) with subtle `1px` `outline-variant` hairlines. No glassmorphism or blur effects are used on docked operational panes.

## Shapes

Crisp, technical corner radii keep the workstation feeling like a precision broadcast instrument rather than a consumer app.

```yaml
rounded:
  sm: 4px
  DEFAULT: 6px
  md: 8px
  lg: 10px
  xl: 14px
  full: 9999px
```

## Motion & Micro-interaction

Interactions are immediate and mechanical. Button presses, hotkey triggers, and frame-scrubbing feedback settle in `80ms–100ms` with no bouncy overshoot. Panel switches and modal drawers transition in `180ms` using `ease-out`. Nothing loops purely for decoration.

```yaml
motion:
  state-change:
    duration: 90ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 180ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 120ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Crisp, technical, and match-authentic. Use standard cricket scoring and coaching terminology (`Over`, `CRR`, `RRR`, `Econ`, `Seam`, `Swing`, `Good Length`, `Cover Drive`, `Bowled`, `Caught`) rather than generic video-editor phrasing.
- **Capitalisation:** Sentence case for panel titles and action verbs (`Export PDF Report`, `Sync Timestamp`, `Map Shortcut`); uppercase strictly for compact 2–4 letter telemetry abbreviations (`CRR`, `ECO`, `SR`, `FPS`, `CAM 1`).
- **Numbers & timecodes:** Always use `tabular-nums` with `Red Hat Mono`. Timecodes format as `HH:MM:SS:FF` (e.g. `01:42:18:14`), overs as `34.4`, speeds as `141.6 km/h`, and rates to two decimals (`6.84`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
