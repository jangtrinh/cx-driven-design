# CX Brainstorm Facilitator Protocol (Mode 1)

**Navigation:** [SKILL.md](../SKILL.md) · [20-Point Checklist](cx-anxiety-checklist.md) · [Industry Blueprints](industry-blueprints.md) · [Decision Matrix](../../../framework/decision-matrix.md) · [First Principles](../../../knowledge/00-first-principles.md)

Use this protocol whenever a user asks to brainstorm a product experience, diagnose conversion drop-off, evaluate a UX flow (`"WDYT"`, `"how should we approach"`, `"apply CX to X"`), or rethink a feature before writing code.

---

## Facilitator Guardrails

1. **Never dump 20 questions.** Select at most **5 diagnostic probes** internally; surface **1–3 blocking questions** to the user only if missing facts would change the recommended architectural tier. If the prompt already contains enough context, diagnose directly and present the 3-Tier Matrix.
2. **Never force physical/spatial patterns onto pure-digital flows.** Fintech checkouts, SaaS billing, and RBAC editors solve anxiety with total-cost ledgers, dry-run diffs, and undo contracts — not isometric floorplans.
3. **Never ship decorative tier options.** Every tier in the solution matrix must directly resolve a concrete user fear, with explicit trade-offs on build cost, speed for repeat users, and maintenance risk.

---

## Phase A: Frame the Moment of Regret & Score Risk (`0–8`)

Before proposing UI components, trace the customer or operator's timeline past the primary button (`Confirm`, `Pay`, `Book`, `Save`, `Order`).

1. **Name the Moment of Regret:**
   Complete this sentence for the specific domain:
   > *"The user clicks `[CTA]` expecting `[assumptions]`, then `[hours/days/minutes later]` discovers `[hidden consequence]` and wishes the UI had shown `[missing proof]` before they committed."*

2. **Score Risk & Uncertainty (`0–8` Total):**
   Score each factor `0`, `1`, or `2` (adapted cleanly from [Decision Matrix](../../../framework/decision-matrix.md) for both physical and digital products):

| Factor | `0` — Low | `1` — Moderate | `2` — High |
| --- | --- | --- | --- |
| **1. Irreversibility** | Instant free undo or swap (`1-click` revert, open seating) | Reversible with wait, fee, or manual support ticket | Locked funds, non-refundable ticket, irreversible state deletion, or multi-hour trapped physical span |
| **2. Outcome / Sensory Variance** | Every unit or execution behaves identically | Noticeable tier/window variance (`quiet vs. busy`, `weekday vs. weekend`) | Outcome swings sharply by lighting, noise dB, sightline, FX spread, bank cutoff, or downstream side effects |
| **3. Edge / Group / Blast-Radius Variance** | Single uniform user or isolated action | Pair coordination or minor dependency link | Mixed body heights/wheelchairs, group splitting, tight room/doorway geometry, or multi-user RBAC/webhook cascade |
| **4. Consequence Severity** | Mild inconvenience (`< 5 min` fix) | Noticeable delay, rework, or unexpected fee | Physical pain/exclusion, ruined milestone, lost revenue/access, costly bulky return, or compliance failure |

### Tier Recommendation by Total Score

| Total Score | Recommended Tier | Rule of Thumb |
| --- | --- | --- |
| **`0–2`** | **Tier 1 — Zero-Redesign Copy / Signal Fix** | Keep existing form/flow; replace ambiguous labels with concrete truth. |
| **`3–5`** | **Tier 2 — Targeted Consequence / Sensory Proof UI** | Add a focused proof surface (diff ledger, `p90` interval, size/clearance check, sensory chips) beside the commit CTA. |
| **`6–8`** | **Tier 3 — Full Spatial / Interactive Paradigm Shift** | Build direct on-object manipulation, 3D/isometric preview, or live simulation when inline text/tables cannot settle physical or coupled risk. |

---

## Phase B: Diagnostic Probes by Anxiety Archetype

Pick up to **5 relevant probes** across the four universal archetypes to expose hidden friction:

### Archetype A — Spatial & Physical Fit
- What real dimensions (`cm`, `mm`, doorway width, turn radius, legroom, weight limit) were flattened into an integer seat count or `S / M / L` tag?
- What sightline, solar glare, acoustic floor (`dB`), or travel orientation (`forward vs. backward`, `Sea vs. Mountain`) flips satisfaction at usage time?
- Who fails silently at the edges (`192 cm` stature, wheelchair `150 cm` turning circle, bulky delivery, group overflow)?

### Archetype B — Temporal & Waiting Uncertainty
- Does a single optimistic timestamp (`"15 min"`, `"2–3 days"`, `"10:15 slot"`) hide a fat `p90` tail, bank cutoff, or peak-hour queue?
- What happens between confirmation and service delivery (curb-to-desk walk, prep fasting, cold-chain handoff, customs delay)?
- What triggers proactive recovery before the user feels abandoned?

