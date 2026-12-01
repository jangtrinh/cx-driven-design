# Six CX Failure Patterns in Booking & Spatial UI (and Their Remedies)

[English](02-cx-failure-patterns.md) | [Tiếng Việt](02-cx-failure-patterns.vi.md)

**Navigation:** [Why CX Drives UI/UX](01-why-cx-drives-uiux.md) · [5-Layer Framework](../framework/cx-to-ui-framework.md) · [Live Demo](https://jangtrinh.github.io/cx-driven-design/) · [README](../README.md)

Across hospitality, aviation, healthcare, and live venues, UI breakdowns trace back to six recurring architectural anti-patterns. Each pattern shifts physical uncertainty onto the customer while presenting a superficially tidy screen.

---

## Pattern 1: Abstract Identifiers

**Symptom:** Users select from opaque labels (`"Table 12"`, `"Room 408"`, `"Seat 23B"`, `"Booth C"`) in a dropdown, radio list, or unlabeled 2D rectangle grid with no orientation cues.

**Why it breaks CX:** An identifier carries zero spatial memory or physical relation. A guest choosing `K1` vs. `W2` cannot infer whether `K1` faces the open kitchen pass or the skyline glass, nor how close `L2` sits to the restrooms (`WC`) or the entry queue.

**Deterministic Remedy:**
- Render an architecturally proportional spatial map anchored to real physical landmarks: `ENTRANCE`, reception/host desk, `WC`/restrooms, perimeter glass, planters, and aisle gaps.
- In [SORA Rooftop](../docs/index.html), every one of the 19 tables sits at calibrated world coordinates (`wx`, `wy`) inside a Hairline isometric hall (`fpSvg`, `viewBox="0 0 760 360"`), paired with explicit `ENTRANCE` arrows, `HOST` desk, South-West `WC` alcove, and zone dividers.

---

## Pattern 2: Static Time Blindness

**Symptom:** The booking page shows a fixed hero photo (typically golden hour or bright midday) regardless of whether the user selects `08:30`, `12:30`, `17:30`, `19:30`, or `21:00`.

**Why it breaks CX:** Light angle, window glare, interior warmth, and ambiance shift completely across a day. In a west-facing hotel room or a window seat on a transatlantic flight, time of day determines whether the customer enjoys a sunset horizon or stares into blinding solar glare or a pitch-black reflection.

**Deterministic Remedy:**
- Bind the primary visual horizon directly to the `time` state and selected `zone`.
- In SORA Rooftop, the **Living Horizon** (`#horizon-layer`) loads dedicated relit skyline photography (`skyline-morning.jpg`, `skyline-noon.jpg`, `skyline-sunset.jpg`, `skyline-twilight.jpg`, `skyline-night.jpg`) and automatically swaps to interior POV assets (`kitchen-pass.jpg`, `interior-main-dining.jpg`, `interior-lounge.jpg`) with time-calibrated brightness/contrast filters when interior zones are selected.

---

## Pattern 3: One-Size-Fits-All Ergonomics

**Symptom:** Seat selection checks only integer capacity (`guestsCount <= seats`) and ignores guest stature, shoulder breadth, legroom depth, or mobility equipment.

**Why it breaks CX:** Four adults do not occupy identical physical volumes. A `192 cm / 118 kg` guest seated on a fixed `44 cm` banquette (`boothSide: "top"`) suffers immediate knee clash, while four `170 cm / 68 kg` guests fit without issue. In aviation, `29"` pitch differs dramatically for a `190 cm` passenger versus a `165 cm` passenger.

**Deterministic Remedy:**
- Parameterize physical furniture envelopes (`lengthCm`, `depthCm`, `maxLegroomCm`, `isBooth`) alongside per-guest anthropometry (`Standard`, `Tall / Broad`, `Wheelchair`, or custom `heightCm` / `weightKg`).
- Compute real-time slot clearance (`widthMargin`, `legroomMargin`, `boothClash`) and provide one-click deterministic remediation (`smartFixBtn`: `"Move to open ends"`, `"Add N chairs"`, or `"Merge M1 + M2"`).
- Crucially, **suppress status badges when fit is clean** (`footerBadgeEl.hidden = evalRes.overall === "good"`). Never clutter the interface with `"Comfortable"` filler badges.

---

## Pattern 4: Scattered Action Chrome

**Symptom:** Controls are fragmented across a sticky top navigation bar (date/guests), a left filter sidebar (zones), an inline tab strip (view modes), floating map zoom buttons, and a separate bottom checkout bar.

**Why it breaks CX:** Split attention forces repeated vertical eye travel between controls and the spatial canvas, shrinking the usable stage on laptop viewports (`1280 × 800`) and mobile screens.

**Deterministic Remedy:**
- Keep top corners passive (brand identity and date/time readout only).
- Consolidate all primary decision inputs (`guests`, `time`, selected table readout, `Hall / Table Seats / Full View` mode tabs, and `Reserve` CTA) into **one Bottom Command Dock** (`.bottom-dock`).
- Place contextual secondary triggers (such as the floating `time-tray` or per-guest `seat-popover`) directly anchored to the control or object that invoked them.

---

## Pattern 5: Unverified Constraints (Broken Depth & Fake Capacity)

**Symptom:** Custom spatial canvases suffer from painter's-algorithm clipping (table tops drawn behind legs, chairs overlapping walls, round tables overlapping adjacent guests) or allow users to reserve impossible setups (such as 7 guests at a 5-seat table without merging).

**Why it breaks CX:** Visual Z-clipping destroys spatial trust—if the diagram cannot render a chair behind a table without intersecting lines, users distrust the floorplan accuracy. Allowing invalid party counts creates guaranteed service failures at check-in.

**Deterministic Remedy:**
- Enforce strict 3D Axis-Aligned Bounding Box (AABB) topological depth sorting (`topoSortSolids`) across every extruded primitive (`pedestal`, `tabletop`, `banquette`, `planters`, `chairs`, `torsos`, `heads`, `wheelchair wheels`) so near geometry always occludes far geometry cleanly.
- Gate impossible states at selection time (`getFitCategory`: `standard`, `expand`, `merge`, `reserved`, `toosmall`) and auto-validate when party count changes (`ensureValidSelection`).

---

## Pattern 6: Lost Operations Context

**Symptom:** Confirmation screens show only `"Reservation Confirmed for 4 Guests at 19:30"`, discarding which chairs were added, which tables were merged, and which guest needs an open aisle end.

**Why it breaks CX:** Spatial precision during booking creates zero operational value if the host stand, housekeeping team, cabin crew, or clinic intake desk never receives the exact setup instructions.

**Deterministic Remedy:**
- Compile every spatial and ergonomic state variable into a deterministic **Operations Handoff Brief** inside the confirmation payload.
- In SORA Rooftop, `hostSpecEl` outputs exact hardware and placement instructions: e.g., `Host Prep Brief: Arrange 4 chairs (150×85 cm). Guest 1 (Wide clearance: 79cm / 58cm legroom); Guest 3 (Wide clearance: 73cm / 55cm legroom).`

---

**Next:** [5-Layer Framework](../framework/cx-to-ui-framework.md) · [Decision Matrix](../framework/decision-matrix.md) · [Live Demo](https://jangtrinh.github.io/cx-driven-design/) · [Tiếng Việt](02-cx-failure-patterns.vi.md)
