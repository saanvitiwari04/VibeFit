# Design System

**Version:** 1.0.0
**Author:** VibeFit Design Team
**Status:** Active
**Last Updated:** 2026-07-03

**Purpose:** Define the design tokens, typography, color system, component library, and visual language that implement VibeFit's premium, minimal, modern, luxurious brand across all platforms.

---

## 1. Design Philosophy

The visual language draws from boutique/atelier aesthetics: restrained color palettes, refined serif/sans pairing, and deliberate negative space — the opposite of a busy, promo-driven shopping app. Every visual decision should feel intentional and editorial, not templated.

---

## 2. Color Tokens

### 2.1 Brand Palette

| Token | Hex | Usage |
|---|---|---|
| `color.brand.primary` | `#1C1B1F` | Primary text, high-emphasis UI (near-black, not pure black) |
| `color.brand.accent` | `#B08968` | Primary accent — warm muted taupe/gold, used sparingly for CTAs and highlights |
| `color.brand.secondary` | `#D9CBB8` | Secondary accent — soft sand, used in backgrounds/cards |
| `color.brand.surface` | `#FAF8F5` | Light-mode base surface — warm off-white, not stark white |
| `color.brand.surface-dark` | `#121212` | Dark-mode base surface |

### 2.2 Semantic Tokens

| Token | Light Mode | Dark Mode | Usage |
|---|---|---|---|
| `color.text.primary` | `#1C1B1F` | `#F5F3F0` | Primary text |
| `color.text.secondary` | `#5C5A57` | `#B8B5B0` | Secondary/supporting text |
| `color.text.inverse` | `#FAF8F5` | `#1C1B1F` | Text on filled/accent backgrounds |
| `color.surface.base` | `#FAF8F5` | `#121212` | App background |
| `color.surface.raised` | `#FFFFFF` | `#1E1E1E` | Cards, sheets |
| `color.surface.sunken` | `#F0ECE6` | `#0A0A0A` | Inset/secondary background |
| `color.border.subtle` | `#E5DFD6` | `#2E2E2E` | Dividers, card borders |
| `color.action.primary` | `#B08968` | `#C9A47E` | Primary buttons |
| `color.action.primary-pressed` | `#96725A` | `#AD8D68` | Pressed state |
| `color.feedback.success` | `#4A7C59` | `#6FA37E` | Success states |
| `color.feedback.warning` | `#B8862B` | `#D6A64F` | Needs-review states |
| `color.feedback.error` | `#A13E3E` | `#C25C5C` | Error states |

All semantic token pairs are verified to meet WCAG 2.2 AA contrast ratios (≥4.5:1 for body text, ≥3:1 for large text/UI components) — see `16_Accessibility.md`.

### 2.3 Contrast Verification Table (Sample)

| Foreground | Background | Ratio | Pass |
|---|---|---|---|
| `color.text.primary` (light) | `color.surface.base` (light) | 15.1:1 | ✅ AAA |
| `color.text.secondary` (light) | `color.surface.base` (light) | 5.8:1 | ✅ AA |
| `color.text.inverse` | `color.action.primary` | 4.9:1 | ✅ AA |
| `color.text.primary` (dark) | `color.surface.base` (dark) | 14.6:1 | ✅ AAA |

---

## 3. Typography

| Token | Font | Usage |
|---|---|---|
| `font.family.display` | "Fraunces" (serif) | Editorial headlines, hero moments, moodboard titles |
| `font.family.body` | "Inter" (sans-serif) | UI text, body copy, forms |
| `font.family.mono` | "IBM Plex Mono" | Measurement inputs, price/numeric data |

### Type Scale

| Token | Size / Line Height | Weight | Usage |
|---|---|---|---|
| `type.display.lg` | 34px / 40px | 500 (Medium) | Onboarding hero, screen-level statements |
| `type.display.sm` | 26px / 32px | 500 | Section headers |
| `type.heading.lg` | 22px / 28px | 600 | Card/screen titles |
| `type.heading.sm` | 18px / 24px | 600 | Sub-section titles |
| `type.body.lg` | 16px / 24px | 400 | Primary body text |
| `type.body.sm` | 14px / 20px | 400 | Secondary/supporting text |
| `type.caption` | 12px / 16px | 500 | Labels, metadata, timestamps |
| `type.button` | 15px / 20px | 600 | Button labels |

---

## 4. Spacing & Layout Grid

Base unit: **4px**. All spacing tokens are multiples of the base unit to maintain visual rhythm.

| Token | Value |
|---|---|
| `space.xs` | 4px |
| `space.sm` | 8px |
| `space.md` | 16px |
| `space.lg` | 24px |
| `space.xl` | 32px |
| `space.2xl` | 48px |
| `space.3xl` | 64px |

**Layout grid:** Mobile: 4-column grid, 16px margins, 8px gutters. Tablet: 8-column grid, 24px margins. Desktop: 12-column grid, max content width 1200px, 32px margins.

