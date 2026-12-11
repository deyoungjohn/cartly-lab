# AGENTS.md — Hard Rules for Cartly Agents

These rules are mandatory for every agent working on **Cartly** across `cartly-lab` (private) and `cartly` (public).

---

## Rule 0 — Sync Before Any Work (Permanent)
- **ALWAYS `git pull` both `cartly-lab` and `cartly` before reading, editing, branching, shipping, or updating anything.**
- Never work off stale local state. If `origin/main` is ahead, fast-forward or rebase before writing code or docs.

## Rule 1 — Main Branch Authority
- **Only the Orchestrator can push directly to `main`.**
- All other agents **must** create a feature/chore branch off `main`, push to that branch, and open a Pull Request to be reviewed and merged by the Orchestrator.
- Default branch on both repos is `main`. `master` is disallowed.
- Never force-push `main`. On feature branches, use `--force-with-lease` only when required.

## Rule 2 — Strict Two-Repository Separation
- **`cartly-lab` (private):** Internal docs only — `AGENTS.md`, `BUILD_PLAN.md`, `ORCHESTRATOR.md`, `MEMORY.md`, `FRICTION_LOG.md`, `blueprint.md`, `cloud_mode.md`, `handoffs/`, `prompts/`.
- **`cartly` (public):** Production application code, Prisma schema, tests, CI workflows (`.github/workflows/ci.yml`), and public `README.md`.
- **Never** copy internal lab files, `AGENTS.md`, `MEMORY.md`, `FRICTION_LOG.md`, secrets, or private handoffs into the public `cartly` repo.

## Rule 3 — Cloud-Mode Shipping Workflow
- Follow `cloud_mode.md` for all cloud-sandbox-to-WSL shipping:
  1. Work on a feature branch (`feat/<phase-name>`) in `cartly` and a chore branch (`chore/<phase>-memory-update`) in `cartly-lab`.
  2. Export verified incremental git bundles (`git bundle create` + `git bundle verify`), wrapped in `.bundle.zip` for transport.
  3. All PR worktrees in WSL MUST live inside `$LAB_DIR/worktrees/<branch>` — never outside `$LAB_DIR`.
  4. Keep `bundles/`, `worktrees/`, and the nested `cartly/` folder excluded locally via `.git/info/exclude` (never dirty tracked `.gitignore`).

## Rule 4 — Traceable Commits & Pull Requests
- Every code commit on a feature branch MUST include a structured multi-line commit body so PR descriptions populate automatically:
  ```text
  <type>(<scope>): <concise title>

  ## Summary
  ...

  ## Key Changes
  - ...

  ## Verification
  - ...
  ```

## Rule 5 — Mandatory Quality Gate Before Shipping
- Before committing or exporting any code bundle in `cartly`, run and pass the full local gate:
  ```bash
  npm run clean && npm run build && npm run typecheck && npm test
  ```
- Never ship failing tests, broken types, or unverified Fiber RPC assumptions.

## Rule 6 — Permanent Memory & Friction Discipline
- **`MEMORY.md`:** Update after every completed phase, architectural change, or shipped fix. It is the single source of truth for current state.
- **`FRICTION_LOG.md`:** Log every bug, wrong assumption, Fiber RPC quirk, or environment issue along with its root cause and verified fix.
- **`ORCHESTRATOR.md`:** Record every non-trivial architectural decision as a numbered ADR.

## Rule 7 — Non-Negotiable Product Invariants
1. **Mandatory Product Type Gate:** Merchants MUST choose `DIGITAL` or `PHYSICAL` before creating a product. There is no "optional digital attachment on any product."
   - `DIGITAL` → Envelope AES-256-GCM encryption + Fiber HTLC preimage-as-decryption-key (`new_invoice(payment_preimage=preimage_i)`).
   - `PHYSICAL` → Standard Fiber checkout + shipping collection + inventory decrement + HMAC-SHA256 signed `order.paid` webhook.
2. **Never expose Fiber JSON-RPC to the browser:** All `fnn` calls run strictly server-side.
3. **2-Line Embed (`embed.js`) is built LAST:** Core dashboard, hosted payment links, hosted checkout, and live demo store must work end-to-end before building `public/embed.js`.
4. **Honest Working vs. Mocked Disclosure:** Core Fiber settlement, preimage decryption, webhooks, and receipts must run live on Fiber testnet. Document clearly that "Pay with Demo Wallet" uses Cartly's hosted testnet Demo Buyer FNN due to the absence of a shared public LSP.

## Locked UI Rule: No Arrows in Buttons or Links
- **Never** include arrow characters (`→`, `↗`, `←`, `↖`, `↘`, `↙`, `➜`, `➔`, `➤`, `⟶`, `->`) or arrow SVG icons (`arrowLeft`, `arrowRight`, top-right diagonal arrows) inside buttons, links, CTAs, emails, or PDF action labels anywhere on the site.
- Enforced automatically by CI in `cartly/src/lib/__tests__/ui-invariants.test.ts`.
