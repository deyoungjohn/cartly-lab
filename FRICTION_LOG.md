# FRICTION_LOG.md — Bugs, Wrong Assumptions & Fixes

Log every bug, wrong assumption, Fiber RPC quirk, or environment issue here with its root cause and verified fix so future agents never repeat it.

---

## Entry Template
```markdown
### F-XXX — <Short Title> (YYYY-MM-DD)
- **Area:** <Fiber RPC | Crypto | DB | UI | CI | Cloud-Mode | Product>
- **Symptom / Wrong Assumption:** ...
- **Root Cause:** ...
- **Fix / Rule Added:** ...
```

---

## Logged Friction

### F-001 — Wrong Product Assumption: "Optional Digital Attachment" vs. Mandatory Type Gate (2026-12-04)
- **Area:** Product / Schema
- **Symptom / Wrong Assumption:** Initial draft proposed an optional `is_digital` file attachment toggle on any product.
- **Root Cause:** Misaligned with the core UX and Fiber rail split—digital vs. physical fulfillment uses fundamentally different Fiber mechanisms (preimage-as-decryption-key vs. standard checkout + shipping/inventory).
- **Fix / Rule Added:** Replaced `is_digital` with a required `ProductType` enum (`DIGITAL` | `PHYSICAL`) chosen as Step 1 before product creation; documented in `blueprint.md`, `ORCHESTRATOR.md` (ADR-001), and `AGENTS.md` (Rule 7).

### F-002 — Attached `deyoungjohn/cartly` Returned HTML Instead of Archive (2026-12-05)
- **Area:** Cloud-Mode / Git
- **Symptom / Wrong Assumption:** Inspecting the attached `cartly` file failed `git status` (`Not a directory`) and `file` reported an HTML document.
- **Root Cause:** `deyoungjohn/cartly` is a brand-new empty GitHub repository with 0 commits (`git ls-remote` returns empty), so GitHub served the repository HTML page instead of a zipball.
- **Fix / Rule Added:** Treat `deyoungjohn/cartly` as an empty bootstrap target; export Phase 0 as a full `main` bundle (`cartly-phase0-bootstrap.bundle.zip`) per `cloud_mode.md` Step A so `apply-cartly-bundles.sh` bootstraps `origin/main` cleanly.

### F-003 — Attached `deyoungjohn/cartly-lab` Is a Zipball Without `.git` History (2026-12-05)
- **Area:** Cloud-Mode / Git
- **Symptom / Wrong Assumption:** `cartly-lab` arrived as a GitHub zipball (`cartly-lab-e9fafec77f54027cbade3d226807636ed3271f72/`) containing only `blueprint.md` and no `.git` metadata.
- **Root Cause:** GitHub archive downloads strip `.git`; creating a synthetic git root commit in the sandbox would cause `git merge` in WSL to fail with `refusing to merge unrelated histories` against commit `e9fafec7`.
- **Fix / Rule Added:** Package initial `cartly-lab` workspace files as a plain zip (`cartly-lab-setup.zip`) to extract directly into the user's local `cartly-lab` checkout and commit on top of `e9fafec7`. Once the user's repo has a shared base (or via bundle workflow), use incremental bundles normally.


### F-004 — Node 18 Missing `globalThis.crypto` in Vitest / `tsx` (2026-12-05)
- **Area:** Crypto / CI / Test Environment
- **Symptom / Wrong Assumption:** `browser.ts` (`globalThis.crypto.subtle`) threw `TypeError: Cannot read properties of undefined (reading 'subtle')` under Node 18.20.4 in Vitest.
- **Root Cause:** Node 18 exposes Web Crypto via `node:crypto`'s `webcrypto` rather than auto-populating `globalThis.crypto` (which became default in Node 19+). Importing `node:crypto` inside `browser.ts` would break Next.js client bundling.
- **Fix / Rule Added:** Kept `src/lib/crypto/browser.ts` 100% pure Web Crypto and added `src/test/setup-webcrypto.ts` (wired via `vitest.config.ts`) plus a 2-line `webcrypto` guard in `scripts/spike-fiber-crypto.ts`.


### F-005 — Forgot to Ship Updated `cartly-lab` Docs Alongside Phase 1 Code Bundle (2026-12-05)
- **Area:** Cloud-Mode / Discipline
- **Symptom / Wrong Assumption:** Updated `MEMORY.md` and `FRICTION_LOG.md` in the sandbox during Phase 1, but only attached `cartly-phase1-fiber-crypto.bundle.zip` without exporting the `cartly-lab` update.
- **Root Cause:** Skipped `cloud_mode.md` Step A.6 for `<project>-lab` because `cartly-lab` is private and not cloned with `.git` history in the sandbox.
- **Fix / Rule Added:** Never ship a `cartly` phase bundle without also exporting and attaching the updated `cartly-lab` docs (`MEMORY.md`, `FRICTION_LOG.md`, `BUILD_PLAN.md`, `ORCHESTRATOR.md`) in the exact same turn.


