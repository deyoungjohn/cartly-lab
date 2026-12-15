# Digital Commerce Market Research & Competitive Landscape (2026)

*Prepared for Cartly — Zero-Knowledge E2EE Digital Commerce on Nervos Fiber Network*
*Date: December 15, 2026*

---

## 1. Executive Summary & Strategic Rationale

Dropping physical products concentrates Cartly on the exact segment where our architectural moat is strongest and most defensible: **direct-to-buyer digital goods (templates, UI kits, codebases, ebooks, research reports, datasets, audio/media packs, AI prompts/workflows)** settled instantly over **Nervos Fiber Network** with **2-of-2 Zero-Knowledge End-to-End Encryption (E2EE)**.

Three structural shifts in late 2026 make this the ideal moment for a lean, digital-only Fiber commerce platform:

1. **Creator commerce is compounding rapidly:** The global creator economy reached **$387.83 billion in 2026** (up from $313.70 billion in 2025) and is projected to hit **$2,116.36 billion by 2034 (23.63% CAGR)**, with ~42% of independent creators launching direct-to-consumer digital products or learning goods ([Fortune Business Insights, Nov 23, 2026](https://www.fortunebusinessinsights.com/creator-economy-market-116180)).
2. **Incumbent platforms are consolidating and raising costs:**
   - **Gumroad** now takes **12.9% + $0.80 all-in** on direct sales (10% + $0.50 platform fee *plus* 2.9% + $0.30 card processing) — **20.9% on a $10 product** ([ParityDeals](https://www.paritydeals.com/gumroad-vs-lemon-squeezy-fees/)).
   - **Lemon Squeezy** was acquired by Stripe and **closed to new sellers on November 16, 2026**, pushing merchants toward Stripe Managed Payments (~6.4% + $0.30) ([AgentAOS](https://agentaos.ai/answers/which-countries-does-stripe-not-support)).
   - **Stripe** added a **new $15 counter-dispute fee** (effective June 17, 2025) on top of its non-refundable $15 dispute fee — meaning a creator who fights and loses a friendly-fraud chargeback pays **$30 in fees** on top of losing the product ([Chargeflow](https://www.chargeflow.io/blog/stripe-dispute-fees), [Chargeback.io](https://www.chargeback.io/pt/blog/stripe-chargeback-policy)).
   - **Coinbase Commerce** retired its legacy self-custodial product on **March 31, 2026**; its successor (Coinbase Business) is custodial and restricted to **US and Singapore merchants only** ([Aurpay](https://aurpay.net/aurspace/crypto-payment-gateway-fees-compared-2026/), [RFP.wiki](https://www.rfp.wiki/crypto/payments-commerce/crypto-payment-processors/coinbase-commerce/btcpay-server)).
3. **Global creators are still locked out of Stripe:** Stripe directly supports only **51 countries/regions** (with India and Indonesia invite-only/preview). Creators in **Vietnam, Philippines, Pakistan, Bangladesh, Argentina, Colombia, Turkey, Egypt, Ukraine, South Korea, and Taiwan** still cannot open a direct Stripe merchant account ([AgentAOS](https://agentaos.ai/answers/which-countries-does-stripe-not-support), [CryptumPay](https://www.cryptumpay.com/blog-posts/stripe-not-available-in-my-country)).

---

## 2. Current E-Commerce & Digital Goods Landscape (2026)

### Market Sizing & Regional Demand
- **Global Creator Economy (2026):** **$387.83B** (2025: $313.70B; 2034 forecast: $2.12T at **23.63% CAGR**) ([Fortune Business Insights](https://www.fortunebusinessinsights.com/creator-economy-market-116180)).
- **Regional Share:** North America **41%**, Europe **27%**, Asia-Pacific **24%** — with APAC and emerging markets representing the fastest-growing pool of independent developers, designers, and educators who face the steepest payment-rail friction.
- **Creator Mix:** Individual independent creators hold **~48%** of market share, and **~42%** are actively building direct-to-consumer digital product lines (UI kits, templates, courses, ebooks, software tools) rather than relying purely on ad revenue or platform sponsorships.

### Why Physical Products Were a Strategic Drag
In physical commerce, payment checkout is only ~20% of the merchant's problem; the remaining 80% is shipping labels, carrier integrations, customs/tariffs, returns, and warehouse fulfillment (where Shopify + ShipStation/EasyPost own deep logistics moats). In **digital commerce**, payment settlement and file delivery *are* 100% of the product. By going digital-only, Cartly owns the entire value chain end-to-end: **payment → cryptographic unlock → verifiable on-chain receipt → instant payout**.

---

## 3. Competitive Landscape (2026 Verified Benchmarks)

### A. Web2 Digital Creator Commerce Platforms

| Platform | All-In Fee (Direct Sale) | $10 Product Net Fee | Payout Speed & Limits | Chargeback Risk | Global Reach | Zero-Knowledge E2EE Delivery |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Gumroad** | **12.9% + $0.80** (10% + $0.50 + 2.9% + $0.30 card); 30% Discover; 40% mobile apps | **$2.09 (20.9%)** | Weekly/delayed; bank/PayPal | Platform holds reserves / freezes accounts | Restricted payout countries | No (platform hosts plaintext files) |
| **Lemon Squeezy** | **5% + $0.50** domestic (+1.5% intl, +1.5% PayPal, +0.5% recurring) | **$1.00–$1.30 (10–13%)** | Twice monthly (14th & 28th), $50–$100 min, +1% non-US bank fee | Stripe MoR rules | **Closed to new sellers Nov 16, 2026** | No |
| **Polar.sh** | **5% + $0.50** (Free) down to 3.4% + $0.30 ($400/mo Scale) | **$1.00 (10%)** | Stripe Connect schedule | Stripe MoR rules | Stripe-only (no PayPal, no crypto) | No |
| **Whop** | **2.7% + $0.30** domestic; **5.2% + $0.30** cross-border (+1.5% intl + 1% FX); +0.5–2% tax | **$0.57–$0.82 (5.7–8.2%)** | Standard card settlement | Card chargebacks | Card/Stripe rails | No |
| **Stripe Direct** | **2.9% + $0.30** US; **5.4% + $0.30** intl + FX; 1.5% instant payout | **$0.59–$0.84 (5.9–8.4%)** | 2–7 days standard | **$15 received + $15 counter-dispute ($30 total)**; >0.75% rate triggers reserves | **Only 51 countries** | No (payment only, no delivery) |

Sources: [ParityDeals](https://www.paritydeals.com/gumroad-vs-lemon-squeezy-fees/), [VeloxThemes](https://veloxthemes.com/blog/polar-vs-lemonsqueezy-vs-gumroad), [AgentAOS (Whop vs Gumroad)](https://agentaos.ai/compare/whop-vs-gumroad), [AgentAOS (Stripe Countries)](https://agentaos.ai/answers/which-countries-does-stripe-not-support), [Eden](https://eden.so/blog/stripe-fees-for-creators/), [Chargeflow](https://www.chargeflow.io/blog/stripe-dispute-fees), [Chargeback.io](https://www.chargeback.io/pt/blog/stripe-chargeback-policy), [CryptumPay](https://www.cryptumpay.com/blog-posts/stripe-not-available-in-my-country).

### B. Crypto Payment Gateways

| Platform | Processing Fee | Custody & KYC | Settlement Speed / Assets | Digital File Delivery & E2EE | Key 2026 Limitation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Coinbase Commerce / Business** | **1%** (+ 0.5–1.5% fiat conversion) | **Custodial**, mandatory business KYC | On-chain / Coinbase account | None | Legacy self-custodial version **retired Mar 31, 2026**; successor **US & Singapore only** |
| **BitPay** | **2% + $0.25** (<$500K/mo) | **Custodial**, mandatory KYC | Bank settlement / crypto | None | High fees + buyer network surcharge |
| **NOWPayments** | **1%** standard / **1.5%** multi-currency | Custodial / pass-through | L1/L2 block times | None | No hosted digital storefront or E2EE delivery |
| **CoinGate** | **1%** + weekly payout fees (~1.54% eff. at $5K/mo) | Custodial, mandatory KYC | Weekly payouts | None | Payout delays + no encrypted delivery |
| **BTCPay Server** | **0%** software fee (~$110/mo self-hosting & maintenance) | **Non-custodial**, no KYC | Bitcoin / Lightning (limited stablecoins) | Basic paywall only (**no E2EE**) | High DevOps burden (~$1,800–$3,000/yr), no stablecoin-first Fiber rails |
| **Cartly (Fiber)** | **0% platform fee** (sub-cent Fiber routing) | **Non-custodial** (own Fiber node or direct L1 wallet) | **Sub-second Fiber HTLC** (`CKB`, `SUSD`, `CUSD`, `RUSD`) | **Built-in 2-of-2 Zero-Knowledge E2EE** (`#linkKey ⊕ Fiber preimage`) + optional **Spore DOB** on-chain receipt | Requires buyer Fiber/JoyID/EVM wallet (mitigated by CCC + JoyID passkeys & one-click demo) |

Sources: [Aurpay (2026 Crypto Gateway Comparison)](https://aurpay.net/aurspace/crypto-payment-gateway-fees-compared-2026/), [RFP.wiki](https://www.rfp.wiki/crypto/payments-commerce/crypto-payment-processors/coinbase-commerce/btcpay-server), [CoinGate](https://coingate.com/blog/post/best-crypto-payment-gateway), [0fiat](https://0fiat.com/blog/5-best-crypto-payment-gateways-in-2026/).

---

## 4. Where Cartly Clearly Wins (Our 5 Unfair Advantages)

1. **Zero-Knowledge Pay-to-Decrypt Delivery (No Competitor Has This):**
   Every Web2 creator platform (Gumroad, Whop, Polar) holds merchants' unencrypted files on their servers — exposing creators to platform snooping, data breaches, arbitrary takedowns, and account freezes. Every crypto gateway (BTCPay, NOWPayments, BitPay) stops at payment confirmation and forces the merchant to stitch together S3 presigned URLs or third-party download plugins. **Cartly encrypts files locally in the merchant's browser with AES-256-GCM and splits the decryption key 2-of-2**: half lives in the checkout URL `#fragment` (never sent to the server), and half is wrapped under the **Fiber HTLC payment preimage** — mathematically binding payment finality directly to client-side file decryption.
2. **Sub-Cent Fees vs. 10–21% Web2 Tax on Micropayments & Indie Products:**
   A creator selling a **$5 template or $10 ebook** loses **$2.09 (20.9%) on Gumroad** or **$1.00 (10%) on Polar**, making $0.50–$5 micro-downloads economically broken on card rails. Over Nervos Fiber Network, settlement costs fractions of a cent — unlocking **high-margin micro-commerce** (AI prompt packs, single datasets, paid newsletters, individual code modules) in native stablecoins (`SUSD`, `CUSD`) and `CKB`.
3. **Zero Friendly-Fraud Chargebacks ($30/Dispute Eliminated):**
   Digital goods suffer the highest friendly-fraud rates in e-commerce because buyers download the file and dispute the card charge. Under Stripe's 2025–2026 policy, fighting a single dispute costs up to **$30 in non-refundable fees** and risks a rolling reserve or account ban above 0.75% dispute volume. Fiber HTLC settlement is **cryptographically final**: once the preimage unlocks the file, payment is irreversible and backed by an optional **on-chain Spore DOB receipt** proving delivery.
4. **Borderless & Permissionless for the 140+ Non-Stripe Countries:**
   With Lemon Squeezy closed to new sellers (Nov 2026), Coinbase Commerce retired for non-US/SG self-custody (Mar 2026), and Stripe still absent in Vietnam, Philippines, Indonesia, Pakistan, Argentina, Colombia, Nigeria, Turkey, and Ukraine, millions of skilled indie developers and designers lack a clean, instant-settlement storefront. Cartly requires **zero merchant bank account, zero Stripe country eligibility, and zero 14-day payout holds** — merchants withdraw directly to their `ckt1...` L1 wallet or Fiber node.
5. **Hosted SaaS UX Without BTCPay's $110/mo DevOps Overhead:**
   Merchants get a Gumroad-simple flow (create product → browser encrypts file → copy short shareable `/pay/<slug>#<22-char-key>` link → track sales, CSV/PDF statements, webhooks, and payouts) with **JoyID passkey + EVM/CKB CCC wallet sign-in** and optional **BYO-FNN** node connection — no VPS administration required to start selling.

---

## 5. Current Customer Demands (2026 Creator & Buyer Signals)

Based on 2026 creator discussions, fee-migration waves (Gumroad → Lemon Squeezy → Polar/Whop), and crypto-checkout friction:

### What Merchants / Creators Are Demanding Right Now
- **Immediate replacement for Lemon Squeezy & high-fee Gumroad:** Creators are actively migrating off Gumroad (after its 12.9% + $0.80 effective fee) and displaced from Lemon Squeezy's November 2026 signup freeze.
- **Stablecoin-denominated pricing & instant payouts:** Creators want prices in dollars (`SUSD`/`CUSD`), not volatile tokens, and refuse to wait 14–30 days for payouts or pay 1–2% FX/withdrawal tolls.
- **Protection from deplatforming, content snooping & chargeback scams:** Independent researchers, open-source devs, privacy-first creators, and Web3 educators want verifiable proof that neither the platform nor a third party can read their files or claw back settled revenue.
- **Zero-DevOps setup with exportable accounting:** Creators want link-in-bio checkout links live in <2 minutes, clean CSV/PDF tax statements, and webhook/email notifications without managing Docker nodes.

### What Buyers Are Demanding Right Now
- **No account creation or seed-phrase walls:** Buyers abandon checkout if forced to register an account or install complex browser extensions. Cartly's **JoyID passkey / CCC wallet selector** + instant QR invoice addresses this directly.
- **Instant, verifiable delivery:** Buyers expect the file to unlock the millisecond payment clears, with cryptographic SHA-256 integrity verification and a permanent **PDF + optional on-chain Spore DOB receipt** they actually own.

---

## 6. Target Beachhead Segments & Positioning for Quest 2 / Demo Pitch

| Priority | Beachhead Segment | Core Pain Solved by Cartly | Typical Price Point |
| :--- | :--- | :--- | :--- |
| **1 (Primary)** | **Global Indie Developers & Designers** (especially APAC, LATAM, Eastern Europe outside Stripe's 51 countries) | Locked out of Stripe/Lemon Squeezy; losing 13–21% on Gumroad; selling UI kits, templates, boilerplates, plugins | $5 – $99 (`SUSD` / `CUSD` / `CKB`) |
| **2** | **Web3 / Crypto-Native Creators & Researchers** (Nervos/CKB ecosystem, DeFi analysts, security researchers) | Already hold CKB/stablecoins; Coinbase Commerce retired self-custody; want non-custodial + E2EE paid reports & tools | $2 – $150 |
| **3** | **Micro-Content & AI Asset Creators** (prompt packs, LoRAs, datasets, paid tutorials, audio stems) | Card minimums ($0.30–$0.80 fixed fee) destroy $0.50–$5 unit economics; Fiber enables sub-cent instant micropayments | $0.50 – $5 |

### One-Sentence Positioning (Digital-Only)
> **Cartly is the zero-knowledge Gumroad for the Fiber Network — instant, sub-cent stablecoin & CKB checkouts where payment finality mathematically decrypts your digital file in the buyer's browser.**
