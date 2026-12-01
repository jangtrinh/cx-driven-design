# Blueprint 05: Live Theater, Concert & Event Seating

[README](../README.md) | [5-Layer Framework](../framework/cx-to-ui-framework.md) | [Workflow](../workflows/cx-discovery-to-prototype.md) | [Live SORA Demo](https://jangtrinh.github.io/cx-driven-design/)

This specification applies the 5-Layer [CX-to-UI Framework](../framework/cx-to-ui-framework.md) to performing arts venues, stadiums, and lecture halls, replacing flat dot-matrix seat charts with real 3D sightlines, acoustic cones, and ergonomic neighbor checks.

---

## Why Standard Event Seat Maps Fail CX

Ticketing platforms show thousands of colored circles on a flat 2D arc labeled `"Section B — Row G — Seat 14"`. Buyers pay full price only to encounter:
- A balcony overhang or lighting rig truss cutting off the top third of the stage or proscenium screen.
- Extreme off-axis parallax (`> 42°`) leaving upstage performers invisible behind stage wings.
- A steep-floor / shallow-riser row where a `190 cm` patron in front blocks `40%` of the stage for a `162 cm` patron behind.
- Wheelchair bays placed far from companion seats or requiring an unassisted stair climb from the concourse.

---

## 5-Layer Architecture Specification

### Layer 1 — Anxiety & Expectation Audit
- **Core irreversibility:** Non-refundable tickets locked to a single performance timestamp.
- **Required venue landmarks:** `STAGE EDGE`, `PROSCENIUM / SCREEN`, `PA SPEAKER ARRAYS`, `BALCONY OVERHANG LINE`, `CONCOURSE ENTRY`, `ACCESSIBLE WC`, `STEP-FREE LIFT`.
- **Zone taxonomy:** `Center Orchestra (Direct Axis)`, `Front Dress Circle (Elevated Full Sightline)`, `Side Box (Angled Parallax)`, `Under-Balcony (Acoustic Shadow)`, `Accessible Platform + Companion`.

### Layer 2 — Sensory & Temporal Proof (Living Horizon)
- **True seat-axis stage preview:** Bind the Living Horizon to the exact row elevation (`z`), lateral offset (`panOffset`), and balcony overhang line:
  - Selecting `Row S` under the balcony visibly renders the upper soffit framing edge.
  - Selecting extreme side seats updates stage crop angle (`panOffset`) so users see the exact wing occlusion before purchasing.
- **Showtime / Lighting mode:** Toggle between `House Lights On` (entry orientation) and `Performance Dark` (stage spill vs. exit-sign glare).
- **Acoustic & proximity chips:** Show calibrated telemetry (`Balanced · 82 dB`, `Near PA stack · 94 dB`, `25 m to WC / zero stairs`).

### Layer 3 — Direct On-Object Manipulation & Command Dock
- **Mode 1 (`Venue Bowl`):** Hairline isometric tiered auditorium (`topoSortSolids` across orchestra floor, balcony deck, stage apron, and guardrails) showing entry vomitories and accessible concourse paths.
- **Mode 2 (`Row & Sightline`):** Hairline isometric cross-section of the selected row plus two rows ahead, showing riser drop (`cm`), legroom pitch, and a visual sightline ray from the guest's seated eye height over the row-ahead head height to the stage downstage edge.
- **Mode 3 (`Stage POV`):** Full-screen eye-level stage horizon with pan drag and acoustic/sightline chips.
- **Bottom Command Dock:** Party size (`1`–`6`), performance time trigger (`Matinee 14:00` / `Evening 19:30`), active seat readout (`Orch G14–G15`), mode tabs, and `Reserve Seats · €XXX` CTA.

### Layer 4 — Physical & Ergonomic Constraints
- **Patron profiles:**
  - `Standard` (`170 cm` seated eye height).
  - `Petite / Child` (`152 cm` or booster-seat flag) -> tests vertical sightline clearance over an average `178 cm` patron in the row directly ahead.
  - `Tall / Long Legroom` (`190+ cm`) -> checks row pitch (`82 cm` orchestra vs. `74 cm` upper balcony) and flags knee compression.
  - `Wheelchair Bay + Companion` -> locks adjacent companion seat automatically (`pairedLock`) and verifies step-free concourse access (`0` stairs).
  - `Transfer Aisle` -> checks folding aisle armrest availability for patrons transferring from a wheelchair into a fixed seat.
- **Deterministic clash checks & 1-click fixes:**
  - `"Sightline blocked (-8°)"` on flat rear orchestra for a `158 cm` patron -> smart fix: `"Move to Dress Circle B14 (unobstructed riser)"`.
  - `"Balcony pitch tight"` for `192 cm` patron -> smart fix: `"Switch to Aisle G1 (+12 cm legroom)"`.
- **Silent-when-clean rule:** Suppress status badges when sightline, legroom, and companion pairing pass cleanly.

### Layer 5 — Operations Handoff Brief (`Box Office & Usher Prep Brief`)
At confirmation, emit structured venue-operations instructions:
```text
Usher Prep Brief: Orchestra Row G, Seats 14-15 (Step-free Concourse Entry B, 22 m to Accessible WC). Unlock transfer aisle armrest on G14; stage booster cushion on G15; wheelchair stowage at Concourse Bay 2.
```

---

**Demos:** [01 SORA Rooftop](01-fnb-sora-rooftop.md) · [02 Hotel](02-hotel-room-preview.md) · [03 Aviation](03-aviation-seat-experience.md) · [04 Healthcare](04-healthcare-clinic-journey.md) · [05 Theater](05-theater-and-events.md)
