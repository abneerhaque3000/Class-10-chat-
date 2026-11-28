---
name: "10-B Forever"
description: "Warm, energetic Class 10 farewell hangout design system combining nostalgic scrapbook warmth with a snappy mobile-first group chat."
---

## Overview

**10-B Forever** is built for a tight-knit Class 10 friend group fresh off their school farewell. The aesthetic blends **Warm Tactile Scrapbook** energy with **Modern Mobile Chat** clarity: sun-baked paper surfaces, bold sunset-coral accents for celebratory moments, and electric cobalt for interactive polls and pinned links. It feels personal, fast, and alive—never corporate or sterile.

## Colors

The palette pairs an energetic **Sunset Coral** primary with **Electric Cobalt** secondary accents on warm paper-tinted surfaces (`#FFF8F6`), keeping contrast crisp on mobile screens.

- **Primary:** Sunset Coral drives key actions, send buttons, and celebratory intro moments.
- **Secondary:** Electric Cobalt highlights polls, pinned links, and active tabs.
- **Surface:** Warm cream-paper tiers (`surface` -> `surface-container-low` -> `surface-container`) separate chat bubbles, memory cards, and sheets without heavy borders.

```yaml
colors:
  light:
    primary: "#B52504"
    on-primary: "#FFFFFF"
    primary-container: "#D93F1E"
    on-primary-container: "#060606"
    secondary: "#2958C2"
    on-secondary: "#FFFFFF"
    secondary-container: "#DBE1FF"
    on-secondary-container: "#00184A"
    tertiary: "#0061A4"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#D2E4FF"
    on-tertiary-container: "#001D36"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FFF8F6"
    on-background: "#271814"
    surface: "#FFF8F6"
    surface-dim: "#F0D4CE"
    surface-bright: "#FFF8F6"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#FFF0ED"
    surface-container: "#FFE9E5"
    surface-container-high: "#FFE2DC"
    surface-container-highest: "#F9DCD6"
    on-surface: "#271814"
    surface-variant: "#FFDAD3"
    on-surface-variant: "#5B403B"
    outline: "#8F7069"
    outline-variant: "#E3BEB6"
    inverse-surface: "#3E2C28"
    inverse-on-surface: "#FFEDE9"
    inverse-primary: "#FFB4A4"
    shadow: "#000000"
    scrim: "#000000"
  dark:
    primary: "#FFB4A4"
    on-primary: "#630E00"
    primary-container: "#D93F1E"
    on-primary-container: "#060606"
    secondary: "#B3C5FF"
    on-secondary: "#002A76"
    secondary-container: "#0543AE"
    on-secondary-container: "#DBE1FF"
    tertiary: "#9FCAFF"
    on-tertiary: "#003259"
    tertiary-container: "#00497E"
    on-tertiary-container: "#D2E4FF"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#1E100D"
    on-background: "#F9DCD6"
    surface: "#1E100D"
    surface-dim: "#1E100D"
    surface-bright: "#473531"
    surface-container-lowest: "#180B08"
    surface-container-low: "#271814"
    surface-container: "#2B1C18"
    surface-container-high: "#372622"
    surface-container-highest: "#42312D"
    on-surface: "#F9DCD6"
    surface-variant: "#5B403B"
    on-surface-variant: "#E3BEB6"
    outline: "#AA8982"
    outline-variant: "#5B403B"
    inverse-surface: "#F9DCD6"
    inverse-on-surface: "#3E2C28"
    inverse-primary: "#B62504"
    shadow: "#000000"
    scrim: "#000000"
```

## Typography

**Red Hat Text** brings geometric warmth and punch to squad titles and headers. **Instrument Sans** keeps rapid-fire chat messages, poll options, and memory captions effortless to scan on small phone screens. **Red Hat Mono** handles passcodes, timestamps, and vote counts with crisp alignment.

```yaml
typography:
  display-lg:
    fontFamily: "Red Hat Text"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 50px
    letterSpacing: -0.75px
  display-lg-mobile:
    fontFamily: "Red Hat Text"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Red Hat Text"
    fontSize: 34px
    fontWeight: 700
    lineHeight: 40px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Red Hat Text"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 30px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Red Hat Text"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 26px
    letterSpacing: -0.2px
  title-lg:
    fontFamily: "Red Hat Text"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Red Hat Text"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Red Hat Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.25px
```

## Layout & Spacing

Mobile-first single-column fluid layout (`max-w-md` centered on larger viewports) built on a 4px/8px spacing grid. Chat streams use tight `8px`–`12px` vertical rhythm, while memory cards and poll widgets breathe with `16px` padding and `16px` gutters.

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

Tonal surface stepping (`surface` -> `surface-container-lowest` -> `surface-container-low`) creates clean visual separation between the chat backdrop, incoming bubbles, and interactive poll/memory cards. Floating composer bars and modal sheets use subtle warm ambient shadows paired with a `1px` `outline-variant` border.

## Shapes

Friendly, tactile corner radii give the hangout an approachable feel: chat bubbles use `16px` (`md`) with a crisp `6px` (`sm`) tail corner, memory cards use `20px` (`lg`), and pills/avatars use `9999px` (`full`).

```yaml
rounded:
  sm: 6px
  DEFAULT: 12px
  md: 16px
  lg: 20px
  xl: 28px
  full: 9999px
```

## Motion & Micro-interaction

The opening sequence is deliberately theatrical: a multi-stage kinetic curtain, floating polaroid reveal, and confetti burst (`intro-reveal`) that welcomes the squad. Inside the app, taps and reactions snap within `120ms` (`state-change`), while drawers and modals glide in over `260ms` (`surface-enter`). All animations animate `transform` and `opacity` only and respect `prefers-reduced-motion`.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 260ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 160ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
  intro-reveal:
    duration: 650ms
    delay: 100ms
    timingFunction: cubic-bezier(0.16, 1, 0.3, 1)
```

## Voice & Content Strategy

Warm, playful, and direct—like a close friend texting the group chat. Use sentence case for headings, buttons, and tabs. Action labels name the outcome (`Unlock Squad Chat`, `Rename Hangout`, `Drop a Memory`, `Post Poll`). Empty states stay encouraging (`No links pinned yet—drop the farewell playlist!`). Timestamps and vote counts use `tabular-nums`.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
