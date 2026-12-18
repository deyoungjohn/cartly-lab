# Cartly Security Audit Remediation Log (2026-12-18)

- **Audit Baseline:** `cartly@c89d592` (`cartly_security_audit_report.md`, 25 findings)
- **Remediation Branch:** `fix/security-audit-hardening` (`d23ed5c`)
- **Verification:** `npm run db:validate`, `npm run typecheck`, `npm test` (30 files / 123 tests passing, including 24 new regression tests in `src/lib/__tests__/security-audit-hardening.test.ts`), and production `next build` (0 errors).

## Summary by Finding

| ID | Severity | Status | Patch Summary |
|---|---|---|---|
| **C-1** | Critical | Patched | Enforced cryptographic identity-to-address binding in `verifyIdentityMatchesAddress()` (`wallet-challenge.ts`); restricted `findMerchantByWallet()` to `authWalletAddress` only (`merchant-session.ts`). |
| **C-2** | Critical | Patched | Added `PROCESSING` status to `PayoutStatus`, atomic `WAITING -> PROCESSING` claim, `BigInt` available-balance enforcement on create + execute, `parse_invoice` amount/UDT script validation, and pure decimal string CSV parsing (`payouts/server.ts`, `api/payouts/**`). |
| **C-3** | Critical | Patched | Expanded `isPrivateOrReservedIp()` IPv4/IPv6 blocklist, added DNS-rebinding-safe `undici.Agent` connect lookup, enforced fetch-time `assertSafeWebhookUrl()` on `customFnnRpcUrl`, and set `redirect: "error"` on all Fiber RPC and webhook fetches (`webhooks.ts`, `fiber/client.ts`, `test-webhook/route.ts`). |
| **H-1** | High | Patched | Restricted `wallet-pay` relay strictly to `isDemoOrder && isTestnetOrDevnet && CARTLY_ALLOW_TESTNET_RELAY === "true"` with a 1,000-unit cap; fail closed with `503` when `DEMO_BUYER_FNN_RPC_URL` is unset before claiming `paymentAttemptKey`. |
| **H-2** | High | Patched | Required valid buyer `downloadToken` or authenticated owning merchant session on `POST /api/orders/[orderId]/mint-spore`, added atomic `sporeTxHash: "PENDING"` lock (reset on error), and sanitized error responses. |
| **H-3** | High | Patched | Rate-limited `POST /api/checkout/[slug]/recover`, stopped rotating `downloadTokenHash` or returning order secrets, and switched to uniform `200` + emailed receipt link. |
| **H-4** | High | Patched | Enforced `merchant.emailVerified` inside `requireAuthenticatedMerchant()` (exempting wallet-authenticated accounts) with structured `AuthError` (`401`/`403`) handling across protected API routes. |
| **H-5** | High | Patched | Always require cryptographic signature + single-use nonce in `POST /api/auth/wallet` (including `bindToCurrent`); check both `walletAddress` and `authWalletAddress` in `PATCH /api/settings`; store email updates in `pendingEmail` and commit only upon `/api/auth/verify-email`. |
| **H-6** | High | Deferred (lockfile sync) | Transitive `ws`/`zod` vulnerabilities originate inside `@ckb-ccc/connector-react`; run `npm audit fix` locally before deployment to update devDependencies (`tsx`, `vitest`, `postcss`) in lockstep with `package-lock.json` without breaking CI `npm ci`. |
| **M-1** | Medium | Patched | Added `src/lib/rate-limit.ts` (`checkRateLimit`, trusted proxy `getTrustedClientIp`, master-keyed `hashTrustedIp`) across auth, recovery, checkout, and faucet routes. |
| **M-2** | Medium | Patched | Added `model WalletNonce` in Prisma and atomic `consumeSignedWalletNonce()` to block 5-minute signature replays; added optional `origin` binding in wallet challenge messages. |
| **M-3** | Medium | Patched | `verifyBuyerDownloadToken()` now fails closed (`false`) when `expectedHash` or `token` is missing. |
| **M-4** | Medium | Patched | Added non-blocking async `hashPasswordAsync`, `verifyPasswordAsync`, and `runDummyPasswordCheck` in `password.ts` and wired them into login, signup, and reset-password routes. |
| **M-5** | Medium | Patched | Redacted `buyerName`/`buyerEmail` on demo-merchant responses in `statements`, `notifications`, `dashboard/orders`, and `dashboard/server-data`. |
| **M-6** | Medium | Patched | Forced `type: "application/octet-stream"` for decrypted Blob downloads in `hosted-checkout.tsx`. |
| **M-7** | Medium | Patched | Stripped `encryptedFek`/`encryptedBlobKey` from `PATCH /api/products/[id]` responses and sanitized raw internal errors across `products`, `mint-spore`, `faucet/cusd`, `demo-wallet/pay`, and `payouts/[id]/execute`. |
| **M-8** | Medium | Patched | Hardened `deploy/Dockerfile` (`USER node`, no `--accept-data-loss`), bound `docker-compose.vps.yml` to `127.0.0.1`, randomized `POSTGRES_PASSWORD` + `chmod 600 .env` in `lightsail-setup.sh`, removed shell interpolation/CLI password args in `lightsail-fnn-setup.sh`, and removed unconditional `Upgrade` headers in `nginx-cartly.incepture.dev.conf`. |
| **M-9** | Medium | Patched | Replaced stale `UNAUTHORIZED_MERCHANT` / dead `!merchant` checks with `isAuthError()` (`401`/`403`) across payouts, settings, products, and e2ee-vault routes. |
| **L-1** | Low | Patched | Added magic-byte image signature verification (`detectImageExtensionFromBytes`) in `product-images.ts` and validated schema/payloads before writing files to disk in `POST /api/products` and `PATCH /api/products/[id]`. |
| **L-2** | Low | Patched | Guarded `upsertZeroKnowledgeDemoProduct` in `demo-seed.ts` to skip modifying any product owned by a non-demo merchant. |
| **L-3** | Low | Patched | Replaced wildcard `postMessage(..., "*")` with `window.location.origin` in `hosted-checkout.tsx`. |
| **L-4** | Low | Patched | Explicitly set `{ authTagLength: 16 }` on AES-256-GCM `createDecipheriv` calls in `faucet/cusd.ts` and `scripts/issue-testnet-xudt.ts`. |
| **L-5** | Low | Patched | Added `permissions: contents: read` and pinned `actions/checkout` and `actions/setup-node` to immutable commit SHAs in `.github/workflows/ci.yml`. |
| **L-6** | Low | Patched | Fixed `PUT /api/settings/e2ee-vault` auth error handling (`401`/`403`) and kept empty-vault wipe protection intact. |
| **L-7** | Low | Patched | Added `lockHash` on `FaucetClaim` and deduplicated CUSD faucet claims by both address and CKB lock script hash (`resolvePudgeLockHash`). |

