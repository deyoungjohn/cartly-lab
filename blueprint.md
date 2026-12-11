# Cartly — Engineering Blueprint

> **Hackathon:** Show Me the Use Case: Fiber Network Product Hackathon (Dec 4 – Dec 18, 2026 UTC)  
> **Product:** Hosted merchant checkout & commerce SaaS on Nervos Fiber Network with instant payment links, real-time SaaS dashboard, cryptographic pay-to-decrypt delivery for `DIGITAL` products, standard checkout + shipping/webhooks for `PHYSICAL` products, a live demo store, and a 2-line storefront embed (built last).

---

## 1. System Architecture & Trust Boundaries

```text
                       ┌───────────────────────────────────────────────┐
                       │            Cartly Web App (Next.js)           │
                       │  • /dashboard   (Merchant SaaS + Order Table) │
                       │  • /pay/[slug]  (Hosted Checkout Page)        │
                       │  • /receipt/[id](Public Verifiable Receipt)   │
                       │  • /demo-store  (Live Sample Storefront)      │
                       │  • /embed.js    (2-Line Storefront Embed)     │
                       └───────────────────────┬───────────────────────┘
                                               │ HTTPS (Session / Public API)
                                               ▼
                       ┌───────────────────────────────────────────────┐
                       │         Cartly API & Services Layer           │
                       │  • Product & Inventory Service                │
                       │  • Envelope Crypto Service (AES-256-GCM)      │
                       │  • Order & Settlement Poller / SSE Stream     │
                       │  • HMAC-SHA256 Webhook Dispatcher             │
                       │  • Fiber RPC Gateway (strictly server-side)   │
                       └──────┬────────────────┬────────────────┬──────┘
                              │                │                │
                              ▼                ▼                ▼
                    ┌────────────────┐ ┌──────────────┐ ┌─────────────────────────┐
                    │   PostgreSQL   │ │ Blob Storage │ │  VPS Testnet Fiber Pair │
                    │   (Prisma)     │ │ (R2/S3/Disk) │ │  1. Merchant FNN Node   │
                    └────────────────┘ └──────────────┘ │  2. Demo Buyer FNN Node │
                                                        │  (Pre-funded RUSD/CKB   │
                                                        │   open channels)        │
                                                        └─────────────────────────┘
```

### Trust & Security Boundaries
- **Zero direct RPC exposure:** Fiber JSON-RPC ports (`8227` / `8228`) are bound to localhost or a private Docker/WireGuard network on the VPS. The browser never communicates directly with a Fiber node.
- **No shared public LSP dependency:** Because there is no shared public LSP for the hackathon, Cartly runs a dedicated **Merchant FNN** (creates invoices, receives RUSD/CKB) and a pre-funded **Demo Buyer FNN** (powers the 1-click "Pay with Demo Wallet" button on the hosted checkout). External testnet Fiber wallets can still scan or copy the raw invoice string.
- **Zero plaintext digital files at rest:** Digital product files are encrypted with a per-product File Encryption Key (`FEK`) before being written to object storage.

---

## 2. Tech Stack & Repository Layout

- **Framework:** Next.js 15 (App Router, TypeScript)
- **Database & ORM:** PostgreSQL + Prisma
- **Styling:** Tailwind CSS + shadcn/ui
- **Crypto:** Web Crypto API (`crypto.subtle` in browser) + Node `node:crypto` (server)
- **Blob Storage:** Cloudflare R2 or S3-compatible bucket (with local `./storage/blobs` fallback for dev)
- **Local Fiber Dev:** `fiber-forge` (spins up local CKB devnet + 2 FNN nodes with channels)
- **Embed Bundle:** Standalone vanilla TypeScript compiled via `esbuild` to `public/embed.js` (~5KB)

