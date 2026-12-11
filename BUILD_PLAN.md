# Cartly — Phased Build Plan

**Target Event:** Show Me the Use Case: Fiber Network Product Hackathon  
**Deadline:** Friday, Dec 18, 2026 at 23:59 UTC  
**Source of Truth:** `blueprint.md`  
**Workflow:** `cloud_mode.md` (branch → verify → bundle → PR → CI → Orchestrator merge to `main`)

---

## Phase 0 — Workspace & Public Repo Bootstrap (Dec 5)
**Goal:** Establish clean two-repo Cloud-Mode workspace, Next.js + Prisma skeleton, CI pipeline, and local tooling.

- **Scope (`cartly-lab`):**
  - Commit `AGENTS.md`, `BUILD_PLAN.md`, `ORCHESTRATOR.md`, `MEMORY.md`, `FRICTION_LOG.md`, `cloud_mode.md`, `handoffs/`, `prompts/`.
  - Generate customized `fetch-cartly-bundles.sh` and `apply-cartly-bundles.sh` once WSL paths are confirmed.
- **Scope (`cartly`):**
  - Bootstrap Next.js 15 (App Router, TypeScript, Tailwind CSS), Prisma + PostgreSQL schema (`Merchant`, `Product`, `Order`, `WebhookDelivery`), `docker-compose.yml`, `.env.example`.
  - Add `.github/workflows/ci.yml` running `npm run build`, `npm run typecheck`, and `npm test`.
  - Add `clean`, `build`, `typecheck`, `test` scripts to `package.json`.
- **Exit Gate:**
  - `cartly` initial `main` pushed and GitHub Actions CI passes green.
  - `prisma validate` and `prisma generate` succeed.

---

## Phase 1 — Fiber Dual-Node & Envelope Crypto Spike (Dec 5 – Dec 6)
**Goal:** De-risk the hardest technical path before building any UI: real Fiber payment → preimage reveal → AES-256-GCM unwrap & file decryption.

- **Scope:**
  - Implement `src/lib/fiber/client.ts` (typed JSON-RPC client: `node_info`, `list_channels`, `new_invoice`, `get_invoice`, `send_payment`).
  - Implement `src/lib/fiber/custom-records.ts` (keys `1001`, `1002`, `1003`).
  - Implement `src/lib/crypto/envelope.ts` (server-side `FEK` encryption, `CARTLY_MASTER_KEY` wrapping, per-order `preimage_i` wrapping) and `src/lib/crypto/browser.ts` (Web Crypto AES-256-GCM unwrap + SHA-256 integrity check).
  - Implement `scripts/spike-fiber-crypto.ts` and unit tests for crypto & custom records.
- **Exit Gate:**
  - `scripts/spike-fiber-crypto.ts` passes against 2 local `fiber-forge` nodes: `new_invoice(preimage_i)` → `send_payment` → `get_invoice` confirms `Paid` → `FEK` unwrapped → decrypted bytes match `fileSha256`.
  - All unit tests pass in CI.

---

## Phase 2 — Merchant Dashboard, Mandatory Type Picker & Instant Payment Links (Dec 7 – Dec 9)
**Goal:** Ship the merchant-facing SaaS dashboard where merchants create `DIGITAL` or `PHYSICAL` products, get instant `/pay/[slug]` links, and monitor real-time orders.

- **Scope:**
  - Storage adapter (`src/lib/storage.ts` — local disk + S3/R2 compatible).
  - APIs: `GET/POST /api/products`, `PATCH /api/products/[id]`, `GET /api/dashboard/orders`, `GET /api/dashboard/metrics`, `POST /api/orders/[orderId]/fulfill`, plus simple merchant auth / demo workspace session.
  - UI:
    - `/dashboard` — SaaS KPIs (settled volume by asset, paid orders, digital deliveries, physical awaiting shipment, live Fiber node status pill) + Real-Time Order Table (2s polling or SSE) with "Mark Shipped" action and webhook delivery status.
    - `/dashboard/products` — Product catalog with instant 1-click copyable `/pay/[slug]` links for WhatsApp/IG/X.
    - `/dashboard/products/new` — **Step 1 mandatory `DIGITAL` vs. `PHYSICAL` picker** → Step 2 type-specific form (`DIGITAL` file upload + live SHA-256; `PHYSICAL` stock count + shipping settings) → Step 3 instant hosted link output.
    - `/dashboard/settings` — Webhook URL, HMAC secret, Fiber node health.
- **Exit Gate:**
  - Can create both a `DIGITAL` product (encrypted blob stored, `encryptedFek` saved, no plaintext on disk) and a `PHYSICAL` product (`stockCount` saved), each yielding a live `/pay/[slug]` link.
  - Real-time order table and KPIs render accurately.

---

## Phase 3 — Hosted Checkout Page, Webhooks & Public Verifiable Receipt (Dec 10 – Dec 12)
**Goal:** Deliver the full end-to-end buyer payment, cryptographic decryption, shipping capture, signed webhook, and receipt experience.