---

# Cartly Security Audit Round 2 Remediation Log (2026-12-18)

- **Audit Baseline:** `cartly@8b42486` (`cartly_security_audit_report_round2.md`, 18 findings: 0 Critical, 4 High, 7 Medium, 7 Low)
- **Remediation Branch:** `fix/security-audit-round2`
- **Verification:** `npm run db:validate`, `npm run db:generate`, `npm run typecheck`, `npm test` (31 files / 147 tests passing, including 24 new regression tests in `src/lib/__tests__/security-audit-round2.test.ts`), and production `next build` (0 errors, 0 `undici` warnings).

## Round 2 Summary by Finding

| ID | Severity | Status | Patch Summary |
|---|---|---|---|
| **R2-H1** | High | Patched | Replaced optional `undici` dispatcher with native `node:https` fail-closed `ssrfSafeFetch()` + `createSsrfSafeLookup()` in `src/lib/webhooks.ts`, wired across webhooks, `test-webhook`, and `FiberRpcClient` (`enforcePublicHttps`). Eliminated webpack `undici` warning. |
| **R2-H2** | High | Patched | Serialized `POST /api/payouts` and `POST /api/payouts/[id]/execute` per merchant with `pg_advisory_xact_lock` inside `db.$transaction`; kept `Inflight`/post-dispatch timeout payouts in `PROCESSING` (only `Success` -> `COMPLETED`, `Failed`/pre-dispatch -> `FAILED`); isolated `l1-transfer.ts` strictly to `MERCHANT_L1_*` keys (removed `CUSD_FAUCET_*` fallback) with `L1PreBroadcastError`. |
| **R2-H3** | High | Patched | Hardened `POST /api/demo-wallet/pay` with per-IP `checkRateLimit`, `CARTLY_ALLOW_TESTNET_RELAY === "true"` + testnet/devnet check, `MAX_RELAY_MINOR_UNITS` (1,000-unit) cap, order-scoped idempotency, and non-production simulated settlement guard. |
| **R2-H4** | High | Deferred (lockfile sync) | Transitive `ws`/`zod`/`postcss` vulnerabilities originate inside `@ckb-ccc/connector-react` and dev tooling (`vitest`/`tsx`). Added advisory `npm audit --omit=dev --audit-level=high || true` in CI; run `npm audit fix` locally in lockstep with `package-lock.json` when upgrading dependencies. |
| **R2-M1** | Medium | Patched | Added `checkRateLimit` to `PATCH /api/settings` email changes (and skipped re-sending when `candidate === merchant.pendingEmail`), `POST /api/settings/test-webhook`, `POST /api/payouts`, `POST /api/payouts/[id]/execute`, `POST /api/demo/seed`, and `GET /api/fiber/health`. |
| **R2-M2** | Medium | Patched | Added oldest-entry eviction cap (`MAX_RATE_LIMIT_BUCKETS = 10,000`) and gated `cf-connecting-ip` behind `TRUST_CF_CONNECTING_IP === "true"` in `src/lib/rate-limit.ts`; keyed per-account login throttling by `(clientIp, email)` with a higher global email ceiling in `src/app/api/auth/login/route.ts`. |
| **R2-M3** | Medium | Patched | Removed `?token=` query-parameter extraction from `extractDownloadTokenFromRequest()` (`download-token.ts`) and stripped `downloadToken` before `localStorage.setItem` in `hosted-checkout.tsx` (relying on the `HttpOnly` cookie for reloads). |
| **R2-M4** | Medium | Patched | Added `Origin: ${window.location.origin}` to CCC and EVM wallet challenges in `wallet-connect-modal.tsx`, and enforced line-anchored `expectedOrigin` verification in `wallet-challenge.ts` and `POST /api/auth/wallet`. |
| **R2-M5** | Medium | Patched | Made token consumption atomic via `db.merchant.updateMany` (`claimed.count === 1`) in `reset-password` and `verify-email`, and incremented `sessionVersion` when `verify-email` commits a `pendingEmail` change. |
| **R2-M6** | Medium | Patched | Scoped `idempotencyKey` lookup to `product.id` (`409` on mismatch) in `checkout/[slug]/orders`, scoped `paymentAttemptKey` lookup to `orderId` (`409` on mismatch) in `wallet-pay` and `demo-wallet/pay`, and replaced `Math.random()` fallback in `makeClientKey` with `crypto.getRandomValues`. |
| **R2-M7** | Medium | Patched | Required `${POSTGRES_PASSWORD:?POSTGRES_PASSWORD is required}` in `deploy/docker-compose.vps.yml`, switched `deploy/nginx-cartly.incepture.dev.conf` to `proxy_set_header Host $server_name;` (resolving the remaining Semgrep finding), and switched `deploy/lightsail-fnn-setup.sh` to `--env-file "${FNN_DIR}/.fnn.env"`. |
| **R2-L1** | Low | Patched | Added NIP-19 `npub1...` Bech32 decoding (`decodeNpubToHex`) in `wallet-challenge.ts` for `NostrEvent` identity verification. |
| **R2-L2** | Low | Patched | Blocked wallet binding (`403`) on unverified email/password accounts in `POST /api/auth/wallet`. |
| **R2-L3** | Low | Patched | Equalized `verifyPasswordAsync` timing for non-`scrypt:` (wallet-only/demo) hashes by running `runDummyPasswordCheck(password)`. |
| **R2-L4** | Low | Patched | Gated `/api/fiber/health` node details strictly behind constant-time `x-cartly-health-secret` (`CARTLY_HEALTH_SECRET`) and sanitized probe error messages. |
| **R2-L5** | Low | Patched | Guarded `initialSpore` in `src/app/receipt/[orderId]/page.tsx` with `order.sporeTxHash !== "PENDING" && order.sporeId`. |
| **R2-L6** | Low | Patched | Restricted `CARTLY_ALLOW_SIMULATED_SETTLEMENT` in `orders/[orderId]/status` and `demo-wallet/pay` to `NODE_ENV !== "production"` and non-mainnet (`FIBER_CURRENCY !== "Fibb"`). |
| **R2-L7** | Low | Patched | Upgraded `FaucetClaim` `@@index([asset, lockHash])` to `@@unique([asset, lockHash])` in `prisma/schema.prisma` and added an advisory `npm audit` step to `.github/workflows/ci.yml`. |

