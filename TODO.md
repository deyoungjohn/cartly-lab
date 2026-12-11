# Cartly — Final Week Hackathon TODOs

**Hard Submission Deadline:** Friday, **18 December 2026, 23:59 UTC** (via CKBoost campaign page)  
**Source Artifacts Saved in Lab:**
- `hackathon/Fiber_Network_Product_Hackathon_Final_Week_Updates_Submission.pdf` (Lotus Lu, Fri 11 Dec 2026)
- `hackathon/quest-2-share-your-project-details.png` (CKBoost Quest 2 — 15 subtasks, 1,000 pts)

---

## Phase 1 — Product & Testnet Readiness (Immediate Engineering Priority)

### 1. Integrate SUSD (Sapa USD) — Community Pudge Testnet Stablecoin
- [x] Obtain **Sapa USD (SUSD)** xUDT type script (`0x25c29dc3...`, `args: 0x6ff0537e5c2510e58ecf8c82766d42e8ff281c993a90189b85178ba6ee19cdc000000000`, 8 decimals) and Fiber Hub (`/ip4/143.198.77.158/tcp/8228/p2p/QmNb3v9r2ewLpb5LQM2eQz57gR2CZrKgy12SWg3XroEon1`) from `https://susd.truthixify.dev/api/token.json`.
- [ ] Claim 500 SUSD on our Pudge testnet node and open/accept the 500 SUSD Fiber channel for live end-to-end testing.
- [x] Added `--setup-susd` to `deploy/lightsail-fnn-setup.sh` to whitelist `SUSD` on both Lightsail FNN nodes and connect to the public SUSD Fiber Hub (run on Lightsail after deploy).
- [x] Added `SUSD` (and `CUSD`) as first-class supported checkout assets across Prisma, Fiber invoices/payouts, `/api/fiber/health`, dashboard revenue, CSV/PDF statements, product creation, and hosted checkout (with direct SUSD faucet link).

### 2. Build a Public CUSD Testnet Faucet (For Judges & Testers)
- [x] Create a dedicated `/faucet` page + `POST /api/faucet/cusd` endpoint so judges and testers can claim testnet **CUSD** (CartlyUSD) directly to their CKB/JoyID testnet address with 12h rate-limiting, live treasury balance, copyable Fiber `udt_whitelist` YAML, and Pudge Explorer links.
- [x] Wired xUDT owner-mode CUSD mint-and-transfer via `--setup-cusd-faucet` in `deploy/lightsail-fnn-setup.sh` (decrypts `${FNN_DIR}/buyer/ckb/key` via Fiber v0 scrypt + AES-256-GCM; run on Lightsail after deploy).
- [x] Linked `/faucet` from the global `ExternalNav`, landing footer, `NewProductForm` (when `CUSD` is selected), and `HostedCheckout` (when `CUSD` is selected).

### 3. Optional / Stretch Fiber Dev Log Updates (9 Dec)
- [ ] Evaluate **Fiber `v0.11.0-rc2`** + Hosted LSP documentation/SDKs (`Peersyst Fiber LSP SDK` / DevRel `Fiber LSP SDK (TypeScript)`) — note: no shared public LSP exists for the hackathon; our self-hosted dual Lightsail FNN setup already fulfills the self-hosted requirement. Document our architecture & v0.11 LSP roadmap clearly.

---

## Phase 2 — Quest 2: "Share your project details" (CKBoost — 15 Subtasks, 1,000 pts)

> **Rule:** Read subtask instructions carefully. Fill all fields. **Do not submit unedited AI-generated content.**

