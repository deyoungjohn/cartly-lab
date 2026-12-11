# ORCHESTRATOR.md — Architectural Decision Records (ADRs)

---

## ADR-001: Mandatory `DIGITAL` vs. `PHYSICAL` Product Type Gate
- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Merchants MUST select `DIGITAL` or `PHYSICAL` as Step 1 when creating a product. There is no "optional digital attachment on any product."
- **Rationale:** Keeps the merchant mental model clean and directly maps product type to the underlying Fiber rail: `DIGITAL` uses atomic preimage-as-decryption-key (`new_invoice(payment_preimage)` + envelope encryption); `PHYSICAL` uses standard Fiber checkout + shipping collection + inventory tracking + signed `order.paid` webhook.

## ADR-002: Per-Order Envelope Encryption for `DIGITAL` Products
- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Encrypt each digital file once at upload with a random 32-byte `FEK` (AES-256-GCM). For each order $i$, generate a unique 32-byte `preimage_i`, wrap `FEK` with `preimage_i`, and create a Fiber invoice with `payment_preimage = preimage_i`.
- **Rationale:** Allows one product link / embed button to be sold to unlimited buyers while guaranteeing every Fiber invoice has a unique `payment_hash` and `payment_preimage`.

## ADR-003: Dual-Node VPS Topology (No Shared Public LSP)
- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Run a dedicated Merchant FNN and a pre-funded Demo Buyer FNN on our VPS on Pudge testnet, exposed only through Cartly's server-side API.
- **Rationale:** The hackathon provides no shared public LSP. This lets judges test live testnet settlement in 1 click on the hosted storefront while still displaying the raw Fiber invoice QR for external testnet wallets.

## ADR-004: Two-Repository Cloud-Mode Workflow
- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Keep all internal docs, handoffs, prompts, memory, and friction logs in private `cartly-lab`, and all production code + CI in public `cartly`. Ship via verified git bundles (`cloud_mode.md`), feature branches, PRs, and passing CI, with only the Orchestrator merging to `main`.
- **Rationale:** Prevents internal agent clutter from leaking into the public hackathon repo and enforces CI-gated merges.

## ADR-005: Build 2-Line Storefront Embed (`embed.js`) Last
- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Build `public/embed.js` in Phase 5 after the Merchant Dashboard, Hosted Payment Links (`/pay/[slug]`), Hosted Checkout, Public Receipts, and Live Demo Store are working end-to-end.
- **Rationale:** De-risks the 14-day sprint by ensuring core payment and fulfillment flows are 100% solid before adding iframe/postMessage embedding.

## ADR-006: Tech Stack Selection
- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Next.js 15 (App Router, TypeScript), Tailwind CSS + shadcn/ui, PostgreSQL + Prisma, Web Crypto API + Node `node:crypto`, Cloudflare R2/S3 (with local disk dev fallback), `fiber-forge` for local Fiber devnet, and `esbuild` for `public/embed.js`.
- **Rationale:** Fastest unified full-stack velocity for a 14-day sprint with strong TypeScript type safety across API, DB, and browser crypto.

## ADR-007: Product Slugs Must Include the Normalized Product Name
- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Every product hosted payment link (`/pay/[slug]`) MUST include the lowercase kebab-case product name (e.g. `sea-fintech-ui-kit` or `sea-fintech-ui-kit-<suffix>` on collision). Opaque random-only slugs are rejected by `createProductSchema`.
- **Rationale:** Improves buyer trust and readability when merchants share links directly on WhatsApp, Instagram, and X.

## ADR-008: Idempotent Payment Endpoints & Local+Server Crash-Recoverable Checkout
- **Date:** 2026-12-05
- **Status:** Accepted
- **Decision:** Require `Idempotency-Key` on both `POST /api/checkout/[slug]/orders` (persisted as unique `Order.idempotencyKey`) and `POST /api/demo-wallet/pay` (atomically claimed via `Order.paymentAttemptKey` before calling Fiber `send_payment`). Persist active checkout session state in `localStorage` (`cartly:checkout:v1:${slug}`) and reconcile against `GET /api/orders/[orderId]/status` on mount/reload.
- **Rationale:** Prevents duplicate Fiber invoices and double payments on network retries, and ensures buyers who close their browser or experience a crash mid-checkout resume cleanly and can still decrypt/download paid digital deliverables or view receipts.

## ADR-009: Drop Phase 5 (`embed.js`) & All External Developer Infrastructure
- **Date:** 2026-12-05
- **Status:** Accepted (Supersedes ADR-005)
- **Decision:** Do NOT build `public/embed.js`, SDKs, or external developer integration tooling. Keep Cartly 100% focused as a standalone, user-facing merchant & buyer commerce product (Merchant Dashboard + Instant Hosted Payment Links `/pay/[slug]` + Storefront `/demo` + Verifiable Receipts `/receipt/[orderId]`).
- **Rationale:** The hackathon explicitly disqualifies infrastructure-focused projects. Keeping Cartly purely user-facing eliminates any eligibility risk and focuses our remaining sprint budget on UX polish, the public landing/onboarding/how-it-works pages, live Pudge testnet deployment, user validation, and the demo video.

### ADR-010 — FloatingLabelInput & MorphSelect as CI-Enforced UI Invariants (2026-12-07)
- **Decision:** Lock `FloatingLabelInput` (SpectrumUI) for all text/email/password/number/search inputs and `MorphSelect` (BeUI-inspired) for all select dropdowns across Cartly, enforced automatically in Vitest CI (`src/lib/__tests__/ui-invariants.test.ts`).
- **Rationale:** Guarantees cohesive startup-grade form polish across every page without drift as new features are added.

## ADR-011: Zero-Knowledge End-to-End Encryption (2-of-2 Split: `#k=` + Fiber HTLC Preimage)
- **Date:** 2026-12-08
- **Status:** Accepted (Extends ADR-002)
- **Decision:** Encrypt every newly uploaded `DIGITAL` product file locally inside the merchant's browser (`AES-256-GCM`) with a random 32-byte `FEK`, split `FEK` into two 32-byte XOR shares (`FEK = serverShare XOR linkKey`), embed `linkKey` in the payment link's RFC 3986 URL fragment (`/pay/<slug>#k=<base64url>`, never sent to servers), and upload ONLY `encryptedBlob` + `serverShare` to Cartly. Cartly wraps `serverShare` per-order with the Fiber HTLC `payment_preimage`.
- **Rationale:** Makes digital products mathematically unreadable to Cartly ("We never see it; we only hold it")—even with full server, database, and `CARTLY_MASTER_KEY` access—while preserving pay-to-decrypt gating (unpaid visitors with `#k=` cannot decrypt without settling the Fiber invoice to obtain `serverShare`) and backward compatibility (`Product.e2eeClientEncrypted = false`) for seeded demo products.

## Locked UI Rule: No Arrows in Buttons or Links
- **Never** include arrow characters (`→`, `↗`, `←`, `↖`, `↘`, `↙`, `➜`, `➔`, `➤`, `⟶`, `->`) or arrow SVG icons (`arrowLeft`, `arrowRight`, top-right diagonal arrows) inside buttons, links, CTAs, emails, or PDF action labels anywhere on the site.
- Enforced automatically by CI in `cartly/src/lib/__tests__/ui-invariants.test.ts`.