### Archetype C — Financial & Irreversible Risk
- What hidden fees, FX spreads, late penalties, taxes, or cancellation forfeitures appear only *after* commitment?
- If the user edits permissions, downgrades a plan, or revokes credentials, what downstream entities break immediately (`active users`, `API keys`, `webhooks`, `data retention`)?
- Is there an explicit grace/undo window, or a clean rollback contract when regret happens within 60 seconds?

### Archetype D — Cognitive & Operational Complexity
- What opaque internal IDs (`Plan Tier B`, `Table 14`, `SKU-99`, `Role: Contributor`) force users to guess or search forums?
- Are controls scattered across sticky navbars, drawers, and detached photo modals instead of anchored to the object/decision of truth?
- Does confirmation drop rich constraints into free-text notes, losing critical setup or audit details needed by operations staff or downstream systems?

---

## Phase C: Challenge Conventional Component-Library Defaults

Interrogate every conventional UI pattern in the existing or proposed screen:

> **Core Prompt:** *"What human consequence did this dropdown, single number, or toast erase?"*

| Conventional Default | What It Erases | CX Proof Replacement |
| --- | --- | --- |
| `<select>` dropdown (`"Window Table"`, `"Pro Plan"`, `"Size L"`) | Physical exposure, dropped features, exact cm tolerances | Zone/attribute pills, live consequence diff, measured fit band |
| Single point ETA (`"Arriving in 15 min"`, `"2 business days"`) | Tail latency, bank/courier cutoffs, prep buffer | Calibrated `min – median – p90` band + causal status (`"Delayed by customs/cutoff"`) |
| Static hero photo / 3D render on white | Scale vs. human body, lighting at booked hour, room clearance | Time/zone-bound POV or true-scale human silhouette + doorway check |
| Green `"Comfortable"` / `"All Good"` / `"Fair Rate"` badge | Real edge violations; trains users to ignore status UI | **Silent-when-clean** (`hidden` on pass); surface alert + 1-tap fix only on real breach |
| Generic `"Are you sure?"` modal | Actual entities affected (`3 admins`, `$42 FX loss`, `12 GB purged`) | Dry-run blast-radius diff ledger with itemized object counts |
| `"Confirmed!"` toast + truncated `"Notes"` field | Setup dimensions, aisle/wheelchair flags, settlement receipt | Structured Operations / Fulfillment / Audit Handoff Brief |

---

## Phase D: Output Format (3-Tier CX Solution Matrix)

Present every Mode 1 brainstorm response in this concise, decision-ready structure:

1. **Moment of Regret & Risk Score:** `X / 8` breakdown + active Archetypes (`A / B / C / D`).
2. **3-Tier CX Solution Matrix:**
   - **Tier 1 (Zero-Redesign Copy / Signal Fix):** Minimal UI change, lowest effort, ships in hours/days.
   - **Tier 2 (Targeted Consequence / Sensory Proof UI):** Focused inline proof module anchored near the decision CTA.
   - **Tier 3 (Full Spatial / Interactive Paradigm Shift):** Deep interactive simulation or spatial twin when physical/coupled stakes justify it.
3. **Honest Trade-Off & Anti-Overengineering Recommendation:** Name the exact recommended Tier, state why the higher Tier is unnecessary overhead (or why Tier 1 is dangerously insufficient), and note engineering/latency/repeat-user costs.
4. **Next Concrete Action:** Provide either the exact Mode 2 Pattern Pack invocation + build prompt OR `1–3` blocking clarifying questions (only if truly ambiguous).

---

## Three Worked Cross-Domain Examples (Non-F&B)

### Example 1: Fintech Cross-Border Transfer & BNPL Checkout
- **Prompt Context:** *"Conversion drops 34% on the final confirmation step of our international supplier/remittance transfer and pay-in-4 checkout."*
- **Moment of Regret:** Sender hits `Send $2,000` on Friday at `17:15`, expecting full delivery Monday morning; recipient actually receives `$1,942` on Wednesday after hidden FX spread, correspondent wire lift fees, and a missed bank cutoff — triggering supplier penalties.
- **Risk Score (`6 / 8`):** Irreversibility `2` (settled wire cannot claw back), Outcome Variance `2` (FX rate + weekend/holiday cutoff + correspondent deductions), Edge Variance `1` (corridor bank holidays / recipient currency limit), Severity `1` (supplier late fee / lost cash).
- **Active Archetypes:** **B (Temporal)** + **C (Financial & Risk)** + **D (Cognitive)**.
- **3-Tier CX Solution Matrix:**
  - *Tier 1 (Copy/Signal):* Replace `"Fee: $5 · 1–3 days"` with `"Total cost incl. FX markup: $58 · Estimated arrival: Mon 10:00 – Wed 16:00 (weekend bank cutoff active)"`.
  - *Tier 2 (Targeted Proof UI — Recommended):* Embed a live **Total-Cost & Settlement Truth Table** directly above the `Send` CTA showing exact principal, transparent FX spread vs. mid-market, intermediary fee lock, guaranteed **Recipient Gets Net**, `min–p90` arrival band, and a silent-when-clean alert that triggers `"Weekend cutoff missed — arrive Wed"` + 1-tap `"Switch to Instant Local Rail (+$4, arrives in 15 min)"` or `"30s Cancel Hold"`.
  - *Tier 3 (Paradigm Shift):* Interactive multi-corridor cashflow & installment calendar simulator comparing 4 payment rails side-by-side over 90 days.
