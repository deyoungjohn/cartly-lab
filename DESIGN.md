---
name: Cartly
colors:
  surface: '#fcfbfa'
  on-surface: '#1c1917'
  surface-dark: '#121110'
  surface-elevated-dark: '#1c1917'
  on-surface-dark: '#faf8f5'
  primary: '#f04e13'
  primary-hover-light: '#d4400b'
  primary-hover-dark: '#ff6b35'
  primary-container: '#fff1eb'
  primary-container-dark: '#2e1710'
  secondary: '#1c1917'
  accent: '#0f766e'
  accent-dark: '#2dd4bf'
  outline: '#e6e1da'
  outline-dark: '#332f2b'
---

# Design System: Cartly

## 1. Visual Theme & Atmosphere

Cartly supports **both Light Mode and Dark Mode** with WCAG AA contrast across every surface, anchored by **Signal Vermilion** (`#f04e13`). Light mode pairs Crisp Porcelain (`#fcfbfa`) and Pure Chalk (`#ffffff`) cards with warm stone dividers (`#e6e1da`). Dark mode pairs Warm Obsidian (`#121110`) and Charcoal Slate (`#1c1917`) cards with Charcoal Hairline (`#332f2b`) dividers and Warm Ivory (`#faf8f5`) typography. Generous `22px` card radii, `10px` control radii, floating sidebar navigation, and tabular numerals give the merchant workspace a crisp, fintech-grade feel.

## 2. Color Palette & Roles (Light & Dark Paired)

| Role | Light Mode | Dark Mode | Usage |
|---|---|---|---|
| **Primary CTA** | Signal Vermilion `#f04e13` | Signal Vermilion `#f04e13` | Primary buttons, active sidebar pill, brand mark, dark-mode toggle |
| **Primary Hover / Link** | Deep Cinnabar `#d4400b` | Bright Ember `#ff6b35` | Hover states and accessible small-text links |
| **Primary Container** | Warm Apricot `#fff1eb` | Deep Ember Tint `#2e1710` | Soft icon boxes, selected product-type cards, highlight tints |
| **Canvas (`--bg`)** | Crisp Porcelain `#fcfbfa` | Warm Obsidian `#121110` | Root application background |
| **Elevated Surface (`--surface`)** | Pure Chalk `#ffffff` | Charcoal Slate `#1c1917` | Floating sidebar, page header card, KPI cards, tables, checkout sheet |
| **Subtle Surface (`--surface-2`)** | Warm Linen `#f5f2ee` | Smoked Stone `#262320` | Search field, segmented period tab tray, muted status chips |
| **Outline (`--border`)** | Stone Hairline `#e6e1da` | Charcoal Hairline `#332f2b` | 1px card borders, table dividers, input outlines |
| **Primary Text (`--text`)** | Espresso Charcoal `#1c1917` | Warm Ivory `#faf8f5` | Headings, KPI figures, table primary values |
| **Secondary / Muted Text** | Warm Graphite `#57534e` / `#8a8179` | Warm Ash `#b8b0a6` / `#877f76` | Descriptions, column headers, timestamps, placeholders |
| **Crypto Accent (`DIGITAL`)** | Mineral Teal `#0f766e` *(on `#f0fdfa`)* | Luminous Teal `#2dd4bf` *(on `rgb(45 212 191 / 0.14)`)* | `DIGITAL` badges, HTLC preimage unlock steps, SHA-256 proofs |
| **Success** | Emerald Leaf `#15803d` *(on `#ecfdf3`)* | Mint Glow `#4ade80` *(on `rgb(74 222 128 / 0.15)`)* | `PAID`, `DELIVERED_CRYPTOGRAPHICALLY`, `SHIPPED` |
| **Warning** | Ochre Amber `#b45309` *(on `#fef7e6`)* | Solar Amber `#fbbf24` *(on `rgb(251 191 36 / 0.14)`)* | `PENDING`, `AWAITING_SHIPMENT`, low physical stock |
| **Error** | Crimson Rust `#b91c1c` *(on `#fef2f2`)* | Coral Red `#f87171` *(on `rgb(248 113 113 / 0.15)`)* | `FAILED`, `EXPIRED`, webhook errors, hash mismatch |

## 3. Typography Rules

- **Body & UI:** `Figtree` (`--font-figtree`, local OFL variable font).
- **Headings & KPIs:** `DM Sans` (`--font-dm-sans`, local OFL variable font) with tight tracking (`-0.02em`) and `tabular-nums` on all currency and count readouts.
- **Scale:** Page `h1` `26px–28px` semibold; Card `h2` `15px` semibold; KPI `20px–24px` semibold; Body/Table `13px–14px`; Badges `11px–12px`.

## 4. Cartly Page Structure (Locked)