- **Scope:**
  - APIs: `POST /api/checkout/[slug]/orders`, `POST /api/demo-wallet/pay` (rate-limited), `GET /api/orders/[orderId]/status` (idempotent `PENDING → PAID` transition + atomic `stockCount` decrement), `GET /api/orders/[orderId]/blob`.
  - Webhook engine (`src/lib/webhooks.ts`): HMAC-SHA256 `X-Cartly-Signature`, 3 retries (`0s`, `5s`, `30s`), persisted in `WebhookDelivery`.
  - UI:
    - `/pay/[slug]` — Clean Stripe-Checkout-style layout. `PHYSICAL` collects shipping info before invoice; `DIGITAL` shows SHA-256 file commitment. Displays QR invoice + copyable string + **"Pay with Demo Wallet (Testnet)"** button. On settlement: `DIGITAL` runs in-browser decrypt + integrity badge + download; `PHYSICAL` shows confirmation + receipt link.
    - `/receipt/[orderId]` — Public verifiable receipt showing `payment_hash`, `custom_records` commitment, amount/asset, timestamp, and fulfillment status.
- **Exit Gate:**
  - End-to-end `DIGITAL` purchase settles in <1s, decrypts in-browser, and verifies `SHA-256`.
  - End-to-end `PHYSICAL` purchase captures shipping, decrements stock atomically, fires signed `order.paid` webhook (logged in dashboard), and supports "Mark Shipped".
  - Concurrent status polls do not double-decrement stock or duplicate webhooks.

---

## Phase 4 — VPS Dual-Node Testnet Deploy & Live Demo Store (Dec 13 – Dec 14)
**Goal:** Deploy Cartly publicly on Pudge testnet with a live sample merchant storefront.

- **Scope:**
  - Provision VPS with Merchant FNN + pre-funded Demo Buyer FNN on Nervos Pudge testnet with open channels.
  - Deploy Next.js app + PostgreSQL + blob storage to public HTTPS domain.
  - Seed & ship `/demo-store` (e.g., *Nusantara Studio*) featuring **1 `DIGITAL` product** and **1 `PHYSICAL` product**, with a banner linking directly to `/dashboard` so judges can watch orders arrive live.
- **Exit Gate:**
  - Public HTTPS URL live; anyone can buy both the `DIGITAL` and `PHYSICAL` items on `/demo-store` using Demo Wallet and see real Pudge testnet Fiber settlement + receipt + dashboard update.

---

## Phase 5 — 2-Line Storefront Embed (`public/embed.js`) — Built LAST (Dec 15 – Dec 16)
**Goal:** Add drop-in 2-line storefront integration without compromising core flows.

- **Scope:**
  - Build `src/embed/embed.ts` compiled via `esbuild` to `public/embed.js` (~5KB vanilla JS).
  - Scans `[data-cartly-product]`, opens responsive modal iframe to `/pay/[slug]?embed=true`, bridges `window.parent.postMessage({ type: "cartly:paid", ... })` to a `CustomEvent("cartly:paid")` on the trigger button.
  - Display copyable 2-line embed snippet in `/dashboard/products`.
  - Wire `/demo-store` purchase buttons to use the exact 2-line `<script>` embed.
- **Exit Gate:**
  - Both `DIGITAL` and `PHYSICAL` checkouts complete cleanly inside the embedded modal on `/demo-store` and emit `cartly:paid`.

---

## Phase 6 — Validation, Documentation, Demo Video & CKBoost Submission (Dec 17 – Dec 18)
**Goal:** Complete all non-code hackathon deliverables and submit cleanly before **Dec 18, 23:59 UTC**.

- **Scope:**
  - Run 2–3 quick user tests with real online sellers/freelancers and capture feedback for the Market Research & PMF writeup.
  - Finalize public `README.md` (technical breakdown, Fiber architecture, explicit working-vs.-mocked disclosure, reproducible runbook, GTM & roadmap).
  - Record ≤3:00 demo video (pain → create Digital/Physical product → buy on `/demo-store` via 2-line embed → <1s Fiber settlement, live preimage decryption, signed webhook, public receipt → GTM & roadmap).
  - Submit on CKBoost (and claim AI tooling allowance if applicable).
- **Exit Gate:**
  - All CKBoost deliverables verified and submitted with buffer before 23:59 UTC.

## Locked UI Rule: No Arrows in Buttons or Links
- **Never** include arrow characters (`→`, `↗`, `←`, `↖`, `↘`, `↙`, `➜`, `➔`, `➤`, `⟶`, `->`) or arrow SVG icons (`arrowLeft`, `arrowRight`, top-right diagonal arrows) inside buttons, links, CTAs, emails, or PDF action labels anywhere on the site.
- Enforced automatically by CI in `cartly/src/lib/__tests__/ui-invariants.test.ts`.
