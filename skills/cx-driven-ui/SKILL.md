---
name: cx-driven-ui
description: Generic CX-Driven UI/UX skill for BOTH interactive product brainstorming across any industry (SaaS, Fintech, E-commerce, Logistics, Healthcare, Hospitality, Rail/Aviation, F&B) and building/auditing high-trust interfaces. Diagnoses buyer anxiety across 4 universal archetypes, generates 3-tier solution options, enforces 5 universal CX invariants, and loads domain Pattern Packs on demand.
---

# CX-Driven UI & Product Experience Skill

Use this skill for both **product/UX brainstorming** and **UI implementation or code review** across any domain where buyer hesitation, irreversible choices, real-world constraints, or post-action fulfillment gaps create regret or conversion drop-off.

This skill folder (`skills/cx-driven-ui/`) is **100% self-contained** when copied standalone into `.agents/skills/cx-driven-ui`. When working inside the full `cx-driven-design` repository, use the companion links at the bottom of each section for deeper architectural specs and vertical case studies.

---

## Operating Mode Router (Auto-Detected from Prompt)

Detect the active mode from the user's request before responding or editing code:

| Trigger Cues | Active Mode | Primary Reference | Expected Output |
| --- | --- | --- | --- |
| `"brainstorm"`, `"WDYT"`, `"how should we approach"`, `"apply CX to X"`, `"why is conversion dropping"`, exploring a new product or flow | **Mode 1 — Interactive CX Brainstorm & Discovery** | [`references/brainstorm-protocol.md`](references/brainstorm-protocol.md) | Moment of Regret diagnosis, `0–8` Risk Score, archetype map, `<= 3` blocking questions (if needed), 3-Tier CX Solution Matrix, honest trade-off guard |
| `"build"`, `"prototype"`, `"implement"`, `"refactor"`, `"fix"`, `"audit"`, `"review UI"`, or writing/inspecting HTML/CSS/TS/React code | **Mode 2 — CX-to-UI Build & Verification** | [`references/cx-anxiety-checklist.md`](references/cx-anxiety-checklist.md) + relevant `references/patterns/*.md` | Code enforcing the 5 Universal CX Invariants, active Pattern Pack rules, structured confirmation handoff brief, and visual screenshot verification |

If the user asks to **brainstorm and prototype** in one turn, complete Mode 1's concise diagnosis and tier selection first, state the chosen Tier explicitly, then execute Mode 2.

---

## Mode 1 — Interactive CX Brainstorm & Discovery

Follow the facilitator workflow in [`references/brainstorm-protocol.md`](references/brainstorm-protocol.md):

1. **Frame the Moment of Regret & Score Risk (`0–8`):**
   - Identify the exact post-action moment where a user says *"If I had seen this before confirming, I would have chosen differently."*
   - Score `0–2` points on four dimensions (`0–8` total): **Irreversibility**, **Outcome / Sensory Variance**, **Edge / Group / Blast-Radius Variance**, and **Consequence Severity** (repo reference: [Decision Matrix](../../framework/decision-matrix.md)).

2. **Map the Scenario to the 4 Universal CX Anxiety Archetypes:**
   - **A. Spatial & Physical Fit:** Seat sightlines, anthropometric clearance, sun/glare/noise orientation, travel direction, room/doorway pass-through, hardware tolerances.
   - **B. Temporal & Waiting Uncertainty:** True wait or delivery confidence intervals (`min–median–p90`), queue position, bank/weekend cutoffs, arrival-to-service preparation.
   - **C. Financial & Irreversible Risk:** Hidden fees/FX spread, pre-commit total-cost truth, dry-run blast-radius diff before saving/downgrading, cancellation/penalty clarity, safe undo window.
   - **D. Cognitive & Operational Complexity:** Too many abstract SKUs/tiers/codes, scattered page chrome, opaque variant side-effects, lost staff/fulfillment/audit handoff context.

