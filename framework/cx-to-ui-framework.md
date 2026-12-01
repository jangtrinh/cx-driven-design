# The 5-Layer CX-to-UI Framework

[English](cx-to-ui-framework.md) | [Tiếng Việt](cx-to-ui-framework.vi.md)

The CX-to-UI Framework converts physical service uncertainty into five ordered architectural layers. Each layer owns a specific user question, a concrete UI surface or calculation contract, and a verifiable pass/fail check.

---

## Architecture Overview

| Layer | Core CX Question | UI Surface / Mechanism | Verification Gate |
| --- | --- | --- | --- |
| **1. Anxiety & Expectation Audit** | What physical surprises trigger regret? | Pre-build CX domain inventory & zone taxonomy | All 20 audit items mapped to state or landmarks |
| **2. Sensory & Temporal Proof** | What will I actually see and hear at that hour? | Persistent Living Horizon + zone acoustic/view chips | Image, filter, mullions, and dB chip change with `time` & `zone` |
| **3. Direct On-Object Manipulation** | Can I inspect and adjust the real space directly? | Isometric Hairline floor/object canvas + Single Bottom Command Dock | Zero top control bars; 3D AABB `topoSortSolids` prevents clipping |
| **4. Physical & Ergonomic Constraints** | Will everyone in my group physically fit? | Anthropometric fit engine + silent-when-clean warnings + 1-click fix | Alerts appear only on `warn`/`bad`; no `"Comfortable"` filler badge |
| **5. Operations Handoff Brief** | Will the venue actually set it up this way? | Structured Host / Ops Prep Brief in confirmation payload | Exact dimensions, chair count, merges, and aisle needs serialized |

---

## Layer 1 — Anxiety & Expectation Audit

**Purpose:** Enumerate every irreversible physical risk before choosing components or writing layout CSS.

### Design Contract
1. **Irreversibility check:** Identify commitments the customer cannot casually undo once arrived (a celebratory dinner table, a 12-hour flight seat, a multi-night hotel room, a live concert seat, a clinic mobility path).
2. **Wayfinding anchors:** Map real entry and utility landmarks (`ENTRANCE`, `HOST`, `WC`/restrooms, elevators, security gates, stage/altar/window wall) so the spatial canvas never floats in a void.
3. **Zone taxonomy:** Replace generic tiers (`"Standard"`, `"VIP"`) with physically meaningful zones carrying explicit sensory attributes (`Skyline Window`, `Garden Terrace`, `Main Dining`, `Wine Lounge`, `Chef's Counter`).

### Verification Check
- Run the [20-point CX Anxiety Checklist](../skills/cx-driven-ui/references/cx-anxiety-checklist.md). Every unchecked spatial, acoustic, temporal, or ergonomic unknown must be resolved in state or explicitly documented as out of scope.

---

## Layer 2 — Sensory & Temporal Proof (Living Horizon)

**Purpose:** Eliminate the gap between promotional photography and the actual seat/room view at the booked hour.

### Design Contract
1. **Persistent Living Horizon:** Anchor the real photographic view above or behind the spatial stage (`.horizon-layer`), rather than burying photos inside a detached modal gallery.
2. **Time-coupled lighting:** Bind the horizon image and tone filters to the selected booking time (`08:30 Morning`, `12:30 Noon`, `17:30 Sunset`, `19:30 Twilight`, `21:00 Night`).
3. **Zone-authentic POV:** When the selected object faces inward (`kitchen` counter, `main` dining hall, `lounge` cellar, interior hotel courtyard, aisle-row flight seat), swap the horizon asset to the true interior view and hide exterior window mullions (`povMullionsEl.classList.toggle("hidden", zone !== "window")`).
4. **Sensory telemetry chips:** Surface measurable environmental expectations (`Quiet · 50 dB` vs. `Lively · 68 dB`, view framing, light quality) in compact chips (`.sensory-chips`) during full-view inspection.

### Verification Check
- Switching from `W2` (`19:30 Twilight`) to `W2` (`08:30 Morning`), then to `K1` (`Chef's Counter`), then to `L1` (`Wine Lounge`) updates the visual horizon, mullion visibility, pan offset (`panOffset`), and decibel tag without leaving the primary screen.

---

## Layer 3 — Direct On-Object Manipulation & Single Command Dock