```text
cartly/
├── BLUEPRINT.md
├── prisma/
│   ├── schema.prisma
│   └── seed.ts                   # Seeds demo merchant + 1 DIGITAL & 1 PHYSICAL product
├── scripts/
│   └── spike-fiber-crypto.ts     # Day 1 verification: FNN invoice -> pay -> preimage -> decrypt
├── src/
│   ├── app/
│   │   ├── page.tsx              # Landing page + links to Dashboard & Demo Store
│   │   ├── dashboard/
│   │   │   ├── page.tsx          # SaaS KPIs + Real-Time Order Table
│   │   │   ├── products/
│   │   │   │   ├── page.tsx      # Product list with instant copyable /pay/[slug] links
│   │   │   │   └── new/page.tsx  # Step 1: Mandatory DIGITAL vs PHYSICAL picker -> Form
│   │   │   └── settings/page.tsx # Webhook URL, signing secret, Fiber node status
│   │   ├── pay/[slug]/page.tsx   # Hosted Checkout (adapts to DIGITAL vs PHYSICAL)
│   │   ├── receipt/[orderId]/page.tsx # Public Verifiable Receipt
│   │   ├── demo-store/page.tsx   # Live sample merchant store (Digital + Physical items)
│   │   └── api/
│   │       ├── auth/...          # Merchant login / demo workspace switcher
│   │       ├── products/route.ts
│   │       ├── products/[id]/route.ts
│   │       ├── checkout/[slug]/orders/route.ts
│   │       ├── orders/[orderId]/status/route.ts
│   │       ├── orders/[orderId]/fulfill/route.ts
│   │       ├── orders/[orderId]/blob/route.ts
│   │       ├── demo-wallet/pay/route.ts
│   │       ├── dashboard/orders/route.ts
│   │       └── dashboard/metrics/route.ts
│   ├── lib/
│   │   ├── db.ts                 # Prisma singleton
│   │   ├── fiber/
│   │   │   ├── client.ts         # Typed JSON-RPC client for Merchant & Demo Buyer FNN
│   │   │   ├── custom-records.ts # Encodes/decodes Cartly metadata in keys 0–65535
│   │   │   └── types.ts
│   │   ├── crypto/
│   │   │   ├── envelope.ts       # Server-side KMS wrap/unwrap & per-order FEK wrapping
│   │   │   └── browser.ts        # Browser-side AES-256-GCM unwrap & file decryption
│   │   ├── storage.ts            # R2/S3 + local disk blob adapter
│   │   └── webhooks.ts           # HMAC-SHA256 signing, dispatch, retry logging
│   └── embed/
│       └── embed.ts              # Built LAST -> compiled to public/embed.js
├── docker-compose.yml            # Postgres + local dev helpers
└── .env.example
```

---

## 3. Database Schema (Prisma)

Every product **must** declare `type: ProductType` (`DIGITAL` or `PHYSICAL`) before filling product details. There is no optional digital attachment on a physical product; the required type directly routes payment and fulfillment onto the matching Fiber rail.

```prisma
enum ProductType {
  DIGITAL
  PHYSICAL
}

enum AssetType {
  RUSD
  CKB
}

enum OrderStatus {
  PENDING
  PAID
  EXPIRED
  FAILED
}

enum FulfillmentStatus {
  AWAITING_PAYMENT
  DELIVERED_CRYPTOGRAPHICALLY // DIGITAL: preimage revealed & file decryptable
  AWAITING_SHIPMENT           // PHYSICAL: paid, merchant needs to ship
  SHIPPED                     // PHYSICAL: merchant marked shipped
}

model Merchant {
  id              String   @id @default(cuid())
  name            String
  email           String   @unique
  passwordHash    String
  slug            String   @unique
  fiberNodePubkey String?
  webhookUrl      String?
  webhookSecret   String   // 32-byte hex for HMAC-SHA256
  createdAt       DateTime @default(now())

  products Product[]
  orders   Order[]
}

model Product {
  id           String      @id @default(cuid())
  merchantId   String
  merchant     Merchant    @relation(fields: [merchantId], references: [id])
  slug         String      @unique // Powers /pay/[slug]
  type         ProductType // REQUIRED: chosen before filling product details
  title        String
  description  String
  imageUrl     String?
  priceAmount  String      // Minor units (shannons or RUSD base units)
  priceDisplay String      // Human-readable (e.g. "2.50")
  asset        AssetType   @default(RUSD)
  active       Boolean     @default(true)
  createdAt    DateTime    @default(now())
  updatedAt    DateTime    @updatedAt

  // --- DIGITAL-ONLY FIELDS (required when type == DIGITAL, null when PHYSICAL) ---
  encryptedBlobKey String? // Storage key for AES-256-GCM ciphertext
  encryptedFek     String? // FEK wrapped with CARTLY_MASTER_KEY (iv.tag.ct base64)
  fileName         String?
  fileSizeBytes    Int?
  fileMimeType     String?
  fileSha256       String? // Plaintext SHA-256 commitment shown on checkout & receipt

  // --- PHYSICAL-ONLY FIELDS (required when type == PHYSICAL, null when DIGITAL) ---
  stockCount             Int?
  collectShippingAddress Boolean @default(false)

  orders Order[]

  @@index([merchantId, createdAt])
}

model Order {
  id                String            @id @default(cuid())
  merchantId        String
  merchant          Merchant          @relation(fields: [merchantId], references: [id])
  productId         String
  product           Product           @relation(fields: [productId], references: [id])
  productType       ProductType       // Snapshot at order creation
  status            OrderStatus       @default(PENDING)
  fulfillmentStatus FulfillmentStatus @default(AWAITING_PAYMENT)

  amount            String
  amountDisplay     String
  asset             AssetType

  // Fiber settlement fields
  paymentHash       String            @unique
  invoiceString     String
  encryptedPreimage String            // Encrypted at rest; released ONLY after PAID
  customRecordsJson Json              // Snapshot of custom_records sent in payment
  expiresAt         DateTime
  paidAt            DateTime?

  // DIGITAL fulfillment (set only for DIGITAL orders)
  wrappedFek        String?           // FEK wrapped with this order's payment_preimage

  // PHYSICAL fulfillment (set only for PHYSICAL orders)
  buyerName         String?
  buyerEmail        String?
  shippingAddress   Json?             // { line1, line2, city, state, postalCode, country, phone }
  trackingNumber    String?
  shippedAt         DateTime?

  createdAt         DateTime          @default(now())
  updatedAt         DateTime          @updatedAt

  webhookDeliveries WebhookDelivery[]

  @@index([merchantId, createdAt])
  @@index([status, expiresAt])
}

model WebhookDelivery {
  id          String    @id @default(cuid())
  orderId     String
  order       Order     @relation(fields: [orderId], references: [id])
  event       String    // "order.paid"
  targetUrl   String
  payloadJson Json
  statusCode  Int?
  attempts    Int       @default(0)
  lastError   String?
  deliveredAt DateTime?
  createdAt   DateTime  @default(now())

  @@index([orderId])
}
```

