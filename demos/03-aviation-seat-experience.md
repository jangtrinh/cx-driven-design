# Blueprint 03: Aviation Seat & Cabin Clearance Experience

[README](../README.md) | [5-Layer Framework](../framework/cx-to-ui-framework.md) | [Workflow](../workflows/cx-discovery-to-prototype.md) | [Live SORA Demo](https://jangtrinh.github.io/cx-driven-design/)

This specification applies the 5-Layer [CX-to-UI Framework](../framework/cx-to-ui-framework.md) to commercial aircraft seat selection, replacing flat 2D square grids (`14A`–`38F`) with real ergonomic and sensory verification.

---

## Why Standard Seat Maps Fail CX

Airline seat maps display uniform rounded rectangles color-coded by fee tier. A passenger cannot verify before boarding that:
- Row `11A` on a narrowbody fuselage has a blank wall panel where a window ought to be (`missing window` row).
- A `190 cm` passenger's femur length exceeds `29"` (`73.6 cm`) economy pitch, causing sustained patella compression against the tray-table hinge.
- Fixed in-armrest entertainment trays at bulkhead row `1` or exit row `16` reduce usable hip width by `4.5 cm` compared to standard movable armrests.
- Sun direction across a 10-hour eastbound or westbound leg turns the starboard window into continuous glare, while seats near the aft galley suffer `78 dB` cart chatter and lavatory queue congestion.

---

## 5-Layer Architecture Specification

### Layer 1 — Anxiety & Expectation Audit
- **Core irreversibility:** Once cabin doors close, a full flight permits zero seat changes for 4 to 14 hours.
- **Required cabin landmarks:** `BOARDING DOOR L1`, `GALLEY`, `LAVATORY`, `WING BOX`, `EMERGENCY EXIT`, `BASSINET MOUNT`.
- **Zone taxonomy:** `Forward Cabin (Quiet)`, `Over-Wing (Engine Hum)`, `Exit / Bulkhead (Extra Pitch, Fixed Armrest)`, `Aft Galley Proximity`.

### Layer 2 — Sensory & Temporal Proof (Living Horizon)
- **True fuselage window alignment:** Bind the Living Horizon strip directly to `seat.windowOffsetCm` and `seat.overWing`:
  - `14A` shows the actual fuselage frame spacing—revealing if the window sits behind the passenger's shoulder or is blocked by an air-conditioning riser.
  - Over-wing rows (`18`–`24`) show the wing leading/trailing edge in the lower horizon instead of unobstructed sky.
- **Solar glare predictor by flight bearing & departure hour:** Replace static day/night toggles with a cruise-leg timeline (`Takeoff`, `Mid-Cruise`, `Descent`) calculating sun azimuth relative to port (`A`) vs. starboard (`F`) sides.
- **Acoustic & traffic chips:** Surface realistic cabin telemetry (`69 dB cruise` forward vs. `76 dB` behind wing/galley, plus `High lavatory queue` flag within `2` rows of toilets).

### Layer 3 — Direct On-Object Manipulation & Command Dock
- **Mode 1 (`Cabin Map`):** Hairline isometric fuselage deck (`topoSortSolids` across bulkheads, galley counters, and seat rows) showing wing chord, window port positions, and exit doors.
- **Mode 2 (`Seat Fit`):** Hairline isometric cross-section of the selected 3-seat bank (`A-B-C`) plus the seatback ahead, rendered with exact pitch, recline arc, under-seat IFE box, and armrest thickness.
- **Mode 3 (`Window POV`):** Eye-level fuselage view from that exact row, switching to an interior cabin-aisle view when an aisle seat (`C`/`D`) is selected.
- **Bottom Command Dock:** Passenger count, leg phase selector (`Takeoff / Cruise / Descent`), active seat readout (`14A · Exit Window`), mode tabs, and `Confirm Seat · €XX` CTA.

### Layer 4 — Physical & Ergonomic Constraints
- **Passenger anthropometry:**
  - `heightCm` -> derives seated buttock-to-knee length (`femurCm = 35 + (heightCm - 165) * 0.48`) and tests against `seatPitchCm - seatBackThicknessCm`.
  - `weightKg` / hip breadth -> tests against `effectiveSeatWidthCm` (subtracting `4.5 cm` on fixed bulkhead/exit tray armrests).
  - `Mobility / Transfer Aisle` -> flags seats lacking folding aisle armrests (`movableAisleArmrest === true`).
- **Deterministic clash states & 1-click fixes:**
  - `"Knee clash (-4 cm)"` when `femurCm > clearPitchCm` -> smart fix: `"Jump to Exit 16A (+14 cm)"`.
  - `"Fixed armrest squeeze"` on bulkhead for wide-clearance passengers -> smart fix: `"Move to 12C (movable armrest)"`.
  - `"Missing window"` advisory when selecting a blank-wall row on a window request.
- **Silent-when-clean rule:** Suppress status pills whenever pitch and width clear cleanly.

### Layer 5 — Operations Handoff Brief (`Gate & Cabin Prep Brief`)
At confirmation, generate exact boarding and cabin prep metadata:
```text
Cabin & Gate Brief: Seat 12C (Movable aisle armrest, 78 cm pitch). Pre-board aisle wheelchair transfer required; IFE box absent under 12B/12C for carry-on stowage.
```

---

**Demos:** [01 SORA Rooftop](01-fnb-sora-rooftop.md) · [02 Hotel](02-hotel-room-preview.md) · [03 Aviation](03-aviation-seat-experience.md) · [04 Healthcare](04-healthcare-clinic-journey.md) · [05 Theater](05-theater-and-events.md)
