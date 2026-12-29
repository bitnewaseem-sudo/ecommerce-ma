---
name: "Kintra Design System"
description: "Editorial-grade multi-vendor social commerce design system pairing warm ivory surfaces, deep forest teal actions, and burnt amber live-shopping urgency."
---

## Overview

Kintra is a next-generation multi-vendor social commerce marketplace that bridges structured catalog discovery with live video selling and shoppable reels. The design system balances **editorial warmth** with **high-density retail clarity**: crisp hairline-bordered cards sit on a warm alabaster canvas, anchored by deep forest teal primary actions and burnt amber accents reserved strictly for live broadcasts, flash countdowns, and creator highlights.

- **Audience**: Everyday mobile and desktop shoppers seeking trusted multi-vendor discovery, alongside creator-vendors managing live studios and storefronts.
- **Style**: Modern Editorial Commerce — generous breathing room, `12px` card geometry, tabular-numeral pricing, and high-contrast typography.

## Colors

The palette pairs a deep Forest Teal primary (`#004337` / `#0F5C4D`) for trust and primary commerce actions with a Burnt Amber secondary (`#9E4300` / `#D96B27`) for live-selling urgency and flash deals, set against a Warm Ivory (`#FBF9F5`) canvas.

- **Primary**: Trust, checkout CTAs, verified vendor badges, and active navigation states.
- **Secondary**: Live broadcast indicators, flash deal timers, and promotional badges.
- **Surface Hierarchy**: Steps outward from `surface` (`#FBF9F5`) to `surface-container-lowest` (`#FFFFFF`) for elevated product cards and `surface-container` (`#EFEEEA`) for subtle section bands.

```yaml
colors:
  light:
    primary: "#004337"
    on-primary: "#FFFFFF"
    primary-container: "#0F5C4D"
    on-primary-container: "#8ED2BF"
    secondary: "#9E4300"
    on-secondary: "#FFFFFF"
    secondary-container: "#FF8843"
    on-secondary-container: "#692B00"
    tertiary: "#602B1F"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#7C4134"
    on-tertiary-container: "#FFB2A1"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FBF9F5"
    on-background: "#1B1C1A"
    surface: "#FBF9F5"
    surface-dim: "#DBDAD6"
    surface-bright: "#FBF9F5"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F5F3EF"
    surface-container: "#EFEEEA"
    surface-container-high: "#EAE8E4"
    surface-container-highest: "#E4E2DE"
    on-surface: "#1B1C1A"
    surface-variant: "#DBE5E0"
    on-surface-variant: "#3F4945"
    outline: "#6F7975"
    outline-variant: "#BFC9C4"
    inverse-surface: "#30312E"
    inverse-on-surface: "#F2F0ED"
    inverse-primary: "#8FD4C1"
  dark:
    primary: "#8FD4C1"
    on-primary: "#00382D"
    primary-container: "#0F5C4D"
    on-primary-container: "#8ED2BF"
    secondary: "#FFB690"
    on-secondary: "#552100"
    secondary-container: "#AD4B00"
    on-secondary-container: "#FFE2D5"
    tertiary: "#FFB4A4"
    on-tertiary: "#532116"
    tertiary-container: "#7C4134"
    on-tertiary-container: "#FFB2A1"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#131412"
    on-background: "#E4E2DE"
    surface: "#131412"
    surface-dim: "#131412"
    surface-bright: "#393937"
    surface-container-lowest: "#0E0E0D"
    surface-container-low: "#1B1C1A"
    surface-container: "#1F201E"
    surface-container-high: "#2A2A28"
    surface-container-highest: "#343533"
    on-surface: "#E4E2DE"
    surface-variant: "#3F4945"
    on-surface-variant: "#BFC9C4"
    outline: "#89938F"
    outline-variant: "#3F4945"
    inverse-surface: "#E4E2DE"
    inverse-on-surface: "#30312E"
    inverse-primary: "#22695A"
```

## Typography

Kintra pairs **Bitter** for editorial campaign and section headlines with **Plus Jakarta Sans** for crisp UI navigation, product titles, and body copy, and **Spline Sans Mono** for SKUs, countdown timers, and tabular pricing.

```yaml
typography:
  display-lg:
    fontFamily: "Bitter"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 50px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Bitter"
    fontSize: 30px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Bitter"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 26px
    letterSpacing: -0.15px
  title-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.4px
  mono-md:
    fontFamily: "Spline Sans Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

Desktop layouts use a **Fixed-Max-Width 12-Column Grid** (`max-width: 1360px` with `24px` page margins and `16px`–`24px` gutters), collapsing cleanly to a 2-column product grid and single-column media feed on mobile (`390px`).

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 48px
  page-margin: 24px
```

## Elevation & Depth

Kintra relies on **tonal surface layering** paired with **1px hairline borders** (`outline-variant`) rather than heavy drop shadows. Interactive product cards lift subtly on hover via border contrast (`outline`) and a whisper-soft ambient shadow.

## Shapes

Cards use a crisp `12px` radius, buttons and form inputs use `8px` for tactile precision, and status/category/live pills use `9999px` (`full`).

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are immediate and restrained: `120ms` `ease-out` for hover/press color and border states, and `220ms` `cubic-bezier(0.2, 0, 0, 1)` for drawer and quick-buy entrances. Only `transform`, `opacity`, and `color` animate.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tone**: Confident, transparent, and helpful — never breathless or hype-driven.
- **Capitalisation**: Sentence case for section headings, navigation, and form labels; Title Case only for brand and product names.
- **Action Labels**: Specific verb + outcome (`Add to bag`, `Watch live`, `Follow shop`, `Compare specs`).
- **Numbers**: Always use `tabular-nums` for prices, discounts, viewer counts, and flash countdowns.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