- **Trade-Off Guard:** **Recommend Tier 2.** Tier 1 leaves correspondent fee shock unresolved; Tier 3 slows repeat weekly senders with calendar bloat. Pair Mode 2 implementation with [`patterns/financial-and-risk.md`](patterns/financial-and-risk.md).

### Example 2: E-Commerce Sectional Sofa & Fitted Apparel Purchase
- **Prompt Context:** *"Our furniture & tailored menswear storefront has a 28% return rate despite clean high-res product photography."*
- **Moment of Regret:** Buyer orders a `240 cm` L-shaped sofa that cannot clear a `76 cm` apartment stairwell corner, or buys a `Size L` wool coat that binds across broad shoulders (`52 cm`) and runs long in the sleeve.
- **Risk Score (`6 / 8`):** Irreversibility `1` (bulky freight return pickup fee + multi-week refund wait), Outcome Variance `2` (true apartment geometry & garment drape vary dramatically from studio shots), Edge Variance `2` (`99th` percentile stature, tight pre-war hallways/elevators), Severity `1` (failed delivery day off work + restocking fee).
- **Active Archetypes:** **A (Spatial & Physical Fit)** + **C (Return Risk)** + **D (Opaque `S/M/L` Codes)**.
- **3-Tier CX Solution Matrix:**
  - *Tier 1 (Copy/Signal):* Replace `"Fits 3–4 · Size L"` with minimum required doorway/hallway width (`"Requires >= 80 cm door width & 210 cm elevator diagonal"`), exact flat garment dimensions, and explicit return-pickup cost upfront.
  - *Tier 2 (Targeted Proof UI — Recommended for Apparel / Standard Furniture):* Show a **True-Scale Human Silhouette (`160` / `185 cm` toggle)** beside the item + inline **Doorway / Body Fit Validator** (height/chest or door width/elevator depth inputs) that stays silent when passing and surfaces `"Fails 76 cm hallway turn by 5 cm"` + 1-tap `"Show 2-piece modular version"` or `"Size XL (+3 cm shoulder)"`, emitting an itemized Delivery/Tailoring Brief at checkout.
  - *Tier 3 (Paradigm Shift — Recommended for Custom Modular Sectionals):* Interactive 2D/isometric room + hallway pass-through simulator where buyers drag walls, door swings, and sectional pieces to verify turning clearance before purchase.
- **Trade-Off Guard:** Use **Tier 2** for apparel and standard furniture (`2–3` inputs, high trust, fast); reserve **Tier 3** only for modular/custom multi-piece room planners (`> $1,500` items). Load [`patterns/ecommerce-and-config.md`](patterns/ecommerce-and-config.md) for Mode 2.

### Example 3: B2B SaaS Role Permissions Edit & Plan Downgrade
- **Prompt Context:** *"Admins hesitate to upgrade/downgrade seats or modify workspace RBAC policies and flood support after breaking production integrations."*
- **Moment of Regret:** An IT admin clicks `Save Role Changes` or `Confirm Downgrade` inside a clean modal and discovers 10 minutes later that 3 billing admins lost SSO access, 2 CI/CD webhooks silently paused, and 90 days of audit logs became locked behind an archived tier.
- **Risk Score (`5 / 8`):** Irreversibility `2` (broken production webhooks / revoked keys disrupt live teams immediately), Outcome Variance `1` (hidden cascading policy inheritance), Edge Variance `2` (multi-team role overrides, service accounts, orphan owners), Severity `1–2` (production incident / lockouts).
- **Active Archetypes:** **C (Financial & Irreversible Risk)** + **D (Cognitive & Operational Complexity)**.
- **3-Tier CX Solution Matrix:**
  - *Tier 1 (Copy/Signal):* Replace `"Are you sure you want to downgrade?"` with concrete static counts of features removed per tier.
  - *Tier 2 (Targeted Proof UI — Recommended):* Render a **Dry-Run Blast-Radius Diff** inline before the `Save / Downgrade` button becomes active: list exact live impacts (`"3 active users lose SSO"`, `"2 production webhooks stop"`, `"14 GB audit logs move to cold archive"`), keep green checks silent when zero resources break, attach 1-tap fixes (`"Reassign Service Account Owner"`, `"Export Audit Bundle Before Save"`), add a 24-hour soft-rollback grace window, and generate an immutable Admin Change Audit Brief.
  - *Tier 3 (Paradigm Shift):* Live interactive permission dependency graph + multi-persona `"Impersonate Role"` simulator across every workspace route.
- **Trade-Off Guard:** **Recommend Tier 2.** A force-directed RBAC graph (Tier 3) adds clutter without answering *"what breaks right now if I press Save?"* Tier 2 solves 95% of admin regret cleanly via [`patterns/financial-and-risk.md`](patterns/financial-and-risk.md).
