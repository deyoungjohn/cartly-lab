# MEMORY.md — Cartly Permanent Agent Memory

> **PERMANENT RULE (DO NOT REMOVE):** Always `git pull` both `cartly-lab` and `cartly` before shipping, editing, branching, or updating anything.

---

## Project Identity & Constraints
- **Project Name:** Cartly
- **Hackathon:** Show Me the Use Case: Fiber Network Product Hackathon (CKBoost)
- **Window:** Dec 4 – Dec 18, 2026 (23:59 UTC hard deadline)
- **Prize Pool:** $20,000 unified pool (user-facing products only; infrastructure-only ineligible; no shared public LSP)
- **Repositories:**
  - Private lab repo: `deyoungjohn/cartly-lab` (`~/Projects/cartly-lab`)
  - Public code repo: `deyoungjohn/cartly` (`~/Projects/cartly-lab/cartly`)
- **Active Agents:** Single agent (Orchestrator + Builder); enforce `AGENTS.md` Rule 1 (only Orchestrator pushes/merges to `main`; feature branches + PRs + CI for code).
- **Workflow:** `cloud_mode.md` (`fetch-cartly-bundles.sh && apply-cartly-bundles.sh`).

## Crucial Product Decisions (Locked)
1. **Mandatory Product Type Choice:** Before creating a product, the merchant MUST choose `DIGITAL` or `PHYSICAL` (no "optional attachment on any product").
   - `DIGITAL` → Client/server AES-256-GCM envelope encryption + Fiber HTLC preimage-as-decryption-key.
   - `PHYSICAL` → Standard Fiber checkout + shipping address collection + atomic inventory decrement + HMAC-SHA256 signed `order.paid` webhook + "Mark Shipped" flow.
2. **Unified Merchant SaaS Surfaces:**
   - Merchant Dashboard + Real-Time Order Table (`/dashboard`)
   - Instant Hosted Payment Link (`/pay/[slug]`) for WhatsApp, IG, X (both `DIGITAL` & `PHYSICAL`)
   - Clean Hosted Checkout Page + Public Verifiable Receipt (`/receipt/[orderId]`)
   - Live Demo Store (`/demo-store`) showcasing 1 `DIGITAL` + 1 `PHYSICAL` item
   - 2-Line Storefront Embed (`public/embed.js`) — **built LAST (Phase 5)**

## Current State
- **Phase 0 (Bootstrap):** COMPLETE — `origin/main` bootstrapped at `b01fb86`, GitHub Actions CI passed in 55s.
- **Phase 1 (Fiber RPC + Envelope Crypto Spike):** SHIPPED (bundle exported on `feat/phase1-fiber-crypto`, awaiting WSL apply + PR + CI merge).
- **Next Phase:** Phase 2 — Merchant Dashboard, Mandatory `DIGITAL` vs. `PHYSICAL` Product Creation, Storage Adapter, Instant `/pay/[slug]` Links & Real-Time Order Table.

---

## Change & Decision Log

### 2026-12-05 — Phase 0 Bootstrapped & CI Green
- Bootstrapped `deyoungjohn/cartly` `main` (`b01fb86`) with Next.js 15, Prisma schema, Zod `DIGITAL`/`PHYSICAL` rules, Vitest (5 tests), and GitHub Actions CI.
- Verified `fetch-cartly-bundles.sh && apply-cartly-bundles.sh` in WSL (`✓ Run CI completed with 'success'`).

### 2026-12-05 — Phase 1 Shipped (`feat/phase1-fiber-crypto`)
- Added typed server-side `FiberRpcClient` (`node_info`, `list_channels`, `new_invoice`, `get_invoice`, `send_payment`) in `src/lib/fiber/client.ts` & `types.ts`.
- Added `custom_records` encoder/decoder (keys `1001`, `1002`, `1003`) + canonical `hashShippingAddress` in `src/lib/fiber/custom-records.ts`.
- Added server-side AES-256-GCM envelope crypto (`src/lib/crypto/envelope.ts`) and browser Web Crypto unwrap/decrypt/SHA-256 verifier (`src/lib/crypto/browser.ts`).
- Added `scripts/spike-fiber-crypto.ts` (`npm run spike:fiber`, supports `--dry-run` and live dual-node FNN).
- Verified full gate: `prisma validate`, `next build`, `tsc --noEmit`, 14/14 Vitest tests, and `--dry-run` spike passed.

- **Permanent Delivery Rule:** Every `cartly` phase shipment MUST attach the matching `cartly-lab` update (`MEMORY.md`, `FRICTION_LOG.md`, `BUILD_PLAN.md`, `ORCHESTRATOR.md`) in the same turn.

### 2026-12-05 — Phase 2 Dashboard UI Ported & Visually Verified (`feat/phase2-dashboard-ui`)
- Approved **Light + Dark** paired palette anchored on `#f04e13` (recorded in `DESIGN.md`).
- Locked Cartly page structure: public (`/`, `/onboarding`, `/how-it-works`, `/docs`, `/demo`) and in-app (`/app`, `/app/overview`, `/app/payments`, `/app/payouts`, `/app/settings`).
- Unpacked `solverr.zip` into `cartly-lab/reference/solverr/` with all `.git*` metadata stripped.
- Ported and built `/app` + `/app/overview`, `/app/payments`, and `/app/payouts` in `cartly` using local OFL `Figtree` & `DM Sans` fonts, Light/Dark `ThemeToggle`, and Cartly's Fiber domain (RUSD/CKB, Digital unlocks, Pending shipments, batch Fiber payouts).
- Ran headless Playwright visual comparison loop (2 iterations) against `UI/ref/overview.png`, `UI/ref/payments-dashboard.png`, and `UI/ref/payouts.png`; fixed `CardHeading` period-tab wrapping on `/app/payments`, `New payouts` textarea contrast, and empty-chart label backdrops.
- Verified full quality gate: `prisma validate`, `next build`, `tsc --noEmit`, and 14/14 Vitest tests passed.

### 2026-12-05 — Phase 2B Shipped (`feat/phase2b-products-api`)
- Added product-name slug utility (`src/lib/slug.ts`) and Zod enforcement in `src/lib/product-rules.ts` guaranteeing every hosted payment link `/pay/[slug]` includes the normalized product name (with short collision suffix only when needed).
- Added encrypted blob storage adapter (`src/lib/storage.ts`, local disk with path-traversal guard) and default merchant workspace helper (`src/lib/merchant-session.ts`).
- Built real PostgreSQL + Prisma API routes: `GET/POST /api/products` (mandatory `DIGITAL` AES-256-GCM upload vs. `PHYSICAL` stock + shipping), `PATCH /api/products/[id]`, `GET /api/dashboard/orders`, and `POST /api/orders/[orderId]/fulfill`.
- Built `/app/products` (`ProductsView` with instant copyable `/pay/[slug]` links) and `/app/products/new` (`NewProductForm` with mandatory Step 1 `DIGITAL` vs. `PHYSICAL` gate + live product-name slug preview), wired into `DashboardSidebar` and `/app/overview`.
- Verified full quality gate: `prisma validate`, `next build` (12 routes), `tsc --noEmit`, and 21/21 Vitest tests (5 test files) passed.

### 2026-12-05 — Phase 3 Shipped (`feat/phase3-hosted-checkout`)
- Ported Solverr's hosted checkout layout (`BandLayout` + `StatusTrack` + `PayHero` + `StackedResult`) into `/pay/[slug]` (`src/components/checkout/hosted-checkout.tsx` & `status-track.tsx`) adapted strictly for single-chain Nervos Fiber Network (`RUSD` and `CKB` only) on Cartly's `#f04e13` Light + Dark tokens.
- Implemented smooth 4-step Fiber status transitions (`Waiting/Sent` → `Detected` → `Unlocking/Settling` → `Paid`) plus live in-browser AES-256-GCM file decryption + SHA-256 integrity verification for `DIGITAL` products and shipping capture + stock decrement for `PHYSICAL` products.
- Made checkout crash- & tab-close-recoverable via `localStorage` session persistence (`cartly:checkout:v1:${slug}`) reconciled against authoritative server/Fiber state (`reconcileCheckoutStage` in `src/lib/checkout/state.ts`).
- Added unique `idempotencyKey` and `paymentAttemptKey` columns to `Order` in `prisma/schema.prisma`, enforcing `Idempotency-Key` headers on `POST /api/checkout/[slug]/orders` and atomic `paymentAttemptKey` locking on `POST /api/demo-wallet/pay` to prevent duplicate invoices and double payments on retries.
- Added `GET /api/orders/[orderId]/status`, `GET /api/orders/[orderId]/blob`, HMAC-SHA256 webhook signer/dispatcher (`src/lib/webhooks.ts`), and Public Verifiable Receipt page (`/receipt/[orderId]`).
- Verified full quality gate: `prisma validate`, `next build` (18 routes), `tsc --noEmit`, and 26/26 Vitest tests (7 test files) passed.

### 2026-12-05 — Phase 4 Shipped (`feat/phase4-demo-settings-deploy`)
- Built Live Demo Store (`/demo`, `src/components/demo/demo-store-view.tsx`) showcasing 1 real AES-256-GCM encrypted `DIGITAL` product (`sea-fintech-ui-kit`, 2.00 RUSD) and 1 `PHYSICAL` product (`heavyweight-studio-tee`, 15.00 RUSD), plus idempotent `prisma/seed.ts` (`npm run db:seed`) and 1-click `POST /api/demo/seed`.
- Built `/app/settings` (`SettingsView`) with live Fiber dual-node health probe (`GET /api/fiber/health`), merchant profile & webhook URL config (`GET/PATCH /api/settings`), HMAC secret reveal/rotation, `POST /api/settings/test-webhook`, and delivery log.
- Wired live PostgreSQL data into `/app`, `/app/overview`, and `/app/payments` (`src/lib/dashboard/server-data.ts`) and added shared `OrdersTable` with inline **Mark shipped** action and receipt links.
- Added VPS production deployment kit (`deploy/docker-compose.vps.yml`, `deploy/Dockerfile`, `deploy/README.md` dual-node Pudge testnet runbook).
- Verified full quality gate: `prisma validate`, `next build` (24 routes), `tsc --noEmit`, and 28/28 Vitest tests (8 test files) passed.

### 2026-12-05 — Scope Cut: Dropped Phase 5 (`embed.js`) to Stay 100% User-Facing (ADR-009)
- Decided NOT to build `embed.js`, SDKs, or external developer integrations so Cartly stays strictly compliant with the hackathon's no-infrastructure rule.
- Next focus: Public user-facing pages (`/`, `/onboarding`, `/how-it-works`), live Pudge testnet dual-node verification, merchant validation, and CKBoost submission (before Dec 18, 23:59 UTC).

### 2026-12-05 — AWS Lightsail 4GB Deployment Hardening (`fix/lightsail-dockerfile`)
- Target VPS: AWS Lightsail 4GB RAM (`ssh lightsail`).
- Fixed `deploy/Dockerfile` (`public/.gitkeep`, 1536MB build heap cap, automatic `prisma db push` on boot) and added `deploy/lightsail-setup.sh` (adds 2GB swap, installs Docker, clones/pulls `cartly`, generates `.env`, builds/starts Postgres + Next.js, and seeds `/demo`).

- **Lightsail Custom Uncommon Ports (zero collision with existing sites):**
  - Cartly Web: `34180` (`CARTLY_WEB_PORT`, maps `34180:3000`)
  - PostgreSQL: Docker-internal only (no host port published)
  - Merchant FNN: RPC `127.0.0.1:18227`, P2P `18228`
  - Demo Buyer FNN: RPC `127.0.0.1:18237`, P2P `18238`

### 2026-12-05 — Landing Page & Hero + Production Domain & Alpine Prisma Fix (`feat/landing-page-hero`)
- Built Cartly's public landing page & hero (`/`, `src/components/marketing/landing-page.tsx`, `src/app/page.tsx`) ported faithfully from `UI/ref/hero.jpg` and `UI/ref/landing-page.webp` onto Cartly's approved `#f04e13` Light + Dark tokens.
- Includes announcement ribbon, floating pill navbar with theme toggle, 2-column hero with 3-card bento revenue/orders/rail-split bar chart widget, `<1s | 0% | 100%` metrics, Nervos/Fiber ecosystem pills, interactive 6-tab Merchant Suite showcase, alternating Atomic Digital Delivery & Crash-Safe Commerce rows, `#f04e13` callout banner, 5-item FAQ accordion, and footer.
- Visually verified Light & Dark renders headlessly via Playwright (caught and fixed zero-height hero bar chart in v4 verification).
- Fixed Lightsail container boot failure (`curl: (7) Failed to connect to 127.0.0.1 port 34180`): added `apk add --no-cache openssl` to `deploy/Dockerfile` (required by Prisma 5 on `node:20-alpine` so `prisma db push` runs cleanly on startup).
- Configured production domain **`https://cartly.incepture.dev`** (DNS A record → `18.169.164.10`): updated `deploy/lightsail-setup.sh` default `PUBLIC_URL` + fail-fast container log output, and added `deploy/nginx-cartly.incepture.dev.conf` reverse-proxying `cartly.incepture.dev` → `127.0.0.1:34180` (`client_max_body_size 110M`).
- Verified full quality gate: `prisma validate`, `next build` (24 routes), `tsc --noEmit`, and 28/28 Vitest tests (8 test files) passed.

### 2026-12-05 — Wallet-Authenticated Merchant Workspaces, Favicon & Deploy CLI (`feat/wallet-merchant-favicon-cli`)
- Added `walletAddress String? @unique` to `Merchant` in `prisma/schema.prisma` and upgraded `src/lib/merchant-session.ts` with HMAC-SHA256 signed HttpOnly session cookies (`cartly_merchant_session`), isolated wallet-bound merchant workspaces, and `getDemoMerchant()` scoping for `/demo` seeding.
- Built `GET /api/auth/session` and `POST/DELETE /api/auth/wallet` supporting EVM (`0x...` via MetaMask/injected `window.ethereum` + `personal_sign`), CKB (`ckt1...`/`ckb1...`), and Fiber compressed pubkeys.
- Built `WalletConnectModal` (`src/components/dashboard/wallet-connect-modal.tsx`) and upgraded `DashboardShell` (`src/components/dashboard/sidebar.tsx` + `src/app/app/layout.tsx`) to display the real connected store name & wallet address, show a Demo Workspace banner with a 1-click **Connect Wallet** CTA when viewing Nusantara Studio, and switch cleanly between personal wallet stores and demo mode.
- Added Cartly's `#f04e13` shopping cart logo as the site favicon (`src/app/icon.svg`).
- Upgraded `deploy/lightsail-setup.sh` into a full CLI accepting `--install`, `--update`, `--restart`, `--status`, `--logs [N|-f]`, `--seed`, `--down`, and `--help`.
- Confirmed `https://cartly.incepture.dev` live over HTTPS via Caddy reverse proxy (`127.0.0.1:34180`).
- Verified full quality gate: `bash -n deploy/lightsail-setup.sh`, `prisma validate`, `next build` (27 routes), `tsc --noEmit`, and 31/31 Vitest tests (9 test files) passed.

### 2026-12-05 — FAQ Accordion Component + Non-Interactive Prisma Push Fix (`feat/faq-accordion-prisma-fix`)
- Wired uploaded `faq-accordion.tsx` into `src/components/marketing/faq-accordion.tsx` and `src/components/marketing/landing-page.tsx` (`#faq`) with `defaultOpenIndex={null}` (all FAQ items closed by default on page load) and Cartly's Light + Dark tokens.
- Fixed Lightsail boot crash when adding `@unique` columns in production: updated `deploy/Dockerfile` `CMD` to `npx prisma db push --skip-generate --accept-data-loss && npm run start`.

