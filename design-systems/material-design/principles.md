# Material Design 3 — Principles

Source: https://m3.material.io/foundations

## The 3 M3 principles

### 1. Personal
The system adapts to the user — dynamic color extracted from the wallpaper, accessibility preferences honored end-to-end, themes following user choice.

**For agents:** never hardcode colors directly. Reference color roles (`primary`, `on-primary`, `surface-container`, etc.) so the system reskinning the user picks at the OS level propagates.

### 2. Adaptive
The system flexes across screen sizes, input modes, and platforms. A component that works at 320dp must also work at 1440dp.

**For agents:** every component you generate must declare how it behaves at compact (<600dp), medium (600-840dp), and expanded (>840dp) breakpoints.

### 3. Expressive
The system gives designers room for brand expression — typography, color, motion are all opinionated but tunable.

**For agents:** if the user supplies a brand palette, route it through M3 color roles (primary/secondary/tertiary). Don't default to the M3 baseline blue unless the user asks.

## Foundational rules

- **4dp grid.** All spacing is a multiple of 4.
- **Touch target ≥ 48×48dp.** Visual size can be smaller; tap target is not.
- **Content first, chrome second.** Surfaces support content, not the other way around.
- **State is visible.** Hover, focus, pressed, dragged, disabled, error — every interactive element exposes its state.
- **Motion has purpose.** Don't animate for decoration. Animate to show causality, hierarchy, or transition.

## What M3 is NOT

- Not a brand. It's a system you put your brand on.
- Not a CSS framework. It's a spec; implementations exist in MUI, Material Web, Compose, Flutter.
- Not enforced. Google itself diverges from M3 in their own apps (Gmail, Drive, etc.).
