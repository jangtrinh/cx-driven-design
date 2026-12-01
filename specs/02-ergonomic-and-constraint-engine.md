# Ergonomic & Constraint Engine Specification

[README](../README.md) | [First Principles](../knowledge/00-first-principles.md) | [5-Layer Framework](../framework/cx-to-ui-framework.md) | [Live SORA Demo](https://jangtrinh.github.io/cx-driven-design/)

**Status:** Normative  
**Reference Implementation:** [`docs/index.html`](../docs/index.html) lines 1360–1664, 2145–2165, 2339–2341  
**Cross-Industry Generalizations:** [Hotel (`02`)](../demos/02-hotel-room-preview.md) · [Aviation (`03`)](../demos/03-aviation-seat-experience.md) · [Healthcare (`04`)](../demos/04-healthcare-clinic-journey.md) · [Theater (`05`)](../demos/05-theater-and-events.md) · [Heritage Train (`06`)](../demos/06-heritage-train-hue-danang.md)

---

## 1. Anthropometric Mapping (`computeGuestMetrics`)

Every seated guest converts body dimensions or mobility hardware into centimeter clearance envelopes (`docs/index.html` lines 1364–1374).

### 1.1 Normative Equations

Given `GuestProfile` `g = { id, preset, heightCm, weightKg }`:

1. **Wheelchair Bay Override (`g.preset === "wheelchair"`):**
   ```js
   if (g.preset === "wheelchair") {
     return { widthCm: 86, legroomCm: 66, needsAisle: true, label: "Wheelchair bay" };
   }
   ```
2. **Continuous Anthropometric Mapping (`standard`, `extra`, `custom`):**
   ```js
   const widthCm = Math.round(
     Math.max(
       48,
       Math.min(
         90,
         50 + Math.max(0, g.weightKg - 60) * 0.44 + Math.max(0, g.heightCm - 170) * 0.26
       )
     )
   );
   const legroomCm = Math.round(40 + Math.max(0, g.heightCm - 165) * 0.65);
   const needsAisle = legroomCm >= 52 || widthCm >= 74;
   const label =
     widthCm >= 74 ? "Wide clearance" : legroomCm >= 52 ? "Extra legroom" : "Standard";
   ```

### 1.2 Verified Reference Outputs

| Profile / Preset | `heightCm` | `weightKg` | `widthCm` | `legroomCm` | `needsAisle` | `label` |
| --- | --- | --- | --- | --- | --- | --- |
| `standard` default | `170` | `68` | `54` | `43` | `false` | `"Standard"` |
| `extra` (`Tall / Broad`) | `188` | `114` | `78` | `55` | `true` | `"Wide clearance"` |
| `wheelchair` | `170` | `72` | `86` | `66` | `true` | `"Wheelchair bay"` |
| `broad4` Guest 1 | `192` | `118` | `81` | `58` | `true` | `"Wide clearance"` |
| `broad4` Guest 3 | `188` | `108` | `76` | `55` | `true` | `"Wide clearance"` |
| `overflow7` Guest 2 | `186` | `84` | `65` | `54` | `true` | `"Extra legroom"` |

Input stepper bounds (`docs/index.html` lines 2444–2447): `heightCm` is clamped to `[150, 205]` in `2 cm` increments; `weightKg` is clamped to `[45, 150]` in `4 kg` increments.

---

## 2. Table Capability & Fit Category Gating

Before slot generation, `getFitCategory(tbl, gCount)` (`docs/index.html` lines 1376–1394) gates hall selection and auto-selection (`ensureValidSelection`):

- `partner`: `TABLES.find((t) => t.id === tbl.mergeWith)` where `partner && !partner.reserved`.
- `singleMax`: `tbl.maxChairs`.
- `mergedMax`: `partner ? tbl.maxChairs + partner.maxChairs : tbl.maxChairs`.

| Condition (Evaluated in Order) | Returned Category | Floorplan Behavior |
| --- | --- | --- |
| `tbl.reserved === true` | `"reserved"` | Dim stroke (`.lo`); non-selectable (`cursor: not-allowed` in mini-HUD) |
| `gCount <= tbl.baseSeats` | `"standard"` | Selectable; `extraChairs = 0`, `merged = false` |
| `gCount <= singleMax` | `"expand"` | Selectable; bright center dot on floorplan; sets `extraChairs = gCount - baseSeats` |
| `partner && gCount <= mergedMax` | `"merge"` | Selectable; sets `state.merged = true`, `extraChairs = max(0, gCount - (tbl.baseSeats + partner.baseSeats))` |
| Otherwise | `"toosmall"` | Dim stroke (`.lo`); blocked from pointer selection |

When merged (`state.merged && partner`), `getPhysicalDimensions(tbl)` computes:
- `lengthCm = tbl.lengthCm + partner.lengthCm`
- `depthCm = tbl.depthCm`
- `maxChairs = tbl.maxChairs + partner.maxChairs`
- `baseSeats = tbl.baseSeats + partner.baseSeats`

---

## 3. Slot Generation (`generateSlots`)

`activeCount = Math.min(dims.maxChairs, Math.max(1, dims.baseSeats + state.extraChairs))` (`docs/index.html` lines 1411–1493).

### 3.1 Radial Circumference Slots (`tbl.shape === "round" && !state.merged`)

Let `L = dims.lengthCm` and `R = L / 2`:
- `slotRadius = R + 34` (cm from table center)
- `chordSpan = Math.round((2 * Math.PI * (R + 22)) / Math.max(activeCount, 2))`
- For `i = 0 .. activeCount - 1`:
  - `theta = -Math.PI * 0.75 + (i / activeCount) * Math.PI * 2`
  - `c = Math.cos(theta)`, `s = Math.sin(theta)`
  - `side = Math.abs(c) >= Math.abs(s) ? (c < 0 ? "left" : "right") : (s < 0 ? "top" : "bottom")`
  - `cx = Math.round(slotRadius * c)`, `cy = Math.round(slotRadius * s)`
  - `spanCm = chordSpan`, `isBooth = false`, `maxLegroomCm = 76`, `active = true`

### 3.2 Rectangular Slots & Open-End Ghost Rings (`shape === "rect"` or merged)

First resolve side counts `(topN, botN, leftN, rightN)`:

| `activeCount` / Rule | `topN` | `botN` | `leftN` | `rightN` |
| --- | --- | --- | --- | --- |
| `tbl.zone === "kitchen"` | `0` | `activeCount` | `0` | `0` |
| `<= 2` | `activeCount === 2 ? 1 : 0` | `1` | `0` | `0` |
| `3` | `1` | `1` | `1` | `0` |
| `4` | `2` | `2` | `0` | `0` |
| `5` | `2` | `2` | `1` | `0` |
| `6` (`L >= 220 cm`) | `3` | `3` | `0` | `0` |
| `6` (`L < 220 cm`) | `2` | `2` | `1` | `1` |
| `7` (`L >= 220 cm`) | `3` | `3` | `1` | `0` |
| `7` (`L < 220 cm`) | `3` | `2` | `1` | `1` |
| `>= 8` | `ceil((activeCount - 2) / 2)` | `floor((activeCount - 2) / 2)` | `1` | `1` |

Slot coordinates and constraints (`D = dims.depthCm`):
- **Top & Bottom rows (`addSide`):**
  - `spanCm = L / count`
  - `cx = -L / 2 + spanCm * (i + 0.5)`
  - `cy = side === "top" ? -D / 2 - 34 : D / 2 + 34`
  - `isBooth = (side === "top" && tbl.boothSide === "top")`
  - `maxLegroomCm = isBooth ? 44 : 74`
- **Open Ends (`tbl.zone !== "kitchen"`):**
  - Always emits `L1` (`cx = -L / 2 - 34, cy = 0, spanCm = D + 8, isBooth = false, maxLegroomCm = 76, active = leftN > 0`) and `R1` (`cx = L / 2 + 34, cy = 0, spanCm = D + 8, isBooth = false, maxLegroomCm = 76, active = rightN > 0`).
  - Inactive end slots render as dashed floor ghost circles (`r = 7` in world units) so a guest can click directly to move onto an open end (`moveActiveGuestToSlot`).
- **4-Guest Booth Open-End Persistence (`M1`):** When `state.slotAssignments.length === slots.length && state.guestsCount === 4 && tbl.id === "M1" && !state.merged` and either `L1` or `R1` holds a guest, `slots.forEach((s, idx) => { s.active = state.slotAssignments[idx] !== null && state.slotAssignments[idx] !== undefined; })` preserves the 4-chair end-shifted layout.

---

## 4. Collision & Clearance Rules (`evaluateFit`)

`evaluateFit()` (`docs/index.html` lines 1523–1588) computes per-slot margins and overall table state:

### 4.1 Rectangular Side Group & Individual Slot Checks

For each occupied `side ∈ { top, bottom, left, right }`:

```js
const totalAvailable = (side === "left" || side === "right") ? dims.depthCm + 8 : dims.lengthCm;
const totalNeeded = items.reduce((sum, it) => sum + it.metrics.widthCm, 0);
const groupMargin = (totalAvailable - totalNeeded) / items.length;

// Per seated guest `it`:
const seatMargin = Math.min(groupMargin, it.slot.spanCm - it.metrics.widthCm);
const legroomMargin = it.slot.maxLegroomCm - it.metrics.legroomCm;
const boothClash = it.slot.isBooth && legroomMargin < 0;
const effectiveMargin = Math.round(Math.min(seatMargin, boothClash ? legroomMargin : 99));
```

- **Booth Depth Limit:** `maxLegroomCm = 44 cm` on any slot with `isBooth === true` (`M1`–`M4` top edge). Any guest with `legroomCm > 44` (`heightCm >= 172 cm`, or `wheelchair`) triggers `boothClash = true` immediately.

### 4.2 Round Ring Chord Clearance

When `isRound && roundItems.length > 0`:

```js
const circumference = Math.PI * (dims.lengthCm + 44);
const totalNeeded = roundItems.reduce((sum, it) => sum + it.metrics.widthCm, 0);
const ringMargin = (circumference - totalNeeded) / roundItems.length;

// Per seated guest `it`:
const seatMargin = Math.min(ringMargin, it.slot.spanCm - it.metrics.widthCm);
const legroomMargin = it.slot.maxLegroomCm - it.metrics.legroomCm; // maxLegroomCm = 76
const effectiveMargin = Math.round(seatMargin);
```

### 4.3 Slot & Overall Thresholds

Per slot:
- `status = "bad"` if `boothClash || effectiveMargin < -4`
- `status = "warn"` if `-4 <= effectiveMargin < 6`
- `status = "good"` if `!boothClash && effectiveMargin >= 6`

Overall evaluation (strict precedence):
1. **Unseated check:** Collect all guest indices `0 <= i < state.guestsCount` missing from `state.slotAssignments`. If `unseated.length > 0` -> `overall = "bad"`, `verdictLabel = "${unseated.length} Unseated"`.
2. **Booth clash / tight width:** Else if `hasBoothClash || worstMargin < -4` -> `overall = "bad"`, `verdictLabel = hasBoothClash ? "Booth clash" : "Tight fit"`.
3. **Snug warning:** Else if `worstMargin < 6` -> `overall = "warn"`, `verdictLabel = "Snug fit"`.
4. **Clean pass:** Else -> `overall = "good"`, `verdictLabel = "Comfortable"`. (If no guests seated, `worstMargin` defaults from sentinel `99` to `20`.)

### 4.4 Worked Verification (`preset=broad4` on `M1`)

- **Initial (`M1`, `150 × 85 cm`, `boothSide: "top"`):**
  - Top booth (`T1`, `T2`, `spanCm = 75`, `maxLegroomCm = 44`) holds Guest 1 (`81 cm` width, `58 cm` legroom) and Guest 2 (`51 cm` width, `42 cm` legroom).
  - `groupMargin = (150 - 132) / 2 = +9 cm`; Guest 1 `seatMargin = min(9, 75 - 81) = -6 cm`; `legroomMargin = 44 - 58 = -14 cm` -> `boothClash = true`, `effectiveMargin = -14 cm`, `overall = "bad"`, `verdictLabel = "Booth clash"`.
- **After `Move to open ends`:**
  - `L1` (`spanCm = 93`, `maxLegroomCm = 76`) holds Guest 1 -> `seatMargin = +12 cm`, `legroomMargin = +18 cm`.
  - `R1` (`spanCm = 93`, `maxLegroomCm = 76`) holds Guest 3 -> `seatMargin = +17 cm`, `legroomMargin = +21 cm`.
  - `T1` (`spanCm = 75`, `maxLegroomCm = 44`) holds Guest 4 (`50 cm` width, `40 cm` legroom) -> `seatMargin = +25 cm`, `legroomMargin = +4 cm`.
  - `B1` (`spanCm = 75`, `maxLegroomCm = 74`) holds Guest 2 (`51 cm` width, `42 cm` legroom) -> `seatMargin = +24 cm`, `legroomMargin = +32 cm`.
  - Result: `worstMargin = +12 cm`, `overall = "good"`, badge hidden.

---

## 5. Generalizable Transit & Venue Constraint Rules

Beyond dining tables, the same constraint engine evaluates directional and dimensional invariants from [`demos/02`](../demos/02-hotel-room-preview.md)–[`06`](../demos/06-heritage-train-hue-danang.md):

### 5.1 Transit Orientation Rule (Hue–Da Nang Heritage Train)

When `VenueConfig.travelDirectionVector` (`D = [dx, dy]`) and `PhysicalUnit.orientationDeg` (`seatFacingVector = [cos(rad), sin(rad)]` in matching route space) are present:

```ts
const facingDot =
  seatFacingVector[0] * travelDirectionVector[0] +
  seatFacingVector[1] * travelDirectionVector[1];
const isReverseSeat = facingDot < 0;
```

- If `dot(seatFacingVector, travelDirectionVector) < 0`: mark slot `status = "bad"`, surface `"Reverse seat"`, and offer one-click `Switch to forward seat` preserving `sideRail` (`"sea"` vs. `"mountain"`) when available.
- If `facingDot >= 0`: stay silent (`overall = "good"`).

### 5.2 Cross-Industry Parametric Constraints

| Industry Vertical | Primary Constraint Formula | Clash Condition | Deterministic Smart Fix |
| --- | --- | --- | --- |
| **Hotel (`02`)** | `bedClearance = bedLengthCm - heightCm`; `turnRadius >= 150` | `bedClearance < 10` or `doorWidthCm < 90` | `Switch to open-foot King / Suite 1210` |
| **Aviation (`03`)** | `femurCm = 35 + (heightCm - 165) * 0.48`; `effectiveWidthCm` (`-4.5` on fixed tray) | `femurCm > pitchCm - seatBackCm` or `widthCm > effectiveWidthCm` | `Jump to Exit 16A` or `Move to 12C (movable armrest)` |
| **Healthcare (`04`)** | `corridorDistanceM <= 40`, `turningRadiusCm >= 150`, `zoneDb <= patientThresholdDb` | `turningRadiusCm < 150` or `zoneDb > thresholdDb` | `Switch to Suite 104` or `Select 08:00 Quiet Bay` |
| **Theater (`05`)** | Vertical sightline ray over row-ahead `178 cm` head height; `pairedCompanionId` | `sightlineSlope < stageTopSlope` or `rowPitch < femurCm` | `Move to Dress Circle B14` or `Switch to Aisle G1` |

---

## 6. Silent-When-Clean State Machine & `SmartFix` Solver

### 6.1 Silent-When-Clean UI Contract

```text
evalRes.overall === "good"
   ├── #footer-badge.hidden = true   (#footer-badge.innerHTML = "")
   ├── #bp-fit-pill.hidden  = true   (#bp-fit-pill.innerHTML = "")
   ├── CSS: .fit-pill.good { display: none; }
   └── #live-status (sr-only aria-live="polite") still updates for screen readers

evalRes.overall === "warn" | "bad"
   ├── #footer-badge.hidden = false  (.fit-pill.warn -> "Snug fit")
   ├── #bp-fit-pill.hidden  = false  (.fit-pill.bad  -> "Booth clash" | "Tight fit" | "N Unseated")
   └── #smart-fix-btn.classList.toggle("visible", fix !== null)
```

Normative rule: **Never** render green `"Comfortable"`, `"Good fit"`, or `"Available"` status pills in clean states. Reserve visible warning/error pills strictly for `warn` and `bad`.

### 6.2 Deterministic `SmartFix` Priority Chain (`getSmartFixAction`)

Evaluated in strict priority order (`docs/index.html` lines 1590–1636):

1. **Resolve Unseated Overflow (`evalRes.unseated.length > 0`):**
   - If `state.guestsCount <= singleMax`:
     - `need = state.guestsCount - evalRes.activeChairCount`
     - Label: `` `Add ${need} ${need === 1 ? "chair" : "chairs"}` ``
     - Action: `state.extraChairs = Math.min(singleMax - tbl.baseSeats, state.extraChairs + need); assignGuestsToActiveSlots();`
   - Else if `partner && !state.merged && state.guestsCount <= mergedMax`:
     - Label: `` `Merge ${tbl.id} + ${partner.id}` ``
     - Action: `state.merged = true; state.extraChairs = Math.max(0, state.guestsCount - (tbl.baseSeats + partner.baseSeats)); assignGuestsToActiveSlots();`
2. **Resolve Ergonomic Clash / Tight Fit (`evalRes.overall !== "good"`):**
   - If `tbl.zone !== "kitchen" && state.guestsCount === 4 && tbl.boothSide === "top" && !state.merged`:
     - Sort `state.guests` descending by `m.widthCm + m.legroomCm`.
     - Label: `"Move to open ends"`
     - Action: Assign `broad[0]` -> `L1`, `broad[1]` -> `R1`, `broad[2]` -> `B1`, `broad[3]` -> `T1`.
   - Else if `partner && !state.merged`:
     - Label: `` `Merge ${tbl.id} + ${partner.id}` ``
     - Action: `state.merged = true; state.extraChairs = Math.max(0, state.guestsCount - (tbl.baseSeats + partner.baseSeats)); assignGuestsToActiveSlots();`
3. **Cross-Domain Directional / Acoustic Fix Extension:**
   - If `dot(seatFacingVector, travelDirectionVector) < 0` (`06-heritage-train`):
     - Label: `"Switch to forward seat"` -> jump to nearest available forward-facing unit on matching `sideRail`.
4. **No Valid Fix:** Returns `null` (`smartFixBtn` remains hidden).

---

**Specs:** [01 Spatial Data Schema](01-spatial-data-schema.md) · [02 Ergonomic & Constraint Engine](02-ergonomic-and-constraint-engine.md) · [03 Interaction & IA Spec](03-interaction-and-ia-spec.md) · [04 Verification & QA Spec](04-verification-and-qa-spec.md)