---

# Cartly Security Audit Round 3 Remediation Log (2026-12-18)

- **Audit Baseline:** `cartly@e52e5f7` (`cartly_security_audit_report_round3.md`, 11 findings: 0 Critical, 1 High [deps only], 3 Medium, 7 Low; 0 Semgrep findings)
- **Remediation Branch:** `fix/security-audit-round3`
- **Verification:** `npm run typecheck`, `npm test` (32 files / 156 tests passing, including 9 new regression tests in `src/lib/__tests__/security-audit-round3.test.ts`), and production `next build` (0 errors, 0 warnings). Zero Prisma schema changes.

## Round 3 Summary by Finding

| ID | Severity | Status | Patch Summary |
|---|---|---|---|
| **R3-H1** | High | Deferred (lockfile/upstream) | Transitive `ws`/`zod`/`postcss` + dev `vitest`/`tsx` advisories; apply targeted `ws` override locally in lockstep with `package-lock.json` and track `@ckb-ccc/connector-react` upstream. |
| **R3-M1** | Medium | Patched | Added total wall-clock timer (`wallTimer`) and `agent: false` to `ssrfSafeFetch()` in `src/lib/webhooks.ts` to prevent Slowloris trickle attacks and shared keep-alive socket exhaustion. |
| **R3-M2** | Medium | Patched | Partitioned `src/lib/rate-limit.ts` by namespace (`MAX_BUCKETS_PER_NAMESPACE = 2,000`, `MAX_RATE_LIMIT_BUCKETS = 10,000`) and throttled `pruneExpired` to 30s intervals so single-namespace floods cannot evict unrelated IP/payout buckets or cause O(N) scans. |
| **R3-M3** | Medium | Patched | Added `deleteEncryptedBlob()` and `deleteProductImage()` in `src/lib/storage.ts`, wired per-merchant rate limits + `MAX_PRODUCTS_PER_MERCHANT = 100` quota + rollback orphan cleanup in `POST /api/products`, and added rate limit + removed/orphan image deletion in `PATCH /api/products/[id]`. |
| **R3-L1** | Low | Patched | Rejected missing `lockHash` (`400`) and mapped Prisma `P2002` to `429` in `POST /api/faucet/cusd`. |
| **R3-L2** | Low | Patched | Wrapped `ccc.Address.fromString` and `ccc.Script.fromKnownScript` in `L1PreBroadcastError` in `src/lib/payouts/l1-transfer.ts` so pre-broadcast RPC errors cleanly mark payouts `FAILED` instead of stranding in `PROCESSING`. |
| **R3-L3** | Low | Patched (script) | Replaced `docker exec -e` secrets in `deploy/lightsail-fnn-setup.sh` with a temporary `chmod 600` `--env-file` removed immediately after execution. (Dockerfile standalone migration deferred post-deadline.) |
| **R3-L4** | Low | Deferred (post-deadline) | Nonce-based CSP middleware deferred to avoid breaking Next.js/CCC inline hydration right before hackathon deadline. |
| **R3-L5** | Low | Deferred (post-deadline) | Interactive E2EE vault re-signing flow deferred post-deadline; empty-vault wipe protection and auth checks remain active. |
| **R3-L6** | Low | Patched | Tightened `Address:` verification in `verifyEvmWalletSignature` and `verifyCccWalletSignature` (auth flows) to case-insensitive exact-line matching (`hasExactLineCaseInsensitive`). |
| **R3-L7** | Low | Patched | Added `AbortSignal.timeout(10_000)` to Resend `fetch` in `src/lib/email.ts`, added per-IP rate limit + 30s treasury TTL cache to `GET /api/faucet/cusd`, mapped `P2002` to `409` in `POST /api/auth/verify-email`, and added a general per-merchant rate limit to `PATCH /api/settings`. |