3. **Run Focused Discovery Probes (Hard Cap):**
   - Select up to **5 diagnostic probes** internally across the relevant archetypes.
   - Surface **1–3 blocking questions** to the user **only** when missing domain facts would flip the recommended architectural tier. **Never dump 20 questions at once.**

4. **Output the 3-Tier CX Solution Matrix + Anti-Overengineering Guard:**
   - **Tier 1 — Zero-Redesign Copy / Signal Fix:** Replace opaque codes, single point numbers, or generic disclaimers with truthful ranges, orientation tags, net-cost labels, or consequence copy inside existing UI components.
   - **Tier 2 — Targeted Consequence / Sensory Proof UI:** Embed a focused proof module (dry-run diff table, calibrated `min–median–p90` timeline, true-scale silhouette, sensory POV strip, or live doorway validator) directly next to the commit button.
   - **Tier 3 — Full Spatial / Interactive Paradigm Shift:** Build an interactive spatial twin, Hairline/isometric object manipulator, 3D eye-level preview, or multi-variable simulator when physical geometry or coupled constraints cannot be settled inline.
   - **Anti-Overengineering Guard:** Explicitly match scope to the `0–8` score (`0–2`: Tier 1; `3–5`: Tier 2; `6–8`: Tier 3). Never propose an isometric 3D canvas for a commodity lookup, password reset, or flat fintech checkout, and never propose a plain dropdown when high-irreversibility choices differ materially in physical fit, direction, acoustic exposure, or financial blast radius.

---

## Mode 2 — CX-to-UI Build & Verification

Enforce **ONLY the 5 Universal CX Invariants** across every domain. **Never** force spatial floorplans, Hairline isometric canvases, or Living Horizon banners onto Fintech, B2B SaaS, or Logistics interfaces where physical space is not the primary anxiety driver.

### The 5 Universal CX Invariants (All Domains)

1. **Proof Before Commitment:** Surface real physical, financial, or temporal consequences directly before the point of no return (`Pay`, `Reserve`, `Save Permissions`, `Confirm Order`), bound reactively to the chosen hour, payload, route, or variant.
2. **Focused Control Surface:** Keep top headers passive (title/context identity only; zero scattered date pickers, filters, or steppers). Consolidate primary controls and the primary CTA into one predictable surface anchored near the object or diff of truth, using one consistent font family across UI controls and SVG/diagram labels.
3. **Silent-When-Clean Alerts + 1-Tap Recovery:** Never render green `"Comfortable"`, `"All Good"`, or `"Safe Change"` filler badges when checks pass. Surface alerts (`warn` / `bad`) only when a real threshold breaks, and pair every alert with a deterministic 1-tap remediation or explicit grace/undo mechanism.
4. **Extreme-Edge & Real-Human Stress Test:** Explicitly validate against realistic outliers — tall/broad anthropometry (`192 cm / 118 kg`), wheelchair/mobility bays (`86 cm` width, `66 cm` legroom, `150 cm` turning circle), group overflow, reverse seat direction, `p90` latency/wait spikes, weekend FX cutoffs, zero-admin lockouts, and tight stairwell turns.
5. **Operational Handoff Contract & Visual Proof:** Emit a structured machine- or staff-actionable handoff brief at confirmation (physical prep dimensions, itemized settlement receipt, RBAC/billing diff record, or delivery/intake instructions) AND capture real rendered desktop (`1440`/`1280 px`) and mobile (`390`/`375 px`) screenshots with zero console errors or horizontal overflow.

### Contextual Pattern Pack Loader (Load On Demand)

Consult [`references/cx-anxiety-checklist.md`](references/cx-anxiety-checklist.md) and [`references/industry-blueprints.md`](references/industry-blueprints.md), then load **only** the Pattern Pack(s) matching the problem:

