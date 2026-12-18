# Cartly — Demo Video Script & Motion Beat Sheet (2:45)

- **Target length:** `2:45` (`165s`, ~390 spoken words)
- **TTS engine:** Gemini 3.8 Flash TTS (Google AI Studio)
- **Motion bookends:** `0:00–0:25` (Intro Hook) & `2:25–2:45` (Audience, GTM & CTA) — `1920×1080`, `30fps`, Cartly dark charcoal + `#F59E0B` amber accent
- **Live screen capture:** `0:25–2:25` (`https://cartly.incepture.dev`)

---

## Voiceover Script (Copy-Paste Ready for Gemini 3.8 Flash TTS)

> **Suggested AI Studio Style Prompt:** *Confident, warm, grounded product founder demoing a tool they built. Natural conversational pace (~145–155 WPM), crisp enunciation on technical terms (Cartly, Nervos Fiber Network, AES-256-GCM, CUSD, SUSD, CKB, HTLC preimage).*

### [0:00 – 0:25] Clip 1: Opening Hook (Motion Graphics)

If you sell digital products online today, you already know the deal. <sigh> Five to ten percent gone to platform and payment fees... days waiting for payouts to clear... and you have to hand your unencrypted files straight to a middleman. <breath> We built **Cartly** to fix all three. <pause> Zero-knowledge browser encryption, paired with instant, sub-second settlement on the **Nervos Fiber Network**. <exhale> Let me show you how it works live.

### [0:25 – 1:05] Live Capture: Merchant Creates an E2EE Product

Here's a merchant dashboard on `cartly.incepture.dev`. <breath> I'll create a new digital product, pick **SUSD** or **CUSD** on Pudge testnet, and drop in a file. Watch what happens when I click **Encrypt locally & create payment link**. <pause> Before a single byte leaves my browser, Cartly encrypts the file with **AES-256-GCM**, splits the key using a two-share XOR mask, and uploads only unreadable ciphertext plus one key share. <breath> The other share stays right here in the URL `#fragment` — which browsers never send to a server. <chuckle> Literally, even if you hacked Cartly's database, you couldn't read a single byte.

### [1:05 – 1:55] Live Capture: Buyer Checkout, Fiber Settlement & Pay-to-Decrypt

Now I'll open that exact payment link in a fresh buyer tab. <breath> First, a quick safeguard: if someone trims or tampers with the `#key` fragment, Cartly catches it against the product's one-way key commitment *before* they ever generate an invoice. <pause> With the valid link, the buyer enters an email and generates a live **Fiber Network** invoice. <breath> Watch the speed here — we settle it across our live dual Fiber nodes... <exhale> boom, instant finality. That payment automatically reveals the **HTLC preimage**, unlocks Cartly's server share, combines it with the `#fragment` in the buyer's browser, decrypts the file locally, and verifies its **SHA-256** hash. Plus, they get a verified receipt and downloadable PDF.

### [1:55 – 2:25] Live Capture: Merchant Dashboard, Vault & Payouts

Back in the merchant dashboard, the sale shows up immediately. <breath> Revenue charts stay unit-accurate across **SUSD**, **CUSD**, and **CKB** — no muddled totals — and every checkout, paid or expired, is tracked with buyer and timestamp. <pause> If you ever switch browsers, your encrypted **E2EE vault** recovers all your `#fragment` keys in one click. And over in **Payouts**, your settled Fiber balance is ready to withdraw directly to your wallet.

### [2:25 – 2:45] Clip 2: Audience, Go-to-Market & Closing CTA (Motion Graphics)

Cartly is built for digital creators, designers, and indie developers outgrowing platforms like Gumroad, Selar, Lemon Squeezy, and Payhip — and sharing links directly across WhatsApp, X, and Discord — without losing ten percent to fees or forcing buyers through clunky wallet setup. <breath> Instant Fiber settlement, zero-knowledge delivery, and one payment link you actually own. <exhale> Try it live today at **cartly.incepture.dev**.

---

## Motion Graphics Beat Sheets (For `@motion-director` + `@remotion-motion-graphics`)