### 2026-12-05 — Email Sign-Up/Sign-In, Payout Wallet Gate & Platform Resend Email Engine (`feat/email-auth-resend-wallet-gate`)
- Added zero-dependency `scrypt` password hashing (`src/lib/auth/password.ts`) + `POST /api/auth/signup` and `POST /api/auth/login` so merchants can sign up and sign in with email & password in addition to direct wallet login.
- Upgraded `POST /api/auth/wallet` and `PATCH /api/settings` so email-authenticated merchants can bind their payout wallet (EVM `0x...`, CKB `ckt1...`/`ckb1...`, or Fiber pubkey) to their existing account.
- Enforced **Payout Wallet Gate** before first product creation both server-side (`POST /api/products` returns `400 WALLET_REQUIRED`) and UI-side (`PayoutWalletGate` on `/app/products/new` + amber prompt banner in `DashboardShell`).
- Added platform-wide Resend transactional email engine (`src/lib/email.ts`, single `RESEND_API_KEY` + `EMAIL_FROM` shared across all merchants, graceful `PREVIEW` fallback) + `EmailLog` model in `prisma/schema.prisma`, wired into welcome signup, `order.paid` (buyer receipt + merchant sale alert), `order.shipped` (buyer tracking update), and displayed in `/app/settings`.
- Verified full quality gate: `prisma validate`, `next build` (29 routes), `tsc --noEmit`, and 32/32 Vitest tests (10 test files) passed.

### 2026-12-05 — Merchant Sale Email Opt-Out, Strict Buyer Checkout Validation, Web3 Email Edge Cases & Live E2E Script (`feat/email-prefs-checkout-validation`)
- Added `Merchant.notifyOnSale` (`@default(true)`) and `Merchant.welcomeEmailSentAt` (`DateTime?`) in `prisma/schema.prisma`.
- Merchants can now toggle **"Email me on every sale"** ON/OFF and optionally add/edit a **Notification email** in `/app/settings`; buyers can never opt out of payment receipts or shipping updates.
- Handled Web3-first merchant edge cases cleanly without enforcing email: wallet-only signups send no welcome email; if an existing wallet merchant adds a real email later in Settings, they receive a concise `email_confirmed` confirmation instead of a "Welcome new user!" email; email signups record `welcomeEmailSentAt` so Welcome is never sent twice.
- Enforced **Full Name + Email** on DIGITAL checkout (`POST /api/checkout/[slug]/orders` + `HostedCheckout`) and **Full Name + Email + client- & server-validated Shipping Address** on PHYSICAL checkout with field-level inline errors.
- Added `scripts/test-live-endpoints.sh` to run a full live E2E test of all auth, wallet-gate, product, checkout, idempotency, fulfillment, and Resend email endpoints against `https://cartly.incepture.dev`.
- Note: External navbar file was not attached in the user's message; ready to wire as soon as uploaded.
- Built the **Openrail Liquid Glass Navbar** (`src/components/marketing/external-nav.tsx` + exact `.glass` tokens and `overflow-x: clip` in `src/app/globals.css`), mounted strictly on external pages (`/` and `/demo`) and never on internal (`/app/*`) or dynamically generated (`/pay/[slug]`, `/receipt/[orderId]`) pages.

### 2026-12-05 — Graceful FNN Offline Fallback for Checkout, Demo Pay & Settlement (`fix/fnn-offline-fallback`)
- Caught via live E2E suite on `https://cartly.incepture.dev` (steps 1–8 passed; step 9 hit `ECONNREFUSED` when `MERCHANT_FNN_RPC_URL` was set in `.env` while FNN daemons were not running yet).
- Added clean `try/catch` fallback to `POST /api/checkout/[slug]/orders`, `POST /api/demo-wallet/pay`, and `GET /api/orders/[orderId]/status` so checkout, AES-256-GCM unlock, receipts, and Resend emails work seamlessly both when FNN daemons are offline (simulated testnet fallback) and automatically switch to real Fiber RPC the instant `fnn` is live on ports `18227`/`18237`.
- Reproduced and fixed a second root cause behind Step 9 `KeyError: 'orderId'`: `isValidIdempotencyKey()` in `src/lib/checkout/state.ts` did not allow underscores (`_`), rejecting `ordkey_<uuid>` / `paykey_<uuid>` keys from both `HostedCheckout` and `scripts/test-live-endpoints.sh`. Added `_` to the regex + regression test (33/33 Vitest tests passing) and improved raw error printing in `scripts/test-live-endpoints.sh`.

### 2026-12-06 — Live Dual Pudge Testnet FNN Deployment Script (`feat/lightsail-fnn-setup`)
- Added `deploy/lightsail-fnn-setup.sh` using official `nervos/fiber:v0.10.1` Docker images + `config/testnet/config.yml`.
- Provisions `cartly-fnn-merchant` (`127.0.0.1:18227` RPC / `18228` P2P) and `cartly-fnn-buyer` (`127.0.0.1:18237` RPC / `18238` P2P) attached directly to `cartly-web`'s Docker network, updates `~/cartly/.env` to `http://cartly-fnn-merchant:8227` and `http://cartly-fnn-buyer:8227`, derives and prints both Pudge testnet `ckt1...` addresses via built-in Bech32m encoding (no `ckb-cli` required), and supports `--init`, `--addresses`, `--open-channel [CKB]`, `--status`, `--logs`, `--restart`, and `--down`.

### 2026-12-06 — Fix FNN v0.10.1 Private-Interface RPC Guard & Docker Tag (`fix/fnn-private-ip-and-tag`)
- Fixed Docker Hub image tag default (`nervos/fiber:0.10.1` without `v` prefix).
- Fixed `fnn` v0.10.1 startup error (`Cannot listen on a public address without a biscuit public key`) by creating a dedicated private Docker subnet (`cartly-fnn-net`, `172.28.0.0/24`), assigning static RFC1918 private IPs (`172.28.0.11` Merchant, `172.28.0.12` Buyer), binding `rpc.listening_addr` to those private IPs, and attaching `cartly-web` (Compose service `web`) to `cartly-fnn-net`.

### 2026-12-06 — Live Dual Pudge Testnet Channel Ready + Resend Compose Env Fix (`fix/compose-resend-and-e2e-poll`)
- Confirmed BOTH live Nervos Fiber v0.10.1 nodes (`cartly-fnn-merchant`, `cartly-fnn-buyer`) online on Lightsail with a live `ChannelReady` Pudge testnet CKB channel (`0xca8677b18383...`) and `/api/fiber/health` returning `online: true, channelCount: 1` for both nodes.
- Passed `RESEND_API_KEY` and `EMAIL_FROM` into `web.environment` in `deploy/docker-compose.vps.yml` so live Resend emails send instead of staying in `PREVIEW` mode.
- Updated `scripts/test-live-endpoints.sh` to use CKB and poll up to 6s for real asynchronous Fiber HTLC settlement.

### 2026-12-06 — Fix Live Fiber v0.10.1 `custom_records` Hex Keys (`fix/fiber-custom-records-hex`)
- Confirmed live Resend email delivery on `https://cartly.incepture.dev` (`[SENT] welcome`, Resend ID `01a24ccb-5a6b-732d-9a5b-55baa44921b7`).
- Fixed live `fnn` v0.10.1 `send_payment` rejection: changed `CARTLY_CUSTOM_RECORD_KEYS` from decimal strings (`"1001"`, `"1002"`, `"1003"`) to `0x`-prefixed hex strings (`"0x3e9"`, `"0x3ea"`, `"0x3eb"`) per `fnn` JSON-RPC `U32` key format, and surfaced `FiberRpcError` directly as HTTP 502 in `POST /api/demo-wallet/pay` instead of silently swallowing RPC errors.

### 2026-12-07 — Stealth README Scrub + CI Keyword Guard + Dec 17 Reminder (`chore/stealth-readme-guard`)
- Scrubbed public `cartly/README.md` and `cartly/deploy/README.md` to minimal stealth versions removing all hackathon, judge, CKBoost, blueprint, and architecture-exposing keywords.
- Added `src/lib/__tests__/stealth-guard.test.ts` (runs in `npm test` & GitHub Actions CI) that fails if any `.md` file in `cartly` contains forbidden keywords (`hackathon`, `ckboost`, `show me the use case`, `prize`, `judge(s)`, `rubric`, `submission`, `blueprint`, `build plan`, `dec 18`, `bri/mdi venture`, `shared public lsp`, `commendation`).
- Created Google Tasks reminder for **Thursday, Dec 17, 2026 (09:00)** — 1 day before the Dec 18 23:59 UTC deadline — to remove `stealth-guard.test.ts`, restore all hackathon keywords, and write the final human-reviewed submission `README.md`.

### 2026-12-07 — Switched Live Demo Store to CKB for Live Pudge Fiber Settlement (`feat/demo-ckb-live-default`)
- Switched `DEMO_DIGITAL_SPEC` (`10.00 CKB`) and `DEMO_PHYSICAL_SPEC` (`25.00 CKB`) in `src/lib/demo-seed.ts` (syncing existing DB rows on `--seed`) and defaulted `NewProductForm` to `CKB` so `/demo` settles real off-chain Fiber HTLC payments over our `ChannelReady` Pudge CKB channel.
- Logged `F-008` in `FRICTION_LOG.md` documenting Stable++'s stalled Pudge testnet RUSD faucet/swap/aggregator.

### 2026-12-07 — Receipt Polish, Checkout Card Contrast, MorphSelect & FloatingLabelInput Invariant (`feat/receipt-polish-morph-select-floating-inputs`)
- Abbreviated Fiber Payment Hash & SHA-256 Commitment on `/receipt/[orderId]` with click-to-copy `CopyableHash` and centered the two bottom action buttons.
- Upgraded `HostedCheckout` two-tone Merchant+Product card to high-contrast `#ffffff` (left) + `#181615` (right) against the `#f04e13` band.
- Added BeUI-inspired `MorphSelect` (`src/components/ui/morph-select.tsx`) and wired it across all select menus.
- Added `Label`, `Input`, and `FloatingLabelInput` from uploaded `ui.zip` + `spectrumui.zip`, wired across every input on the site, documented as locked invariants in `DESIGN.md` & `ORCHESTRATOR.md` (ADR-010), and enforced via `src/lib/__tests__/ui-invariants.test.ts` (36/36 tests passing).
- Added merchant UX cleanup on top of UI invariants: `beforeunload` reload warning on `/app/products/new`, mandatory Business Name on both email and wallet signups (eliminating `Store 0x...`), removed all dev/infra webhook/pubkey/HMAC fields from `/app/settings`, mapped `Fibt` → `Fiber Testnet (Pudge)`, rephrased Settings subtitle, and moved **Products** before **Payments** in the sidebar.

### 2026-12-08 — Amazon Orange + Cobalt Blue Palette, Toned Checkout Band & Demo-Only Wallet Rule (`feat/amazon-orange-palette-and-wallet-pay`)
- Shifted Cartly's primary accent from `#f04e13` to **Amazon Orange** (`#e47911` light / `#ff9900` dark with `#121110` dark ink) and replaced the teal-green crypto accent with **Cobalt Blue** (`#2563eb` light / `#60a5fa` dark) across `globals.css`, `CartlyLogo`, and `src/app/icon.svg`.
- Toned down the `HostedCheckout` top band to a warm obsidian-amber gradient.
- Permanently removed the Demo Wallet button from real merchant checkouts (shown only when `merchant.slug === "nusantara-studio"`), replacing it with an **Open in Fiber Wallet** (`fiber:<invoice>`) deep-link button + QR + Copy Invoice.

### 2026-12-08 — EVM Wallet Connect & Pay on Real Merchant Checkouts (`feat/evm-wallet-checkout-pay`)
- Added `POST /api/checkout/[slug]/wallet-pay` validating EVM `0x...` address, EIP-191 `personal_sign` signature bound to `order.paymentHash`, and `Idempotency-Key` single-flight lock before settling live over Cartly's Pudge testnet Fiber channel.
- Replaced `Open in Fiber Wallet` with **Connect Wallet & Pay** (`MetaMask`, `OKX`, `Rabby`, `Coinbase Wallet`) on all real merchant checkouts (`/pay/[slug]`), while keeping Demo Wallet strictly on `/demo`.

