Used MCP tool: chrome-devtools/list_pages
Used MCP tool: chrome-devtools/list_console_messages
Used MCP tool: chrome-devtools/list_console_messages
Analyzed route.ts:L1-235
Analyzed settings-view.tsx:L1-486
Used MCP tool: chrome-devtools/navigate_page
Used MCP tool: chrome-devtools/navigate_page
Used MCP tool: chrome-devtools/take_snapshot
Used MCP tool: chrome-devtools/take_snapshot
Analyzed demo-store-view.tsx:L1-183
Analyzed server-data.ts:L1-120
Used MCP tool: chrome-devtools/navigate_page
Used MCP tool: chrome-devtools/navigate_page
Analyzed hosted-checkout.tsx:L801-1193
Analyzed demo-seed.ts:L1-152
Used MCP tool: chrome-devtools/take_snapshot
Used MCP tool: chrome-devtools/take_snapshot
Used MCP tool: chrome-devtools/click
Analyzed fill.json:L1
Analyzed page.tsx:L1-226
Used MCP tool: chrome-devtools/navigate_page
Used MCP tool: chrome-devtools/navigate_page
Used MCP tool: chrome-devtools/take_snapshot
Analyzed next.config.ts:L1-36
Analyzed route.ts:L1-81
Analyzed wallet-connect-modal.tsx:L1-499
Used MCP tool: chrome-devtools/list_network_requests
Used MCP tool: chrome-devtools/click
Analyzed output.txt:L1-120
Analyzed output.txt:L121-180
Used MCP tool: chrome-devtools/navigate_page
Used MCP tool: chrome-devtools/take_snapshot
Used MCP tool: chrome-devtools/fill
Used MCP tool: chrome-devtools/fill
Used MCP tool: chrome-devtools/fill
Used MCP tool: chrome-devtools/fill
Used MCP tool: chrome-devtools/fill
Used MCP tool: chrome-devtools/click
Used MCP tool: chrome-devtools/take_snapshot
Analyzed slug.ts:L1-103
Analyzed route.ts:L1-246
Analyzed webhooks.ts:L1-236
Used MCP tool: chrome-devtools/click
Used MCP tool: chrome-devtools/take_snapshot
Searched "Fiber Network" Nervos "hold invoice" OR "cross-chain" OR "Lightning" OR "wasm" OR "JoyID" OR "CCC" OR "RGB++" OR "Spore"

Here is a brutally honest, engineering + VC-grade review of **Cartly** based on walking through `https://cartly.incepture.dev` in Chrome, reading the full repository (`deyoungjohn/cartly`), and grading it against the official criteria of the **Show Me the Use Case: Fiber Network Product Hackathon** (`talk.nervos.org/t/11371`).

---

### The Bottom Line: Can Cartly Win #1?

**As it stands today: No — it’s a Top 5 / Commendation contender, NOT a #1 winner.**

Here is why:
1. **The good news first:** Unlike 80% of hackathon submissions that fake everything, **Cartly actually runs two real `nervos/fiber:0.10.1` Pudge testnet nodes** (`cartly-fnn-merchant` and `cartly-fnn-buyer`), generates real `fibt...` invoices, settles real off-chain Fiber payments (`25.00 CKB` settled live in ~1 second during our test), attaches `custom_records` (`0x3e9`–`0x3eb`) to the payment onion, and has a genuinely clever **2-of-2 zero-knowledge E2EE digital delivery** idea (client-side AES-256-GCM + URL `#fragment` key + Fiber HTLC preimage). The codebase also shows real engineering discipline (SSRF-hardened webhooks, idempotency locks, atomic stock decrement, 17 Vitest suites).
2. **The brutal truth:** Several of Cartly’s biggest headline claims are **architecturally untrue, half-wired, or broken in production**. A technical judge from the CKB/Fiber team or a VC judge from BRI/MDI Ventures will poke at the exact seams below and immediately downgrade it from #1 to 3rd–5th place.

---

### Claim-by-Claim Verification (Marketing vs. Code & Live Chrome)

