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