---

## 4. Cryptographic Specification (`DIGITAL` Products)

### Envelope Encryption + Fiber Preimage
A single `DIGITAL` product can be sold to unlimited buyers via one `/pay/[slug]` link or embed button, while each Fiber invoice requires a unique `payment_hash` and `payment_preimage`. Envelope encryption encrypts the file once and derives a unique decryption unlock per order.

- **Cipher:** `AES-256-GCM` (256-bit key, 12-byte random IV, 16-byte auth tag).
- **Wrapped key serialization:** `base64(iv).base64(authTag).base64(ciphertext)`.
- **Encrypted blob binary format:** `[12-byte IV][ciphertext + 16-byte GCM authTag]`.

### Lifecycle
1. **Product Upload (`type === DIGITAL`):**
   - Compute `fileSha256 = SHA-256(plaintextBytes)`.
   - Generate random 32-byte `FEK`.
   - Encrypt `plaintextBytes` with `AES-256-GCM(FEK, randomIV_1)` → upload ciphertext to Blob Storage (`encryptedBlobKey`).
   - Wrap `FEK` with `CARTLY_MASTER_KEY` (32-byte server env secret) → store `encryptedFek` in Postgres. Discard raw `FEK`.
2. **Order Creation (`POST /api/checkout/[slug]/orders`):**
   - Generate random 32-byte `preimage_i` (`0x` + 64 hex chars) and compute `payment_hash_i = SHA-256(preimage_i)`.
   - Unwrap `FEK` in memory using `CARTLY_MASTER_KEY`.
   - Wrap `FEK` using `preimage_i` as the 32-byte AES-256-GCM key → store `wrappedFek` on `Order`.
   - Store `encryptedPreimage = AES-256-GCM(CARTLY_MASTER_KEY, preimage_i)` on `Order`.
   - Call Merchant FNN `new_invoice` with `payment_preimage: preimage_i`.
3. **Settlement & In-Browser Decryption:**
   - Buyer pays invoice (via Demo Wallet or external Fiber node).
   - Once `get_invoice(payment_hash_i)` returns `status: "Paid"`, `GET /api/orders/[orderId]/status` returns `{ preimage: preimage_i, wrappedFek, blobUrl: "/api/orders/[orderId]/blob", fileName, fileMimeType, fileSha256 }`.
   - In the buyer's browser (`src/lib/crypto/browser.ts`):
     1. Import `preimage_i` as raw AES-GCM key via `crypto.subtle.importKey`.
     2. Decrypt `wrappedFek` → recovers 32-byte `FEK`.
     3. Fetch encrypted blob bytes from `/api/orders/[orderId]/blob`.
     4. Slice first 12 bytes as `iv`, remaining bytes as `ciphertext+tag`, and run `crypto.subtle.decrypt({ name: "AES-GCM", iv }, fekKey, ciphertext)`.
     5. Verify `SHA-256(decryptedBytes) === fileSha256`, display a **"Cryptographic Integrity Verified"** badge, and trigger file download.

