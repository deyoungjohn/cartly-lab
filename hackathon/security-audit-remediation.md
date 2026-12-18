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