### Public Pages
- `/` — Landing page
- `/onboarding` — Merchant onboarding
- `/how-it-works` — Product & Fiber protocol walkthrough
- `/docs` — Integration & API documentation
- `/demo` — Interactive demo store (built in Phase 4)

### In-App Merchant Pages (`/app/*`)
- `/app` and `/app/overview` — Main merchant dashboard (Payment health, Daily rhythm heatmap, Paid revenue, 4 KPIs, Revenue by Fiber asset, Checkouts vs paid, Latest payments)
- `/app/payments` — Payments dashboard (Payment outcomes donut, 2×2 KPIs, All payments table)
- `/app/payouts` — Refunds & payouts dashboard (4 KPIs, Sent from your Fiber node chart, Batch Fiber payouts form, Transfers table)
- `/app/settings` — Merchant & Fiber node configuration

### Buyer & Receipt Pages
- `/pay/[slug]` — Hosted Checkout page
- `/receipt/[orderId]` — Public Verifiable Receipt

## 5. Component Stylings & Layout Principles

- **Floating Card Shell:** Sidebar (`w-60`, collapsible to `72px`) and main content (`max-w-[1180px]`) sit as `22px`-rounded elevated cards over `--bg` with `16px–20px` grid gutters.
- **Controls:** `10px` radius buttons/inputs; segmented period tabs (`7 days | 30 days | 12 months`) in a `--surface-2` pill tray with an elevated `--surface` active tab.
- **Theme Switch:** Explicit `data-theme="dark" | "light"` attribute on `<html>`, persisted in `localStorage` (`cartly-theme`) via inline pre-hydration script so there is zero theme flash.

## 6. Design System Notes for Stitch Generation

- **Atmosphere:** Warm-neutral dual-mode fintech checkout SaaS anchored on Signal Vermilion (`#f04e13`), paired with Mineral/Luminous Teal (`#0f766e` / `#2dd4bf`) for Fiber cryptographic proof moments.
- **Reference Implementation:** Ported from `reference/solverr` layout structure and verified visually against `UI/ref/overview.png`, `UI/ref/payments-dashboard.png`, and `UI/ref/payouts.png`.

---

## Locked Component Invariants (2026-12-07)
- **Floating Label Inputs (Mandatory Invariant):** Every text, email, password, number, and search input across Cartly MUST use `FloatingLabelInput` (`src/components/spectrumui/floating-label-input.tsx` backed by `src/components/ui/input.tsx` and `src/components/ui/label.tsx`). Raw text `<input>` elements are forbidden and fail CI via `src/lib/__tests__/ui-invariants.test.ts`.
- **Morph Select (Mandatory Invariant):** Every select dropdown across Cartly MUST use `MorphSelect` (`src/components/ui/morph-select.tsx`, BeUI-inspired spring-morphing trigger-to-panel select). Raw `<select>` elements are forbidden and fail CI.
- **Receipt Hashes & Actions:** Long cryptographic hashes on `/receipt/[orderId]` MUST be abbreviated and click-to-copy (`CopyableHash`), and bottom receipt action buttons MUST be center-aligned.
- **Checkout Hero Card Contrast:** The two-tone Merchant/Product + Amount Due card over the `#f04e13` accent band MUST maintain crisp separation using an elevated `#ffffff` left surface (`#1c1917` text) paired with a `#181615` right surface (`#faf8f5` text).

---

## Palette Revision — Amazon Orange + Cobalt Blue (2026-12-08)
- **Primary Brand Accent:** Amazon Orange (`#e47911` light with `#ffffff` ink; `#ff9900` dark with `#121110` ink for 9.3:1 WCAG AAA contrast; hover `#c9660a` light / `#ffad33` dark; container `#fff7e6` light / `#2c200e` dark).
- **Secondary Crypto/Rail Accent:** Replaced teal/green (`#0f766e` / `#2dd4bf`) with Cobalt Blue (`#2563eb` light / `#60a5fa` dark; soft background `#eff6ff` light / `rgb(96 165 250 / 0.14)` dark).
- **Checkout Top Band:** Toned-down warm obsidian-amber gradient (`#231a10 → #181410` with subtle Amazon Orange radial glow) instead of a full-width bright solid orange wall.
- **Demo Wallet Scoping:** The 1-click Demo Wallet payment button is strictly restricted to `/demo` (`nusantara-studio`) products and never appears on real merchant checkouts.

## Locked UI Rule: No Arrows in Buttons or Links
- **Never** include arrow characters (`→`, `↗`, `←`, `↖`, `↘`, `↙`, `➜`, `➔`, `➤`, `⟶`, `->`) or arrow SVG icons (`arrowLeft`, `arrowRight`, top-right diagonal arrows) inside buttons, links, CTAs, emails, or PDF action labels anywhere on the site.
- Enforced automatically by CI in `cartly/src/lib/__tests__/ui-invariants.test.ts`.
