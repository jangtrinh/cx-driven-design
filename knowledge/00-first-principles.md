# First Principles & Way of Thinking

[README](../README.md) | [Tiếng Việt](00-first-principles.vi.md) | [Why CX](01-why-cx-drives-uiux.md) | [5-Layer Framework](../framework/cx-to-ui-framework.md) | [Specs Overview](../specs/01-spatial-data-schema.md) | [Live Demo](https://jangtrinh.github.io/cx-driven-design/)

Before selecting a component library, drafting wireframes, or writing layout CSS, a product team needs an engineering ground truth for why physical-service interfaces succeed or fail. Most booking tools fail not from broken UI controls, but from modeling physical space as an abstract form.

This document defines the **7 First Principles** behind CX-Driven Design and the **5-Question Mental Model** used to audit, design, and verify physical-service interfaces across dining, rail, aviation, hospitality, live venues, and healthcare.

---

## Part 1: The 7 First Principles of CX-Driven Design

### Principle 1: Reality Precedes Interface

**Core law:** The UI is not the product. The UI is a pre-arrival simulation and proof contract for an impending physical hour, sightline, ambient noise floor, temperature, and piece of furniture.

When a restaurant app displays five staged sunset photographs above a dropdown reading `Window Table — 2 Guests`, it severs aesthetics from commitment. In **SORA Rooftop v5**, selecting `W2` (`Skyline Window`) at `19:30 Twilight` renders the actual twilight skyline behind window mullions, while selecting `K1` (`Chef's Counter`) swaps the horizon to the inward-facing open kitchen pass (`68 dB`) because that seat never sees the skyline. In **Hotel Room Preview**, a `3rd-floor` courtyard room never borrows a `20th-floor` penthouse photo.

- **Failure mode:** Treating environmental context as marketing decoration rather than stateful seat/room telemetry.
- **Architectural consequence:** Bind view assets, lighting filters, acoustic readings, and sightline crops directly to the selected physical unit and booking timestamp.

---

### Principle 2: Irreversibility Dictates Proof Depth

**Core law:** The harder it is to swap, leave, or recover after arrival, the deeper the pre-booking sensory and geometric proof must be.

Not every transaction requires a spatial twin. Ordering standard takeout coffee is trivial to recover from; committing to an irreversible physical span is not:

| Domain | Irreversible Commitment | Required Pre-Booking Proof |
| --- | --- | --- |
| **Hue–Da Nang Heritage Train** (Tùng Đường) | Sold-out 3-hour coastal leg along Hai Van Pass (`HĐ1`–`HĐ4`) | Route travel vector, `Sea Side` vs. `Mountain Side` rail labels, per-seat forward/reverse glyphs, and **"Ngồi thử"** 3D eye-level carriage camera |
| **SORA Rooftop v5** | Sold-out Friday evening celebration (`19:30`) with €10–€15/guest deposit | Floorplan wayfinding (`ENTRANCE`, `HOST`, `WC`), time-calibrated horizon, ergonomic clearance check |
| **Aviation** (`demos/03`) | 4–14 hour flight after cabin doors lock | Fuselage window alignment (`11A` blank wall check), femur pitch clearance, solar glare side, galley/lavatory `dB` |
| **Theater & Events** (`demos/05`) | Non-refundable performance timestamp | Row elevation sightline ray over patron ahead, balcony overhang crop, `PA` speaker proximity, step-free companion lock |
| **Hotel & Clinic** (`demos/02`, `04`) | Multi-night stay or delayed outpatient care | Solar azimuth glare by hour, overnight `dB` near elevators, `150 cm` wheelchair transfer circle from curb to exam room |

If switching seats or rooms after arrival triggers embarrassment, extra fees, or ruined time, flat text IDs are an architectural defect.

---

### Principle 3: No Average Human Exists

**Core law:** Designing for a single "average" guest (`170 cm`, able-bodied, party of 2) guarantees physical failure at real human edges.

Standard booking engines treat seats as dimensionless integers (`guests: 4 -> 4 seats`). Physical furniture enforces hard centimeter envelopes:

- **Booth legroom ceiling:** In SORA Rooftop v5, booths `M1`–`M4` (`boothSide: "top"`) cap legroom at `44 cm`. A `192 cm` / `118 kg` guest (`legroomCm = 58 cm`) booked into a 4-seat booth suffers immediate knee compression even though the seat counter reads available.
- **Radial crowding:** Round table `W4` (`120 × 120 cm`) distributes its effective chair ring (`Math.PI * (120 + 44)`) across seated bodies; broad-shouldered guests hit shoulder interference before nominal seat count maxes out.
- **Mobility hardware:** A wheelchair slot requires `86 cm` width, `66 cm` legroom, and unobstructed aisle access (`needsAisle: true`)—or `90 cm` door width and `150 cm` turning clearance in hotel and clinic suites.
- **Group overflow:** A 7-person party selecting a 5-seat slab (`M6`) cannot silently squeeze two extra chairs without merging adjacent geometry (`M3 + M6` or `T2 + T3`).

Systems must model body variance and party geometry explicitly via fast presets (`Standard`, `Tall / Broad`, `Wheelchair`) and progressive custom inputs (`heightCm`, `weightKg`), never by hiding behind averages.

---

### Principle 4: Show Physics, Not Labels

**Core law:** Replace opaque inventory codes (`Table 14`, `Carriage 2 · Seat 18`, `Room 402`, `Section B · Row G`) with measurable physical cues—vectors, facing arrows, centimeter envelopes, decibel zones, and hour-by-hour sunlight.

Labels require tribal knowledge or off-platform forum research; physics is self-evident in one look:

- **Direction and orientation:** On Tùng Đường's Hue–Da Nang Heritage Train, fixed opposing seat banks cause roughly half of every carriage to ride backward depending on route direction (`Hue -> Da Nang` vs. `Da Nang -> Hue`). Stamping live travel-direction arrows, per-seat forward/reverse glyphs, and explicit **Sea Side / Mountain Side** rail labels removes all directional guesswork.
- **Acoustics and zone exposure:** SORA Rooftop exposes calibrated decibel expectations (`Quiet · 50 dB` at Skyline Window, `Warm · 52 dB` in Wine Lounge, `Lively · 68 dB` at Chef's Counter) alongside physical landmarks (`ENTRANCE`, `HOST`, `WC`).
- **True 3D depth order:** In isometric spatial canvases, sorting solids by 3D AABB topology (`topoSortSolids`) prevents tabletops, chairs, and pedestals from clipping out of order—preserving physical truth on screen.

---

### Principle 5: One Surface of Truth, Direct On-Object Control

**Core law:** Keep the user's eyes and pointer anchored on the spatial canvas; consolidate party, time, active selection, view mode, and confirmation into a single bottom command dock.

Fragmented UI splits attention across top filter bars, side drawers, modal photo galleries, and checkout forms. Every eye jump away from the floorplan breaks spatial orientation.

- **Single Bottom Command Dock:** In SORA Rooftop v5, one bottom dock holds party count, booking hour (`08:30`–`21:00`), selected table readout (`W2 · €30`), view mode tabs (`Hall`, `Table Seats`, `Full View`), and the primary reserve CTA.
- **Direct on-object manipulation:** Users tap tables directly on the isometric hall, tap individual chairs or open floor slots directly on the table stage to seat or rearrange guests, and click into **"Ngồi thử"** (Try Sitting) directly from a train seat to fly the camera to eye level.
- **Typographic discipline:** Enforce one coherent font family across HTML HUD and SVG canvas labels so technical dimensions and spatial telemetry read as a single surface of truth.

---

### Principle 6: Silence When Safe, Precision When Blocked

**Core law:** Stay completely silent when every physical constraint passes cleanly; alert only when a real constraint breaks, and pair every alert with a deterministic 1-tap fix.

Green filler badges such as `"Comfortable"`, `"Good Fit"`, or `"Recommended"` train users to ignore status UI and add visual clutter to healthy states.

| Context | Clean State Behavior | Blocked State Behavior | Deterministic 1-Tap Fix |
| --- | --- | --- | --- |
| **SORA Rooftop (`M1` Booth)** | Fit pill hidden (`overall === "good"`) | Red booth & guest silhouette + `"Booth clash"` (`44 cm` limit vs. `58 cm` legroom) | `Move to open ends` (`L1` / `R1`) |
| **SORA Rooftop (`M6`, 7 guests)** | Fit pill hidden once merged | `"2 Unseated"` / overflow flag on 5-seat slab | `Merge M3 + M6` or `Add N chairs` |
| **Heritage Train (Tùng Đường)** | Silent acceptance on forward-facing seat | Inline warning on reverse-facing seat (`dot(seatFacing, trainDirection) < 0`) | 1-tap switch to equivalent forward-facing seat |
| **Aviation / Clinic (`demos/03`, `04`)** | No status pill on passing pitch/transfer | `"Knee clash (-4 cm)"` or `"High waiting load (64 dB)"` | `Jump to Exit 16A` or `Select 08:00 Quiet Bay` |

---

### Principle 7: A Digital Promise Without an Operational Contract Is a Lie

**Core law:** Every layout, ergonomic, and orientation decision validated by the guest must compile deterministically into a structured Operations Handoff Brief before arrival.

Free-text booking notes (`"tall guest, please give extra room"`) get truncated on POS terminals or overlooked during rush setup. If the screen promises a merged table, an open-end chair swap, a forward-facing coastal seat, or a `150 cm` wheelchair transfer bay, operations must receive exact hardware instructions:

- **SORA Rooftop (`Host Prep Brief`):** `"Arrange 4 chairs (150×85 cm). Guest 1 (Wide clearance: 79cm / 58cm legroom); Guest 3 (Wide clearance: 73cm / 55cm legroom)."` (plus exact merged table IDs like `M3 + M6` and aisle flags).
- **Heritage Train:** Locks explicit carriage ID, seat number, verified forward orientation, and `Sea Side` / `Mountain Side` allocation—preventing post-boarding seat-swap disputes with train attendants.
- **Hotel / Clinic / Theater:** Emits exact prep briefs (`"Open-foot King setup; clear 150 cm turning radius on window side"`, `"Pre-stage hydraulic low exam table + 1 caregiver chair"`, `"Unlock transfer aisle armrest on G14"`).

---

## Part 2: Way of Thinking — The 5-Question Mental Model

Whether you are a user evaluating a service, a PM scoping a booking flow, or a designer/engineer building a spatial UI, run these five questions in order before writing specs or code.

### Question 1: Zoom out of the screen — where does post-arrival regret happen?

Ignore the current UI for five minutes and trace the customer's physical timeline from arrival door to departure. Ask:
- What moment triggers *"If I had known this, I would have booked differently"*?
- Examples: arriving at `21:00` expecting a sunlit skyline (`SORA`), boarding a sold-out train only to ride backward facing inland rock (`Heritage Train`), sitting behind a `190 cm` patron under a theater balcony (`Theater`), or finding a `62 dB` service elevator outside a hotel room (`Hotel`).

### Question 2: What physical variables (`time`, `direction`, `dimension`, `acoustics`, `wayfinding`) were flattened into an abstract ID?

Take every dropdown label or seat code (`Table 14`, `Seat 18`, `Suite 300`, `11A`) and list the physical variables it hides:
- **Time:** Daylight, solar glare azimuth, rush-hour waiting density.
- **Direction:** Travel vector, seat facing vector, coastal vs. inland side, stage parallax angle.
- **Dimension:** Width (`cm`), legroom/pitch (`cm`), aisle/door clearance (`cm`), mergeable table spans.
- **Acoustics & sensory load:** Ambient `dB` floor, kitchen heat, fluorescent glare, elevator/galley traffic.
- **Wayfinding:** Distance and obstacles from `ENTRANCE`, `HOST`, `ELEVATOR`, `WC`, or `DROP-OFF CURB`.

### Question 3: What is the 3-second Moment of Truth that settles hesitation without opening 5 modals?

Design one primary visual proof on the main canvas that answers the highest-anxiety question in three seconds:
- In **SORA Rooftop**, the persistent Living Horizon shifts lighting by selected hour and zone immediately above the isometric hall.
- In **Tùng Đường's Heritage Train**, the carriage arrow, `Sea Side` / `Mountain Side` rails, and **"Ngồi thử"** 3D seat camera settle facing direction and window view without leaving the carriage flow.
- In **Clinic / Theater**, a walking vector from drop-off or a sightline ray over the row ahead settles accessibility and view obstruction immediately.

### Question 4: What breaks when you stress-test the extremes (`192 cm`, `wheelchair`, `7 guests`, `reverse seat`, `21:00 night`)?

Never test only the happy path (`2 standard guests at sunset`). Run five mandatory boundary tests against your spatial state:
1. **Tall / broad body (`192 cm / 118 kg`):** Does a fixed booth or economy seatback cause knee compression?
2. **Wheelchair / mobility aid (`86 cm` width, `66 cm` legroom, `150 cm` turn):** Is an unobstructed aisle or step-free path enforced?
3. **Group overflow (`7 guests` on a `5-seat` unit):** Does the layout propose an exact adjacent merge or block cleanly?
4. **Directional inversion (`reverse seat` / `backward leg`):** Does the constraint engine detect inverted orientation and offer a 1-tap swap?
5. **Adverse time (`21:00 night` / `16:30 west sun` / `10:30 peak clinic`):** Does the sensory horizon switch from promotional daylight to real operational conditions?

### Question 5: What exact prep spec reaches the host, train attendant, or hotel housekeeping team?

Trace the confirmation payload down to the person holding the clipboard or tablet on site. If the confirmed state only saves `{ tableId: "M1", guests: 4 }` or `{ seat: "18" }`, the loop is broken. Verify that confirmation emits an exact, un-truncated physical setup specification covering hardware dimensions, merges, chair counts, orientation, and accessibility clearances.

---

**Next:** [Why CX Drives UI/UX](01-why-cx-drives-uiux.md) -> [5-Layer Framework](../framework/cx-to-ui-framework.md) -> [Spatial Data Schema](../specs/01-spatial-data-schema.md)
