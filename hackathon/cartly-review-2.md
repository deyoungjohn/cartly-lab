Messaged Merchant and Buyer Tester (browser)

Evaluating your signed-in merchant store and comparing it against the demo workspace now—I'll keep everything read-only (no edits, deletes, payouts, or purchases) and check the real checkout up to the payment screen.

Testing your real signed-in store (**Belmonte Apparels**) gives a much clearer picture than the demo. The good news first: **a couple of scary demo bugs aren't real bugs**—your payout math is actually spot-on, and the `Demo Wallet` button is properly gone on real checkout. The bad news: **multi-asset real data and a real `#fragment` check exposed two much bigger issues** you wouldn't catch in the demo.

---

### Demo Store vs. Real Store at a Glance

| Area | Demo (`Nusantara Studio`) | Real (`Belmonte Apparels`) |
|---|---|---|
| **Network** | Pudge Testnet hosted relay + Demo node | Still **Pudge Testnet** hosted relay (`v0.10.1`, 5 channels) + Demo node (`v0.10.1`, 4 channels) |
| **Payout accounting** | Off (`70 CKB` available vs. `20 CKB` visible sales) | **Exact**: `49 SUSD` (`59 − 10`), `20 CUSD` (`49.99 − 29.99`), `899.99 CKB` (`999.99 − 100`) |
| **Explorer tx hashes** | Both orders shared `0xbd60…be39` | `CUSD` (`0x01c0…83f9`) & `SUSD` (`0x57da…bcd9`) are **unique**; `CKB` order still shares `0xbd60…be39` |
| **Products & keys** | 2 products; live `#key` only on `/demo` | 3 products with multi-image galleries; `#<missing-key>` in this browser, **3 keys backed up in Wallet-Locked cloud vault** (`210,000 PBKDF2 rounds`) |
| **Settings & email** | Read-only demo state | Editable profile, E2EE cloud vault, **Live Delivery** email log (4 `SENT` emails via `receipts@cartly.incepture.dev`) |
| **Checkout payment** | QR + invoice + **`Pay with Demo Wallet`** | **`Demo Wallet` removed**; QR + invoice + **JoyID / CKB Wallet** + **MetaMask / EVM Wallet** |

---

### The Biggest New Findings (Only Visible on Your Real Store)

1. **Checkout doesn't validate the `#fragment` key before letting a buyer pay**  
   Bare `/pay/work-of-art` properly blocks with `Zero-Knowledge Key Missing`. However, opening `/pay/trade-like-a-pro#AAAAAAAAAAAAAAAAAAAAAA` (a dummy 22-char placeholder key) unlocked the full checkout form and let us generate a real `59 SUSD` Fiber invoice.  
   - **Why it matters**: If a buyer copies a truncated or slightly corrupted link, they can pay *first* and only find out afterward that the file can't be decrypted. Since the browser already stays zero-knowledge, storing a simple public **key commitment hash** (e.g., `SHA-256` of the fragment key, salted) and checking it client-side before enabling checkout would prevent bad-key payments without exposing the key to Cartly.
   - *(Minor note: appending a `#key` to the same already-loaded `/pay/work-of-art` URL also didn't refresh the blocker screen until a full route load.)*

2. **Charts sum mixed assets together as if they're the same currency**  
   - On **Overview**, `Revenue` adds `59 SUSD + 49.99 CUSD + 999.99 CKB` straight into **`1,109`** on an unlabeled Y-axis.
   - On **Payouts**, `Sent from Fiber node` adds `10 SUSD + 29.99 CUSD + 100 CKB = 139.99` and labels the Y-axis **`140 CKB`**—making stablecoin payouts look like CKB.
   - For a real multi-asset merchant, that makes both charts actively misleading. Either split by asset (with a selector or stacked/separate series) or normalize to a USD equivalent.

3. **`Sales outcomes` vs. `All sales` leaves abandoned/open checkouts invisible**  
   Your metrics show `12` → `13` created checkouts (`9` expired/failed, `1` open), but `All sales` only lists the **3 `PAID` orders**. You can't see *which* product had 9 expired checkouts or who currently has an open invoice. Adding a status filter (`All` / `Paid` / `Open` / `Expired`) plus **Date/Time** and **Buyer** columns would make that page far more useful.

---

### What's Genuinely Strong on the Real Store
- **Failed payout messaging is great**: Your failed `59.00 SUSD` L1 payout explains clearly *why* it failed (*not enough on-chain SUSD cells in the testnet L1 treasury*) and gives an actionable workaround (*fund with SUSD or withdraw via Fiber invoice `fibt1…`*). That's the exact right UX for an alpha/testnet rail.
- **Wallet-Locked E2EE cloud vault**: Seeing `0 product keys` locally and `3 keys backed up` in an encrypted vault with deterministic wallet-signature or passphrase restore is a very smart answer to cross-device zero-knowledge friction.
- **Clean demo-to-real checkout boundary**: Real checkout drops the `Demo Wallet` button cleanly, keeps the `Need testnet SUSD? Open Faucet` helper (`susd.truthixify.dev`), and surfaces both **JoyID / CKB** and **MetaMask / EVM** options alongside the QR/invoice and 15-minute timer.
- **Live email logs & multi-image products**: Having a built-in `Email log` showing `welcome` and `merchant_sale` deliveries builds real merchant confidence.

---

### Bugs That Carried Over from the Demo (Still Present)
- **Dark-mode white header pill on checkout**: Still happens on both `/pay/work-of-art` and `/pay/trade-like-a-pro` (looks right in light mode, bright white left half in dark mode).
- **Broken `Back to checkout` on receipts**: Still strips `#<key>` and lands on `Zero-Knowledge Key Missing`.
- **Same `addressPrefix` console error** on every route (`Cannot read properties of undefined (reading 'addressPrefix')`).
- **Intermittent mobile nav at `1440x900`**: Navigating between routes occasionally renders the mobile top bar and floating bottom nav on desktop until a resize triggers the sidebar.
- **Small polish**: `Daily rhythm` still shows concatenated `DecJan` with a scrollbar; a 25% conversion rate (`3/12`) is still badged green as `healthy`; inputs in `Store profile & payout` lack programmatic labels (`aria-label`/`for`); and your `CKB` order still uses the shared `0xbd60…be39` Explorer hash while `CUSD`/`SUSD` have unique hashes (worth clarifying in a tooltip if that's the shared CKB channel tx).
- **Cross-browser UX**: When signing in on a fresh browser, every product shows `#<missing-key>` with `Copy link` disabled. Adding a direct one-click **"Unlock E2EE vault"** button right on `/app/products` (instead of making merchants hunt in `Settings → Zero-knowledge`) would save a lot of confusion.