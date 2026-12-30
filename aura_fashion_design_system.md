---
name: "AURA Fashion - Design System"
description: "Editorial, conversion-focused light-mode design system for an Indian multi-category fashion and lifestyle e-commerce web application."
---

## Overview

AURA is a modern, editorial fashion and lifestyle e-commerce platform targeting style-conscious shoppers in India across Men, Women, Kids, Beauty, and Home & Kitchen. The interface prioritizes generous whitespace, crisp typographic hierarchy, and distraction-free product presentation so photography remains the hero. Trust is reinforced through transparent pricing breakdowns, clear delivery and return signals, and calm, structured checkout flows.

The visual direction is **Editorial Minimalism**—strictly light-mode, free of heavy gradients or glassmorphism, relying on clean white canvases, soft off-white surfaces, steel blue primary actions, warm gold editorial accents, and sage green trust indicators.

## Colors

The palette pairs a composed **Steel Blue** (`#496379`) primary action color with a **Warm Gold** (`#765C24`) secondary accent for category highlights, filter headers, and curated callouts. **Sage Green** (`#667F70`) communicates trust, discounts, and order confirmation, while **Soft Cream** (`#FBEEC3`) provides warm editorial highlights. Surfaces alternate between pure white (`#FFFFFF`) and soft off-white (`#F7F8F5`).

- **Primary (`#496379`):** Primary CTAs ("ADD TO BAG", "PLACE ORDER", "Pay Now"), active navigation states, and focus rings.
- **Secondary (`#765C24`):** Warm gold section highlights, filter group headers, and editorial badges.
- **Sage / Success (`#667F70`):** Discount percentages, COD/return trust badges, and order confirmation states.
- **Highlight (`#FBEEC3`):** Promotional strip backgrounds and featured selection tints.

```yaml
colors:
  primary: "#496379"
  on-primary: "#FFFFFF"
  primary-container: "#E7F2FF"
  on-primary-container: "#173347"
  secondary: "#765C24"
  on-secondary: "#FFFFFF"
  secondary-container: "#FFEFD5"
  on-secondary-container: "#402D00"
  tertiary: "#667F70"
  on-tertiary: "#0C0C0C"
  tertiary-container: "#DCF7E5"
  on-tertiary-container: "#1E3529"
  surface: "#FFFFFF"
  surface-low: "#F7F8F5"
  surface-container: "#F0F1EE"
  surface-high: "#E2E3E0"
  on-surface: "#191C1B"
  on-surface-muted: "#5C5F5D"
  outline: "#757875"
  outline-variant: "#E2E3E0"
  highlight: "#FBEEC3"
  on-highlight: "#261900"
  success: "#344C3F"
  on-success: "#FFFFFF"
  success-container: "#DCF7E5"
  on-success-container: "#1E3529"
  error: "#BA1A1A"
  on-error: "#FFFFFF"
  error-container: "#FFDAD6"
  on-error-container: "#410002"
```

## Typography

A dual-sans strategy balances editorial fashion presence with effortless shopping legibility. **Hanken Grotesk** with slightly tight letter spacing gives headings a tailored, condensed fashion feel, while **DM Sans** ensures comfortable scanning across product titles, prices, and filter lists. **DM Mono** is reserved for order IDs, coupon codes, and pincodes.

```yaml
typography:
  display-lg:
    fontFamily: "Hanken Grotesk"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 48px
    letterSpacing: -0.8px
  display-lg-mobile:
    fontFamily: "Hanken Grotesk"
    fontSize: 30px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Hanken Grotesk"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.5px
  headline-md:
    fontFamily: "Hanken Grotesk"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.3px
  headline-sm:
    fontFamily: "Hanken Grotesk"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: -0.2px
  title-md:
    fontFamily: "DM Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "DM Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "DM Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "DM Sans"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "DM Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.4px
  label-md:
    fontFamily: "DM Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.5px
  label-sm:
    fontFamily: "DM Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.6px
  mono-md:
    fontFamily: "DM Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

The layout uses a **1440px max-width container** on desktop with a 12-column fluid grid, collapsing cleanly to 8 columns on tablet (`768px`) and 4 columns on mobile (`375px`). Product cards use 16px–24px internal padding, and major page sections are separated by 32px–48px vertical gaps. All touch targets maintain a minimum 44px height/width.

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

Hierarchy is achieved through clean tonal contrast (`#FFFFFF` vs `#F7F8F5`) and crisp 1px hairline borders (`#E2E3E0`) rather than heavy drop shadows. Subtle ambient shadows appear only on product card hover states and sticky navigation/summary bars. Glassmorphism, backdrop blurs, and heavy gradients are strictly prohibited.

## Shapes

Corners are subtle and tailored—avoiding overly playful pill shapes on primary controls and cards:
- **Inputs & text fields:** `2px` (`rounded-sm`)
- **Buttons & badges:** `4px` (`rounded`)
- **Product cards, summary panels & payment cards:** `8px` (`rounded-md`)
- **Modals & drawers:** `12px` (`rounded-lg`)
- **Color swatches & circular icons:** `9999px` (`rounded-full`)

```yaml
rounded:
  sm: 2px
  DEFAULT: 4px
  md: 8px
  lg: 12px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are crisp, tactile, and restrained. Hover lifts on product cards and button press states animate `transform`, `opacity`, and `color` only. Filter accordions and inline payment forms expand smoothly without layout jarring.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  card-hover:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  drawer-enter:
    duration: 250ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

Copy is **concise, confident, and helpful**—written for Indian fashion shoppers using INR (`₹`) pricing with comma formatting (e.g., `₹2,499`).

- **Capitalisation:** Brand names and primary CTAs use uppercase tracking (`ADD TO BAG`, `PLACE ORDER`); product titles and navigation use Title Case; descriptions and trust notes use Sentence case.
- **Terminology:** Use "Bag" consistently for shopping cart actions ("Add to Bag", "Your Bag is Empty"), "MRP" for original prices, and "COD" for Cash on Delivery.
- **Do's and Don'ts:**
  - **Do** use outline icons for navigation and filled icons for active/selected states (like active Wishlist hearts and stars).
  - **Do** break down all cart fees individually (Total MRP, Discount, Coupon Discount, Platform Fee, Delivery Fee).
  - **Don't** use dark mode, heavy gradients, glassmorphic `backdrop-blur`, or pill-shaped buttons.
  - **Don't** use a hamburger menu on desktop; keep full category navigation visible.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