**Purpose:** Keep the user's eyes and pointer on the physical object while confining global controls to one predictable bar.

### Design Contract
1. **Single Bottom Command Dock (`.bottom-dock`):** House party size, time trigger, active selection readout, mode tabs (`Hall`, `Table Seats`, `Full View`), and primary reserve CTA in one unified bottom bar. Top corners remain passive identity only.
2. **Direct canvas hit-testing:** Users tap tables directly on the isometric hall (`fpHost` via `unproj(fpC, sx, sy, 10)`) and tap seated guests or open floor circles directly on the isometric table stage (`arHost` via `unproj(arCam, sx, sy, 14)`).
3. **3D AABB Topological Depth Sorting (`topoSortSolids`):** Every extruded 3D primitive (`[x0, y0, z0, x1, y1, z1]`) must be topologically sorted before SVG DOM emission so nearer geometry never clips behind farther pedestals, banquettes, or tabletops.
4. **One single font family:** Enforce a single coherent typeface across HTML and SVG text (`--font: "Be Vietnam Pro", sans-serif` in SORA Rooftop) to prevent typographic fragmentation between technical labels and UI controls.

### Verification Check
- Inspect desktop (`1280 × 800`) and mobile (`390 × 844`) viewports: zero horizontal overflow, zero overlapping buttons in the top header, and zero Z-order clipping across round tables, merged tables, booths, and wheelchair models.

---

## Layer 4 — Physical & Ergonomic Constraints

**Purpose:** Replace naive integer seat counts with real millimeter/centimeter collision physics and silent-when-clean feedback.

### Design Contract
1. **Furniture envelope model:** Every physical station stores true geometry (`lengthCm`, `depthCm`, `baseSeats`, `maxChairs`, `mergeWith`, `boothSide`, `shape`).
2. **Anthropometric & mobility presets:** Provide fast presets (`Standard`, `Tall / Broad`, `Wheelchair`) plus progressive-disclosure custom controls (`heightCm`, `weightKg`) computing `widthCm`, `legroomCm`, and `needsAisle`.
3. **Deterministic collision rules:**
   - Rectangular side span: `(totalAvailable - totalNeeded) / items.length` vs. individual `slot.spanCm - metrics.widthCm`.
   - Round circumference ring: `(Math.PI * (dims.lengthCm + 44) - totalNeeded) / roundItems.length`.
   - Fixed booth legroom check: `boothClash = slot.isBooth && (slot.maxLegroomCm - metrics.legroomCm < 0)`.
4. **Silent-when-clean warning discipline:** Status pills (`#footer-badge`, `#bp-fit-pill`) remain `hidden` whenever `evalRes.overall === "good"`. Only surface `"Snug fit"` (`warn`), `"Tight fit"`, `"Booth clash"`, or `"N Unseated"` (`bad`). Never render `"Comfortable"` green filler badges.
5. **Actionable 1-click remediation:** When an error exists, compute the exact deterministic fix (`getSmartFixAction()`: `"Add N chairs"`, `"Merge A + B"`, or `"Move to open ends"`).

### Verification Check
- Load `?mode=arrange&preset=broad4`: `M1` top booth seats (`44 cm` limit) must flag `Booth clash`, highlight the clashed guest and booth in red, and offer `Move to open ends`. Clicking `Move to open ends` must move both broad/tall guests to `L1`/`R1` and hide the warning pill completely.

---

## Layer 5 — Operations Handoff Brief

**Purpose:** Ensure the physical venue executes the exact configuration validated by the user.

### Design Contract
1. **Structured prep summary:** At reservation confirmation, serialize hardware dimensions, total chairs (`activeChairCount`), merged table IDs, acoustic zone, worst clearance margin, and per-guest aisle/wheelchair requirements into a plain-language operational brief (`hostSpecEl`).
2. **Zero free-text guessing:** Operations staff should read actionable quantities (`"Arrange 4 chairs (150×85 cm). Guest 1 (Wide clearance: 79cm / 58cm legroom)"`), not ambiguous user comments.

### Verification Check
- Trigger reservation confirmation across three scenarios (2-guest window table, 7-guest merged `M6 + M3` or `T2 + T3`, and `broad4` moved to open ends) and verify the Host Prep Brief reflects exact current state.