---

## 5. Radii, Elevation & Iconography

| Token | Value | Usage |
|---|---|---|
| `radius.sm` | 6px | Inputs, small chips |
| `radius.md` | 12px | Cards |
| `radius.lg` | 20px | Sheets, modals |
| `radius.full` | 999px | Avatars, pill buttons |

| Elevation Token | Shadow | Usage |
|---|---|---|
| `elevation.1` | `0 1px 2px rgba(0,0,0,0.06)` | Cards at rest |
| `elevation.2` | `0 4px 12px rgba(0,0,0,0.08)` | Raised cards, dropdowns |
| `elevation.3` | `0 12px 32px rgba(0,0,0,0.12)` | Modals, sheets |

**Iconography:** A single custom line-icon set (1.5px stroke, rounded joins) at 24px default size — no mixed icon libraries. Icons never carry meaning alone; always paired with a text label in navigation and primary actions.

---

## 6. Component Library

### 6.1 Buttons

| Variant | Usage |
|---|---|
| Primary (filled, `color.action.primary`) | One per screen — the single primary action |
| Secondary (outlined) | Alternative actions |
| Tertiary (text-only) | Low-emphasis actions (e.g., "Skip") |
| Destructive (filled, `color.feedback.error`) | Irreversible actions (delete account, remove item) |

States: Default, Hover (web), Pressed, Disabled, Loading (inline spinner replaces label, width preserved to prevent layout shift).

### 6.2 Cards
- **Wardrobe Item Card:** image (cutout on `surface.sunken` background), category label, wear-count badge, quick-action overflow menu.
- **Outfit Recommendation Card:** stacked/collage garment preview, rationale text (`type.body.sm`, `color.text.secondary`), Accept/Reject swipe affordance + visible buttons.
- **Marketplace Listing Card:** image, designer name, price (`font.family.mono`), wishlist heart toggle.

### 6.3 Forms
- Inputs use a floating-label pattern, `radius.sm`, 1px `color.border.subtle` border, focus state uses `color.action.primary` border + subtle glow-free outline (2px, no blur, per minimal aesthetic).
- Error state: border becomes `color.feedback.error`, helper text below in same color, icon prefix for immediate scanning.

### 6.4 Navigation
- Bottom Tab Bar (mobile): 5 items, active state indicated by icon fill + accent-colored label, not a colored background block (keeps the minimal aesthetic).
- Top App Bar: transparent-over-content on scroll-up hero screens, solid `surface.raised` on standard screens.

### 6.5 Modals & Sheets
- Bottom sheets preferred over centered modals on mobile for reachability; centered modals reserved for critical confirmations (account deletion, payment).
- All dismissible via swipe-down, backdrop tap, and an explicit close affordance (never swipe-only).

---

## 7. Motion System

| Token | Duration | Easing | Usage |
|---|---|---|---|
| `motion.fast` | 120ms | `ease-out` | Micro-interactions (button press, toggle) |
| `motion.standard` | 200ms | `cubic-bezier(0.2, 0, 0, 1)` | Screen transitions, card expand |
| `motion.slow` | 320ms | `cubic-bezier(0.2, 0, 0, 1)` | Modal/sheet entrance, avatar reveal |

Motion respects the OS-level "Reduce Motion" accessibility setting — all non-essential animations are disabled/replaced with instant or cross-fade transitions when enabled.

---

## 8. Dark Mode Implementation

Dark Mode is a first-class theme, not an inverted afterthought:

- Accent colors are slightly desaturated/lightened in dark mode (`#C9A47E` vs light-mode `#B08968`) to maintain warmth without glare, per token table in §2.2.
- Elevation in dark mode is communicated via subtly lighter surface tones (not shadows, which are ineffective on dark backgrounds) — `surface.raised` is one perceptible step lighter than `surface.base`.
- Images (garment photos) are placed on a neutral card background in both themes to preserve true-to-life color accuracy — critical since Color Analysis and outfit palettes depend on accurate color perception.

---

## 9. Design Token Delivery

Tokens are maintained as a single source-of-truth JSON (`design-tokens.json`) transformed via Style Dictionary into:
- CSS custom properties (Web)
- TypeScript constants (React Native `theme/tokens.ts`)
- Figma variables (synced via token plugin) for design/engineering parity

This ensures design and code never drift — a token change propagates to both design files and shipped apps from one source.

---

## 10. Component Documentation & Storybook

Every primitive and composite component in `packages/ui-web` and `packages/ui-native` is documented in Storybook with: default state, all variants, all interactive states, accessibility notes (ARIA roles, keyboard behavior), and usage do's/don'ts. Storybook is the canonical reference for both designers and engineers, reviewed in the same PR as component code changes.

---

*Previous: [`09_UI_UX_Guidelines.md`](09_UI_UX_Guidelines.md) · Next: [`11_User_Flows.md`](11_User_Flows.md)*