### Clip 1 — Opening Hook (`0:00 – 0:25`, `750 frames @ 30fps`)

- **Visual System:** Dark charcoal canvas (`#0B0C0E`), elevated flat card surfaces (`#14161A`, `1px solid #262A32`), single hero accent (`#F59E0B` warm amber), crisp white primary type (`#F9FAFB`), muted zinc secondary (`#9CA3AF`), subtle `BgMesh` + `Grade` + `Grain` + `Vignette` 5-layer depth stack, zero CSS gradients on cards, zero arrows.
- **0.0s – 0.5s (Opening Hit):** Immediate motion on frame 1 — Cartly amber mark snaps in with spring scale + Y slide alongside a subtle horizontal rule sweep.
- **0.5s – 9.0s (Beat 1 — The 3 Creator Pain Points):** Three crisp flat stat cards stagger in (4-frame offsets, `opacity + translateY + scale`) synced to voiceover:
  1. `5–10%` — *Platform & processor fees*
  2. `3–7 days` — *Payout settlement lag*
  3. `Plaintext` — *Files exposed to middlemen*
  *(At 8.2s, cards exit cleanly in 10 frames — twice as fast as entrance.)*
- **9.0s – 18.5s (Beat 2 — Enter Cartly):** Bold kinetic title reveal (`WordReveal`): **"Cartly"** + badge pills staggering in: `Zero-Knowledge E2EE` | `Nervos Fiber Network` | `Sub-Second Settlement`.
  - Clean 3-node flat architecture diagram animates in: `Browser AES-256-GCM` | `#fragment key stays local` | `Fiber HTLC Preimage Unlock`.
- **18.5s – 25.0s (Beat 3 — Live Transition):** URL bar pill (`cartly.incepture.dev`) pops in with breathing micro-motion and a crisp wipe transition ready to cut straight into the live browser screen recording.

### Live Screen Capture Cues (`0:25 – 2:25`)

- **0:25 – 1:05:** `/app/products/new` → pick `CUSD` or `SUSD`, select a small/medium file (so encryption + upload finishes in 2–3 seconds on camera!), click **Encrypt locally & create payment link**, highlight the `#fragment` in the generated link, click **Copy payment link**.
- **1:05 – 1:55:** Incognito tab → paste link *without* `#key` (or bogus `#AAAAAAAAAAAAAAAAAAAAAA`) for 2 seconds to show the client-side commitment rejection banner → paste full valid `/pay/<slug>#<key>` → enter buyer email → generate Fiber invoice → settle via live Fiber node → watch instant decryption + SHA-256 match + click into receipt/PDF.
- **1:55 – 2:25:** Switch to `/app/overview` (toggle `SUSD` / `CUSD` / `CKB` chart tabs) → quick glimpse of `/app/sales` (`All` / `Paid` / `Expired` filter tabs) → `/app/products` (point out E2EE vault) → `/app/payouts` (`Sent from Fiber node`).

### Clip 2 — Audience, GTM & Closing CTA (`2:25 – 2:45`, `600 frames @ 30fps`)

- **0.0s – 7.5s (Beat 1 — Who It's For):** Staggered migration & distribution pill matrix:
  - Upgrading from: `Gumroad` | `Selar` | `Lemon Squeezy` | `Payhip`
  - Sharing directly on: `WhatsApp` | `X` | `Discord` | `Telegram`
  - Highlight line: *"Replace 10% platform fees with one link you own."*
- **7.5s – 14.5s (Beat 2 — Three Pillars Recap):** Three compact flat proof cards stagger in with spring physics:
  1. `AES-256-GCM` — *Zero-knowledge browser delivery*
  2. `CKB | SUSD | CUSD` — *Instant Fiber settlement*
  3. `No wallet friction` — *Hosted checkout + testnet faucets*
- **14.5s – 20.0s (Beat 3 — Held Closing End Card, 3.0s+ hold):** Clean centered Cartly logo lockup, bold `cartly.incepture.dev` URL pill in warm amber `#F59E0B`, subtitle *"Zero-knowledge digital commerce on Nervos Fiber Network"*, gentle `Breathing` micro-motion held cleanly through 20.0s.
