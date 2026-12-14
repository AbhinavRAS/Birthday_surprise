---
name: "Scrapbook Love Note"
description: "A warm, playful, romantic stationery-inspired design system with blush rose accents, cream grid paper surfaces, and expressive display typography."
---

## Overview

Scrapbook Love Note is a light-mode, tactile stationery-inspired design system built for personal birthday surprises and heartfelt interactive cards. It pairs warm cream graph-paper backgrounds and soft pink gingham accents with bold, playful display headlines, delicate script subtitles, and pill-shaped interactive buttons.

## Colors

The palette centers on a vibrant rose pink primary (`#F45B84` container / `#B02653` accessible text-bearing primary) set against warm cream paper (`#FFF8F7`) and deep espresso-plum ink (`#25181A`). Blush pink tints (`#FFE9EB`, `#FFD9DF`) and soft neutral pills (`#F5DDDF`) create gentle layering without harsh contrast.

```yaml
colors:
  rose-spark: "#F45B84"
  blush-gingham: "#F9B8C9"
  gold-sparkle: "#F7D96F"
  light:
    primary: "#B02653"
    on-primary: "#FFFFFF"
    primary-container: "#F45B84"
    on-primary-container: "#5B0023"
    secondary: "#914758"
    on-secondary: "#FFFFFF"
    secondary-container: "#FEA1B3"
    on-secondary-container: "#7A3445"
    background: "#FFF8F7"
    on-background: "#25181A"
    surface: "#FFF8F7"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#FFF0F1"
    surface-container: "#FFE9EB"
    surface-container-high: "#FBE2E5"
    surface-container-highest: "#F5DDDF"
    on-surface: "#25181A"
    on-surface-variant: "#584145"
    outline: "#8B7074"
    outline-variant: "#DFBFC3"
  dark:
    primary: "#FFB1C0"
    on-primary: "#660028"
    primary-container: "#F45B84"
    on-primary-container: "#5B0023"
    secondary: "#FFB1C0"
    on-secondary: "#581A2B"
    secondary-container: "#773243"
    on-secondary-container: "#FA9EB0"
    background: "#1C1012"
    on-background: "#F5DDDF"
    surface: "#1C1012"
    surface-container-lowest: "#160B0D"
    surface-container-low: "#25181A"
    surface-container: "#291C1E"
    surface-container-high: "#342629"
    surface-container-highest: "#403133"
    on-surface: "#F5DDDF"
    on-surface-variant: "#DFBFC3"
    outline: "#A6898E"
    outline-variant: "#584145"
```

## Typography

A three-font expressive pairing: **Boogaloo** delivers bold, upbeat personality for main greetings; **Dancing Script** adds an intimate, handwritten note feel for romantic messages; and **Capriola** keeps buttons, navigation pills, and labels crisp and friendly.

```yaml
typography:
  display-lg:
    fontFamily: "Boogaloo"
    fontSize: 48px
    fontWeight: 400
    lineHeight: 52px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Boogaloo"
    fontSize: 32px
    fontWeight: 400
    lineHeight: 38px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Dancing Script"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 38px
    letterSpacing: 0px
  headline-md-mobile:
    fontFamily: "Dancing Script"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: 0px
  body-md:
    fontFamily: "Capriola"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Capriola"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0.5px
  label-sm:
    fontFamily: "Capriola"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0.75px
```

## Layout & Spacing

Mobile-first centered single-column stationery layout (`390px` mobile frame, scaling cleanly to desktop viewports) with generous vertical breathing room and a consistent `8px` spacing grid.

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

Soft, tactile paper elevation: primary pill actions use diffused rose-tinted shadows to lift off the grid-paper surface, while secondary pills and circular utility buttons rest flat with hairline borders (`outline-variant`).

## Shapes

Generous pill-shaped controls (`9999px`) echo cut-paper stickers and soft stationery tags, balanced by subtle rounded containers where needed.

```yaml
rounded:
  sm: 8px
  DEFAULT: 16px
  md: 20px
  lg: 24px
  full: 9999px
```

## Motion & Micro-interaction

Motion is gentle, expressive, and storybook-paced: the opening screen fades in slowly to build anticipation, playful evasive controls bounce smoothly to new positions, and the primary heart transition expands at a moderate, immersive pace as if stepping into the surprise.

```yaml
motion:
  slow-fade-in:
    duration: 1800ms
    delay: 0ms
    timingFunction: cubic-bezier(0.22, 1, 0.36, 1)
  evasive-bounce:
    duration: 320ms
    delay: 0ms
    timingFunction: cubic-bezier(0.34, 1.56, 0.64, 1)
  heart-enter:
    duration: 1100ms
    delay: 0ms
    timingFunction: cubic-bezier(0.4, 0, 0.2, 1)
```

## Voice & Content Strategy

Warm, affectionate, casual, and personal — written like a handwritten birthday note from a partner ("Oye... It's your day today... and I have made something special for you..."). Buttons use clear, sweet conversational phrases ("Yes, please" and "No, thank you") in sentence or uppercase pill styling.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
