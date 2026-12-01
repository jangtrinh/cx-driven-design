# Pattern Pack: Financial, Billing & Irreversible Risk UIs

**Navigation:** [SKILL.md](../../SKILL.md) · [Brainstorm Protocol](../brainstorm-protocol.md) · [20-Point Checklist](../cx-anxiety-checklist.md) · [Industry Blueprints](../industry-blueprints.md)

**Load this pack when:** building or auditing Fintech transfers, FX/remittance, BNPL/lending checkouts, SaaS plan upgrades/downgrades, billing seat adjustments, IAM/RBAC permission editors, API key/webhook changes, or any irreversible state mutation.

**Repository Deep References (optional outside standalone copies):** [Decision Matrix](../../../../framework/decision-matrix.md) · [First Principles](../../../../knowledge/00-first-principles.md)

**Anti-Overengineering Guard:** Never force isometric canvases or Living Horizon banners onto financial checkouts or admin settings flows. Apply the **5 Universal CX Invariants** using truthful numbers, dry-run entity diffs, safe grace periods, and auditable receipts.

---

## 1. Total-Cost Truth Table Before Final CTA (Fintech / Checkout)

**CX Failure Mode:** Showing `"$0 fee"` or `"From 0% APR"` at step 1, then hiding a 2.8% FX markup, intermediary wire deduction, late-fee compounding, or weekend settlement slip inside fine-print tooltips or post-receipt emails.

### Required UI Contract
- Anchor a **Total-Cost Truth Table** directly above or beside the final commit CTA (`Send`, `Lock Rate`, `Confirm Plan`) showing:
  1. **Headline Principal / Base Amount**
  2. **All Explicit & Implicit Deductions:** platform fee, quoted FX rate vs. live mid-market reference (`spread %` and currency delta), tax/VAT, and potential correspondent bank lift (`$0` guaranteed vs. `up to $25` unguaranteed).
  3. **Guaranteed Net Outcome:** exact amount credited to recipient (`Recipient Gets Exactly: €1,814.20`) or total cash out over life of loan/installment (`Total Repaid: $1,084.00 across 4 payments`).
  4. **Cutoff & Settlement Band:** honest arrival window (`Mon 09:00 – Wed 17:00`) factoring weekends/holidays (`"Friday 17:15 cutoff missed — Next-day rail unavailable"`).

---

## 2. Pre-Commit Cashflow & Penalty Simulator (BNPL / Subscriptions / Lending)

- Replace abstract `"4 interest-free payments"` or `"Pro Annual"` cards with an **interactive pre-commit schedule** tied to today's actual calendar date:
  - Exact auto-debit dates (`Dec 01`, `Dec 15`, `Dec 29`, `Jan 12`) and exact dollar amounts.
  - Explicit **downside rules** surfaced cleanly on toggle or threshold breach: late fee trigger (`+$15 after 48h grace`), early-payoff savings (`$0 penalty`), proration credit on mid-cycle downgrade, and auto-renewal notice timing.
- Keep payment/billing controls inside **one focused summary & action bar** rather than scattering promo codes, currency switches, and rail selectors across top headers and collapsible accordions.

---

## 3. Dry-Run Blast-Radius Diff (SaaS RBAC, Plan Downgrades & Destructive Ops)

**CX Failure Mode:** Replacing a consequential workspace mutation with a vague modal reading *"Are you sure you want to downgrade to Starter?"* or *"Save 14 permission edits?"* — causing accidental admin lockouts, dead CI/CD webhooks, or orphaned audit archives.

### Required UI Contract
Before enabling final confirmation, run a **synchronous dry-run simulation** against live workspace state and emit an entity-level **Blast-Radius Diff**:
- **Affected People & Access:** exact count and names (`"3 Workspace Admins lose SSO login; 2 active API tokens become read-only"`).
- **Broken Automations & Integrations:** exact integration IDs (`"Webhook prod-deploy-hook pauses at 00:00 UTC"`).
- **Data & Retention Cliff:** exact storage/history impact (`"14 GB of >90-day audit logs move to locked cold archive — downloadable for 7 days"`).
- **Deterministic 1-Tap Mitigations:** attach inline fix actions beside each blocker rather than forcing the user to abandon checkout (`"Assign Backup Owner"`, `"Export Audit Bundle (.zip)"`, `"Keep Webhook Add-On (+$12/mo)"`).

---

## 4. Silent-When-Clean Alerts & Reversible Undo Contracts

- **Silent-when-clean rule:** Never render green `"Good Rate"`, `"Safe Edit"`, or `"Healthy Permissions"` filler badges when risk checks pass cleanly. Keep the status pill hidden until an anomaly occurs.
- **When a real breach occurs (`warn` / `bad`):**
  - Example triggers: zero remaining billing admins (`admin lockout`), FX slippage exceeding user threshold (`> 1.5%`), cutoff miss pushing settlement past invoice due date, or production token revocation.
  - Pair every warning with a **1-tap remediation** (`"Switch to Instant Rail (+$4)"`, `"Add secondary admin"`, `"Revert draft edits"`).
- **Explicit Reversibility Contract:**
  - If reversible: show a visible countdown grace period (`"30s Hold — Undo Transfer"` or `"24h Soft Rollback"`), confirming zero penalty within that window.
  - If irreversible: state lock finality cleanly (`"Instant ledger settlement — cannot be clawed back after Confirm"`).

---

## 5. Extreme-Edge Stress Tests & Operations Audit Brief

### Mandatory Boundary Stress Tests
1. **Zero-admin / orphan-owner edit:** Confirm UI blocks removing the last billing/security owner and offers 1-tap owner reassignment.
2. **Friday 17:15 / holiday bank cutoff:** Confirm arrival SLA shifts honestly from `2h` to `next banking window + p90` with an instant rail fallback if available.
3. **Max/min limits & currency rounding:** Test `0.01`, fractional cents, daily limit caps, and fee-exceeding-principal micro-transfers (`Net Received <= 0` blocked cleanly).
4. **Partial failure / downgrade clash:** Test downgrading a plan with active SSO + `> tier` seat count (`"6 active seats exceed 5-seat limit — select 1 seat to deactivate before downgrade"`).

### Confirmation Handoff Contract (`Settlement Receipt / Audit Brief`)
Every confirmation screen must emit a compact, verifiable record useful to both buyer and finance/security/support teams:
- **Fintech example:** `Settlement Brief: Transfer #TX-9042 · Send $2,000.00 USD -> Guaranteed Net €1,814.20 EUR (Rate 0.9182 locked for 15m; Fee $22.40; Instant Rail; Arrival Mon 09:00–11:30; Cancel Hold expires 14:22:30 UTC).`
- **SaaS example:** `Admin Audit Brief: Plan Downgrade Starter ($49/mo effective Jan 01) · 2 Webhooks preserved · Audit Archive exported · Backup Admin: @linh.tran · Rollback ID: RB-441 (valid 24h).`

### Visual Proof Gate
Verify desktop (`1440 px`) and mobile (`390 px`) screenshots covering: clean default state (no green filler pills), triggered warning/blast-radius diff state with 1-tap fix, post-fix clean state, and final Handoff Audit Brief modal/page with `0` console errors and `0` horizontal overflow.
