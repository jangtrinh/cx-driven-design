# Why Customer Experience (CX) Must Drive UI/UX Architecture

[English](01-why-cx-drives-uiux.md) | [Tiếng Việt](01-why-cx-drives-uiux.vi.md)

**Navigation:** [Six CX Failure Patterns](02-cx-failure-patterns.md) · [5-Layer Framework](../framework/cx-to-ui-framework.md) · [Live Demo](https://jangtrinh.github.io/cx-driven-design/) · [README](../README.md)

Design systems excel at visual consistency: spacing tokens, accessible contrast ratios, crisp focus rings, and predictable button states. Yet clean component libraries routinely ship booking, seating, and spatial selection interfaces that fail the moment a customer steps through the physical door.

The failure is rarely visual polish. It is architectural blindness to the physical reality the interface claims to represent.

---

## 1. The Expectation Gap (Marketing Media vs. Seated Reality)

Most hospitality, travel, and venue interfaces separate **inspiration** from **selection**. A hero carousel displays five wide-angle sunset photographs taken by an architectural photographer on an empty Tuesday. Three steps later, the user selects `"Window Table — 2 Guests"` from a dropdown or taps a flat rectangle labeled `T-14` at `21:00`.

Four distinct mismatches follow:

- **Temporal mismatch:** A rooftop photographed at `17:30` golden hour looks nothing like the dark glass reflection a diner faces at `21:00`, or the morning glare hitting an east-facing hotel room at `08:30`.
- **Zonal mismatch:** In a multi-zone venue, booking `"Chef's Counter"` or `"Wine Lounge"` does not face the exterior skyline at all. Showing skyline photography for an interior kitchen pass (`68 dB`, open-pass heat) creates immediate arrival disappointment.
- **Line-of-sight mismatch:** In aviation (`14A` over the wing box) or live theater (balcony overhang cutting the upper stage proscenium), an identical seat icon conceals radically different visual horizons.

When UI treats sensory context as decorative marketing rather than stateful booking data, the user absorbs the verification risk.

---

## 2. Spatial Anxiety (Unanswered Physical Questions)

Before committing money or a non-refundable evening, physical-service customers carry silent spatial questions that standard form inputs ignore:

- *Where is the entrance relative to this table, and will foot traffic brush past my chair?*
- *If I book the quiet corner, how far is the walk to the restroom (`WC`), and do I have to cross the main dining aisle?*
- *Is my hotel room opposite the elevator bank, above the loading dock, or adjacent to the rooftop bar?*
- *In a clinic, how many steps and waiting transitions separate parking from the exam room?*

In the [SORA Rooftop reference prototype](../docs/index.html), a `19`-table floorplan without wayfinding markers leaves guests guessing orientation. Adding explicit `ENTRANCE` chevrons, `HOST` desk placement, and the South-West `WC` alcove directly on the isometric plate turns an abstract grid into a legible architectural plan. Guests resolve orientation anxiety in one glance without opening a FAQ modal.

---

## 3. Ergonomic Fit Variance (The Myth of the Average Body)

Booking engines treat seats as boolean counters (`2 guests = 2 seats`). Physical furniture is dimensional, and human bodies vary widely:

- **Table geometry vs. party size:** A `95 × 80 cm` window table (`W2`) holds two guests comfortably, can squeeze a third chair (`maxChairs: 3`), and fails at four unless merged with `W3` (`150 × 85 cm`).
- **Banquette depth limits:** Fixed booths (such as `M1`–`M4` with `boothSide: "top"` in SORA Rooftop) lock legroom to `44 cm`. For a guest `192 cm` tall (`legroomCm = 58 cm` under the prototype's anthropometric model), a standard `4`-person assignment creates physical knee compression against the banquette apron—even though the headcount says "4 seats available."
- **Shoulder width & radial crowding:** Round tables (`W4`, `120 cm` diameter) divide circumference (`Math.PI * (dims.lengthCm + 44)` effective chair ring) across seated bodies. Three broad-shouldered guests fit differently than five standard guests.
- **Mobility hardware:** A wheelchair user requires unobstructed floor clearance (`86 cm` width, `66 cm` legroom, aisle-accessible slot), not a fixed booth seat or a cramped inner bay.

Ignoring body variance forces guests into awkward on-site negotiations with hosts, flight attendants, or ushers—the highest-friction moment in physical service.

---

## 4. The Operations Handoff Gap

Even when a UI lets a guest customize a preference, most booking flows serialize it into a free-text comment box (`"tall friend, needs corner"`) that gets truncated on a POS screen or ignored during pre-shift setup.

Without a structured **Operations Handoff Brief**:

- Hosts discover at `19:28` that a 7-person party booked a 5-seat table (`M6`) without extra chairs pulled.
- Table `M1 + M2` has not been pushed together before the party arrives.
- Cabin crew or theater ushers learn about a mobility clearance requirement during boarding instead of pre-assignment.

CX-Driven Design closes the loop: the exact spatial state manipulated by the guest in the UI (`activeChairCount`, `merged` table IDs, `lengthCm × depthCm`, and individual `needsAisle` clearances) compiles deterministically into the Host Prep Brief inside the confirmation dialog.

---

## Summary Principle

> A clean component library solves **pixel hygiene**. CX-Driven UI/UX architecture solves **physical certainty**: proving what the guest will see and hear, letting them test whether their party physically fits, and handing the exact setup to operations before anyone arrives.

---

**Next:** [Six CX Failure Patterns](02-cx-failure-patterns.md) · [5-Layer Framework](../framework/cx-to-ui-framework.md) · [Live Demo](https://jangtrinh.github.io/cx-driven-design/) · [Tiếng Việt](01-why-cx-drives-uiux.vi.md)
