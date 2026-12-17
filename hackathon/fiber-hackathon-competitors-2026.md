# Fiber Network Hackathon Competitor Study (Build on CKB — Dec 2026)

*Source: Live inspection of the **Build on CKB** Telegram group (288 members, Dec 5–16, 2026) & pinned messages.*
*Date: December 16, 2026*

## 1. Direct Competitors (Digital Goods & Payment Links on Fiber)

### 1. KagiDrop — by Tartuff (Closest Direct Competitor)

* **What it is:** Non-custodial atomic file escrow ("WeTransfer with instant payment settlement"). Users drop a PNG, JPEG, WebP, or ZIP, set a UDT price, and share one link.

* **Cryptography & Fiber Flow:** Ties AES-256-GCM decryption to a SHA-256 Fiber Hold Invoice via `HKDF-SHA256(K, #s)` with `#s=` kept in the browser URL fragment. Buyers verify an Ed25519 signed preview and settle across `Buyer fnn -> KagiDrop LSP -> Seller fnn` in <1s.

* **Infrastructure:** 3 `nervos/fiber:0.11.0-rc2` nodes on an **isolated private `ckb-devnet`** (`fibt` invoices) with a 1-click demo buyer wallet and LSP dashboard.

* **Links:** [Live App](https://kagidrop.duckdns.org/) | [LSP Dashboard](https://kagidrop.duckdns.org/dashboard) | [Demo Video (2:38)](https://youtu.be/j9bpLmKGljk) | [GitHub](https://github.com/Louzoufie/Kagidrop)

* **Community Feedback:** Aiman tested in \~5s with SHA-256 match; Prateek praised *"tying the decrypt key to the hold invoice is a really neat design"*. Testers were briefly confused by `Devnet` vs `fibt` invoice prefix labeling.

#### Where Cartly Clearly Beats KagiDrop

| Dimension | KagiDrop | Cartly | 
| ----- | ----- | ----- | 
| **Network** | Private isolated `ckb-devnet` | **Live Public Nervos Pudge Testnet** (`CKB`, `SUSD`, `CUSD`, `RUSD`) with clickable Nervos Explorer links | 
| **Product Scope** | Single-shot ephemeral file drop (PNG/JPEG/WebP/ZIP) | **Full Merchant SaaS:** multi-product storefront, 5-image galleries, custom slugs, pause/resume | 
| **Key Recovery** | Browser URL fragment only | **2-of-2 ZK E2EE** (`#linkKey` ⊕ Fiber preimage) **+ Wallet-Derived Encrypted Cloud Key Vault** (never lose keys across devices) | 
| **On-Chain Proof** | Payment hash only | **Optional Spore DOB On-Chain Receipt** + downloadable PDF receipt | 
| **Merchant Ops** | LSP dashboard only | **Sales analytics, CSV/PDF tax statements, HMAC webhooks, Resend emails, Direct L1 (`ckt1...`) + Fiber + Bulk CSV payouts** | 
| **Auth & Wallets** | Demo wallet | **Email + JoyID Passkey + CKB/EVM CCC Wallet** + optional BYO-FNN node | 

### 2. FiberTill — by Dez (`@0xmadirax`)

* **What it is:** A 30-second payment-link builder for small sellers settling on Fiber Network (`CKB` or `RUSD`).

* **Infrastructure:** Static GitHub Pages app. Originally stored links in `localStorage` (broke in fresh browsers), then switched to encoding product JSON into `?d=` URL parameters. Hosted demo **simulates payment** rather than settling live Fiber invoices.

* **Links:** [Live App](https://mohammad-modares.github.io/fiber-till/) | [Demo Video (78s)](https://youtu.be/kX6uppH3Qs8) | [GitHub](https://github.com/mohammad-modares/fiber-till) | [X Post](https://x.com/0xmadirax/status/2131744556232118574?a=3LFz3Xr_2Pn24p8atwM&s=19)

* **Where Cartly Wins:** Real PostgreSQL persistence, **true live Fiber settlement** (not simulated), **2-of-2 E2EE digital file delivery** (FiberTill has no file delivery), and full merchant accounting/payouts.

## 2. Adjacent Fiber Network Hackathon Projects (Other Verticals)

| Project | Builder | Use Case | Live Status / Community Notes | 
| ----- | ----- | ----- | ----- | 
| **Fibup** | Smilez (`@ebubedev`) | Hold-invoice checkout for airtime, electricity, cable TV, eSIMs & gift cards ("pay only when it delivers") | Shared via [X post](https://x.com/ebubedev/status/2133206866742161439?a=BtcBoM-sFd9SghVMAxA&s=20) on Dec 16; no chat feedback yet | 
| **Handed** | Meguru_jr II | Freelancer escrow links on Fiber (48h auto-release, 0.5% fee after 3 free) | [Live App](https://use-handed.vercel.app) | [GitHub](https://github.com/defiprince-bit/handed) — testers hit 500 timeout (`"The Handed node didn't answer in time"`) | 
| **Sesen** | Aiman | Per-minute micro-task payouts (2 CKB hold invoice → \~521ms settle) | [Live App](https://sesen.sasateguh.com) — smooth live payouts verified by Sanchay & Prateek | 
| **Two Cents** | Sanchay | Paid cold-eye app testing micro-bounties over Fiber (463ms payouts) | [Live App](https://two-cents.duckdns.org/) — live payouts working | 
| **Kirim** | Swift Bot Labs | HK\$ → village shop cash-pickup remittance over Fiber | [Sender](https://kirim.swiftbotlab.workers.dev/send/) | [Agent](https://kirim.swiftbotlab.workers.dev/agent/) — fixed `429` & language bugs | 
| **Meter** | Milla | | Pay-as-you-go AI model streaming per chunk over Fiber | [Live App](https://meter.heclab.xyz) — working on testnet; free tier lacked Fiber context | 
| **Tsunagu** | Prateek | Group pre-orders/escrow ("money waits in your pocket until everyone's in") | [Live App](https://mytsunagu.online) | [Video](https://youtu.be/JaTzPh3D4kc) — fixed passkey backup check | 
| **MergeMint** | PR_Parker (`@prddparker`) | Conditional open-source bounties on Fiber | Shared via [X post](https://x.com/prddparker/status/2132406480854987138?a=iqrZyOpm-twORoHFSGo&s=20) | 

## 3. Actionable Takeaways for Cartly (Before Dec 18 Deadline)

1. **Share Cartly in `Build on CKB` Now:** Builders like Aiman, Prateek, Sanchay, and Tartuff are actively testing each other's demos and giving fast UX feedback. Posting our `/demo` + `/faucet` message there gets real community testers and builds visibility.

2. **Differentiate Explicitly Against "File Drops" & "Static Links":** Emphasize in Quest 2/3 and our demo video that Cartly is **not** an ephemeral private-devnet file drop or a simulated payment link—it is a **live Pudge Testnet digital commerce SaaS** combining 2-of-2 ZK E2EE, a wallet-derived cloud key vault, JoyID/CCC wallets, Spore DOB receipts, CSV/PDF statements, and direct L1/Fiber payouts.

3. **CKBoost Submission Rule (Pinned by Neon, Dec 16):** CKBoost stores campaign data on Nostr relays, which reject payloads over **100 KB**—host all demo videos and screenshots externally (YouTube, GitHub, etc.) and submit links.