---

## 5. Fiber Network Node (FNN) Setup & RPC Contract

### Dual-Node Topology
- **Merchant FNN (`MERCHANT_FNN_RPC_URL`):** Holds merchant node identity, generates all invoices, receives RUSD/CKB payments.
- **Demo Buyer FNN (`DEMO_BUYER_FNN_RPC_URL`):** Pre-funded on Nervos Pudge testnet with an open channel to Merchant FNN to power the 1-click **"Pay with Demo Wallet"** checkout button.
- **Local Dev:** Use `fiber-forge` to spin up a local CKB devnet + 2 FNN nodes with open channels in one command before deploying to the VPS.

### Typed JSON-RPC Methods (`src/lib/fiber/client.ts`)
- `node_info` — Health check for dashboard status pill & merchant pubkey.
- `list_channels` — Verifies outbound capacity on Demo Buyer FNN and inbound capacity on Merchant FNN.
- `new_invoice`:
  - `amount`: hex-encoded uint128 string
  - `currency`: `"Fibt"` (testnet) / `"Fibd"` (devnet)
  - `description`: `Cartly Order ${orderId} — ${product.title}`
  - `expiry`: `900` (15 minutes)
  - `payment_preimage`: `0x...` (`preimage_i` for `DIGITAL` orders; generated preimage or standard FNN invoice for `PHYSICAL` orders)
  - `udt_type_script`: included when `asset === RUSD`
- `get_invoice({ payment_hash })` — Authoritative settlement check (`Open` | `Received` | `Paid` | `Cancelled` | `Expired`).
- `send_payment({ invoice, custom_records })` — Called on Demo Buyer FNN when the user clicks **"Pay with Demo Wallet"**.

### `custom_records` Schema (Fiber User Keys `0–65535`)
- Key `1001`: UTF-8 bytes of `orderId`
- Key `1002`: UTF-8 bytes of `productType` (`DIGITAL` | `PHYSICAL`)
- Key `1003`: UTF-8 bytes of `fileSha256` (`DIGITAL`) or `SHA-256(canonicalShippingJson)` (`PHYSICAL`, anchoring a shipping commitment without putting PII on the payment onion)

---

## 6. REST API Contract

| Endpoint | Method | Purpose & Validation |
|---|---|---|
| `/api/products` | `GET` | List merchant's products with order counts & total revenue. |
| `/api/products` | `POST` | Create product. **Requires `type: "DIGITAL" \| "PHYSICAL"`.** Multipart form for `DIGITAL` (requires file, max 25MB in MVP, runs AES-GCM encryption); JSON for `PHYSICAL` (requires `stockCount >= 1`). Returns product + hosted link `/pay/[slug]`. |
| `/api/products/[id]` | `PATCH` | Toggle `active`, update price/description, or restock `PHYSICAL` `stockCount`. |
| `/api/checkout/[slug]/orders` | `POST` | Creates `PENDING` order & calls Merchant FNN `new_invoice`. For `PHYSICAL`: requires `buyerName`, `buyerEmail`, `shippingAddress`, and `stockCount > 0`. For `DIGITAL`: wraps `FEK` with `preimage_i`. Returns `{ orderId, invoiceString, paymentHash, expiresAt, amountDisplay, asset }`. |
| `/api/demo-wallet/pay` | `POST` | Body: `{ orderId }`. Looks up `PENDING` order, calls Demo Buyer FNN `send_payment` with `custom_records`. Rate-limited per IP. |
| `/api/orders/[orderId]/status` | `GET` | Polls Merchant FNN `get_invoice(paymentHash)`. On first transition to `PAID`: runs atomic DB transaction (marks `PAID`, sets `fulfillmentStatus`, decrements `stockCount` for `PHYSICAL` with `stockCount > 0` guard, triggers async `order.paid` webhook). Returns status + receipt URL + (if `DIGITAL` & `PAID`) `{ preimage, wrappedFek, blobUrl, fileName, fileSha256 }`. |
| `/api/orders/[orderId]/blob` | `GET` | Streams encrypted ciphertext bytes from Blob Storage (only if `order.status === PAID` and `productType === DIGITAL`). |
| `/api/orders/[orderId]/fulfill` | `POST` | Merchant action for `PHYSICAL` orders: updates `fulfillmentStatus = SHIPPED` and optional `trackingNumber`. |
| `/api/dashboard/orders` | `GET` | Real-time order feed (polled every 2s or SSE) + merchant KPIs (gross volume by asset, paid orders, conversion rate, webhook delivery status). |