- [ ] **1. Team update** *(social)* — List all team members if changed from Registration quest (or `N/A` if solo).
- [ ] **2. Team name** *(social)* — Team name (or `N/A`).
- [ ] **3. Project overview** *(social)* — What we are building, who it is for, and what users can do with it.
- [ ] **4. Problem or pain point** *(content)* — Real-world problem, how painful/frequent/costly it is, and how merchants/buyers deal with it today.
- [ ] **5. Value proposition** *(content)* — 1–2 sentences on the main benefit/outcome users get (focus on user outcome, not technical features).
- [ ] **6. Target audience** *(content)* — Specific people/organizations we are building for, their needs, and who is *not* our intended user.
- [ ] **7. Market research and size** *(content)* — Research conducted with potential users/sources + TAM / SAM / SOM estimates with explicit assumptions.
- [ ] **8. Competition and differentiation** *(content)* — Alternatives/competitors today, why now, and what makes Cartly hard to copy/replace.
- [ ] **9. Product-market fit** *(content)* — Evidence/assumptions for sustained adoption and retention signals beyond temporary incentives.
- [ ] **10. Validation and traction** *(content)* — Real-world testing/validation conducted during the hackathon period (live Lightsail deployment, Pudge testnet Fiber settlements, CUSD issuance, user testing findings).
- [ ] **11. User experience, onboarding and go-to-market** *(content)* — How users discover, understand, and start using Cartly; onboarding steps and user acquisition plan.
- [ ] **12. Revenue model and sustainability** *(content)* — Pricing/revenue model, margin assumptions, CAC, and non-reliance on token incentives.
- [ ] **13. Fiber use and system design** *(technical)* — How Cartly uses Fiber, why Fiber is essential (sub-second HTLC preimage pay-to-decrypt, onion `custom_records`, non-custodial channels, BYO-FNN), main user flow, and system architecture.
- [ ] **14. Technical implementation and roadmap** *(technical)* — Current tech stack, CKB/Fiber tools/scripts/SDKs used (`nervos/fiber`, `@ckb-ccc/connector-react`, xUDT CUSD/SUSD, AES-256-GCM 2-of-2 ZK E2EE), what works now vs. any mocked/incomplete pieces, and next milestones.
- [ ] **15. Security, regulation and key risks** *(content)* — Security, regulatory, and operational risks, relevant jurisdictions, safeguards already built (SSRF guards, CSPRNG tokens, ZK E2EE, idempotency locks, non-custodial settlement), and areas needing expert legal/compliance review.

---

## Phase 3 — Quest 3: Final Project Submission (CKBoost — Due Fri 18 Dec, 23:59 UTC)

> **Rules:** Use **external links** rather than attaching images/videos directly. All submissions must go through the **CKBoost campaign page**. Review and test all code/content before submitting. Clearly identify any mocked or incomplete steps.

- [ ] **Subtask 1 — Project pitch:** 2–3 crisp sentences explaining what we built, who it's for, and why they would use it.
- [ ] **Subtask 2 — Demo video (external link):** Record and host an accessible video (YouTube/Loom) demonstrating one complete end-to-end user journey on `https://cartly.incepture.dev`, showing exactly where Fiber is used (invoice creation, sub-second HTLC settlement, preimage reveal & browser AES-256-GCM decryption, merchant dashboard/payouts/verifiable receipt) and clearly identifying any mocked steps.
- [ ] **Subtask 3 — Hosted demo & testing instructions:** Share `https://cartly.incepture.dev` + clear step-by-step testing guide (Demo Store 1-click live Fiber payment, JoyID/Email merchant onboarding, SUSD + CUSD Faucet testing, ZK E2EE verification, server-side crash recovery).
- [ ] **Subtask 4 — What works now & what comes next:** Honest inventory of live functionality vs. mocked/incomplete items, post-hackathon roadmap, and significant changes/findings since Quest 2.
- [ ] **Code access & final `README.md` (Dec 17 target):** Lift `stealth-guard.test.ts`, ensure judges have repository access to `github.com/deyoungjohn/cartly`, and publish the final submission `README.md` covering overview, team, market/PMF, Fiber architecture, hosted demo, video link, and roadmap.

---

## Support Contacts (from Final Week Email)
- **DevRel Coordinator:** Lotus Lu — `lotus@nervos.community` / Telegram `@lotuslu`
- **Community:** Build on CKB Telegram group
