# Pattern Pack: Temporal, Logistics & Service Journey UIs

**Navigation:** [SKILL.md](../../SKILL.md) · [Brainstorm Protocol](../brainstorm-protocol.md) · [20-Point Checklist](../cx-anxiety-checklist.md) · [Industry Blueprints](../industry-blueprints.md)

**Load this pack when:** designing or auditing outpatient healthcare clinic portals, parcel/freight delivery trackers, on-demand courier dispatches, lab/diagnostic visits, field-service windows, support SLA escalations, or any queue-driven workflow where waiting uncertainty and arrival friction cause anxiety.

**Repository Deep References (optional outside standalone copies):** [Healthcare Clinic Journey (04)](../../../../demos/04-healthcare-clinic-journey.md) · [Decision Matrix](../../../../framework/decision-matrix.md)

---

## 1. Calibrated `min – median – p90` Bands Over Fake Point ETAs

**CX Failure Mode:** Displaying a fabricated single timestamp (`"Arriving in 15 min"`, `"10:15 AM Appointment"`, `"Delivered Tomorrow"`) that repeatedly slips by `10–45 minutes`, destroying trust and leaving customers stranded at curbs, loading docks, or waiting rooms.

### Required UI Contract
- Compute and present **calibrated confidence intervals** (`min – median – p90`):
  - **Primary readout:** typical band (`"12–18 min typical"`) + honest `p90` upper bound (`"up to 28 min if intake backlog / bridge congestion holds"`).
  - **Clinic slot example:** distinguish nominal booking time (`10:30`) from true peak door-to-provider span (`"Check-in 10:30 · Typical wait 15–25 min · Peak p90: 40 min"` vs. `"08:00 First Slot · Typical wait 2–5 min"`).
- **Causal transparency:** Pair delays with concrete upstream reasons (`"2 patients ahead in triage"`, `"Waiting customs clearance at hub"`, `"Driver completing 3 multi-floor drops"`) — never a frozen spinner reading `"On the way"`.

---

## 2. Arrival-to-Service Wayfinding & Sensory / Privacy Load

Service anxiety starts at the parking curb or app ticket screen, not inside the exam chair or handoff moment:

- **Physical Arrival Chain (Clinics / Pickups):** Break arrival into explicit spatial waypoints (`DROP-OFF CURB` -> `ACCESSIBLE PARKING` -> `ELEVATOR / RAMP` -> `CHECK-IN` -> `QUIET BAY` / `EXAM ROOM`) with real distance and barrier telemetry (`"32 m step-free · 0 stairs · Accessible WC adjacent"`).
- **Sensory & Crowding Telemetry:** Pair time slots with real environmental expectations:
  - Ambient noise (`Quiet · 42 dB · Dimmed bay` at `08:00` vs. `Busy · 64 dB · Bright main lobby` at `10:30`).
  - Privacy cue for sensitive visits (`Private side check-in available` vs. `Open counter`).
- **Focused Control Surface:** Keep top headers quiet (patient/parcel ID + live phase only); place time/slot switcher, mobility/delivery preferences, view toggle, and primary confirm/reroute action in one anchored control dock.

---

## 3. Pre-Visit Prep & Blocking Prerequisite Gates

**CX Failure Mode:** Discovering at reception or on the doorstep that a visit or delivery cannot proceed due to an unmentioned prerequisite (`8h fasting`, `referral document`, `government photo ID`, `freight dock window`, `cold-chain recipient presence`).

### Required UI Contract
- Surface hard prerequisites **at selection time and T-24h / T-2h checkpoints** as concrete action gates (`"Fasting required after 00:00"`, `"Adult signature required — courier cannot leave at door"`).
- Let users satisfy or adjust blockers in 1 tap before travel (`"Switch to afternoon non-fasting slot"`, `"Upload referral PDF"`, `"Authorize neighbor/locker drop"`).

---

## 4. Silent-When-Clean Escalation & Deterministic Delay-Recovery Triggers

- **Silent-when-clean discipline:** While wait time, queue progress, and corridor/accessibility compatibility remain inside expected bounds, keep warning pills hidden. **Never** display fake green `"On Time!"` or `"Comfortable"` badges when ETA variance is widening or already late.
- **When `p90` threshold breaks or a physical/sensory mismatch occurs:**
  - Trigger an explicit warning pill paired with a **1-tap deterministic recovery**:
    - *Sensory / Peak Overload (`64 dB` at `10:30`):* `"High waiting load (64 dB)"` -> `Switch to 08:00 Quiet Bay` or `Enable Car Check-in (SMS when room ready)`.
    - *Transfer Clearance Clash (`< 150 cm` bay):* `"Exam room 204 tight for wheelchair transfer"` -> `Move to Suite 104 (150 cm bay)`.
    - *Courier / Freight `p90` Breach:* `"Delivery window likely +35 min past 18:00"` -> `Reroute to Secure Locker (200 m)` or `Shift to Tomorrow 08:00–10:00`.
    - *Support / Field Tech Queue Spike:* `"Queue p90 > 45 min"` -> `Keep Place + Request Callback` (preserving queue position without holding open screen).

---

## 5. Extreme-Edge Stress Tests & Operations Handoff Brief

### Mandatory Boundary Stress Tests
1. **Peak-hour clinic surge (`10:30`):** Verify `min–median–p90` wait expansion, `64 dB` sensory flag, and working 1-tap quiet/car-check-in mitigation.
2. **Mobility & caregiver escort:** Test wheelchair profile (`90 cm` door minimum, `150 cm` exam transfer circle, `<= 40 m` walk, `+1` caregiver chair) against a cramped room (`Suite 204` -> auto-offer `Suite 104`).
3. **Cold-chain / missed-signature parcel edge:** Test courier arrival outside recipient availability window (`p90` crosses cutoff) and verify blocker + locker/reschedule recovery.
4. **Zero-barrier mobile glance:** Verify live milestone + recovery bar fits inside `390 × 844` / `375 × 812` without vertical hunt or horizontal scroll.

### Operations Handoff Brief (`Intake / Dispatch Prep Brief`)
Confirmation and active dispatch views must emit structured frontline instructions rather than burying flags in a comment field:
- **Clinic example:** `Intake Prep Brief: Suite 104 (Step-free, 32 m from Drop-off Curb). Pre-stage hydraulic low exam table + 150 cm left-side wheelchair transfer space; route past main waiting directly to Quiet Bay (42 dB); place 1 caregiver chair.`
- **Logistics example:** `Courier Handoff Brief: Order #DL-884 · Delivery band 14:15–14:40 (p90 15:05) · Gate code #4491 · Signature required (fallback: Ground-floor Mailroom Locker #4 if delayed past 15:15).`

### Visual Proof Gate
Capture rendered desktop (`1440 px`) and mobile (`390 px`) screenshots proving: clean nominal tracking/booking state (no green filler badges), triggered peak/delay/accessibility warning with 1-tap fix, post-recovery clean state, and final Ops Handoff Brief with `0` runtime errors and `overflow none`.