### 2026-12-08 — Real Product Switch, Paused Product View + API 403 Block, Checkout Theme Toggle & Owner-Aware PDF Receipt (`feat/receipt-pdf-paused-state-theme-toggle`)
- Replaced clickable `Active`/`Paused` pill in `ProductsView` with a real accessible `role="switch"` toggle.
- Paused products now display product details + a `Sales Paused` notice on `/pay/[slug]` (no raw 404), while `POST /api/checkout/[slug]/orders`, `POST /api/checkout/[slug]/wallet-pay`, and `POST /api/demo-wallet/pay` hard-block paused products with HTTP `403`.
- Cleaned up `HostedCheckout`: removed amount from **Connect Wallet & Pay**, removed the blue dot before `{asset} on Nervos Fiber Network`, and added a Light/Dark theme toggle with light-mode band styling.
- Upgraded `/receipt/[orderId]`: state-aware `Merchant dashboard` button (visible ONLY when logged in as the product's owner), human-readable UTC timestamps (`Dec 8, 2026, 10:34 AM UTC`), and zero-dependency client-side **Download PDF** receipt export (`DownloadPdfButton`).
- Removed trailing `→` from `Receipt` links in `OrdersTable`.

### 2026-12-08 — BeUI DateRangePicker, Settled-Only Sales Table, Unpaid Receipt Guard, Orange Light Checkout Band & Overview CTA (`feat/sales-filter-date-range-and-light-band`)
- Added BeUI-inspired motion `DateRangePicker` (`src/components/ui/date-range-picker.tsx`) with morphing calendar popover, hover range preview, summary header, Clear button, and quick-pick presets; wired into `StatementsCard` and locked via CI invariant in `src/lib/__tests__/ui-invariants.test.ts` (forbids raw `type="date"` inputs anywhere in `src/`).
- Fixed abandoned checkouts leaking into Sales & Receipts:
  - `getLiveOverviewSnapshot()` and `GET /api/dashboard/orders` now auto-expire stale `PENDING` orders past `expiresAt` (`EXPIRED`) and return **settled `PAID` sales only** in the sales ledger.
  - `OrdersTable` only renders `Receipt` links for `PAID` orders; `/receipt/[orderId]` blocks receipt/PDF rendering for `PENDING` or `EXPIRED` orders with a clean `No Receipt Available` card.
- Restored rich Cartly Amazon Orange gradient (`#f59122 → #e47911 → #c96408`) on the light-mode checkout band in `HostedCheckout` with high-contrast white theme toggle pill.
- Renamed **New payment link** → **New product** in `OverviewView`.
- **Note from Neon (Build on CKB TG admin):** Confirmed we can create our own Pudge testnet xUDT token for live stablecoin demonstration via `https://docs.nervos.org/docs/dapp/create-token` (useful fallback for Stable++ RUSD `F-008` if we want a second live Fiber UDT channel alongside CKB).
- Verified full quality gate: `prisma validate`, `next build` (32 routes), `tsc --noEmit`, and 41/41 Vitest tests across 13 test files passed.

### 2026-12-08 — Monochrome Checkout Band, Product-First Card, Viewport-Aware DateRangePicker, Live Notification Bell & Email Toggle Gate (`feat/checkout-band-picker-bell-email-gate`)
- Removed the orange background from the top band of `HostedCheckout` (now pure `#ffffff` in Light mode and `#0e0d0c` in Dark mode) while retaining Amazon Orange accents on buttons, logo, badges, and `CheckoutStatusTrack`; flipped the checkout header card so the **Product name** is bold & larger above the **Store name**.
- Made BeUI `DateRangePicker` viewport position-aware (`useLayoutEffect` + resize/scroll listeners), automatically flipping upward (`top`) or right-aligned (`right`) so the calendar popover always stays inside the visible viewport.
- Wired real merchant notifications via `GET /api/notifications` + `NotificationBell` in `PageHeader` (live settled sales, pending physical shipments, low/out-of-stock products, and missing payout wallet alerts with unread count badge and read-state tracking).
- Disabled the `Email me on every sale` switch in `SettingsView` (`disabled={!hasValidEmail}`, forced OFF visually and on save) whenever the merchant has not entered a valid notification email.
- Verified full quality gate: `prisma validate`, `next build` (33 routes), `tsc --noEmit`, and 41/41 Vitest tests across 13 test files passed.

### 2026-12-08 — `/app/notifications` + BeUI Pagination, Settings Web Notification Preferences, Rectangle Theme Transition, Uniform Checkout & Global Sales Copy Sweep (`feat/notifications-page-theme-wipe-sales-copy`)
- Built `/app/notifications` (`src/app/app/notifications/page.tsx`, `src/components/dashboard/notifications-view.tsx`) — intentionally excluded from the sidebar and reachable strictly via the bell icon → pop-up → **View all notifications** button. Displays a 10-row-per-page table with BeUI-inspired `AnimatedPagination` (`src/components/ui/animated-pagination.tsx`) for anything exceeding 10 rows.
- Added 4 web notification preference columns (`webNotifySales`, `webNotifyShipments`, `webNotifyStock`, `webNotifyAccount`, all `@default(true)`) to `Merchant` in `prisma/schema.prisma`, wired into `GET/PATCH /api/settings`, `GET /api/notifications`, and a dedicated **Web notifications** preferences card (`#web-notifications`) in `SettingsView` (works with or without an email).
- Removed the horizontal page divider and separate top-band background on `HostedCheckout` so the checkout page has one seamless uniform background in Light and Dark mode.
- Added BeUI rectangle wipe theme transition (`src/lib/theme-transition.ts` + `::view-transition-new(root)` rules in `globals.css`) and wired it across all theme toggles (dashboard `ThemeToggle`, external `ExternalNav`, and `HostedCheckout`).
- Completed site-wide **Payments → Sales** merchant copy sweep (`Paid payments · 7 days` → `Sales`, `Latest payments` → `Latest sales`, `Payment health` → `Sales health`, `Paid payments across the last year` → `Completed sales across the last year`, plus `PayoutsView` and landing page footer).
- Verified full quality gate: `prisma validate`, `next build` (34 routes), `tsc --noEmit`, and 41/41 Vitest tests across 13 test files passed.

### 2026-12-08 — True Zero-Knowledge End-to-End Encryption (E2EE) for Digital Products & Core UVP (`feat/zero-knowledge-e2ee-digital-products`)
- Upgraded `DIGITAL` product uploads to true **Zero-Knowledge End-to-End Encryption (2-of-2 XOR Split: `#k=` URL Fragment + Fiber HTLC Preimage)** so Cartly **never sees plaintext files or raw decryption keys** ("We never see it; we only hold it"):
  - `src/lib/crypto/browser.ts`: Added `encryptFileZeroKnowledgeInBrowser` (client-side `AES-256-GCM`, local `SHA-256`, 32-byte `FEK = serverShare XOR linkKey`), `parseLinkKeyFromHash`, `appendLinkKeyToUrl`, merchant local key vault (`cartly:e2ee:keys:v1`), and E2EE reconstruction inside `unlockDigitalDelivery`.
  - `prisma/schema.prisma`: Added `Product.e2eeClientEncrypted Boolean @default(false)` (backward-compatible with existing/seeded demo products).
  - `src/app/api/products/route.ts`: `POST /api/products` accepts `e2eeClientEncrypted: "true"`, opaque `encryptedBlob`, and 32-byte `serverShare` without touching plaintext; wraps only `serverShare` with `CARTLY_MASTER_KEY`.
  - `src/components/dashboard/new-product-form.tsx` & `products-view.tsx`: Encrypts files locally in the merchant's browser before upload, stores `linkKey` in `localStorage`, automatically appends `#k=<linkKey>` on link creation and **Copy link**, and displays `Zero-Knowledge E2EE` badges + notice.
  - `src/components/checkout/hosted-checkout.tsx` & `src/lib/checkout/state.ts`: Extracts `#k=<linkKey>` from `window.location.hash`, persists it in `PersistedCheckoutSession.e2eeLinkKey` for crash recovery, blocks checkout before payment if `#k=` is missing on an E2EE product, and combines `#k=` + Fiber HTLC preimage in-browser to decrypt and verify SHA-256.
  - `src/components/marketing/landing-page.tsx` & `faq-accordion.tsx`: Elevated **Zero-Knowledge End-to-End Encryption ("We never see it; we only hold it")** as a flagship UVP across the hero, metrics (`E2EE`), ecosystem strip, feature showcase, how-it-works section (`0 bytes` server visibility), and FAQ.
  - `src/lib/__tests__/e2ee-zero-knowledge.test.ts`: Added 6 cryptographic unit tests proving full roundtrip, server blindness (even with `CARTLY_MASTER_KEY` + `preimage`), unpaid buyer blindness (with `#k=` alone), wrong-key rejection, hash validation, and legacy product compatibility.
- Verified full quality gate: `prisma validate`, `next build` (34 routes), `tsc --noEmit`, and 47/47 Vitest tests across 14 test files passed.

### 2026-12-09 — Short 22-Char Zero-Knowledge E2EE Link Fragment (`feat/short-e2ee-link-fragment`)
- Upgraded `src/lib/crypto/browser.ts` to v2 short bare `#<22-char>` fragments (16-byte / 128-bit random `linkKey`, 32-byte XOR mask derived via `SHA-256("cartly-e2ee-v2:" || linkKey)`), cutting digital product URL fragments in half (22 chars vs. 45 chars, no `k=` prefix) while maintaining full backward compatibility with v1 43-char `#k=` links.
- Updated UI link previews and copy in `new-product-form.tsx`, `hosted-checkout.tsx`, `landing-page.tsx`, and `faq-accordion.tsx`.
- Expanded `src/lib/__tests__/e2ee-zero-knowledge.test.ts` (7 tests, 48/48 total) proving v2 short-key roundtrip, server blindness, unpaid visitor blindness, wrong-key rejection, and v1 `#k=` backward compatibility.
- **Permanent Packaging Rule:** Always ship two separate `.bundle.zip` archives (`cartly-*.bundle.zip` and `cartly-lab-*.bundle.zip`) so `fetch-cartly-bundles.sh` picks up both automatically.

### 2026-12-09 — Universal Inventory Management & Checkout Out-of-Stock Guard (`feat/inventory-management`)
- Added `Product.showInventory Boolean @default(true)` in `prisma/schema.prisma` and unified `stockCount` across **both** `DIGITAL` and `PHYSICAL` products.
- Required `stockCount >= 1` on `createProductSchema` (`src/lib/product-rules.ts`) and `NewProductForm` for every new product, paired with an accessible **Show inventory to buyers** toggle (`showInventory`).
- Added inline `-` / `+` stock stepper controls and a `Shown`/`Hidden` buyer-visibility toggle to the **Inventory** column in `ProductsView` (`PATCH /api/products/[id]` now supports `stockCount` and `showInventory` on all product types).
- Enforced hard out-of-stock blocks (`HTTP 409`) across `POST /api/checkout/[slug]/orders`, `POST /api/checkout/[slug]/wallet-pay`, and `POST /api/demo-wallet/pay`, atomic `stockCount` decrement on `PENDING → PAID` in `GET /api/orders/[orderId]/status`, and low/out-of-stock notifications in `GET /api/notifications` for all product types.
- Upgraded `HostedCheckout` (`/pay/[slug]`): clearly displays an **Out of Stock** card and disables checkout when `stockCount <= 0`, and displays a remaining-stock badge (`Only X left in stock` / `X in stock`) when `showInventory` is enabled.
- Verified full quality gate: `prisma validate`, `next build` (34 routes), `tsc --noEmit`, and 48/48 Vitest tests across 14 test files passed.

### 2026-12-09 — Physical-Only Inventory, Apostrophe Slug Fix & Smooth Expandable Products Table (`feat/products-expandable-rows-and-slug-fix`)
- Scoped inventory management (`stockCount >= 1`, `showInventory`, atomic decrement, out-of-stock blocking, and low-stock notifications) strictly to `PHYSICAL` products across `src/lib/product-rules.ts`, `NewProductForm`, `HostedCheckout`, and all checkout/order/product/notification APIs (`DIGITAL` products are now unlimited with `stockCount: null` and `showInventory: false`).
- Fixed apostrophe slugification (`['’]`) in `src/lib/slug.ts` (`slugifyProductName`, `buildUniqueProductSlug`) and `NewProductForm` (`previewSlug`) so apostrophes attach to the preceding word instead of splitting with a hyphen (e.g., `Men's Long Sleeve T shirt` → `/pay/mens-long-sleeve-t-shirt`), covered by new unit tests in `src/lib/__tests__/slug.test.ts`.
- Slimmed `ProductsView` (`/app/products`) for mobile safety by removing the `Shown` pill tag and wide inline columns, and wired in Openrail's smooth expandable chevron rows (`--ease: cubic-bezier(0.2, 0, 0, 1)` in `globals.css`, `open`/`everOpened` double-rAF state, 3-div `0fr → 1fr` grid transition, full-row click guard, rotating chevron) housing hosted payment link copy, physical inventory stepper + checkout visibility switch, digital unlimited/E2EE metadata, and completed sales count.
- Verified full quality gate: `prisma validate`, `next build` (34 routes), `tsc --noEmit`, and 49/49 Vitest tests across 14 test files passed.

### 2026-12-09 — Receipt PDF Redesign & Security Audit Phase 1 (All 4 Critical Fixes) (`feat/receipt-pdf-and-security-phase1`)
- **Receipt PDF Redesign (`src/lib/receipt/pdf.ts`, `src/components/receipt/download-pdf-button.tsx`):** Fixed the relative `Td` off-page coordinate bug (blank values) and UTF-8 em-dash mojibake (`â`) by rewriting the zero-dependency PDF generator with absolute `Tm` positioning and WinAnsi-safe sanitization. Adapted the editorial receipt layout for Cartly with subtle burnt-orange accents (`#C2590A` / `#D87711` / `#FDF8F3`), titled **Receipt** (never Invoice), with `FROM`, `PAYMENT RAIL`, `RECEIPT DETAILS`, item table, `Subtotal`/`Network Fee`/`TOTAL PAID`, and a warm-tinted `CRYPTOGRAPHIC VERIFICATION` box; visually verified via `pdftoppm` render + unit tests (`src/lib/__tests__/receipt-pdf.test.ts`).
- **CRITICAL-1 (Wallet Auth Signature Verification):** Added single-use HMAC-signed challenge nonce endpoint (`GET /api/auth/wallet/nonce`, `src/lib/auth/wallet-challenge.ts`), enforced EIP-191 signature verification via `viem` `verifyMessage` in `POST /api/auth/wallet` (clearing the nonce cookie on use and rejecting unsigned direct wallet logins with `401`), and updated `WalletConnectModal` to fetch the nonce and sign the challenge.
- **CRITICAL-2 (Wallet-Pay Verification, Demo-Wallet Scoping & Settlement Guard):** Added cryptographic EIP-191 `verifyMessage` enforcement (`401` on invalid signature) and demo-merchant relay scoping in `POST /api/checkout/[slug]/wallet-pay`, restricted `POST /api/demo-wallet/pay` strictly to demo merchant (`nusantara-studio`) orders (`403` otherwise), and gated simulated settlement fallback in `GET /api/orders/[orderId]/status` behind `CARTLY_ALLOW_SIMULATED_SETTLEMENT === "true"`.
- **CRITICAL-3 (Webhook SSRF Protection):** Added `assertSafeWebhookUrl` and `isPrivateOrReservedIp` in `src/lib/webhooks.ts` (HTTPS-only, no credentials, DNS resolution check blocking loopback/RFC1918/link-local/CGNAT/IPv6 ULA/mapped IPv4, `redirect: "error"`, 8s timeout) and enforced across `PATCH /api/settings`, `POST /api/settings/test-webhook`, and `dispatchOrderPaidWebhook`.
- **CRITICAL-4 (Dependency Upgrades):** Upgraded `next` to `15.5.29`, `react`/`react-dom` to latest `19.x`, `zod` to `4.6.7`, `postcss` to latest, `vitest` to `3.2.7`, and added `viem` — clearing all Critical production CVEs (`npm audit --omit=dev`).
- Verified full quality gate: `prisma validate`, `next build` (35 routes), `tsc --noEmit`, and 55/55 Vitest tests across 16 test files passed.

### 2026-12-10 — Security Audit Phase 2: All High, Medium & Low Remediation (`feat/security-phase2-hardening`)
- **HIGH-1 (Authenticated Mutation Guard):** Added `requireAuthenticatedMerchant()` in `src/lib/merchant-session.ts` and enforced it on `PATCH /api/settings`, `POST /api/settings/test-webhook`, `POST /api/products`, `PATCH /api/products/[id]`, and `POST /api/orders/[orderId]/fulfill` (returning `401` for unauthenticated demo callers while preserving read-only `/demo` exploration).
- **HIGH-2 (Fail-Fast `CARTLY_MASTER_KEY` & Expiring Revocable Sessions):** Added `src/lib/crypto/master-key.ts` (throws in production runtime if `CARTLY_MASTER_KEY` is missing or all-zero, and derives a domain-separated HMAC subkey for session cookies), added `Merchant.sessionVersion` in `prisma/schema.prisma`, added 7-day `exp` + `sessionVersion` to signed session tokens, and incremented `sessionVersion` on `DELETE /api/auth/wallet` sign-out.
- **HIGH-3 (CSPRNG `orderId` & Buyer `downloadToken` IDOR Protection):** Upgraded `POST /api/checkout/[slug]/orders` to 128-bit CSPRNG `orderId`s and high-entropy `downloadToken` + `downloadTokenHash` (`Order.downloadTokenHash`), gated `GET /api/orders/[orderId]/blob` (`403` without valid token or owning merchant) and `digitalUnlock` on `GET /api/orders/[orderId]/status`, and wired `x-download-token` into `HostedCheckout` + `PersistedCheckoutSession`.
- **MEDIUM-1 (Email HTML Escaping):** Added `escapeHtml` in `src/lib/email.ts` and wrapped all dynamic fields (`storeName`, `productTitle`, `buyerName`, `merchantName`, `trackingNumber`, `orderId`, URLs).
- **MEDIUM-2 (CSV Formula Neutralization):** Updated `csvEscape` in `src/lib/statements/csv.ts` to prefix leading `=`, `+`, `-`, `@`, `\t`, and `\r` with `'`.
- **MEDIUM-3 (HTTP Security Headers):** Disabled `poweredByHeader` and added `Strict-Transport-Security`, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, and `Permissions-Policy` in `next.config.ts`.
- **LOW-1 & LOW-2 (Upload Cap, Sanitized `500`s & `/api/fiber/health`):** Enforced 25 MB upload limit before buffering in `POST /api/products` (`413`), restricted detailed node IDs/versions/channel counts/RPC errors in `GET /api/fiber/health` to authenticated merchants, and sanitized `500` error responses across updated API routes.
- Verified full quality gate: `prisma validate`, `next build` (35 routes), `tsc --noEmit`, and 59/59 Vitest tests across 17 test files passed.

### 2026-12-10 — Security Audit Final Cleanup Sweep (`feat/security-phase3-final-sweep`)
- Sanitized the remaining 6 HTTP `500` error handlers (`GET /api/dashboard/orders`, `POST /api/checkout/[slug]/orders`, `POST /api/checkout/[slug]/wallet-pay`, `POST /api/demo-wallet/pay`, `POST /api/demo/seed`, `GET /api/auth/session`) to log internally and return generic `500` responses (completing `LOW-2` across 100% of API routes).
- Added a `Content-Security-Policy` header (`default-src 'self'`, `frame-ancestors 'none'`, `base-uri 'self'`, `form-action 'self'`) to `next.config.ts` alongside the existing 5 security headers (`MEDIUM-3` complete).
- Tightened `client_max_body_size` in `deploy/nginx-cartly.incepture.dev.conf` from `110M` to `30M` to align with the 25 MB application upload cap (`LOW-1` complete).
- Verified full quality gate: `prisma validate`, `next build` (35 routes), `tsc --noEmit`, and 59/59 Vitest tests across 17 test files passed. All 12/12 security audit findings are now remediated.

### 2026-12-10 — Senior Engineer Review (`reviews/cartly-review-1.md`) & Remediation Item 1: Critical Live Production Bugs (`fix/review-item1-live-bugs`)
- Added senior engineer review report to `cartly-lab/reviews/cartly-review-1.md` and established a 6-item sequential remediation queue (executing one item per turn to maintain high focus).
- **Item 1 Fixes (`cartly` branch `fix/review-item1-live-bugs`):**
  1. **Checkout Unlocking Polling Loop (`src/components/checkout/hosted-checkout.tsx`):** Excluded `stage === "unlocking"` from the 1.5s polling & countdown `useEffect` hooks, prevented `pollOrderStatus` from re-entering `"unlocking"` once unlock has started or completed, passed `activeSession.downloadToken` directly to `runDigitalUnlock` (fixing stale React closure on restored sessions), and transitioned cleanly to `"paid"` with error notice if decryption fails.
  2. **Asset-Accurate Revenue & Live Dashboard Charts (`src/lib/dashboard/mock-data.ts`, `src/lib/dashboard/server-data.ts`, `src/components/dashboard/overview-view.tsx`, `src/components/dashboard/payments-view.tsx`):** Stopped mislabeling CKB totals as USD (`$20.00` → `20 CKB` / `formatAssetTotals`), replaced hardcoded `Dec 5` dates with dynamic UTC date buckets (`7d`, `30d`, `12m`), wired real PostgreSQL sales into `Daily rhythm` 52-week heatmap, `Revenue by Fiber asset` cards, `Paid revenue` & `Checkouts vs paid` bar charts, and proportional SVG donut arcs in `PaymentsView`.
  3. **Settings Demo Redaction & Privacy (`src/components/dashboard/settings-view.tsx`, `src/app/api/settings/route.ts`):** Fixed `Online · v · 0 active channels` when `/api/fiber/health` redacts node telemetry in demo mode (now shows `"Connected · sign in for node version & channel telemetry"`), and updated `GET /api/settings` to use `getActiveMerchant()` so unauthenticated demo sessions never expose real buyer `emailLogs`, merchant email, or `webhookSecret`.
  4. **CSP WebAssembly & Demo Order Action Feedback (`next.config.ts`, `src/components/dashboard/orders-table.tsx`):** Added `'wasm-unsafe-eval'` to `script-src` in `next.config.ts` CSP (fixing Chrome wallet extension WASM errors and preparing for Fiber WASM/CCC), and added a dismissible inline error banner in `OrdersTable` when `Mark shipped` returns HTTP `401` in demo mode.
- Added `src/lib/__tests__/dashboard-metrics.test.ts` (3 new tests); verified full quality gate: `prisma validate`, `next build` (35 routes), `tsc --noEmit`, and 62/62 Vitest tests across 18 test files passed.

### 2026-12-10 — Senior Engineer Review Remediation Item 2: Live Demo Zero-Knowledge E2EE & Merchant Key Vault Backup (`feat/review-item2-demo-zk-e2ee-key-backup`)
- **Flagship Demo Zero-Knowledge E2EE (`src/lib/demo-seed.ts`, `src/app/demo/page.tsx`, `src/components/demo/demo-store-view.tsx`):**
  - Upgraded `SEA Fintech UI Kit` (`DEMO_DIGITAL_SPEC`) from server-managed envelope encryption to true v2 2-of-2 Zero-Knowledge E2EE (`e2eeClientEncrypted: true`, deterministic 22-char `#Y2FydGx5LWRlbW8temswMQ` URL fragment, `serverShare = FEK XOR SHA-256("cartly-e2ee-v2:" || linkKey)`), using `getMasterKeyBuffer()` and auto-upgrading any legacy non-E2EE demo row in place when `/demo` loads or `seedDemoStore()` runs.
  - Updated `/demo` to link directly to `/pay/sea-fintech-ui-kit#Y2FydGx5LWRlbW8temswMQ` and display the `Zero-Knowledge E2EE` badge + `#fragment` preview so judges can inspect the live `#` flow immediately.
- **Merchant Key Vault Backup & Recovery (`src/lib/crypto/browser.ts`, `src/components/dashboard/new-product-form.tsx`, `src/components/dashboard/products-view.tsx`):**
  - Added `getAllMerchantLinkKeys`, `exportMerchantKeyBackupJson`, `importMerchantKeyBackupJson`, `buildSingleProductKeyBackupText`, and `downloadTextFile` to `src/lib/crypto/browser.ts`.
  - Added a **Download key backup (.txt)** button and explicit browser-only key recovery warning on the E2EE product creation success card (`NewProductForm`).
  - Added **Export E2EE keys** / **Import E2EE keys** JSON vault controls in `ProductsView`, per-row **Backup key** buttons, demo fallback for `sea-fintech-ui-kit`, and a clear missing-key warning (disabling broken key-less link copies) when a merchant opens their dashboard on a browser that lacks the local `#fragment` key.
- Expanded `src/lib/__tests__/demo-seed.test.ts` (4 tests) proving Node→Browser ZK E2EE roundtrip, fail-closed server-only decryption, and key backup JSON/TXT export/import; verified full quality gate: `prisma validate`, `next build` (35 routes), `tsc --noEmit`, and 64/64 Vitest tests across 18 test files passed.

### 2026-12-10 — Senior Engineer Review Remediation Item 3: Nervos CCC & JoyID Passkey Wallet Integration (`feat/review-item3-ccc-joyid-wallet`)
- **Global CCC Provider (`src/components/providers/ccc-provider.tsx`, `src/app/layout.tsx`, `next.config.ts`):**
  - Installed `@ckb-ccc/connector-react` (`2.3.1`) and wrapped `RootLayout` in a client-side `<CccProvider>` configured for `CKB Testnet (Pudge)` (default) and `CKB Mainnet`, enabling **JoyID Passkey**, UTXO Global, OKX, Rei, and MetaMask across the entire app.
  - Updated `connect-src` in `next.config.ts` CSP to include `wss:` for CCC RPC/wallet transports.
- **Server-Side CCC Cryptographic Verification (`src/lib/auth/wallet-challenge.ts`, `src/app/api/auth/wallet/route.ts`, `src/app/api/checkout/[slug]/wallet-pay/route.ts`):**
  - Added `CccSignatureSchema` and `verifyCccWalletSignature()` using `@ckb-ccc/core` (`ccc.Signer.verifyMessage`) verifying `JoyId`, `CkbSecp256k1`, `EvmPersonal`, `BtcEcdsa`, `DogeEcdsa`, and `NostrEvent` signatures bound to the claimed address and single-use server nonce (or order `paymentHash` on checkout).
  - Upgraded `POST /api/auth/wallet` so merchants can now sign in passwordlessly with **JoyID Passkey (`ckt1...`/`ckb1...`)** or any CKB wallet directly (alongside MetaMask/EVM EIP-191).
  - Upgraded `POST /api/checkout/[slug]/wallet-pay` to accept and verify CKB (`ckt1...`/`ckb1...`) and JoyID CCC signatures in addition to EVM EIP-191 signatures.
- **First-Class JoyID / CKB UI (`src/components/dashboard/wallet-connect-modal.tsx`, `src/components/checkout/hosted-checkout.tsx`):**
  - Promoted **Connect JoyID Passkey / CKB Wallet (CCC)** as the primary wallet CTA in both merchant sign-in / payout-wallet linking and buyer checkout (`/pay/[slug]`), keeping MetaMask / EVM as a clean secondary option.
- Added `src/lib/__tests__/ccc-wallet-auth.test.ts` verifying real CCC CKB Secp256k1 signature authentication, nonce mismatch rejection, and message tamper rejection; verified full quality gate: `prisma validate`, `next build` (35 routes), `tsc --noEmit`, and 65/65 Vitest tests across 19 test files passed.

### 2026-12-10 — Senior Engineer Review Remediation Item 4: Real Fiber Payouts (`send_payment`), DB-Backed Ledger & Bring-Your-Own-FNN RPC (`feat/review-item4-real-payouts-and-byo-fnn`)
- **Database Schema (`prisma/schema.prisma`):** Added `PayoutStatus` (`WAITING`, `COMPLETED`, `FAILED`), `PayoutKind` (`PAYOUT`, `REFUND`, `CHANNEL_CLOSE`), `Payout` model (with `paymentHash`, `feeAmount`, `errorMessage`, `executedAt`), and `Merchant.customFnnRpcUrl` for self-hosted Fiber Node RPC routing.
- **Real Fiber Payouts API & Ledger (`src/lib/fiber/client.ts`, `src/lib/payouts/server.ts`, `src/app/api/payouts/route.ts`, `src/app/api/payouts/[id]/execute/route.ts`):**
  - Added `createFiberClientForMerchant(customFnnRpcUrl)` routing outbound Fiber RPC calls to a merchant's configured HTTPS FNN endpoint when present, falling back to Cartly's hosted Pudge testnet Fiber node.
  - Added `GET /api/payouts` and authenticated `POST /api/payouts` (parses and validates Fiber invoices, Fiber compressed pubkeys for keysend, and CKB addresses, persisting `WAITING` rows in PostgreSQL).
  - Added authenticated `POST /api/payouts/[id]/execute` dispatching live Fiber `send_payment` RPC (supports BOLT-style Fiber `invoice` and `keysend` via `target_pubkey`, rejects L1 `ckt1...` addresses with clear Fiber-channel guidance, and records `COMPLETED` + `paymentHash` + fee or `FAILED` + error in PostgreSQL).
- **Payouts Dashboard (`src/app/app/payouts/page.tsx`, `src/components/dashboard/payouts-view.tsx`, `src/lib/dashboard/mock-data.ts`):**
  - Replaced mock payouts with live PostgreSQL-backed `getLivePayoutsSnapshot()`, asset-native totals (`formatAssetTotals`), real bar chart buckets, inline **Approve & send** button invoking `/api/payouts/[id]/execute`, payment hash / error telemetry, and an honest custody/settlement mode callout.
- **Bring-Your-Own-FNN & Honest Custody Disclosure in Settings (`src/app/api/settings/route.ts`, `src/components/dashboard/settings-view.tsx`):**
  - Added SSRF-validated (`assertSafeWebhookUrl`, HTTPS-only) `customFnnRpcUrl` persistence in `GET`/`PATCH /api/settings` (redacted in demo mode) and a `FloatingLabelInput` in `SettingsView`.
  - Added an explicit **Hosted Testnet Relay vs. Self-Hosted FNN (Non-Custodial)** disclosure banner and status chip in `SettingsView`.
- **Tests & Verification:** Added `src/lib/__tests__/payouts.test.ts` (2 tests for CSV parsing/validation and asset-native payout aggregation); verified full quality gate: `prisma validate`, `next build` (37 routes including `/api/payouts` and `/api/payouts/[id]/execute`), `tsc --noEmit`, and 67/67 Vitest tests across 20 test files passed.

### 2026-12-10 — Senior Engineer Review Remediation Item 5: RUSD xUDT Channel Support, 6 Interactive Landing Suite Tabs & Public `/docs` (`feat/review-item5-rusd-udt-landing-tabs-docs`)
- **RUSD (xUDT) Channel Detection & Provisioning (`src/app/api/fiber/health/route.ts`, `src/components/dashboard/new-product-form.tsx`, `deploy/lightsail-fnn-setup.sh`, `.env.example`):**
  - Updated `GET /api/fiber/health` to report live `rusdConfigured`, `rusdChannelReady` (matching `funding_udt_type_script` against `FIBER_RUSD_UDT_TYPE_SCRIPT_JSON`), and `udtChannelCount`.
  - Updated `NewProductForm` to probe `/api/fiber/health` on mount, display accurate live badges (`Live` vs `Configured` vs `UDT Setup`) in the `MorphSelect` asset selector, and show an honest inline notice when `RUSD` is selected without an open UDT channel.
  - Added `--open-udt-channel [AMOUNT] [UDT_TYPE_SCRIPT_JSON]` to `deploy/lightsail-fnn-setup.sh` to open an xUDT/RUSD channel via `open_channel` (`funding_udt_type_script`), persist `FIBER_RUSD_UDT_TYPE_SCRIPT_JSON` in `.env`, and restart `cartly-web`.
- **Interactive 6-Tab `Merchant Suite` & Honest Custody Copy (`src/components/marketing/landing-page.tsx`, `src/components/marketing/external-nav.tsx`):**
  - Replaced the static 3-card preview in `Merchant Suite` with 6 distinct per-tab panels (`Dashboard Overview`, `Payment Links`, `Zero-Knowledge E2EE`, `Physical Orders`, `Fiber Payouts`, `Verifiable Receipts`), each with its own subtitle, CTA link, and 3 tailored cards.
  - Aligned hero, FAQ, and ecosystem pills with the honest Hosted Testnet Relay vs. Self-Hosted BYO-FNN architecture and JoyID Passkey (CCC) support.
  - Added `Docs` (`/docs`) links to `ExternalNav` (desktop + mobile) and the landing page footer.
- **Public Technical Documentation (`/docs`, `src/app/docs/page.tsx`):**
  - Built `/docs` with sticky section navigation covering Quickstart, 2-of-2 Zero-Knowledge E2EE crypto flow & Key Vault backup, Nervos Fiber RPC methods & RUSD xUDT channel setup, JoyID/CCC wallet authentication, Hosted Testnet Relay vs. Self-Hosted BYO-FNN custody disclosure, and Security guarantees.
- **Verification:** Verified full quality gate: `bash -n deploy/lightsail-fnn-setup.sh`, `prisma validate`, `next build` (38 routes including static `/docs`), `tsc --noEmit`, and 67/67 Vitest tests across 20 test files passed.

### 2026-12-10 — Custom Pudge Testnet xUDT Stablecoin Issuance & Live Fiber UDT Channel Automation (`feat/custom-xudt-stablecoin-channel`)
- **Idempotent xUDT Issuance Script (`scripts/issue-testnet-xudt.ts`, `npm run xudt:issue`):** Uses `@ckb-ccc/core` (`ClientPublicTestnet`, `SignerCkbPrivateKey`, `KnownScript.XUdt`, `numLeToBytes(baseUnits, 16)`) following `https://docs.nervos.org/docs/dapp/create-token` to mint a custom 8-decimal Pudge testnet xUDT stablecoin (`CartlyUSD`, default `10,000.00` tokens) directly from the existing funded Demo Buyer FNN wallet, checks existing live UDT cells for idempotency, waits for on-chain `committed` status, and prints the exact `udtTypeScript` + `cellDepTypeId` JSON.
- **One-Command Lightsail Provisioning (`deploy/lightsail-fnn-setup.sh`, `deploy/Dockerfile`):**
  - Copied `scripts/` into the `cartly-web` Docker runner image so `npx tsx scripts/issue-testnet-xudt.ts` runs directly inside the container with zero host Node dependencies.
  - Added `--setup-stablecoin [MINT_AMT] [CHANNEL_AMT]` (defaults `10000` / `5000`) to `deploy/lightsail-fnn-setup.sh`: mints the xUDT from `~/cartly-fnn/buyer/ckb/key`, adds `CartlyUSD` with verified Pudge xUDT `cell_deps` Type ID (`0x44ec8b96...`) and `auto_accept_amount: 0` to `ckb.udt_whitelist` on both Merchant & Buyer FNN `config.yml`, restarts both FNNs, opens a live Fiber xUDT channel, updates `FIBER_RUSD_UDT_TYPE_SCRIPT_JSON` in `~/cartly/.env`, restarts `cartly-web`, and polls until `CHANNEL_READY`.
- **Tests & Verification:** Added `src/lib/__tests__/xudt-script.test.ts` (2 tests); verified `bash -n deploy/lightsail-fnn-setup.sh`, `prisma validate`, `next build`, `tsc --noEmit`, and 69/69 Vitest tests across 21 test files passed.

### 2026-12-10 — Abbreviate Custom Stablecoin to `CUSD` & Decrypt Fiber v0 Encrypted `ckb/key` (`feat/cusd-xudt-key-fix`)
- **Root Cause Fixed:** `nervos/fiber:0.10.1` migrates plaintext `ckb/key` in-place to an encrypted binary format (`version=0x00 || salt[16] || nonce[12] || ciphertext || gcmTag[16]` derived via `scrypt` + `FIBER_SECRET_KEY_PASSWORD`) on first boot, causing raw bash `tr` reading of `ckb/key` to strip null bytes and fail hex validation.
- **Fix (`scripts/issue-testnet-xudt.ts`, `deploy/lightsail-fnn-setup.sh`, `src/lib/__tests__/xudt-script.test.ts`):**
  - Added `decryptFiberKeyBytes()` implementing Fiber's exact `v0` `scrypt` (`N=131072` / `32768`, `r=8`, `p=1`) + `AES-256-GCM` decryption in Node `node:crypto` (with plaintext hex and raw 32-byte fallbacks).
  - Updated `lightsail-fnn-setup.sh --setup-stablecoin` to source `~/cartly-fnn/.fnn.env` and pass `ISSUER_KEY_B64` (`base64 -w0`) + `FIBER_SECRET_KEY_PASSWORD` into `cartly-web`.
  - Renamed `CartlyUSD` → **`CUSD`** across the issuance script, `udt_whitelist` config injection, and unit tests (70/70 tests passing).

### 2026-12-10 — Fix Unescaped Newlines in `lightsail-fnn-setup.sh` Embedded Python Blocks (`feat/fix-udt-whitelist-heredoc`)
- Fixed literal newlines inside two `<< 'PYEOF'` blocks (`whitelist_udt_in_config` and `cmd_open_udt_channel` `.env` writer) in `deploy/lightsail-fnn-setup.sh` and verified all 8 embedded `PYEOF` blocks compile cleanly with `python3` `compile()` + `bash -n`.
- Confirmed Step 1 (`CUSD` xUDT minting on Pudge testnet via decrypted Fiber `ckb/key`) already succeeded on-chain; re-running `--setup-stablecoin` detects the existing balance idempotently and proceeds straight to whitelisting + opening the live `CUSD` Fiber channel.

### 2026-12-10 — Live Pudge Testnet `CUSD` xUDT Whitelisted on Both FNN Nodes & Fix Empty `addresses[]` on Restart (`feat/fix-udt-open-channel-peer-id`)
- **Live On-Chain `CUSD` xUDT Type Script (Pudge Testnet):**
  - `code_hash`: `0x25c29dc317811a6f6f3985a7a9ebc4838bd388d19d0feeecf0bcd60f6c0975bb`
  - `hash_type`: `type`
  - `args`: `0xb888c9a3b1c1a93bf5de66b99f405b0d16b87cb2a321733844d1ec79e85ce00800000000`
  - Confirmed loaded in `node_info.udt_cfg_infos` (`name: "CUSD"`, `auto_accept_amount: "0x0"`) on live Lightsail FNN nodes.
- **Fix (`deploy/lightsail-fnn-setup.sh`):** Updated `cmd_open_udt_channel` so it only requires `m_pubkey` (skipping `connect_peer` when `node_info.addresses` is empty right after container restart, since both FNN nodes are already connected peers).

### 2026-12-11 — Replayable Checkout Sessions (Clear Terminal `paid`/`expired`/`failed` State on Revisit) (`feat/fix-demo-replayable-checkout`)
- **Root Cause:** `HostedCheckout` persisted `stage: "paid"` in `localStorage` (`cartly:checkout:v1:${slug}`) after settlement and restored it unconditionally on mount—causing any revisit to a previously purchased demo or merchant link on the same browser profile to immediately race straight to the completed `Payment settled on Fiber` screen.
- **Fix (`src/lib/checkout/state.ts`, `src/components/checkout/hosted-checkout.tsx`, `src/lib/__tests__/checkout-state.test.ts`):**
  - Added `shouldRestorePersistedSession()` so crash recovery ONLY restores active in-flight sessions (`awaiting_payment` before expiry, `sent`, `detected`, `unlocking`), while discarding completed (`paid`), `expired`, or `failed` sessions on mount.
  - Cleared `localStorage` as soon as a checkout settles (`reconciled === "paid"`) while keeping React state intact on the current tab for downloading the decrypted file or opening `/receipt/[orderId]`.
  - Verified full quality gate: `prisma validate`, `next build`, `tsc --noEmit`, and 71/71 Vitest tests across 21 test files passed.

### 2026-12-10 — Server-Side Checkout Crash Recovery, BeUI Motion Tabs & Merchant Forgot Password
- **Server-Side Checkout Crash Recovery (1s Heartbeat + Cross-Device Resume):**
  - Added `Order.checkoutStage` (`@default("awaiting_payment")`) and `Order.checkoutHeartbeatAt` in `prisma/schema.prisma`.
  - Added `POST /api/orders/[orderId]/heartbeat` (authenticated via `idempotencyKey` or buyer `downloadToken` hash) persisting active checkout stage every 1 second and locking `"completed"` upon settlement (`GET /api/orders/[orderId]/status` also transitions `checkoutStage` to `"completed"` / `"expired"` / `"failed"`).
  - Added `POST /api/checkout/[slug]/recover` accepting buyer email to resume an active unexpired `PENDING` Fiber invoice onto a brand-new device (rotating buyer `downloadToken` for unpaid digital orders) or direct buyers to `/receipt/[orderId]` if already settled in the last 24h.
  - Updated `HostedCheckout` with a 1-second heartbeat loop while active, immediate `"completed"` sync on settlement, and a collapsible **"Device crashed or switched devices? Recover active checkout"** panel.
- **BeUI Motion Tabs Everywhere (`src/components/ui/motion-tabs.tsx`):**
  - Implemented zero-dependency `MotionTabs` (`"pill" | "segment" | "underline"` variants, `ResizeObserver`-measured sliding high-contrast `bg-accent text-accent-ink` active pill, keyboard navigation, `prefers-reduced-motion`).
  - Upgraded `WalletConnectModal` (`Email Account | JoyID / Wallet`), `PeriodTabs` (`overview`, `payments`, `payouts`), and `LandingPage` (`SHOWCASE_TABS`).
- **Merchant Forgot Password Flow:**
  - Added `Merchant.passwordResetTokenHash` and `Merchant.passwordResetExpiresAt` to `prisma/schema.prisma`.
  - Added `sendPasswordResetEmail()` in `src/lib/email.ts` (Resend), `POST /api/auth/forgot-password` (32-byte CSPRNG token, SHA-256 hash, 30m TTL, generic 200), `POST /api/auth/reset-password` (updates password hash, clears token, increments `sessionVersion`, issues signed session cookie), `/reset-password` page, and inline **Forgot password?** mode in `WalletConnectModal`.
- **Verification:** `prisma validate`, `prisma generate`, `npm run build`, `npm run typecheck`, and `npm test` (21 files, 72/72 tests) all passed.

### 2026-12-11 — Metadata Pipes, Statement PDF Filenames & Final Week Hackathon Plan
- **Metadata Separator (`cartly`):** Replaced `·` with `|` in `src/app/layout.tsx` (`title.template: "%s | Cartly"`).
- **Statement PDF/CSV Filename Fix (`cartly`):** Added `buildStatementFilename()` & `formatHumanDuration()` in `src/lib/statements/csv.ts` producing `<storeName>-<humanReadableDuration>.pdf` (e.g., `Nusantara-Studio-Nov-11-to-Dec-11-2026.pdf`). Added `?raw=1` inline PDF endpoint with `Content-Disposition: inline; filename="..."` and updated `StatementsCard` `<iframe>` to use it so browser PDF viewer downloads never fall back to blob UUID filenames.
- **Hackathon Lab Artifacts (`cartly-lab`):** Saved Final Week Updates email PDF and Quest 2 screenshot under `hackathon/` and created `TODO.md` covering SUSD integration, CUSD faucet, Quest 2 (15 subtasks), and Quest 3 (4 subtasks, due Dec 18, 23:59 UTC).

### 2026-12-12 — Sapa USD (SUSD) & CartlyUSD (CUSD) Full Stack Integration
- Pulled live SUSD metadata from `https://susd.truthixify.dev/api/token.json`: 8-decimal Pudge xUDT (`code_hash: 0x25c29dc317811a6f6f3985a7a9ebc4838bd388d19d0feeecf0bcd60f6c0975bb`, `hash_type: type`, `args: 0x6ff0537e5c2510e58ecf8c82766d42e8ff281c993a90189b85178ba6ee19cdc000000000`) and public Fiber Hub (`/ip4/143.198.77.158/tcp/8228/p2p/QmNb3v9r2ewLpb5LQM2eQz57gR2CZrKgy12SWg3XroEon1`).
- Added `src/lib/assets.ts`, extended `AssetType` enum (`CKB`, `SUSD`, `CUSD`, `RUSD`), wired `getConfiguredUdtScript()` for Fiber invoices & keysend payouts, upgraded `/api/fiber/health`, dashboard metrics, CSV/PDF statements, `NewProductForm`, and `HostedCheckout` (with direct `susd.truthixify.dev` faucet badge on SUSD checkouts).
- Added `--setup-susd` to `deploy/lightsail-fnn-setup.sh` to whitelist SUSD on both FNN nodes and connect them to the public SUSD Hub.
- Verified: `prisma validate`, `next build`, `tsc --noEmit`, and `vitest run` (21 files, 74/74 tests).

### 2026-12-12 — Public CUSD Testnet Faucet (`/faucet`, `/api/faucet/cusd`, `--setup-cusd-faucet`) (`feat/cusd-testnet-faucet`)
- **Schema (`prisma/schema.prisma`):** Added `FaucetClaim` model (`asset`, `address`, `ipHash`, `amountDisplay`, `txHash`, `createdAt`) with indexes on `[address, createdAt]` and `[ipHash, createdAt]`.
- **Backend (`src/lib/faucet/cusd.ts`, `src/app/api/faucet/cusd/route.ts`):**
  - Supports `CUSD_FAUCET_PRIVKEY` or `CUSD_FAUCET_KEY_B64` + `FIBER_SECRET_KEY_PASSWORD` (decrypting Fiber's v0 `scrypt + AES-256-GCM` `ckb/key` directly).
  - Mints and transfers **250 CUSD** (`25_000_000_000n` base units, 8 decimals) in xUDT owner mode via `@ckb-ccc/core`, covering recipient xUDT cell capacity and tx fee from the treasury wallet.
  - Enforces PostgreSQL rate limits (1 claim per `ckt1...` address per 12h; max 5 claims per hashed IP per 12h) and returns `txHash` + Pudge Explorer URL.
- **UI (`/faucet`, `ExternalNav`, `LandingPage`, `NewProductForm`, `HostedCheckout`):**
  - Built branded `/faucet` page using `ExternalNav`, `FloatingLabelInput`, 1-click JoyID/CKB address auto-fill (`ccc.useSigner()`), live treasury/status readout, copyable Fiber `udt_whitelist` YAML, recent claims table, and companion links to SUSD Faucet, CKB Faucet, and `/demo`.
  - Added **Faucet** link in `ExternalNav` (desktop + mobile), `CUSD Faucet` in landing footer, and contextual `/faucet` links in `NewProductForm` and `HostedCheckout` whenever `CUSD` is selected.
- **Ops (`deploy/docker-compose.vps.yml`, `deploy/lightsail-fnn-setup.sh`):**
  - Passed `CUSD_FAUCET_KEY_B64`, `CUSD_FAUCET_PRIVKEY`, `FIBER_SECRET_KEY_PASSWORD`, and `CKB_TESTNET_RPC_URL` through to `cartly-web`.
  - Added `--setup-cusd-faucet` command to encode `${FNN_DIR}/buyer/ckb/key`, write credentials into `${APP_DIR}/.env`, recreate `cartly-web`, reattach `cartly-fnn-net`, and verify `/api/faucet/cusd`.
- **Verification:** `bash -n deploy/lightsail-fnn-setup.sh`, `prisma validate`, `next build`, `tsc --noEmit`, and `vitest run` (22 files, 78/78 tests including `faucet.test.ts`, `ui-invariants.test.ts`, and `stealth-guard.test.ts`) all passed.

### 2026-12-12 — Direct Nervos Explorer Links Everywhere (Zero Raw Tx Hashes) (`feat/explorer-links`)
- **On-Chain Channel Funding Resolution (`src/lib/fiber/explorer.ts`, `prisma/schema.prisma`):**
  - Added `Order.channelFundingTxHash` and `Payout.channelFundingTxHash` to persist the exact on-chain CKB Layer-1 Fiber channel funding transaction hash (`channel_outpoint` from `list_channels`, matched per asset `CKB` / `SUSD` / `CUSD` / `RUSD`) at settlement time so every link opens a real, verified Pudge/Mainnet Nervos Explorer transaction (never a 404 off-chain payment hash).
  - Added 60-second cached `resolveChannelFundingTxMap()` for retroactive explorer resolution on historical orders/payouts.
- **UI & Deliverables (No Raw Tx Hashes — Direct Explorer Links Only):**
  - **Main Dashboard (`/app/overview`) & Sales (`/app/sales`, `/app/payments`):** Replaced raw truncated `paymentHash` under product titles in `OrdersTable` with a direct `Explorer ↗` column linking to Nervos Explorer.
  - **Payouts (`/app/payouts`):** Replaced `Hash: 0x...` in `PayoutsView` with a direct `View on Explorer ↗` link.
  - **Checkout (`/pay/[slug]`):** Captured `explorerUrl` from `/api/orders/[orderId]/status` and replaced the `Payment hash` row on the settled card with `On-chain proof -> View on Nervos Explorer ↗`.
  - **Receipts (`/receipt/[orderId]` & Receipt PDF):** Replaced raw `Fiber Payment Hash` on the receipt page and Receipt PDF (`src/lib/receipt/pdf.ts`) with a direct clickable `View on Nervos Explorer ↗` link (including a real PDF `/Subtype /Link /URI` annotation).
  - **Statements (CSV & PDF):** Replaced `payment_hash` with `explorer_url` in CSV statements (`src/lib/statements/csv.ts`) and added a clickable `EXPLORER` column (`Explorer ->` with real PDF `/Subtype /Link /URI` annotations) in Statement PDFs (`src/lib/statements/pdf.ts`).
- **Verification:** `prisma validate`, `next build`, `tsc --noEmit`, and `vitest run` (23 files, 81/81 tests including new `explorer.test.ts`) all passed.

### 2026-12-12 — Removed All Arrows From Buttons & Links + Locked CI Invariant (`fix/remove-button-arrows`)
- Removed all Unicode arrows (`→`, `↗`, `←`), ASCII `->` arrows, and SVG arrow icons (`PrimaryPillCta` top-right arrow badge, `<Icon name="arrowLeft" />`, bento `↗` badges) from every button, link, email CTA, and PDF link across the entire Cartly app (`landing-page.tsx`, `external-nav.tsx`, `hosted-checkout.tsx`, `orders-table.tsx`, `payouts-view.tsx`, `wallet-gate-card.tsx`, `new-product-form.tsx`, `demo-store-view.tsx`, `cusd-faucet-view.tsx`, `date-range-picker.tsx`, `receipt/[orderId]/page.tsx`, `docs/page.tsx`, `reset-password/page.tsx`, `email.ts`, `receipt/pdf.ts`, `statements/pdf.ts`).
- Also replaced the raw truncated tx hash in `/faucet` recent claims with a direct `View on Explorer` link.
- Added a 4th locked CI invariant in `src/lib/__tests__/ui-invariants.test.ts` forbidding arrow glyphs and arrow icons in TSX UI files, and documented the rule across all `cartly-lab` docs (`AGENTS.md`, `DESIGN.md`, `ORCHESTRATOR.md`, `BUILD_PLAN.md`, `blueprint.md`).
- Verified: `next build`, `tsc --noEmit`, and `vitest run` (23 files, 82/82 tests) all passed.

### 2026-12-11 — Zero-Knowledge E2EE Cloud Key Vault & On-Chain Spore DOB Verifiable Receipts (`feat/e2ee-vault-and-spore-receipts`)
- **#1 — Encrypted Merchant E2EE `#linkKey` Cloud Vault Backup:**
  - Added `Merchant.encryptedKeyVault` (`String?`) and `Merchant.encryptedKeyVaultUpdatedAt` (`DateTime?`) in `prisma/schema.prisma`.
  - Added `EncryptedKeyVaultEnvelope`, `encryptMerchantKeyVault()`, and `decryptMerchantKeyVault()` in `src/lib/crypto/browser.ts` using browser WebCrypto `PBKDF2-SHA256` (210,000 iterations) + `AES-256-GCM` so only opaque ciphertext leaves the browser.
  - Added `GET`/`PUT /api/settings/e2ee-vault` (`src/app/api/settings/e2ee-vault/route.ts`) with Zod envelope validation, `requireAuthenticatedMerchant()` mutation guard, and demo redaction.
  - Built `E2eeVaultCard` (`src/components/dashboard/e2ee-vault-card.tsx`, mounted in `SettingsView`) showing local vs. cloud vault key counts, `<FloatingLabelInput type="password" />` passphrase, **Encrypt & sync cloud vault**, **Restore from cloud vault**, **Download encrypted vault file** (`.cartly-vault.json`), and **Import vault file** (zero arrows).
  - Added `src/lib/__tests__/e2ee-vault.test.ts` (3 tests: round-trip + plaintext blindness, wrong-passphrase rejection, minimum 8-char passphrase enforcement).
- **#2 — On-Chain Spore DOB Verifiable Receipts (CKB Layer 1):**
  - Added `Order.sporeId`, `Order.sporeTxHash`, `Order.sporeOwnerAddress`, and `Order.sporeMintedAt` in `prisma/schema.prisma`.
  - Added `src/lib/spore/receipt.ts` (`buildSporeReceiptPayload()`, `isSporeMintConfigured()`, `mintReceiptSpore()`) minting permanent Spore V2 Digital Objects (`application/json`) on CKB Pudge Testnet via `@ckb-ccc/spore` + Cartly's funded Pudge testnet treasury key.
  - Added idempotent `POST /api/orders/[orderId]/mint-spore` (`src/app/api/orders/[orderId]/mint-spore/route.ts`) validating `PAID` status and optional `ckt1...` recipient address (defaulting to treasury archive address).
  - Built `MintSporeCard` (`src/components/receipt/mint-spore-card.tsx`, mounted in `src/app/receipt/[orderId]/page.tsx`) with optional `ckt1...` `<FloatingLabelInput />`, 1-click CCC wallet connect, **Mint On-Chain Spore DOB** button, and direct **View Spore DOB on Nervos Explorer** link (zero raw tx hashes, zero arrows).
  - Added `src/lib/__tests__/spore-receipt.test.ts` (2 tests: canonical payload + length caps + optional commitment).
- Verified full quality gate: `prisma validate`, `prisma generate`, `npm run clean && npm run build`, `npm run typecheck`, and 87/87 Vitest tests across 25 test files passed (including all 4 UI invariants and stealth guard).

### 2026-12-11 — 5 UX & Onboarding Fixes: Modal Backdrop Guard, Donut Margin, `/onboarding` Email Activation, Viewport-Aware `MorphSelect` & Tabbed CCC Wallet Popup (`feat/ux-onboarding-wallet-tabs`)
- **1. Modal Backdrop Click-Only Guard (`src/components/dashboard/wallet-connect-modal.tsx`):** Tracked `backdropMouseDownRef` via `onMouseDown` on the modal overlay so highlighting text inside the modal and dragging outside no longer closes it; modal now closes only when both `mousedown` and `click` occur on the backdrop outside the modal.
- **2. Donut Chart Empty-State Margin (`src/components/dashboard/payments-view.tsx`):** Constrained the centered empty-state message (`"No sales were created in this period."`) to `px-11` / `max-w-[96px] text-[11px] leading-[1.35]` so text never touches or bleeds into the thick circular SVG ring.
- **3. Merchant Email Activation Flow at `/onboarding` (`prisma/schema.prisma`, `src/lib/auth/email-verification.ts`, `src/lib/email.ts`, `src/app/api/auth/signup/route.ts`, `src/app/api/auth/verify-email/route.ts`, `src/app/api/auth/resend-verification/route.ts`, `src/app/api/auth/login/route.ts`, `src/app/api/auth/session/route.ts`, `src/app/app/layout.tsx`, `src/app/onboarding/page.tsx`, `src/components/onboarding/onboarding-view.tsx`):**
  - Added backward-compatible `emailVerified Boolean @default(true)`, `emailVerifiedAt`, `emailVerificationTokenHash`, and `emailVerificationExpiresAt` to `Merchant` (existing merchants and wallet-only merchants remain active immediately).
  - New email signups start with `emailVerified: false`, receive a 24-hour CSPRNG activation link (`/onboarding?token=...`), and redirect to `/onboarding`. Unverified authenticated merchants visiting `/app/*` are redirected to `/onboarding` until verified; once activated, they unlock their dashboard while product creation stays restricted until a payout wallet address is added.
- **4. Viewport Position-Aware `MorphSelect` Site-Wide (`src/components/ui/morph-select.tsx`):** Added `useLayoutEffect` viewport measurement with `resize` and capture `scroll` listeners so every `MorphSelect` dropdown across Cartly (including Statements Format) automatically flips upward (`bottom-[calc(100%+6px)] origin-bottom`) when near the bottom of the viewport.
- **5. Tabbed CCC Connect Wallet Popup (`src/components/providers/ccc-provider.tsx`):** Added a compact floating pill tab bar (`CKB & Fiber` | `EVM & Other`) above the CCC Connect Wallet modal using `signerFilter` (`ccc.SignerType.CKB` vs non-CKB) and `hideKhie` so native CKB & Fiber wallets (JoyID Passkey, Khie) are separated from EVM/other wallets, eliminating the scrollbar.
- **Verification:** Added `src/lib/__tests__/email-verification.test.ts` (3 tests); passed `prisma validate`, `next build` (44 routes), `tsc --noEmit`, and **90/90 Vitest tests** across 26 test files (including all 4 UI invariants and stealth guard).

### 2026-12-12 — Fix Hung Wallet Modal on Popup Close, Switch Wallet Action & Portal-Docked CCC Tabs (`fix/wallet-modal-cancel-and-ccc-tabs`)
- **Fixed stuck `Linking...` / `Saving...` modal state (`src/components/dashboard/wallet-connect-modal.tsx`):** Split shared `busy` boolean into per-action `busyAction`, added 45s timeout (`withWalletTimeout`) and `attemptIdRef` cancellation so closing an external extension popup (e.g., OKX) never freezes the modal, kept close `X` / backdrop always interactive, and added an inline **Cancel wallet request** button while waiting on a wallet.
- **Fixed OKX trap (`Switch wallet`):** Added a connected-wallet status bar with a **Switch wallet** button (calls `disconnectCcc()` then `openCccModal()`) in both the **Link Your Payout Wallet** view and the **JoyID / Wallet** sign-in tab so previously connected CCC wallets never bypass the chooser.
- **Portal-docked CCC Wallet Category Tabs (`src/components/providers/ccc-provider.tsx`):** Rendered `CKB & Fiber` | `EVM & Other` tabs via `createPortal(..., document.body)` at `z-[2147483647]` and dynamically measured `ccc-connector`'s `.main` bounding box inside Shadow DOM so the tab pill docks cleanly 12px above the Connect Wallet card.
- **Verification:** `next build`, `tsc --noEmit`, and 90/90 Vitest tests across 26 files passed.

### 2026-12-12 — Baked CCC Sheet Tabs & EIP-6963 EVM Wallet Chooser (`fix/baked-ccc-tabs-and-eip6963-picker`)
- **Baked tabs directly into the CCC Connect Wallet sheet (`src/components/providers/ccc-provider.tsx`):** Replaced the floating dark overlay pill with an injected light-themed segmented tab bar (`CKB & Fiber` | `EVM & Other`) rendered directly inside `<ccc-dialog>`'s open Shadow DOM between the `"Connect Wallet"` header and `.body` wallet list, syncing automatically via `MutationObserver` and hiding on sub-views (`canBack`).
- **EIP-6963 Multi-Wallet EVM Chooser (`src/lib/wallet/eip6963.ts`, `src/components/dashboard/wallet-connect-modal.tsx`):** Added `useEip6963Providers()` so clicking **Connect MetaMask / EVM Wallet** lists every installed browser wallet (MetaMask, Rabby, OKX, Phantom, Backpack, etc.) with its icon and name instead of letting OKX hijack `window.ethereum`.
- **Verification:** `next build`, `tsc --noEmit`, and 90/90 Vitest tests across 26 files passed.

### 2026-12-12 — Expanded Sidebar Command Search, BeUI AnimatedToastStack, Email Log Copy & E2EE Vault UX (`feat/expanded-search-beui-toasts-vault-fix`)
- **Expanded Sidebar Search (`src/components/dashboard/sidebar.tsx`):** Upgraded the 4-page filter into a full workspace search (`Search everything...`) across **Pages**, **Settings & Cards** (with `#anchor` deep-links to Fiber status, Store profile, E2EE key vault, Web notifications, Email delivery log, Statements), **Your Products** (live-fetched from `/api/products`), and **Quick Actions** (Connect/Switch Wallet) with full keyboard navigation (`ArrowDown`/`ArrowUp`/`Enter`/`Escape`).
- **BeUI Animated Toast Stack (`src/components/ui/animated-toast-stack.tsx`, `src/components/providers/toast-provider.tsx`, `src/app/layout.tsx`):** Built a zero-dependency BeUI-inspired morphing toast island (`bottom-right`, hover/focus pause & expand, `+N more` stack toggle, `success`/`error`/`info`/`loading` states) and wired it globally across Settings (`Store settings saved.`, `Web notification preferences saved.`) and E2EE Vault actions.
- **Settings Email Log & E2EE Vault UX (`src/components/dashboard/settings-view.tsx`, `src/components/dashboard/e2ee-vault-card.tsx`):** Renamed `Transactional emails` to `Email delivery log` (with `|` separator), clarified that digital products are encrypted automatically on upload without a passphrase (vault passphrase is optional cross-device backup only), disabled `Encrypt & sync cloud vault` cleanly when `0 product keys` are stored locally with an inline explanation, and cleared errors on passphrase input.
- **Verification:** `next build`, `tsc --noEmit`, and 90/90 Vitest tests across 26 files passed.
- **Wallet-Derived Zero-Knowledge E2EE Cloud Vault (`src/lib/crypto/browser.ts`, `src/app/api/settings/e2ee-vault/route.ts`, `src/components/dashboard/e2ee-vault-card.tsx`, `src/lib/__tests__/e2ee-vault.test.ts`):** Added **Wallet Key** (default) alongside **Passphrase** fallback inside `E2eeVaultCard`. Merchants sign a deterministic domain-separated message (`buildWalletVaultDerivationMessage`) with any deterministic secp256k1/EVM wallet (MetaMask, Rabby, OKX, Phantom, UTXO Global via EIP-6963 or CCC; non-deterministic `JoyId` WebAuthn signatures are guarded with a clear fallback hint), derive a 256-bit local vault secret (`deriveWalletVaultSecret`) + PBKDF2-SHA256 + AES-256-GCM inside the browser, and restore all `#fragment` keys on any browser where the wallet is available — zero passphrase to remember. Added 1 new unit test (91/91 Vitest tests passing).

### 2026-12-12 — BeUI Morphing Tabs for Settings & 0-Key Wallet Vault Initialization (`feat/settings-morphing-tabs-and-vault-init`)
- **Clickable Wallet-Locked Cloud Vault Initialization (`src/components/dashboard/e2ee-vault-card.tsx`):** Removed the `localKeyCount === 0` disable/early-return guard on vault sync so merchants can click **Initialize vault with wallet** (or **Initialize cloud vault** in Passphrase mode) immediately with 0 local keys to bind and lock their zero-knowledge cloud vault upfront. Added `embedded` layout support for clean rendering inside tab panels.
- **BeUI Morphing Tabs on `/app/settings` (`src/components/ui/morphing-tabs.tsx`, `src/components/dashboard/settings-view.tsx`):** Implemented a zero-dependency BeUI-inspired `MorphingTabs` component using concave Bezier liquid folder-tab SVG geometry (`buildLiquidTabPath`) + `requestAnimationFrame` glide animation on `md+` screens and a touch-friendly horizontal scrollable pill rail on mobile (`< md`). Categorized `/app/settings` into 5 tabs (`Store profile & payout`, `Zero-knowledge`, `Notifications`, `Node`, `Email log`) with bidirectional URL hash syncing (`#store-profile`, `#e2ee-key-vault`, `#web-notifications`, `#fiber-status`, `#email-delivery-log`) so sidebar search deep-links open the exact matching tab.
- **Verification:** `next build` (44 routes), `tsc --noEmit`, and 91/91 Vitest tests across 26 test files passed (including all 4 UI invariants and stealth guard).

### 2026-12-12 — Smooth MorphingTabs Frame & Wallet Key Vault Polish (`fix/morphing-tabs-smooth-and-wallet-vault-ux`)
- **Unified MorphingTabs Parent Frame & Smooth Transition (`src/components/ui/morphing-tabs.tsx`):** Wrapped both the tab rail and content panel in a single recessed parent container (`rounded-[26px] border border-line bg-surface-2/65 p-1.5 sm:p-2`), replaced the split SVG + square `rounded-t-none` panel with ONE continuous full-height liquid SVG path (`buildFullLiquidSurfacePath`) so middle tabs never expose rough top-left/top-right corners, and fixed the React `useEffect` dependency bug that was cancelling `requestAnimationFrame` on tab switch so the 340ms glide + panel fade-in animate smoothly.
- **Wallet Key Vault Clickability & Reliability (`src/components/dashboard/e2ee-vault-card.tsx`):** Distinguished the **Vault unlock method** (`Wallet Key` | `Passphrase`) neutral radio toggle from the single orange **Initialize vault with wallet** CTA, hex-encoded EIP-191 `personal_sign` payloads (`utf8ToHex`), added 45s timeout + inline **Cancel request** button, case-insensitive JoyID detection, and a `"Connect another CKB / EVM wallet"` option in the inline chooser.
- **Verification:** `next build` (44 routes), `tsc --noEmit`, and 91/91 Vitest tests across 26 files passed.

### 2026-12-13 — Mobile Floating Dock, Landing Nav Fix, Safari Revenue Chart Fix & Returning Wallet Sign-In (`fix/mobile-dock-nav-chart-wallet-signin`)
- **Landing Mobile Nav Menu (`src/components/marketing/external-nav.tsx`):** Replaced the cramped 5-pill single-row wrap with a clean 2-column grid for `How it works`, `Live Demo`, `Faucet`, and `Docs` plus a full-width primary `Open the app` CTA pill.
- **Revenue Label & Flat Graph Fix (`src/components/dashboard/overview-view.tsx`, `src/components/dashboard/payments-view.tsx`):** Renamed `Paid revenue` to `Revenue` across Overview and Sales, and fixed the iOS Safari/WebKit bar-collapse bug where `flex items-end` + child `h-full` collapsed percentage bar heights to `0px` (switched both Revenue and Checkouts vs paid charts to explicit plot heights, `items-stretch`, and pixel bar heights).
- **Floating Bottom Dock for Mobile & Tablet (`src/components/dashboard/sidebar.tsx`, `src/components/dashboard/page-header.tsx`, `src/components/dashboard/settings-view.tsx`):** Replaced the mobile/tablet hamburger drawer (`< lg`) with a 5-item floating bottom dock (`Overview`, `Products`, `Sales`, `Payouts`, `Settings`), pinned the theme toggle right next to the notification bell in the top-right mobile/tablet header (hiding the duplicate bell in `PageHeader` on `< lg`), and nested the Connect/Manage Wallet card cleanly inside Settings on `< lg`.
- **Returning Wallet Sign-In (`src/components/dashboard/wallet-connect-modal.tsx`, `src/app/api/auth/wallet/route.ts`):** Removed the pre-connect business-name blocker on the `JoyID / Wallet` tab so returning wallet merchants sign in immediately without re-entering their store name (business name is now marked optional for new stores only and validated server-side only when creating a brand-new wallet store).
- **Verification:** `next build` (44 routes), `tsc --noEmit`, and 91/91 Vitest tests across 26 files passed.

### 2026-12-13 — Registration-Wallet Vault Enforcement, Modal Wallet Picker, Full Sign-Out Reload & 5-Image Product Gallery (`feat/product-images-vault-enforcement-signout-reload`)
- **Enforced Registration Wallet for Vault Initialization (`src/app/api/settings/e2ee-vault/route.ts`, `src/components/dashboard/e2ee-vault-card.tsx`):** Wallet-registered merchants (`passwordHash === "wallet-authenticated"`) are now enforced both client-side (before signing) and server-side (`PUT /api/settings/e2ee-vault`) to initialize, sync, and restore their E2EE cloud vault with their exact registration wallet; email-registered merchants remain free to pick any deterministic wallet or passphrase (no payout-wallet enforcement).
- **Modal Wallet Picker (`src/components/dashboard/e2ee-vault-card.tsx`):** Moved `"Choose wallet to derive vault key"` from an inline card section into a centered modal dialog with click-only backdrop dismiss and `X` close button.
- **Full Page Reload on Sign-Out & Sign-In (`src/components/dashboard/wallet-connect-modal.tsx`):** Replaced `router.refresh()` after sign-out (`DELETE /api/auth/wallet`) and sign-in with `window.location.reload()` so stale client state (e.g. Settings form values) never persists across sessions.
- **Product Image Gallery — Up to 5 Images for Physical & Digital Products (`prisma/schema.prisma`, `src/lib/product-images.ts`, `src/lib/storage.ts`, `src/app/api/product-images/[key]/route.ts`, `src/app/api/products/route.ts`, `src/components/dashboard/new-product-form.tsx`, `src/components/dashboard/products-view.tsx`, `src/app/pay/[slug]/page.tsx`, `src/components/checkout/hosted-checkout.tsx`):** Added backward-compatible `Product.imageKeys` (`@default("[]")`), validated JPG/PNG/WebP/GIF uploads up to 5 images (5 MB each) for both product types, cover-image selection & preview grid in `/app/products/new`, cover thumbnails with `+N` badge in `/app/products`, and an interactive hero + thumbnail gallery on `/pay/[slug]`.
- **Verification:** `prisma validate`, `next build` (45 routes), `tsc --noEmit`, and 94/94 Vitest tests across 27 files (including 3 new `product-images.test.ts` tests) passed.

### 2026-12-13 — Unified Wallet Roles, Product Upload Progress & Speed, and Testnet Wallet-Pay Relay Fix (`feat/unified-wallet-upload-progress-susd-pay-fix`)
- **Unified Wallet Roles (`prisma/schema.prisma`, `src/lib/merchant-session.ts`, `src/app/api/auth/wallet/route.ts`, `src/app/api/settings/route.ts`, `src/app/api/settings/e2ee-vault/route.ts`, `src/components/dashboard/settings-view.tsx`, `src/lib/__tests__/wallet-roles.test.ts`):** Added backward-compatible `Merchant.authWalletAddress String? @unique` to cleanly separate immutable registration & E2EE vault identity (`authWalletAddress`) from the editable payout destination (`walletAddress`). Existing wallet-registered accounts backfill `authWalletAddress` automatically on sign-in or before any payout wallet edit, so updating payout address in Settings never breaks wallet login or E2EE vault access. Added read-only immutable Registration & E2EE vault wallet card in Settings above the editable Payout wallet address field.
- **Product Upload Progress Bar & Live Speed (`src/components/dashboard/new-product-form.tsx`):** Replaced `fetch("/api/products")` with an `XMLHttpRequest` upload helper (`uploadFormWithProgress`) tracking `xhr.upload.progress` with EMA-smoothed speed (`KB/s` or `MB/s`), uploaded/total MB, percentage bar, ETA, and `"Finalizing & saving product…"` server handoff state for both digital encrypted files and physical product images.
- **Testnet Wallet-Pay Relay Fix for Merchant Stores (`src/app/api/checkout/[slug]/wallet-pay/route.ts`, `deploy/docker-compose.vps.yml`):** Fixed the HTTP 403 (`Platform Fiber relay is restricted to demo store orders`) that blocked buyers from testing wallet-signed Fiber checkouts (CKB/SUSD/CUSD) on non-demo Pudge testnet merchant stores. Testnet/devnet (`Fibt`/`Fibd`) now enables the hosted Pudge Fiber relay by default (configurable via `CARTLY_ALLOW_TESTNET_RELAY` in `docker-compose.vps.yml`) while mainnet (`Fibb`) remains strictly gated, and insufficient channel liquidity errors now return a clear actionable message.
- **Verification:** `prisma validate`, `next build` (45 routes), `tsc --noEmit`, and 97/97 Vitest tests across 28 files (including 3 new `wallet-roles.test.ts` tests) passed.

### 2026-12-13 — Checkout BeUI Dot Matrix Loader, Centered Gallery Thumbnails, Embedded On-Chain Spore Receipt & Live Fiber Merchant–Buyer SUSD Channel Runbook (`feat/checkout-dot-matrix-loader-receipt-gallery`)
- **BeUI 3×3 Dot Matrix Loader (`src/components/ui/dot-matrix-loader.tsx`, `src/app/globals.css`, `src/components/checkout/hosted-checkout.tsx`):** Replaced the dimming/pinging dot (`animate-ping`) in the active checkout settlement/decryption status banner with the 3×3 diagonal-wave BeUI Dot Matrix Loader (`gap = size * 0.14`, Manhattan-distance wave delay, `prefers-reduced-motion` opacity-only fallback).
- **Centered Product Image Thumbnails (`src/components/checkout/hosted-checkout.tsx`):** Centered the up-to-5 product gallery thumbnail buttons beneath the hero image (`flex flex-wrap items-center justify-center gap-2`).
- **On-Chain Spore Receipt Embedded Inside Main Receipt Card (`src/app/receipt/[orderId]/page.tsx`, `src/components/receipt/mint-spore-card.tsx`):** Moved `<MintSporeCard embedded />` directly inside the main Verifiable Fiber Receipt `<Card>` div below a clean `border-t border-line` divider instead of rendering it as a separate card underneath.
- **Operational Runbook — Connecting Merchant FNN (`cartly-fnn-merchant`) & Buyer FNN (`cartly-fnn-buyer`) for Live SUSD Checkouts on Lightsail:**
  - **Container topology & RPC access:** `cartly-fnn-merchant` (`172.28.0.11:8227`) and `cartly-fnn-buyer` (`172.28.0.12:8227`) communicate with `cartly-web` over the private Docker bridge `cartly-fnn-net`; `127.0.0.1:18237` is not exposed on the host. Query live Fiber RPCs directly from inside `cartly-web` using `ssh lightsail 'sudo docker exec -i cartly-web node' << 'EOF'` with `process.env.MERCHANT_FNN_RPC_URL` and `process.env.DEMO_BUYER_FNN_RPC_URL` (heredocs avoid nested bash quote breakage).
  - **Why `susdChannelReady: true` still threw `max outbound liquidity 0`:** `/api/fiber/health` checks whether `merchantNode` has an SUSD channel—Merchant had a `500 SUSD` inbound channel (`0xaad0d02716`, `local: 0, remote: 500`) from the external SUSD hub, whereas `cartly-fnn-buyer` only had a CKB channel (`0xca8677b183`, `171.5 CKB` outbound) and **zero** SUSD channels.
  - **Fixing `Peer Pubkey(...)'s feature not found, waiting for peer to send Init message`:** On Fiber `0.10.1`, `node_info.addresses` can be empty after restart and `list_peers` on Buyer can be `[]`, causing `open_channel` to reject with missing peer `Init` features. Fix: extract Merchant's `/p2p/<peer_id>` from `sudo docker logs cartly-fnn-merchant | grep -oE "/p2p/[A-Za-z0-9]+" | head -n 1`, call `connect_peer` on Buyer with `{ address: "/ip4/172.28.0.11/tcp/8228/p2p/<peer_id>", save: true }` so the peer persists across restarts, wait ~3s for the Noise + Fiber `Init` handshake to complete, and then call `open_channel` with `{ pubkey: merchantPubkey, funding_amount: "0x...", funding_udt_type_script: susdScript, public: true }`.
  - **Live Result:** Funded Buyer's Pudge testnet `default_funding_lock_script` address with `1000 SUSD` from `https://susd.truthixify.dev/`, opened a live `1000 SUSD` (`0x174876e800`) direct Fiber channel from Buyer to Merchant, and completed a live **59 SUSD** end-to-end encrypted digital product checkout on `https://cartly.incepture.dev`.
- **Verification:** `tsc --noEmit`, `next build` (45 routes), and 97/97 Vitest tests across 28 files passed.

### 2026-12-13 — Two-Column Equal-Height Desktop Checkout Redesign (`feat/checkout-two-column-desktop-layout`)
- **Expanded Two-Column Desktop Checkout (`src/components/checkout/hosted-checkout.tsx`):** Expanded the checkout parent container from `max-w-[600px]` to `lg:max-w-[1040px]` on desktop (`lg+`) during active payment stages (and details stage when product images are present) instead of stacking vertically long.
- **Equal Fixed Height & Width Columns:** Split the payment view into a balanced `lg:grid-cols-2` grid where both columns share equal width (`min-w-0`) and equal fixed height (`lg:h-[600px]`, with a clean vertical divider). Left column holds the product image gallery (or product summary card), session/error banners, and the Fiber amount hero; right column holds everything starting from the **Zero-Knowledge E2EE** badge through the Fiber QR code, copyable invoice, wallet pay CTAs, and countdown (or active Dot Matrix Loader transition banner). Stacks cleanly to a single auto-height column on mobile/tablet (`< lg`).
- **Verification:** `tsc --noEmit`, `next build` (45 routes), and 97/97 Vitest tests across 28 files passed.

### 2026-12-13 — Revenue Graph Fix + Payment Assets Table, Receipt Button Order & Persistent Product Image Volume (`fix/revenue-graph-asset-table-receipt-order-product-thumb`)
- **Flat Revenue Graph Root Cause & Fix (`src/components/dashboard/overview-view.tsx`, `src/components/dashboard/payouts-view.tsx`, `src/lib/dashboard/server-data.ts`, `src/lib/dashboard/mock-data.ts`):**
  - `tailwind.config.ts` maps `crypto-accent` and `accent` to raw CSS variables (`var(--crypto-accent)`, `var(--accent)`) without RGB `<alpha-value>` channels. In Tailwind CSS v3, slash-opacity utilities (`bg-crypto-accent/85` on Overview Revenue bars and `bg-accent/85` on Payouts bars) do not resolve to a valid CSS color, making the bar divs transparent while the solid baseline (`bg-crypto-accent`) remained visible. Replaced with `bg-crypto-accent opacity-90 hover:opacity-100` and `bg-accent opacity-90 hover:opacity-100`.
  - Updated `buildPeriodSeries` in `server-data.ts` to track `susd` and `cusd` separately instead of lumping them into `ckb`, and added per-period `assets: AssetRevenueRow[]` (`Asset | Payments | Total`).
  - Added a compact payment-assets table at the top of the Overview **Revenue** card and reduced the chart plot height from `200px` to `146px` (max bar `126px`) when populated so the card height stays compact.
- **Receipt Action Buttons After On-Chain Spore (`src/app/receipt/[orderId]/page.tsx`):** Moved `Back to checkout`, `Download PDF`, and `Merchant dashboard` to the very bottom of the main receipt `<Card>` below `<MintSporeCard embedded />` with a `border-t border-line pt-6` divider.
- **Product Image Persistence Across Docker Rebuilds (`src/lib/storage.ts`, `src/components/dashboard/products-view.tsx`):**
  - Diagnosed `HTTP 404` on `/api/product-images/img-love-of-the-game-*.jpg` on production: `deploy/docker-compose.vps.yml` mounts `cartly_blobs:/app/storage/blobs`, whereas `DEFAULT_IMAGES_DIR` previously wrote to `/app/storage/product-images` (ephemeral container filesystem wiped on every `lightsail-setup.sh --update`).
  - Moved `DEFAULT_IMAGES_DIR` inside `/app/storage/blobs/product-images` (with legacy read fallback to `storage/product-images`) so all newly uploaded product images survive container rebuilds, and added an `onError` fallback icon (`<Icon name="asset" />`) in `/app/products` so missing legacy thumbnails never render a broken browser `<img>`.
- **Verification:** `tsc --noEmit`, `next build` (45 routes), and 97/97 Vitest tests across 28 files passed.

### 2026-12-13 — Missing-Key Copy, Digital Upload Validation/Label & Portaled Vault Wallet Picker (`fix/missing-key-copy-and-upload-check`)
- **Missing E2EE Key Copy (`src/components/checkout/hosted-checkout.tsx`):** Updated the missing `#k=` fragment notice to `"<Product> is a digital product encrypted by <Merchant>. Cartly never sees the file or holds the full decryption key."`
- **Digital File 25 MB Validation & Bundled Media Progress Label (`src/components/dashboard/new-product-form.tsx`):** Added an immediate client-side 25 MB size check in `handleFileSelect`, switched metadata separators to `|`, and clarified the progress bar label (`Uploading encrypted file + N images`) when product gallery images are bundled into the same `FormData` upload (explaining why a 24.39 MB `.exe` + ~4.84 MB of gallery images showed `29.23 MB` total HTTP upload size).
- **Portaled Vault Wallet Picker Modal (`src/components/dashboard/e2ee-vault-card.tsx`):** Wrapped the `"Choose wallet to derive vault key"` modal in `createPortal(..., document.body)` with `z-[100]` and `max-h-[85vh]` flex scrolling so it escapes `FolderTabs`'s CSS `transform` + `overflow-hidden` ancestor that previously trapped `position: fixed` and clipped the modal inside the Settings tab card.
- **Merchant-Only Email Delivery Log (`src/app/api/settings/route.ts`):** Filtered `template: { not: "buyer_receipt" }` out of `GET /api/settings` so the merchant Settings Email log only displays merchant-facing emails (`merchant_sale`, `welcome`, etc.).
- **Verification:** `tsc --noEmit`, `next build` (45 routes), and 97/97 Vitest tests across 28 files passed.

### 2026-12-13 — Paid-Only Completed Sales Count & E2EE Cloud Vault Overwrite Protection (`fix/completed-sales-count-and-vault-overwrite-guard`)
- **Paid-Only Product Sales Count (`src/app/api/products/route.ts`):** Filtered `_count.orders` to `{ where: { status: "PAID" } }` so `Completed sales:` in `/app/products` no longer counts `PENDING`, `EXPIRED`, or `FAILED` checkout attempts.
- **Prevented Empty-Browser Cloud Vault Overwrite + Non-Destructive Merge (`src/app/api/settings/e2ee-vault/route.ts`, `src/components/dashboard/e2ee-vault-card.tsx`):**
  - **Root cause:** Clicking `Encrypt & sync with wallet` from a new browser (`0` local keys) overwrote an existing non-empty cloud vault (`3 keys backed up`) with `0 keys backed up`, causing subsequent restores to pull `0` keys.
  - **Server guard:** `PUT /api/settings/e2ee-vault` now rejects overwriting a non-empty cloud vault (`existingKeyCount > 0`) with an empty payload (`keyCount === 0`) with HTTP `409 Conflict`.
  - **Client UX & merge:** When `localKeyCount === 0` and the cloud vault has keys, **Restore with wallet** is promoted to the primary CTA and **Encrypt & sync** is disabled until restored. When syncing with existing cloud keys, `executeVaultAction("sync")` now decrypts and merges `{ ...cloudKeys, ...localKeys }` before re-encrypting so syncing from any browser never drops keys created on another device.
- **Verification:** `tsc --noEmit`, `next build` (45 routes), and 97/97 Vitest tests across 28 files passed.

### 2026-12-13 — Single-Column Pre-Payment Checkout & Full Name Validation (`fix/checkout-prepay-single-col-fullname-fix`)
- **Two-Column Layout Scoped to QR/Payment Stage Only (`src/components/checkout/hosted-checkout.tsx`):** Restricted `isTwoColDesktop` (`lg:max-w-[1040px]` + equal-height two-column grid) strictly to `isPaymentStage` (when the Fiber QR code / payment controls appear) and restored the pre-payment buyer details step (`stage === "shipping"`) to the compact single-column `max-w-[600px]` layout.
- **Full Name Enforcement (`src/components/checkout/hosted-checkout.tsx`, `src/app/api/checkout/[slug]/orders/route.ts`):** Enforced first + last name validation (at least 2 space-separated words, each ≥ 2 characters) both client-side and in the server-side Zod schemas so single-word names are rejected.
- **Verification:** `tsc --noEmit`, `next build` (45 routes), and 97/97 Vitest tests across 28 files passed.

### 2026-12-14 — Stacked Multi-Asset Revenue Totals & Flat Home Page Comparison Section (`feat/stacked-revenue-and-home-comparison`)
- **Stacked Multi-Asset Revenue Totals (`src/lib/dashboard/mock-data.ts`, `src/components/dashboard/kpi-card.tsx`, `src/components/dashboard/overview-view.tsx`, `src/components/dashboard/payments-view.tsx`, `src/components/dashboard/payouts-view.tsx`):** Added `formatAssetTotalLines` + `<StackedAssetTotals />` so multi-asset revenue/payout totals (e.g., `59 SUSD`, `49.99 CUSD`, `999.99 CKB`) stack cleanly one asset per line (`whitespace-nowrap`, `tabular-nums`, scaled typography for 2+ assets) while keeping the `live` chip aligned next to the `Revenue` label and preserving equal card heights across the KPI row.
- **Flat Comparison Section on Home Page (`src/components/marketing/landing-page.tsx`):** Added a `#comparison` ("Why get paid through Cartly?") two-column section comparing **Custodial gateways** (struck-through items with `×` icons) vs **Cartly** (check-circle items on a crisp flat card with `border-crypto-accent` and zero gradients).
- **Live CUSD Channel Opened:** Confirmed `cartly-fnn-buyer` held `10,000 CUSD` on Pudge testnet, opened a live `5,000 CUSD` direct Fiber channel to `cartly-fnn-merchant`, and completed live **49.99 CUSD**, **59 SUSD**, and **999.99 CKB** end-to-end checkouts on `https://cartly.incepture.dev`.
- **Verification:** `tsc --noEmit`, `next build` (45 routes), and 97/97 Vitest tests across 28 files passed.

### 2026-12-14 — Merchant Product Metadata & Image Editor + Home Page Section Order & Accent Styling (`feat/product-metadata-edit-and-home-order`)
- **Product Metadata & Image Editor (`src/app/api/products/[id]/route.ts`, `src/components/dashboard/products-view.tsx`):** Extended `PATCH /api/products/[id]` to accept both JSON and `multipart/form-data` updates for `title`, `description`, `priceDisplay`, `asset` (recalculating `priceAmount` in minor units), and product gallery images (keeping/removing existing images and uploading new ones up to 5 total into persistent `/app/storage/blobs/product-images`). Added an **Edit details** button in each expanded product row opening a portaled modal built with `<FloatingLabelInput />` and `<MorphSelect />`.
- **Home Page Section Order & Accent Styling (`src/components/marketing/landing-page.tsx`):** Placed `#comparison` before the FAQ and moved the `"Zero-knowledge digital delivery, real-time Fiber sales, and physical shipments in one place."` callout banner to be the final section right before the footer. Switched `"through Cartly?"` and the right comparison card accents from blue (`crypto-accent`) to Cartly's warm `accent` color (flat, zero gradients).
- **Verification:** `tsc --noEmit`, `next build` (45 routes), and 97/97 Vitest tests across 28 files (including all 4 UI invariants) passed.

### 2026-12-14 — Payouts Available Balance Summary & Single-Payout Form (`feat/payouts-available-balance-and-form`)
- **Live Available Balance Calculation (`src/lib/dashboard/mock-data.ts`, `src/lib/payouts/server.ts`):** Extended `PayoutsSnapshot` with `availableByAsset` (settled `PAID` order totals minus `COMPLETED` and `WAITING` payouts across `CKB`, `SUSD`, `CUSD`, `RUSD`) and `defaultRecipient` (`merchant.fiberNodePubkey`).
- **Available to Withdraw Cards & Single/Bulk Payout Form (`src/components/dashboard/payouts-view.tsx`):** Added an **Available to withdraw** card at the top of `/app/payouts` displaying each asset with a positive settled balance and a one-click **Withdraw** button that prefills the form. Upgraded the **New payout** card with a **Single | Bulk CSV** toggle using `<FloatingLabelInput />`, `<MorphSelect />`, and a **Max** quick-fill button (while preserving Bulk CSV for batch transfers).
- **Verification:** `tsc --noEmit`, `next build` (45 routes), and 97/97 Vitest tests across 28 files (including all 4 UI invariants) passed.

### 2026-12-15 — Direct L1 Wallet Payouts (`feat/direct-l1-wallet-payouts`)
- **Direct Pudge Testnet L1 Transfer Helper (`src/lib/payouts/l1-transfer.ts`):** Added `executeL1PayoutTransfer()` using `@ckb-ccc/core` and `resolveCusdFaucetPrivKey()` to settle direct L1 withdrawals to a merchant's `ckt1...` address for `CKB` (min 61 CKB cell capacity), `CUSD` (owner-mode or xUDT inputs with explicit change output), and `SUSD` (xUDT inputs with explicit change output), returning the live transaction hash and Nervos Pudge Explorer URL.
- **Payout Execution & Snapshot (`src/lib/dashboard/mock-data.ts`, `src/lib/payouts/server.ts`, `src/app/api/payouts/[id]/execute/route.ts`):** Exposed `savedPayoutWallet` (`merchant.walletAddress`) in `PayoutsSnapshot`, widened `isCkbAddress` to `{30,160}`, and wired `POST /api/payouts/[id]/execute` to dispatch `ckt1...` recipients via `executeL1PayoutTransfer()`, storing `txHash` in `paymentHash` and `channelFundingTxHash` so the Payouts table renders a direct clickable Nervos Explorer link.
- **Seamless 3-Way Payouts UI (`src/components/dashboard/payouts-view.tsx`):** Upgraded **New payout** to a 3-way toggle (**My Wallet** | **Fiber** | **Bulk CSV**) defaulting to **My Wallet** pre-filled with the merchant's saved `ckt1...` wallet from Settings.
- **Verification:** `tsc --noEmit`, `next build` (45 routes), and 97/97 Vitest tests across 28 files (including all 4 UI invariants) passed.

### 2026-12-15 — Use Merchant L1 Treasury Key for SUSD & CKB Payouts (`fix/merchant-l1-treasury-key`)
- **Root cause:** `CUSD_FAUCET_KEY_B64` on Lightsail is `~/cartly-fnn/buyer/ckb/key` (the CUSD issuer, which holds 0 L1 SUSD because its SUSD is locked in the Fiber channel), whereas the merchant node (`~/cartly-fnn/merchant/ckb/key`, `ckt1qzda0cr08m85hc8jlnfp3zer7xulejywt49kt2rr0vthywaa50xwsq2nqkhpq0mc7sxh3m37xtfqvlym0252e4g3d8w9y`) holds **1,500 SUSD** and **99,245 CKB** on L1.
- **Fix (`src/lib/faucet/cusd.ts`, `src/lib/payouts/l1-transfer.ts`, `deploy/docker-compose.vps.yml`, `deploy/lightsail-setup.sh`):** Added `resolveMerchantL1PrivKey()` (`MERCHANT_L1_PRIVKEY` / `MERCHANT_L1_KEY_B64`), routed `CKB` and `SUSD` direct L1 withdrawals to the merchant L1 key while keeping `CUSD` on the CUSD issuer key, passed `MERCHANT_L1_KEY_B64` into `cartly-web`, and auto-synced it from `~/cartly-fnn/merchant/ckb/key` in `lightsail-setup.sh --update`.
- **Verification:** `tsc --noEmit`, `next build` (45 routes), and 97/97 Vitest tests across 28 files passed.

### 2026-12-15 — Digital-Only Product Focus & 2026 Digital Commerce Market Research (`feat/digital-only-focus` / `docs/digital-only-and-market-research`)
- **Strategic Pivot (Digital-Only Moat):** Dropped physical products completely from Cartly's UI and API to keep the product and hackathon pitch lean and anchored on Cartly's strongest differentiator — 2-of-2 Zero-Knowledge E2EE digital file delivery tied to Fiber HTLC payment preimages.
- **Codebase Refactor (`cartly@feat/digital-only-focus`):**
  - Removed `/api/orders/[orderId]/fulfill`, removed shipping/inventory fields from product creation/editing (`src/lib/product-rules.ts`, `src/app/api/products/**`, `src/components/dashboard/new-product-form.tsx`, `products-view.tsx`) and checkout (`src/components/checkout/hosted-checkout.tsx`, `src/app/api/checkout/[slug]/orders/route.ts`).
  - Kept the Prisma `ProductType` enum untouched for safe zero-downtime compatibility with existing Lightsail PostgreSQL rows while filtering product, order, dashboard, and statement queries to `DIGITAL` and returning `404` for legacy physical checkout slugs.
  - Replaced the `Pending shipments` dashboard KPI with `Active products` and replaced the physical demo item with a second E2EE digital product (`Fiber Commerce Playbook`, `5.00 CUSD`) so `/demo` showcases both `CKB` and `CUSD` instant zero-knowledge unlocks.
  - Updated landing page, `/docs`, `/app/settings`, webhooks, Spore receipt payloads, and all unit tests (`tsc --noEmit`, `next build`, and 96/96 Vitest tests across 28 files passed).
- **Market Research (`hackathon/market-research-digital-commerce.md`):** Benchmarked 2026 creator economy sizing ($387.83B, 23.63% CAGR), Web2 fees/disruptions (Gumroad 12.9%+$0.80, Lemon Squeezy closed to new sellers Nov 16 2026, Stripe $30 total dispute fee & 51-country cap), and crypto checkout gaps (Coinbase Commerce self-custody retired Mar 31 2026, BTCPay ~$110/mo DevOps with no E2EE).

### 2026-12-17 — Permanent CUSD Faucet Hard Caps & Live Competitor Audit (`feat/faucet-hard-caps` / `docs/faucet-caps-and-competitors`)
- **Permanent Faucet Caps (`src/lib/faucet/cusd.ts`, `src/app/api/faucet/cusd/route.ts`, `src/components/faucet/cusd-faucet-view.tsx`):**
  - Replaced the 12-hour per-wallet cooldown with a **permanent, immutable 250 CUSD lifetime hard cap per wallet address** (1 claim ever per normalized `ckt1...` address, serialized via an in-process mutex to prevent concurrent race claims).
  - Added a **100,000 CUSD permanent global faucet supply cap** (400 claims max × 250 CUSD; bumped from 10,000) and a **2,500 CUSD / 24h global daily ceiling** (10 claims/day) alongside the existing 5-claim / 12h per-IP burst limit.
  - Updated `/faucet` UI to display remaining global supply (`Remaining: X / 10,000 CUSD`), permanent per-wallet cap, and auto-disable claiming once daily or lifetime caps are reached.
- **Competitor Audit (`hackathon/fiber-hackathon-competitors-2026.md`):** Audited Build on CKB Telegram submissions and live-tested **KagiDrop** (private devnet atomic file drop) and **FiberTill** (static GitHub Pages simulated demo) in the cloud browser.
### Review 2 Complete Sweep (`cartly@fix/review-2-complete-sweep`, 2026-12-17)
- Archived live merchant evaluation in `hackathon/cartly-review-2.md`.
- **Fixed all 12 findings + leftover physical/shipping copy:**
  1. Added `Product.e2eeKeyCommitment` (SHA-256 of `#fragment` key), verified client-side before checkout (blocks fake/tampered `#` keys), auto-backfills existing products when local keys are present, and added `hashchange` listener on `/pay/[slug]`.
  2. Separated `CKB`, `SUSD`, `CUSD`, `RUSD` in Overview `Revenue` and Payouts `Sent from Fiber node` charts with per-asset selector pills (no mixed-asset summing).
  3. Included all order statuses (`PAID`, `PENDING`, `EXPIRED`, `FAILED`) + `Date (UTC)` and `Buyer` columns + status filter tabs on `/app/sales`.
  4. Replaced hardcoded light colors on the `/pay/[slug]` header card with theme tokens for dark mode.
  5. Added `<ReceiptBackLink />` using `sessionStorage` to preserve `#<key>` on `/receipt/[orderId]` (falls back to `/` when absent).
  6. Guarded `@ckb-ccc/connector` `<ccc-connector>` SSR upgrade in `ccc-provider.tsx` to eliminate `Cannot read properties of undefined (reading 'addressPrefix')` across all routes.
  7. Added explicit `@media (min-width: 1024px)` desktop/mobile nav rules in `globals.css` + `sidebar.tsx`.
  8. Spaced `Daily rhythm` heatmap month labels (`>= 3` columns apart) and removed forced `min-w-[460px]` scrollbar.
  9. Calibrated `Sales health` badge thresholds (`>= 60%` healthy, `30–59%` moderate, `< 30%` low).
  10. Added programmatic `aria-label` attributes to `FloatingLabelInput` and Settings switches.
  11. Added explanatory tooltips on Nervos Explorer channel funding tx links in `OrdersTable` and `/receipt/[orderId]`.
  12. Added 1-click **"Unlock E2EE vault"** banner on `/app/products` deep-linking to `/app/settings?tab=e2ee-key-vault`.
- Verified: `npx prisma generate`, `npm run typecheck`, `npm test` (29 files / 99 tests passed), and full production `next build`.
### Review 2 Final Polish (`cartly@fix/review-2-final-polish`, 2026-12-17)
- Closed out the final 2 items from the follow-up verification pass (14/14 resolved):
  1. Added `#fragment` key entropy check (`>= 6` unique decoded bytes) + non-empty hash detection in `src/lib/crypto/browser.ts` and `checkingE2eeKey` gate in `hosted-checkout.tsx` so bogus/malformed fragments like `#AAAAAAAAAAAAAAAAAAAAAA` are rejected immediately with **Invalid Zero-Knowledge Key** even on legacy products, AND added automatic `backfillProductKeyCommitments()` right after E2EE vault unlock/restore in `e2ee-vault-card.tsx`.
  2. Hid alternate month labels on narrow screens (`idx % 2 === 1 ? "hidden sm:inline" : ""`) in `DailyRhythm` (`overview-view.tsx`) so mobile (`390×844`) shows 6 cleanly spaced months with zero overlap while desktop (`>= 640px`) keeps all 12 months.
