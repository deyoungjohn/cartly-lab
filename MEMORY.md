# MEMORY.md — Cartly Permanent Agent Memory

> **PERMANENT RULE (DO NOT REMOVE):** Always `git pull` both `cartly-lab` and `cartly` before shipping, editing, branching, or updating anything.

---

## Project Identity & Constraints
- **Project Name:** Cartly
- **Hackathon:** Show Me the Use Case: Fiber Network Product Hackathon (CKBoost)
- **Window:** Dec 4 – Dec 18, 2026 (23:59 UTC hard deadline)
- **Prize Pool:** $20,000 unified pool (user-facing products only; infrastructure-only ineligible; no shared public LSP)
- **Repositories:**
  - Private lab repo: `deyoungjohn/cartly-lab` (internal docs: `AGENTS.md`, `BUILD_PLAN.md`, `ORCHESTRATOR.md`, `MEMORY.md`, `FRICTION_LOG.md`, `blueprint.md`, `cloud_mode.md`, `handoffs/`, `prompts/`)
  - Public code repo: `deyoungjohn/cartly` (production code, tests, CI, public `README.md`)
- **Active Agents:** Single agent (acting as Orchestrator + Builder for now); enforce `AGENTS.md` Rule 1 (only Orchestrator pushes/merges to `main`; feature branches + PRs + CI for code).
- **Workflow:** `cloud_mode.md` (Cloud-Sandbox → WSL Git-Bundle → PR → CI → Auto-Merge).

## Crucial Product Decisions (Locked)
1. **Mandatory Product Type Choice:** Before creating a product, the merchant MUST choose `DIGITAL` or `PHYSICAL` (no "optional attachment on any product").
   - `DIGITAL` → Client/server AES-256-GCM envelope encryption + Fiber HTLC preimage-as-decryption-key.
   - `PHYSICAL` → Standard Fiber checkout + shipping address collection + atomic inventory decrement + HMAC-SHA256 signed `order.paid` webhook + "Mark Shipped" flow.
2. **Unified Merchant SaaS Surfaces:**
   - Merchant Dashboard + Real-Time Order Table (`/dashboard`)
   - Instant Hosted Payment Link (`/pay/[slug]`) for WhatsApp, IG, X (both `DIGITAL` & `PHYSICAL`)
   - Clean Hosted Checkout Page + Public Verifiable Receipt (`/receipt/[orderId]`)
   - Live Demo Store (`/demo-store`) showcasing 1 `DIGITAL` + 1 `PHYSICAL` item
   - 2-Line Storefront Embed (`public/embed.js`) — **built LAST (Phase 5)**

## Current State
- **Current Phase:** Phase 0 (Workspace & Repo Bootstrap) — **IN PROGRESS**
- **`cartly-lab`:** Contains `blueprint.md` (at commit `e9fafec77f54027cbade3d226807636ed3271f72`). Workspace docs (`AGENTS.md`, `BUILD_PLAN.md`, `ORCHESTRATOR.md`, `MEMORY.md`, `FRICTION_LOG.md`, `cloud_mode.md`, `handoffs/`, `prompts/`) drafted and packaged for initial sync.
- **`cartly`:** Brand-new empty GitHub repo (0 commits on `origin`). Ready for Phase 0 Next.js + Prisma + CI bootstrap.
- **Pending User Input:** Exact WSL paths for `cartly-lab`, `cartly`, and Windows Downloads folder (required by `cloud_mode.md` before generating `fetch-cartly-bundles.sh` and `apply-cartly-bundles.sh`).

---

## Change & Decision Log

### 2026-12-05 — Initial Workspace Setup (Phase 0)
- **Completed:**
  - Locked product name **Cartly** and finalized `blueprint.md`.
  - Created `AGENTS.md`, `BUILD_PLAN.md`, `ORCHESTRATOR.md`, `MEMORY.md`, `FRICTION_LOG.md`, `cloud_mode.md`, `handoffs/.gitkeep`, and `prompts/.gitkeep` in `cartly-lab`.
  - Permanently recorded Rule 0 (`git pull` before shipping/updating anything) and Rule 1 (only Orchestrator pushes to `main`).
- **Next Steps:**
  1. Receive user's exact WSL paths to generate `fetch-cartly-bundles.sh` and `apply-cartly-bundles.sh`.
  2. Bootstrap `deyoungjohn/cartly` (Next.js 15 + Prisma schema + CI workflow) and export `cartly-phase0-bootstrap.bundle.zip`.
  3. Begin Phase 1 (Fiber RPC client + envelope crypto + `spike-fiber-crypto.ts`).
