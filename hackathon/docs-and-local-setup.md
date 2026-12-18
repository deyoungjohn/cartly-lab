# GitBook-Style `/docs` Portal & One-Command Local Setup

- **Date:** 2026-12-18
- **Code Branch:** `feat/gitbook-docs-and-local-setup` (`1563173`, branched from `fix/security-audit-round3`)

## Summary of Changes

1. **GitBook-Style `/docs` Portal (`src/components/docs/docs-shell.tsx`, `src/components/docs/docs-content.tsx`, `src/app/docs/page.tsx`)**
   - Dedicated sticky docs header with `Cartly` + `Docs` badge, `Search the docs` (`Ctrl K` / `⌘ K`) command palette modal (`FloatingLabelInput`), public GitHub link (`https://github.com/deyoungjohn/cartly`), theme switcher, and `Open the app` CTA.
   - 3-column GitBook layout: sticky rounded left navigation sidebar (12 pages across `Getting started`, `Concepts`, `Guides`, and `Reference`), clean editorial reading canvas with copyable code blocks, semantic callouts, and Previous/Next page switchers, plus a sticky right-hand `On this page` rail with `IntersectionObserver` active-heading tracking.
   - Technical depth covering 2-of-2 Zero-Knowledge E2EE v2, envelope wrapping & Key Vault, Fiber JSON-RPC 2.0 (`node_info`, `list_channels`, `new_invoice`, `get_invoice`, `send_payment`), verified Pudge xUDT type scripts (`CKB`/`SUSD`/`CUSD`/`RUSD`), custom onion records (`0x3e9`–`0x3eb`), Spore DOB `cartly-receipt-v1` schema, JoyID/CCC/EVM auth, REST API reference, HMAC-SHA256 `X-Cartly-Signature` webhook verification, BYO-FNN, and security controls.

2. **One-Command Local Setup (`scripts/local-setup.sh`, `docker-compose.yml`, `package.json`, `README.md`)**
   - Automated bootstrap script (`bash scripts/local-setup.sh` or `npm run setup:local`) that verifies prerequisites (`node` 20+, `npm`, `docker`, `openssl`), generates `CARTLY_MASTER_KEY`, `POSTGRES_PASSWORD`, and `CARTLY_HEALTH_SECRET` via `openssl rand`, writes `.env` (`0600`), starts PostgreSQL via Docker Compose and syncs DB password, installs dependencies, runs `db:generate`, `prisma db push`, and `db:seed`, and starts `npm run dev`.
   - Prompts only for an optional `RESEND_API_KEY` (pressing Enter skips cleanly into `PREVIEW` mode).

3. **Verification**
   - `bash -n scripts/local-setup.sh` passed.
   - `npm run typecheck` passed (0 errors).
   - `npm test` passed (32/32 files, 157/157 tests, including `ui-invariants.test.ts` and `stealth-guard.test.ts`).
   - Production `next build` passed (0 errors, `/docs` statically prerendered).

## Final Submission README
- Lifted scheduled pre-launch `stealth-guard.test.ts` (scheduled removal 2026-12-17).
- Published final `README.md` structured around the 5 official Submission Guidelines pillars and Quest 3 subtasks.

## Demo Store & Checkout Final Polish
- Added `fiber-commerce-playbook` to `DEMO_LINK_KEYS` in `products-view.tsx` so both demo products hydrate `#fragment` keys in fresh browsers.
- Embedded `MintSporeCard` directly on the post-payment settled screen of `HostedCheckout` (`/pay/[slug]`).
- Added behind-the-scenes Demo Wallet explanation directly beneath the Demo Wallet CTA.