### Signed `order.paid` Webhook
- Header: `X-Cartly-Signature: t=<unix_ts>,v1=<hmac_sha256_hex(secret, "${ts}.${rawBody}")>`
- Payload: `{ event: "order.paid", orderId, productId, productType, amount, asset, paymentHash, paidAt, receiptUrl, shippingAddress? }`
- Retry policy: 3 attempts (`0s`, `5s`, `30s`), logged in `WebhookDelivery` and displayed in the Merchant Dashboard.

---

## 7. UI Surfaces & User Flows

1. **Merchant Dashboard (`/dashboard`)**
   - **KPI Row:** Total Settled Volume (RUSD / CKB), Paid Orders, Digital Instant Deliveries, Physical Orders Awaiting Shipment, Live Fiber Node Status pill.
   - **Create Product (`/dashboard/products/new`):**
     - **Step 1 (Mandatory Gate):** Required choice between **Digital Product** (*"Instant pay-to-decrypt delivery via Fiber HTLC preimage"*) and **Physical Product** (*"Sub-second Fiber checkout with shipping collection, inventory & webhooks"*).
     - **Step 2 (Type-specific form):** `DIGITAL` requires file upload (displays live SHA-256 fingerprint); `PHYSICAL` requires stock count + shipping fields.
     - **Step 3 (Instant Output):** Displays the live hosted payment link (`/pay/[slug]`) with a 1-click Copy button for WhatsApp/IG/X and (once built) the 2-line embed snippet.
   - **Real-Time Order Table:** Live rows showing Order ID, Product + `DIGITAL`/`PHYSICAL` badge, Amount, Settlement speed, Fulfillment status (`Delivered Cryptographically` vs. `Awaiting Shipment` with "Mark Shipped" button), Webhook status badge, and Receipt link.
2. **Hosted Checkout Page (`/pay/[slug]`)**
   - Clean, Stripe-Checkout-style layout with zero crypto jargon on the main CTA.
   - Left column: Merchant branding, product image, title, description, price in RUSD/CKB. For `DIGITAL`, displays file name, size, and `SHA-256` commitment badge.
   - Right column:
     - `PHYSICAL`: compact shipping & contact form → "Continue to Payment" → generates Fiber invoice.
     - `DIGITAL`: generates Fiber invoice immediately on load (or on clicking "Unlock Now").
     - Payment panel: Scannable Fiber invoice QR + copyable invoice string + **"Pay with Demo Wallet (Testnet)"** button.
     - Post-payment state: Sub-second confirmation → for `DIGITAL`, live step indicator (*"Preimage revealed → Key unwrapped → File decrypted & verified"*) + Download button; for `PHYSICAL`, *"Order confirmed — shipping details sent to merchant"* + link to `/receipt/[orderId]`.
3. **Public Verifiable Receipt (`/receipt/[orderId]`)**
   - Shareable proof page showing Merchant, Product, Amount/Asset, `payment_hash`, `custom_records` commitment, settlement timestamp, and fulfillment status.
4. **Live Demo Store (`/demo-store`)**
   - Realistic indie storefront featuring **1 Digital Product** (triggers instant pay-to-decrypt) and **1 Physical Product** (triggers shipping form + webhook + order fulfillment), with a banner linking judges directly to the Merchant Dashboard to watch orders arrive live.
5. **2-Line Storefront Embed (`public/embed.js` — Built LAST)**
   ```html
   <script src="https://your-cartly-domain.com/embed.js"></script>
   <button data-cartly-product="sea-fintech-ui-kit">Buy Now — $2 RUSD</button>
   ```
   - Scans DOM for `[data-cartly-product]`, attaches click listener, opens a responsive modal iframe to `/pay/[slug]?embed=true`.
   - On settlement, `/pay/[slug]` posts `window.parent.postMessage({ type: "cartly:paid", orderId, paymentHash, receiptUrl }, "*")` and `embed.js` dispatches a `CustomEvent("cartly:paid")` on the trigger button.
   - Wire `/demo-store` to use this exact 2-line embed once core flows are complete.

