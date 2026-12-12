---
name: "Mkhukhu / Zozo Shacks Design System"
description: "Industrial-modern South African construction design system combining dark charcoal, crisp white, brushed silver, and emerald green accents."
---

## Overview

Mkhukhu / Zozo Shacks embodies dependable, accessible South African prefab construction. The interface balances rugged industrial authority—evoking corrugated galvanized steel and structural timber—with warm, approachable clarity so families and property owners can compare room configurations and order via WhatsApp in seconds.

The design style pairs **Corporate / Modern** grid discipline with **High-Contrast / Bold** typographic hierarchy: deep charcoal anchors the header, hero, and footer, crisp white surfaces showcase product pricing and details, brushed silver borders and tonal containers echo galvanized steel, and emerald green drives every primary action and WhatsApp conversion.

## Colors

The palette pairs deep charcoal structural surfaces with crisp white cards, silver-slate metallic borders, and high-contrast emerald green accents for primary actions and trust badges.

- **Primary (Emerald Green):** Drives all WhatsApp CTAs, order buttons, and key trust highlights.
- **Secondary (Silver / Slate):** Represents galvanized corrugated steel, used for metallic borders, secondary badges, and subtle surface containers.
- **Charcoal & White:** Deep charcoal (`#181C20`, `#2D3135`) grounds the hero, navigation, and dark feature bands, while pure white (`#FFFFFF`) and cool light surfaces (`#F7F9FF`) keep pricing and product details effortless to scan.

```yaml
colors:
  charcoal: "#181C20"
  charcoal-elevated: "#2D3135"
  silver: "#CBD5E1"
  silver-dark: "#64748B"
  green-accent: "#15803D"
  light:
    primary: "#00652C"
    on-primary: "#FFFFFF"
    primary-container: "#15803D"
    on-primary-container: "#D3FFD5"
    secondary: "#515F74"
    on-secondary: "#FFFFFF"
    secondary-container: "#D5E3FD"
    on-secondary-container: "#57657B"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F7F9FF"
    on-background: "#181C20"
    surface: "#F7F9FF"
    surface-dim: "#D7DADF"
    surface-bright: "#FFFFFF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F1F4F9"
    surface-container: "#EBEEF3"
    surface-container-high: "#E5E8EE"
    surface-container-highest: "#E0E3E8"
    on-surface: "#181C20"
    surface-variant: "#E0E3E8"
    on-surface-variant: "#3F493F"
    outline: "#6F7A6E"
    outline-variant: "#C3C7CC"
    inverse-surface: "#181C20"
    inverse-on-surface: "#EEF1F6"
    inverse-primary: "#79DB8D"
  dark:
    primary: "#79DB8D"
    on-primary: "#003916"
    primary-container: "#15803D"
    on-primary-container: "#D3FFD5"
    secondary: "#B9C7E0"
    on-secondary: "#233144"
    secondary-container: "#3C4A5E"
    on-secondary-container: "#ABB9D2"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#101418"
    on-background: "#E0E3E8"
    surface: "#101418"
    surface-dim: "#101418"
    surface-bright: "#363A3E"
    surface-container-lowest: "#0B0F12"
    surface-container-low: "#181C20"
    surface-container: "#1C2024"
    surface-container-high: "#262A2E"
    surface-container-highest: "#313539"
    on-surface: "#E0E3E8"
    surface-variant: "#3F493F"
    on-surface-variant: "#BECABC"
    outline: "#889487"
    outline-variant: "#3F493F"
    inverse-surface: "#E0E3E8"
    inverse-on-surface: "#2D3135"
    inverse-primary: "#006D30"
```

## Typography

**Instrument Sans** provides bold, architectural weight for headlines and pricing figures, paired with **Alata** for clean, highly legible body copy and **Spline Sans Mono** for structural tags, room counts, and South African Rand (`R`) price callouts.

```yaml
typography:
  display-lg:
    fontFamily: "Instrument Sans"
    fontSize: 52px
    fontWeight: 700
    lineHeight: 58px
    letterSpacing: -1px
  display-lg-mobile:
    fontFamily: "Instrument Sans"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Instrument Sans"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Instrument Sans"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Instrument Sans"
    fontSize: 26px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.25px
  title-lg:
    fontFamily: "Instrument Sans"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Instrument Sans"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Alata"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-md:
    fontFamily: "Alata"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 23px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.25px
  label-sm:
    fontFamily: "Spline Sans Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.5px
```

## Layout & Spacing

The layout uses a responsive **12-Column Fixed-Max-Width Grid** (`max-w-7xl` / `1280px`) on desktop, collapsing cleanly to a 2-column grid on tablet and a single-column fluid stack on mobile (`390px`) with `16px` horizontal page gutters. An `8px` spacing base keeps card padding, grid gaps, and section rhythm aligned.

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

Hierarchy relies on **Tonal Layers** and crisp **Low-Contrast Silver Outlines** (`1px` solid `outline-variant`) rather than heavy drop shadows. Elevated product cards sit on pure white (`surface-container-lowest`) over a cool light-silver background (`surface`), lifting slightly on hover with subtle ambient shadow and border emphasis.

## Shapes

Architectural, slightly softened corners reflect precision-cut steel panels—never overly bubbly, keeping a confident, built-to-last silhouette.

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

Motion is crisp, grounded, and purposeful. Hover states on product cards and WhatsApp buttons respond in `150ms`, while gallery lightboxes and mobile drawers enter smoothly over `250ms` with deceleration easing. All animations respect `prefers-reduced-motion` and animate only `transform`, `opacity`, and color.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 250ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Direct, trustworthy, practical, and unmistakably South African. Clear value propositions ("Materials + Labour + Windows + Doors Included!") without corporate fluff or invented claims.
- **Capitalisation:** Title Case for section headlines and brand names; Sentence case for descriptions and form labels; uppercase for high-intent CTA buttons (`VIEW OUR PRICES`, `ORDER VIA WHATSAPP`, `ORDER NOW`).
- **Numbers & Currency:** Always format South African Rand with `R` and comma thousands separators (`R2,500`, `R3,000`, `R3,500`, `R4,000`, `R4,500`) using `tabular-nums`.
- **Contact:** Always format the WhatsApp number as `+27 61 984 8409` with `https://wa.me/27619848409?text=...` links.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Modal** → `@components/modal.html` — `modal-standard`, `modal-alert`, `modal-drawer`