| Claim on `cartly.incepture.dev` | Verdict | Evidence from Code & Live Chrome |
| :--- | :--- | :--- |
| **Live Nervos Fiber Network settlement (`<1s`)** | **VERIFIED** | `/api/fiber/health` reports both Pudge testnet nodes online. Live checkout on `/pay/heavyweight-studio-tee` generated a genuine `fibt25000000001...` invoice and settled over Fiber. |
| **"0% Platform Custody" / "Non-Custodial Fiber Settlement — funds flow directly to your node"** | **FALSE** | Every merchant shares **one global server-side FNN node** (`MERCHANT_FNN_RPC_URL` in [orders/route.ts](file:///home/dell/.gemini/antigravity/brain/66095589-90f0-4974-8adc-3e4e90b0be21/scratch/cartly/src/app/api/checkout/%5Bslug%5D/orders/route.ts#L171-L182)). `Merchant.walletAddress` and `Merchant.fiberNodePubkey` are saved to Postgres and **never used to issue invoices or route payouts**. Cartly is 100% custodial today. |
| **"Zero-Knowledge E2EE — we never see your files; `#key` + Fiber HTLC"** | **PARTIALLY TRUE (with a major UX trap)** | The crypto in [browser.ts](file:///home/dell/.gemini/antigravity/brain/66095589-90f0-4974-8adc-3e4e90b0be21/scratch/cartly/src/lib/crypto/browser.ts#L137-L187) is mathematically sound for **newly created** digital products (`serverShare = FEK XOR SHA-256("cartly-e2ee-v2:" || linkKey)`). **However:** (1) the flagship demo item (`/pay/sea-fintech-ui-kit`) uses legacy server-side encryption ([demo-seed.ts](file:///home/dell/.gemini/antigravity/brain/66095589-90f0-4974-8adc-3e4e90b0be21/scratch/cartly/src/lib/demo-seed.ts#L72)) and decrypts with **no `#` fragment**; (2) for real E2EE products, the merchant’s `#linkKey` is stored **only in `window.localStorage`** (`cartly:e2ee:keys:v1`)—clear browser cache or switch laptops and the merchant permanently loses their own product link key; (3) the server stores `encryptedPreimage` and sends the preimage back over HTTPS in `/api/orders/[orderId]/status` rather than the buyer deriving it from their own Fiber wallet. |
| **"RUSD & CKB channels on Nervos Fiber"** | **MISLEADING** | RUSD is promoted across the landing page, `/demo`, and `/app/settings`, but `.env.example` leaves `FIBER_RUSD_UDT_TYPE_SCRIPT_JSON=""`, the VPS setup script only opens a CKB channel, and `/app/products/new` only lets merchants pick **CKB** (RUSD is unavailable). |
| **"Connect Wallet & Pay (MetaMask, OKX, Rabby — EIP-191 settled live on Fiber)"** | **SMOKE & MIRRORS** | Look at [wallet-pay/route.ts](file:///home/dell/.gemini/antigravity/brain/66095589-90f0-4974-8adc-3e4e90b0be21/scratch/cartly/src/app/api/checkout/%5Bslug%5D/wallet-pay/route.ts#L109-L192): the buyer signs a free off-chain EVM text message (`personal_sign`), **zero funds leave the buyer's EVM wallet**, and Cartly pays the invoice using its own `DEMO_BUYER_FNN_RPC_URL`. Worse, lines 125–134 hard-block every non-demo merchant with HTTP `403` (`Platform Fiber relay is restricted to demo store orders`). |
| **"Refunds & Payouts — Money only ever leaves from your own Fiber node"** | **COMPLETELY MOCKED** | [payouts-view.tsx](file:///home/dell/.gemini/antigravity/brain/66095589-90f0-4974-8adc-3e4e90b0be21/scratch/cartly/src/components/dashboard/payouts-view.tsx#L30-L68) only appends parsed CSV lines to React `useState`. No API route, no DB table, no Fiber RPC call, no refund flow. Refresh the page and everything disappears. |
| **Crash-safe checkout & digital unlock** | **BROKEN BY A LIVE BUG** | In Chrome on `/pay/sea-fintech-ui-kit`, resuming a paid session got **permanently trapped** on `"HTLC preimage revealed — unlocking file…"` while hammering `GET /api/orders/.../status` every 1.5s. Root cause in [hosted-checkout.tsx](file:///home/dell/.gemini/antigravity/brain/66095589-90f0-4974-8adc-3e4e90b0be21/scratch/cartly/src/components/checkout/hosted-checkout.tsx#L302-L386): `stage === "unlocking"` is not excluded from the 1.5s polling loop, so each poll sees `PAID`, calls `setStage("unlocking")` again, and `runDigitalUnlock` early-returns because `unlockStarted.current === true`. |

---

### Live Production Bugs & Polish Gaps Found in Chrome

These are the exact things a judge will hit in their first 3 minutes:
1. **CKB Misrepresented as USD (`$20.00` for `20 CKB`):** In [server-data.ts](file:///home/dell/.gemini/antigravity/brain/66095589-90f0-4974-8adc-3e4e90b0be21/scratch/cartly/src/lib/dashboard/server-data.ts#L54-L57), `revenueUsd` literally sums `Number(o.amountDisplay)` regardless of asset and formats it with `$`. On `/app/overview`, two `10.00 CKB` sales (~$0.10 total) display as **`$20.00`**.
2. **Dead Dashboard Charts:** On `/app/overview`, `Daily rhythm` says `"0 completed sales in the last 52 weeks"`, `Revenue by Fiber asset` says `"0 assets · No sales in the last 30 days"`, and the line/bar charts are empty with hardcoded x-axis labels stopping at `Dec 5`—even with live settled sales right below them. `server-data.ts` spreads `...fallback` and never computes chart series.
3. **Broken Node Status in `/app/settings`:** Because `/api/fiber/health` redacts `version` and `channelCount` for demo sessions, [settings-view.tsx](file:///home/dell/.gemini/antigravity/brain/66095589-90f0-4974-8adc-3e4e90b0be21/scratch/cartly/src/components/dashboard/settings-view.tsx#L221-L224) renders **`Online · v · 0 active channels`** for both nodes. A judge checking Settings thinks your Fiber channels aren't even open.
4. **Public PII Leak in Demo Workspace:** `GET /api/settings` is unauthenticated in demo mode and publicly exposes the `Transactional emails` table—showing real personal Gmail addresses of past test buyers (`stanislauz363@gmail.com`).
5. **Landing Page Stubs & Docs Gap:**
   - The 6 tabs in the `Merchant Suite` showcase only change the title text; the 3 cards underneath never change.
   - `README.md` is **22 lines** with zero architecture diagram, zero Fiber explanation, and zero GTM/setup docs—and `/docs` returns `404`. Remember: **Documentation quality** is an explicit judging criterion.
   - `next.config.ts` sets `script-src 'self' 'unsafe-inline'` (no `'wasm-unsafe-eval'`), which throws CSP `WebAssembly.instantiate()` errors in Chrome when wallet extensions inject WASM (and will block `fiber-wasm` if you add it).
   - Clicking `Mark shipped` in demo mode returns HTTP `401` silently with no UI feedback.

---

### VC & Hackathon Judging Breakdown

The hackathon explicitly states: *"We’re asking developers to think like entrepreneurs... advisors from MDI Venture and BRI Venture... Relevance to Fiber Network and CKB, Technical soundness, Market viability, Documentation quality."*

- **Product-Market Fit Critique (VC lens):** "Gumroad/Lemon Squeezy on crypto" is a crowded graveyard unless you answer **why Fiber is strictly required instead of Stripe, QRIS (Indonesia), or USDC on Base/Solana.** Right now, your strongest wedge is **Zero-Knowledge Pay-to-Decrypt** (sell high-value digital goods, research, datasets, leaks, AI prompts, indie software where the platform *cannot* censor, inspect, or leak the file, and settlement is atomic via HTLC). That is a genuinely differentiated primitive—lean 10x harder into *that* instead of generic t-shirt e-commerce.
- **CKB / Fiber Relevance Critique (Sponsor lens):** Look at [package.json](file:///home/dell/.gemini/antigravity/brain/66095589-90f0-4974-8adc-3e4e90b0be21/scratch/cartly/package.json#L18-L26): **there is zero Nervos/CKB SDK in the entire repo**—only `viem` (Ethereum!). Merchant sign-in and buyer checkout only support **MetaMask/EVM**, forcing CKB users to "sign up with email first." For a Nervos hackathon, making CKB-native users second-class citizens behind MetaMask is a massive unforced error.

---

### Sponsor Technologies That Would Take Cartly to #1

If you want to actually win **$6,500 (1st Place)** and impress Nervos DevRel + BRI/MDI Ventures, integrate these sponsor-native primitives:

1. **CCC (`@ckb-ccc/connector-react`) + JoyID Passkey Wallet (Highest ROI — Do This First)**
   - Replace the awkward MetaMask-only `Wallet Direct` modal with **CCC**, which natively supports **JoyID (FaceID/TouchID passkey wallet — zero seed phrases, zero extensions)** alongside MetaMask, OKX, and UniSat.
   - *Why VCs & Nervos love it:* The hackathon explicitly emphasizes onboarding non-crypto users. A buyer or Indonesian SME merchant onboarding with FaceID via JoyID in 5 seconds is a night-and-day UX upgrade over "install MetaMask and paste a `ckt1...` address."

2. **Real RUSD (RGB++ / xUDT Stablecoin) Channel + Settlement**
   - Merchants don't want to price t-shirts or UI kits in volatile CKB. Actually fund and open an **RUSD (xUDT) Fiber channel** between your two Pudge nodes, populate `FIBER_RUSD_UDT_TYPE_SCRIPT_JSON`, and enable RUSD in `/app/products/new`.
   - *Why it wins:* Multi-asset stablecoin payment channels are Fiber’s #1 technical advantage over Bitcoin Lightning. Showing real sub-second **RUSD** settlement proves you're using Fiber for what only Fiber can do.

3. **Real Non-Custodial Merchant Routing (Bring-Your-Own-FNN or Automated Forwarding)**
   - Stop claiming "0% platform custody" while running one shared node. Either:
     - Let merchants plug in their own Fiber node RPC / Biscuit token (or run a `fiber-wasm` light node in-browser) to issue invoices directly, **or**
     - Use Fiber's **HTLC forwarding / automated payout settlement** to route incoming payments to the merchant's `fiberNodePubkey` and actually wire up `/app/payouts` to real `send_payment` RPC calls (with an honest disclosure in the UI/docs of what's LSP-routed vs. self-hosted).

4. **Fiber Hold Invoices for Physical Goods Escrow (Huge Differentiation)**
   - Right now, physical goods are just "pay and hope the merchant ships." Using **Fiber Hold Invoices** (or CKB L1 timelocked escrow fallback), the buyer’s RUSD is *locked* in the HTLC until tracking/delivery is confirmed or a dispute timeout expires. That turns Cartly’s physical rail from a generic form into a **trust-minimized commerce protocol**.

5. **Spore DOBs (On-Chain Digital Objects) for Verifiable Receipts / Licenses**
   - Currently, Cartly's "verifiable receipt" is a Postgres row rendered as HTML + a client-side PDF. If the Cartly server goes down, the receipt dies.
   - Minting an optional **Spore DOB** on CKB L1 (or anchoring the order's `paymentHash` + `fileSha256` commitment on-chain) gives buyers a permanent, wallet-held, transferable software license or proof-of-purchase—tying Fiber L2 directly back to CKB L1.

6. **Cross-Chain Bitcoin Lightning → Fiber Settlement (Killer Narrative)**
   - Fiber is protocol-compatible with Bitcoin Lightning for cross-network swaps. Even demonstrating or documenting a **pay with BTC Lightning → merchant receives RUSD on Fiber** flow (via HTLC hash-lock compatibility) immediately elevates Cartly's TAM from "CKB users" to "every Lightning wallet globally."

---

### Immediate Action Plan Before Submission (Prioritized)

1. **Fix the critical live bugs first (1–2 hours):**
   - Fix the `stage === "unlocking"` infinite polling trap in `hosted-checkout.tsx`.
   - Fix `$` USD formatting on CKB amounts and wire real data into the `/app/overview` & `/app/sales` charts.
   - Fix `/app/settings` showing `v · 0 active channels` and **stop exposing buyer emails** in the unauthenticated demo workspace.
   - Either wire `/app/payouts` to real Fiber `send_payment` RPC or remove the fake CSV form and label it honestly as Roadmap.
   - Make the demo digital product (`SEA Fintech UI Kit`) actually use the **Zero-Knowledge `#key` E2EE flow** so judges can inspect the `#` URL fragment and verify your core UVP live.
2. **Ship CCC + JoyID + real RUSD channel (1 day):** This alone flips "Relevance to Fiber & CKB" from a 5/10 to a 9.5/10.
3. **Be ruthlessly honest about custody & demo relay:** Judges *will* read your code (the rules explicitly require code review and disclosure of mocked/simulated parts). Rename "Connect Wallet & Pay" on demo items to clearly explain the testnet relay, and never claim "0% custody" unless funds actually hit the merchant's own node/address.
4. **Rewrite `README.md` into a VC + Technical Architecture Memo:** Include the system diagram (E2EE 2-of-2 key split + HTLC preimage flow), exact Fiber RPC calls used, what is live vs. simulated, target market (e.g., SEA creators/indie devs facing 5–10% cross-border fees & platform censorship), and GTM strategy.