### F-006 — Headless Chromium Blocked `127.0.0.1` / `localhost` in Sandbox (`ERR_BLOCKED_BY_ADMINISTRATOR`) (2026-12-05)
- **Area:** UI / Headless Visual Verification
- **Symptom / Wrong Assumption:** `playwright-core` launching `/usr/bin/chromium` failed `page.goto("http://localhost:3000/...")` with `net::ERR_BLOCKED_BY_ADMINISTRATOR` (and latest `playwright-core` required Node 20 while sandbox runs Node 18.20.4).
- **Root Cause:** System Chromium policy blocks direct localhost navigation inside the sandbox, and Node 18 requires `playwright-core@1.49.1`.
- **Fix / Rule Added:** Pinned `playwright-core@1.49.1` in `/tmp/pw-runner`, fetched SSR HTML from local `next start` via Node `fetch`, loaded it with `page.setContent`, and injected the compiled `.next/static/css/*.css` via `page.addStyleTag` to render pixel-accurate Dark and Light screenshots in ~6 seconds.


### F-007 — `deploy/Dockerfile` Copied Non-Existent `public/` Directory (2026-12-05)
- **Area:** Deployment / Docker
- **Symptom / Wrong Assumption:** `deploy/Dockerfile` included `COPY --from=builder /app/public ./public`, which fails `docker build` when no `public/` directory exists in git.
- **Root Cause:** Phase 5 (`public/embed.js`) was dropped per ADR-009, leaving `public/` absent.
- **Fix / Rule Added:** Added `public/.gitkeep`, set `NODE_OPTIONS="--max-old-space-size=1536"` for 4GB Lightsail RAM safety, ran `npx prisma db push --skip-generate` in container entrypoint, and added `deploy/lightsail-setup.sh`.

### F-008 — Stable++ Pudge Testnet RUSD Faucet, Swap & Mint Aggregator Stalled (2026-12-07)
- **Symptom:** All 3 self-serve ways to obtain Pudge testnet RUSD failed on `testnet0815.stablepp.xyz`:
  1. **Claim 20 RUSD faucet:** `TransactionFailedToVerify: Script(TransactionScriptError { source: Inputs[0].Type, cause: ValidationFailure: error code 26 })` (faucet hot-wallet cell depleted/invalid).
  2. **Swap RUSD:** External testnet swap page down.
  3. **Mint RUSD against CKB / BTC collateral:** CKB vault stuck in Recovery Mode (`Price Alert`); BTC vault (`346.6%` CR) confirmed intent (`0x5d…f01f`) but stalled indefinitely on `Aggregator executing — High Network Traffic` (`Queue 7/40`).
- **Workaround / Decision:** Switched Cartly's live `/demo` store (`10.00 CKB` digital / `25.00 CKB` physical) and default product asset to **CKB** so every checkout settles 100% live over our funded `ChannelReady` Pudge Fiber CKB channel (`0xca8677b18383...`). Kept RUSD UDT support intact and requested testnet RUSD from DevRel in Build on CKB Telegram.

### F-009 — JoyID Testnet Blocks Supported Windows 11 22H2+ / Chrome 157 Environment Despite Passing Checks (2026-12-12)
- **Area:** Ecosystem / Wallet UX (JoyID + CCC)
- **Symptom / Wrong Assumption:** Opening JoyID Passkey (`testnet.joyid.dev`) from Cartly's CCC wallet connector on a regular, non-Incognito Google Chrome 157 profile signed into a Google Account on Windows 11 22H2+ with Windows Hello enabled displays a blocking modal: `"JoyID is not supported in current environment"`, showing green checkmarks for both `Windows 11 22H2+` and `Chrome 157`, while telling the user `"Please use Google Chrome 130 or later, and sync Chrome with Google Account."`
- **Root Cause:** JoyID's client-side environment gate falsely rejects newer Chrome builds (Chrome 157) / Windows 11 synced profiles even when both OS and browser version checks pass.
- **Fix / Rule Added:** Keep multi-wallet fallback first-class in Cartly's CCC Connect Wallet modal (`CKB & Fiber` tab with JoyID + Khie alongside `EVM & Other` tab with Rabby, MetaMask, OKX, UniSat, etc., all mapped via CCC to valid `ckt1...` addresses) so merchants and buyers are never blocked by JoyID's false-positive environment check. Documented as a concrete Nervos ecosystem DX friction finding for the hackathon submission.