| Domain / Flow | Load Pattern Pack | Focus |
| --- | --- | --- |
| Seating, dining, hotels, aviation, rail, clinics, venues | [`references/patterns/spatial-and-booking.md`](references/patterns/spatial-and-booking.md) | Living Horizon, Single Bottom Command Dock, landmarks, 3D AABB `topoSortSolids`, anthropometrics & merge math |
| Cross-border FX, BNPL, billing, SaaS downgrades, IAM/RBAC | [`references/patterns/financial-and-risk.md`](references/patterns/financial-and-risk.md) | Cashflow/penalty simulator, total-cost truth table, dry-run blast-radius diff, undo/grace contracts |
| Healthcare clinics, courier/freight ETAs, queues, support SLAs | [`references/patterns/temporal-and-service.md`](references/patterns/temporal-and-service.md) | `min–median–p90` intervals, arrival-to-service wayfinding, sensory load, delay-recovery triggers |
| Furniture, apparel sizing, hardware/appliance configurators | [`references/patterns/ecommerce-and-config.md`](references/patterns/ecommerce-and-config.md) | True-scale silhouettes, doorway/turn bottlenecks, compatibility validators, return/installer briefs |

---

## Companion Repository References (Optional Outside Standalone Copies)

When working inside `cx-driven-design`, cross-check these normative files:
- [`../../knowledge/00-first-principles.md`](../../knowledge/00-first-principles.md) — 7 First Principles & 5-Question Mental Model
- [`../../framework/cx-to-ui-framework.md`](../../framework/cx-to-ui-framework.md) — 5-Layer spatial architecture specification
- [`../../framework/decision-matrix.md`](../../framework/decision-matrix.md) — 0–8 Complexity vs. Irreversibility matrix
- [`../../specs/01-spatial-data-schema.md`](../../specs/01-spatial-data-schema.md) — Normative TypeScript/JSON schema for physical spaces
- [`../../specs/02-ergonomic-and-constraint-engine.md`](../../specs/02-ergonomic-and-constraint-engine.md) — Normative anthropometric & clash equations
- [`../../specs/03-interaction-and-ia-spec.md`](../../specs/03-interaction-and-ia-spec.md) — Living Horizon, Bottom Command Dock, `topoSortSolids`
- [`../../specs/04-verification-and-qa-spec.md`](../../specs/04-verification-and-qa-spec.md) — Deterministic QA gates & 5-state visual proof matrix

---

## Pre-Ship Checklist (Modes 1 & 2)

### Mode 1 Deliverables Gate
1. Stated the exact **Moment of Regret** and scored risk (`0–8`) across all 4 factors.
2. Diagnosed active anxieties using the **4 Universal Archetypes** without dumping a survey (`<= 3` blocking questions only if ambiguous).
3. Delivered a concrete **3-Tier CX Solution Matrix** with an honest **Anti-Overengineering Guard** recommending the simplest tier that neutralizes regret.
4. Ended with one actionable next step (Mode 2 build prompt, prototype scope, or single unresolved decision).

### Mode 2 Build & QA Gate
1. Completed the 20-point audit in [`references/cx-anxiety-checklist.md`](references/cx-anxiety-checklist.md) and applied only the relevant Pattern Pack(s).
2. Verified all **5 Universal CX Invariants**: proof before commit, quiet top header + focused control surface, silent-when-clean badges + 1-tap fix, extreme-edge test cases, and structured operational/audit handoff brief.
3. For spatial/isometric builds: confirmed `topoSortSolids` depth sorting, `ENTRANCE`/`WC`/landmark anchoring, and single consistent font family.
4. Executed syntax, hygiene (zero emojis, zero local paths, zero broken links), and layout checks (`overflow none`, `0` console errors) per [Verification Spec](../../specs/04-verification-and-qa-spec.md).
5. Captured and visually inspected real desktop (`1440`/`1280 px`) and mobile (`390`/`375 px`) screenshots covering clean, blocked/error, remediation, and confirmation handoff states.