---

## 8. Edge Cases & Hackathon Guardrails

- **Idempotency:** Transitioning an order from `PENDING` to `PAID` uses a conditional update (`where: { id, status: "PENDING" }`) so concurrent polls never double-decrement stock or send duplicate webhooks.
- **Physical stock race condition:** Decrement inventory atomically with `updateMany({ where: { id: productId, stockCount: { gt: 0 } }, data: { stockCount: { decrement: 1 } } })`.
- **Invoice expiry:** Invoices expire after 15 minutes; expired checkouts show a 1-click "Refresh Invoice" button that creates a fresh order/invoice.
- **Working vs. Mocked disclosure:** Keep 100% of Fiber payments, preimage decryption, webhook signing, and receipts **real on Fiber testnet**. Document clearly in the submission README that "Pay with Demo Wallet" routes through Cartly's hosted testnet Demo Buyer FNN because there is no shared public LSP during the hackathon.

---

## 9. 14-Day Build Sequence (Dec 4 – Dec 18 UTC)

| Days | Phase | Exit Gate |
|---|---|---|
| **Days 1–2 (Dec 4–5)** | **Fiber + Crypto Spike** | Register on CKBoost, claim Pudge testnet tokens, run `scripts/spike-fiber-crypto.ts` against 2 local `fiber-forge` nodes: `new_invoice(preimage_i)` → `send_payment` → verify `Paid` → unwrap `FEK` → decrypt file & match `fileSha256`. |
| **Days 3–5 (Dec 6–8)** | **DB + Merchant Dashboard + Payment Links** | Prisma migrations live; mandatory `DIGITAL` vs. `PHYSICAL` product creation working; instant `/pay/[slug]` links generated; real-time Order Table & KPI dashboard live. |
| **Days 6–8 (Dec 9–11)** | **Hosted Checkout + Public Receipt** | `/pay/[slug]` handles both `DIGITAL` (live browser decrypt + integrity check) and `PHYSICAL` (shipping form + stock decrement + HMAC webhook + Mark Shipped); `/receipt/[orderId]` live. |
| **Days 9–10 (Dec 12–13)** | **VPS Dual-Node Deploy + Live Demo Store** | Deploy Merchant FNN + Demo Buyer FNN on VPS with open testnet channels; deploy Next.js app; ship `/demo-store` with 1 Digital + 1 Physical product working end-to-end publicly. |
| **Days 11–12 (Dec 14–15)** | **2-Line Storefront Embed (`embed.js`)** | Compile `public/embed.js`, test modal iframe + `postMessage` flow, and switch `/demo-store` buttons to use the exact 2-line snippet. |
| **Days 13–14 (Dec 16–18)** | **Validation, Docs & CKBoost Submission** | Run 2–3 quick merchant tests for PMF/market-research writeup; write technical breakdown + GTM/roadmap; record ≤3:00 demo video; submit on CKBoost before **Dec 18, 23:59 UTC**. |

---

## 10. Environment Variables (`.env.example`)

```bash
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/cartly"
CARTLY_MASTER_KEY="<64-hex-chars-32-bytes>"
NEXT_PUBLIC_APP_URL="http://localhost:3000"

# Fiber Network Nodes (server-side only)
MERCHANT_FNN_RPC_URL="http://127.0.0.1:8227"
DEMO_BUYER_FNN_RPC_URL="http://127.0.0.1:8228"
FIBER_CURRENCY="Fibt" # Fibd for local devnet, Fibt for Pudge testnet
FIBER_RUSD_UDT_TYPE_SCRIPT_JSON="" # Optional UDT script JSON for RUSD

# Blob Storage (defaults to local ./storage/blobs if unset)
BLOB_STORAGE_DRIVER="local" # "local" | "s3"
S3_ENDPOINT=""
S3_BUCKET=""
S3_ACCESS_KEY_ID=""
S3_SECRET_ACCESS_KEY=""
```

## Locked UI Rule: No Arrows in Buttons or Links
- **Never** include arrow characters (`→`, `↗`, `←`, `↖`, `↘`, `↙`, `➜`, `➔`, `➤`, `⟶`, `->`) or arrow SVG icons (`arrowLeft`, `arrowRight`, top-right diagonal arrows) inside buttons, links, CTAs, emails, or PDF action labels anywhere on the site.
- Enforced automatically by CI in `cartly/src/lib/__tests__/ui-invariants.test.ts`.
