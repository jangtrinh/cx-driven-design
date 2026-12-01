# Blueprint 02: Hotel Room & Sensory Preview

[README](../README.md) | [5-Layer Framework](../framework/cx-to-ui-framework.md) | [Workflow](../workflows/cx-discovery-to-prototype.md) | [Live SORA Demo](https://jangtrinh.github.io/cx-driven-design/)

This specification translates the 5-Layer [CX-to-UI Framework](../framework/cx-to-ui-framework.md) from rooftop dining to multi-night hotel room selection.

---

## Why Standard Hotel Booking Fails CX

Hotel OTAs and brand portals ask guests to choose between identical labels (`"Deluxe King — City View"` vs. `"Deluxe King — Courtyard"`) backed by one staged daytime photograph. Guests arrive to discover:
- Room `402` sits directly across from the service elevator chime (`62 dB` overnight).
- West-facing floor-to-ceiling glass turns into a `32°C` solar greenhouse at `16:30`.
- The `"King"` room lacks `150 cm` wheelchair turning clearance or has a shallow `45 cm` desk unsuitable for two days of remote laptop work.

---

## 5-Layer Architecture Specification

### Layer 1 — Anxiety & Expectation Audit
- **Core irreversibility:** Multi-night stay; room switches mid-stay require repacking.
- **Required floor landmarks:** `ELEVATOR BANK`, `STAIRWELL`, `ICE / SERVICE CLOSET`, `ROOFTOP BAR BELOW/ABOVE`, `STREET FACADE`, `COURTYARD`.
- **Zone taxonomy:** `Quiet Courtyard Wing`, `High-Floor Skyline`, `Corner Terrace Suite`, `Accessible Step-Free Wing`.

### Layer 2 — Sensory & Temporal Proof (Living Horizon)
- **Floor-calibrated real window POV:** Instead of using one 20th-floor penthouse hero photo for every room, bind the Living Horizon image to `room.floorElevation` (`Floor 3` tree canopy vs. `Floor 18` skyline).
- **Solar azimuth & glare scrubber (`07:00` to `22:00`):** Replace SORA's dining-hour selector with a sunlight/night-glare scrubber tied to room compass bearing (`N`, `E`, `S`, `W`):
  - `E`-facing room at `08:00` -> direct morning sun + blackout curtain state.
  - `W`-facing room at `17:00` -> warm sunset glare + thermal/shade note.
- **Acoustic dB telemetry chips:** Compute real estimated `dB` from distance to elevator core, street arterial, and rooftop venue (`e.g., Quiet · 34 dB night` vs. `Street pulse · 49 dB`).

### Layer 3 — Direct On-Object Manipulation & Command Dock
- **Mode 1 (`Floor Wing`):** Hairline isometric wing map sorted via `topoSortSolids`, highlighting available rooms and showing acoustic halo rings around elevators and service doors.
- **Mode 2 (`Room Layout`):** Hairline isometric room cross-section showing exact bed footprint (`200 × 200 cm`), desk depth, luggage bench, and bathroom doorway width.
- **Mode 3 (`Window View`):** Full-screen pan-able horizon with floor-authentic mullion framing and sensory chips.
- **Bottom Command Dock:** Nights/dates, guest count, sun-hour trigger, selected room tag (`Floor 12 · 1208`), mode tabs, and `Book · €XXX` CTA.

### Layer 4 — Physical & Ergonomic Constraints
- **Guest & equipment profiles:**
  - `Standard Couple` -> default bed & circulation check.
  - `Tall Sleeper (195+ cm)` -> flags `200 cm` beds with footboards (`"Footboard clash — switch to 210 cm California King or open-foot frame"`).
  - `Remote Worker` -> checks desk surface depth (`>= 60 cm`) and chair clearance (`>= 75 cm` behind desk).
  - `Wheelchair / Mobility` -> verifies `>= 90 cm` bathroom doorway, `150 cm` turning radius beside bed, and roll-in shower clearance.
  - `Rollaway / Crib` -> tests physical floor placement without blocking egress paths; triggers `"Crib blocks balcony door — swap to 1210 corner layout"`.
- **Silent-when-clean rule:** No `"Spacious"` green badge when checks pass; show alerts only on clearance conflicts.

### Layer 5 — Operations Handoff Brief (`Housekeeping & Front Desk Brief`)
At confirmation, emit structured setup instructions:
```text
Housekeeping Prep Brief: Room 1208 (Quiet Courtyard · 34 dB). Open-foot King setup (no footboard); clear 150 cm turning radius on window side; pre-stage desk lamp & ergonomic task chair.
```

---

**Demos:** [01 SORA Rooftop](01-fnb-sora-rooftop.md) · [02 Hotel](02-hotel-room-preview.md) · [03 Aviation](03-aviation-seat-experience.md) · [04 Healthcare](04-healthcare-clinic-journey.md) · [05 Theater](05-theater-and-events.md)
