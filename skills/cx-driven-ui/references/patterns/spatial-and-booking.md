# Pattern Pack: Spatial & Booking UIs

**Navigation:** [SKILL.md](../../SKILL.md) · [Brainstorm Protocol](../brainstorm-protocol.md) · [20-Point Checklist](../cx-anxiety-checklist.md) · [Industry Blueprints](../industry-blueprints.md)

**Load this pack when:** designing or auditing physical-space reservation interfaces — restaurants, hotels, airline cabins, heritage/passenger rail, live theaters/stadiums, outpatient exam suites, or coworking venues where seat orientation, lighting, acoustics, wayfinding, or body clearance drive satisfaction.

**Repository Deep References (optional outside standalone copies):** [SORA Demo Case Study](../../../../demos/01-fnb-sora-rooftop.md) · [Tùng Đường's Hue–Da Nang Train](../../../../demos/06-heritage-train-hue-danang.md) · [Spec 01: Spatial Schema](../../../../specs/01-spatial-data-schema.md) · [Spec 02: Ergonomic Engine](../../../../specs/02-ergonomic-and-constraint-engine.md) · [Spec 03: Interaction & IA](../../../../specs/03-interaction-and-ia-spec.md) · [Spec 04: QA](../../../../specs/04-verification-and-qa-spec.md)

---

## 1. Living Horizon Over Detached Galleries

- **Never** bury venue, cabin, or window imagery inside a marketing photo carousel or modal gallery.
- Anchor one persistent **Living Horizon** (`.horizon-layer`) directly above or behind the spatial stage, reactive to both **selected time of day** (`08:30`, `12:30`, `17:30`, `19:30`, `21:00`, or solar azimuth) and **selected zone POV**.
- **True interior vs. exterior switching:** When an inward zone is selected (open kitchen pass, interior dining hall, wine lounge, courtyard wing, aisle-row cabin), swap the horizon asset to the true interior view and hide exterior window mullions (`povMullionsEl.classList.toggle("hidden", zone !== "window")`). Never fake exterior views for interior units.
- **Sensory & directional proof:** Pair the horizon with measurable sensory tags (`Quiet · 50 dB` vs. `Lively · 68 dB`, solar glare side, window occlusion) or an inline eye-level camera view such as **"Ngồi thử" (Try Sitting)** on directional rail/theater seats.
- **GPU-composited transitions:** Reveal and pan `.horizon-layer` via `clip-path` and `transform: translate3d(...) scale(...)` rather than animating `height`, `top`, or `margin`.

---

## 2. Single Bottom Command Dock & Passive Top Corners

- Keep top corners quiet: top-left holds passive identity (`brand-mark` venue title, date, floor/level only — zero buttons or pickers); top-right holds at most two compact pill triggers (`Playbook`, dynamic `View from {id}`).
- Consolidate all primary state controls into **one Bottom Command Dock (`.bottom-dock`)**:
  - **Left:** Party/guest count stepper + time-of-day trigger (`aria-controls="time-tray"`).
  - **Center:** Selected unit readout (`zone · unit · setup`) + conditional fit badge (`hidden` when clean).
  - **Right:** View mode tabs (`Hall / Carriage`, `Seat / Room Fit`, `Full View`) + primary `Reserve / Confirm` CTA.
- Anchor secondary trays (`#time-tray`, `#seat-popover`) directly to their trigger or tapped canvas object, hiding competing quick bars whenever a tray opens (`time-tray-open`).
- **Single Consistent Font Family:** Enforce one coherent font family across HTML HUD controls, inputs, badges, and SVG architectural text (`svg text { font-family: var(--font); }`).

---

## 3. Architectural Wayfinding & Directional Landmarks

Never render tables, rooms, or seats floating in an unlabeled void. Stamp real physical anchors directly onto the spatial canvas:
- **Building & hospitality anchors:** `ENTRANCE` approach vector arrow, `HOST` / reception counter, `WC` / restrooms alcove with doorway gap, aisles, structural columns, planters, and zone dividers ([Spec 01](../../../../specs/01-spatial-data-schema.md)).
- **Transit & rail anchors (Hue–Da Nang Heritage Train pattern):** Live **carriage travel-direction arrow** (`Hue -> Da Nang` vs. `Da Nang -> Hue`), explicit geographic rail labels (**Sea Side** vs. **Mountain Side**) flipping dynamically with route direction, and per-seat forward/reverse glyphs.
- **Aviation & theater anchors:** `STAGE` / proscenium axis, `BALCONY OVERHANG`, `PA` speakers, fuselage `WING BOX`, `GALLEY`, `LAVATORY`, and `EXIT` doors.

---

## 4. Isometric Hairline Rendering, `topoSortSolids` & Pointer Hit-Testing

When rendering extruded 3D furniture, booths, planters, seats, or guests in an isometric SVG/canvas scene:

1. **3D AABB Topological Depth Sort (`topoSortSolids`):**
   - Never sort solids by naive center-point distance (painter's algorithm fails on wide tables, banquettes, round surfaces, and adjacent chairs).
   - Represent every primitive with world-space 3D bounds `box: [x0, y0, z0, x1, y1, z1]` (plus optional `roundTop` flag for circular tabletops).
   - Determine pairwise draw order `A` before `B`:
     - Check strict Z separation first (`A.box[5] <= B.box[2] + 0.05` -> lower object draws first).
     - Handle circular tabletops explicitly against neighboring solids so legs/pedestals never poke through tabletops.
     - Fall back to 3D axis separation (`boxBehind(a, b)` along camera depth axes).
   - Run Kahn's topological sort (`indeg`, priority tie-break `((b[0]+b[3]) + (b[1]+b[4])) * 0.5 + (b[2]+b[5]) * 0.25`) with cycle-safe fallback.
2. **Inverse Projection Hit-Testing (`unproj`):**
   - Map screen pointer `(sx, sy)` back onto the world floor plane via `unproj(camera, sx, sy, zPlane)` so users tap tables, chairs, booths, or open floor slots directly on the scene without guesswork hitboxes.

---

## 5. Anthropometric Clearance, Merge Math & Silent-When-Clean Rules

Replace raw seat counts (`guests <= seats`) with deterministic physical geometry ([Spec 02](../../../../specs/02-ergonomic-and-constraint-engine.md)):

### Normative Anthropometric Equations (`computeGuestMetrics`)
- **Wheelchair bay override:** `{ widthCm: 86, legroomCm: 66, needsAisle: true, label: "Wheelchair bay" }` (renders explicit wheelchair geometry and step-free aisle check).
- **Continuous body envelope (`heightCm` in `[150, 205]`, `weightKg` in `[45, 150]`):**
  ```text
  widthCm    = round(clamp(48, 90, 50 + max(0, weightKg - 60) * 0.44 + max(0, heightCm - 170) * 0.26))
  legroomCm  = round(40 + max(0, heightCm - 165) * 0.65)
  needsAisle = legroomCm >= 52 || widthCm >= 74
  ```
- **Fast presets + progressive disclosure:** Offer one-click presets (`Standard: 170 cm / 68 kg`, `Tall / Broad: 188 cm / 114 kg`, `Wheelchair`), exposing custom sliders/steppers inside the seat popover.

### Slot Geometry & Collision Checks
- **Rectangular spans:** Side slot width `spanCm = L / sideCount`. Top booth slots (`boothSide === "top"`) cap `maxLegroomCm = 44 cm` vs. open-chair `74 cm`.
- **Round tables (`shape === "round"`):** `slotRadius = L / 2 + 34`, circumference chord span `chordSpan = round((2 * Math.PI * (L / 2 + 22)) / max(activeCount, 2))`.
- **Unit merging & capacity gating (`getFitCategory`):**
  - Gate units in order: `reserved` -> `standard` (`gCount <= baseSeats`) -> `expand` (`<= maxChairs`) -> `merge` (`partner` available and `<= tbl.maxChairs + partner.maxChairs`, setting `lengthCm = tbl.lengthCm + partner.lengthCm`) -> `toosmall` (non-selectable).
- **Directional seat check (Transit/Rail):** Evaluate `dot(seatFacingVector, travelDirectionVector) < 0`.

### Silent-When-Clean Alerts & 1-Tap Fixes
- Keep `#footer-badge` and `#bp-fit-pill` **`hidden` whenever `overall === "good"`**. **Never** display green `"Comfortable"` or `"All Good"` filler badges.
- Surface `warn` / `bad` pills **only** on real constraint violations, paired with a deterministic 1-tap fix:
  - Fixed booth knee clash (`legroomCm > 44`) -> highlight booth + guest in red -> `Move to open ends` (`L1` / `R1`).
  - Reverse-facing rail seat -> inline warning -> `Switch to forward seat` (preserving Sea/Mountain side).
  - Unseated party overflow -> `Add N chairs` or `Merge A + B`.

---

## 6. Operations Handoff Brief & Mandatory Visual Proof

- **Confirmation payload:** Emit a plain-language, exact **Operations / Host / Cabin Prep Brief** containing unit IDs, merged unit dimensions (`150×85 cm`), active chair count, acoustic zone, worst clearance margin, orientation/side lock (`Forward · Sea Side`), and individual wheelchair/wide-clearance requirements.
- **5-State Visual Proof Matrix (verify via rendered desktop + mobile screenshots with `0` console errors):**
  1. Default hall/carriage view (landmarks, Living Horizon, clean dock with zero `"Comfortable"` filler).
  2. Active clash state (red highlight + actionable 1-tap smart fix).
  3. Remediation / complex geometry state (round or merged table proving zero `topoSortSolids` Z-clipping, warning hidden post-fix).
  4. Interior/zone POV switch + mobile viewport (`390 × 844` / `375 × 812`) with `overflow none`.
  5. Confirmation modal showing live Operations Prep Brief.
