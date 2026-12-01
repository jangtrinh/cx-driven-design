# Blueprint 04: Healthcare Clinic Arrival-to-Exam Journey

[README](../README.md) | [5-Layer Framework](../framework/cx-to-ui-framework.md) | [Workflow](../workflows/cx-discovery-to-prototype.md) | [Live SORA Demo](https://jangtrinh.github.io/cx-driven-design/)

This specification applies the 5-Layer [CX-to-UI Framework](../framework/cx-to-ui-framework.md) to outpatient clinic scheduling, solving the physical and sensory barriers between parking arrival and the exam table.

---

## Why Standard Clinic Portals Fail CX

Healthcare portals treat appointments as pure timestamp/provider pairs (`"Dr. Patel — 10:15 AM — Suite 300"`). Patients with mobility aids, post-operative pain, neurosensory sensitivity, or accompanying caregivers discover barriers only upon arrival:
- Suite `300` requires a `140 m` walk from the garage elevator across polished glare-heavy corridors with no intermediate resting bench.
- The main waiting room runs `66 dB` with fluorescent overhead lighting and pediatric foot traffic—triggering acute distress for migraine, concussion, or neurodivergent patients.
- Standard exam rooms place the exam chair sideways in a tight bay that prevents a `150 cm` wheelchair transfer or lacks room for an interpreter/caregiver chair.

---

## 5-Layer Architecture Specification

### Layer 1 — Anxiety & Expectation Audit
- **Core irreversibility:** Missed or aborted medical visits delay care by weeks and incur cancellation fees.
- **Required campus landmarks:** `DROP-OFF CURB`, `ACCESSIBLE PARKING`, `ELEVATOR`, `CHECK-IN KIOSK`, `MAIN WAITING`, `QUIET BAY`, `WC (ACCESSIBLE)`, `EXAM ROOM`.
- **Zone taxonomy:** `Direct Step-Free Wing`, `Low-Stimulation Quiet Bay`, `Standard Clinic Waiting`, `Bariatric & Transfer Suite`.

### Layer 2 — Sensory & Temporal Proof (Living Horizon)
- **Step-by-step arrival corridor POV:** Bind the Living Horizon to the selected arrival leg (`Curb Drop-off` -> `Lobby & Elevator` -> `Waiting Bay` -> `Exam Suite`) rather than showing generic stock doctor portraits.
- **Peak crowding & sensory schedule:** Tie the time-of-day selector (`08:00 First Slot`, `10:30 Peak`, `14:00 Midday`, `16:30 Late`) to real waiting-bay density and ambient dB/lighting profiles (`Quiet · 42 dB · Dimmed bay` at `08:00` vs. `Busy · 64 dB` at `10:30`).
- **Sensory load chips:** Explicitly display `Step-free · 0 stairs`, `35 m from drop-off`, `42 dB low-light bay`, and `Accessible WC adjacent`.

### Layer 3 — Direct On-Object Manipulation & Command Dock
- **Mode 1 (`Clinic Path`):** Hairline isometric clinic floorplate (`topoSortSolids` across reception desk, seating pods, privacy partitions, and exam doors) showing the exact walking/rolling vector from `DROP-OFF` / `ELEVATOR` to the assigned exam room.
- **Mode 2 (`Exam Room`):** Hairline isometric room layout displaying exam table height/clearance, patient chair, caregiver chair, and wheelchair transfer radius (`150 cm`).
- **Mode 3 (`Arrival POV`):** Full-screen corridor/room view with lighting and crowding cues for the chosen hour.
- **Bottom Command Dock:** Companion/caregiver count (`1`–`3`), appointment time trigger, assigned suite readout (`Suite 104 · Quiet Bay`), mode tabs, and `Confirm Visit` CTA.

### Layer 4 — Physical & Ergonomic Constraints
- **Patient & companion profiles:**
  - `Standard Ambulatory`
  - `Wheelchair / Walker` (`90 cm` minimum door width, `150 cm` transfer circle beside exam table, `<= 40 m` corridor distance).
  - `Sensory-Sensitive` (flags high-glare/high-dB `10:30` main waiting slots; recommends `Quiet Bay` or direct-to-room intake).
  - `Bariatric / Wide Chair` (verifies `>= 66 cm` armless waiting chair and hydraulic low-height exam table).
- **Deterministic clash checks & 1-click fixes:**
  - `"Transfer clearance tight"` in compact exam room `204` -> smart fix: `"Switch to Suite 104 (150 cm transfer bay)"`.
  - `"High waiting load (64 dB)"` for sensory-sensitive profile -> smart fix: `"Select 08:00 Quiet Bay / Car check-in"`.
- **Silent-when-clean rule:** Keep status pills hidden when path, suite geometry, and sensory load match the patient profile.

### Layer 5 — Operations Handoff Brief (`Intake & Nurse Prep Brief`)
At confirmation, transmit actionable clinical logistics to front-desk and nursing staff:
```text
Intake Prep Brief: Suite 104 (Step-free, 32 m from Drop-off). Pre-stage hydraulic low exam table + 150 cm left-side wheelchair transfer space; route directly past main waiting to Quiet Bay; 1 caregiver chair in suite.
```

---

**Demos:** [01 SORA Rooftop](01-fnb-sora-rooftop.md) · [02 Hotel](02-hotel-room-preview.md) · [03 Aviation](03-aviation-seat-experience.md) · [04 Healthcare](04-healthcare-clinic-journey.md) · [05 Theater](05-theater-and-events.md)
