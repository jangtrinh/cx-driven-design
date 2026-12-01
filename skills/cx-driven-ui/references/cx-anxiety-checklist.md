# 20-Point Pre-Build CX Anxiety Checklist

Run this audit before designing or coding any spatial, seating, room, or physical-service booking UI. Every item must resolve to either a concrete UI state/landmark or an explicit out-of-scope note.

---

## 1. Arrival & Wayfinding (Points 1–4)

1. **Entry vector clarity:** Does the spatial view show where the customer enters (`ENTRANCE` arrow, main doors, security gate, or elevator lobby) relative to the selectable stations?
2. **Reception / Check-in anchor:** Is the host stand, front desk, boarding gate, or intake counter visibly marked so users understand initial check-in flow?
3. **Essential utility proximity:** Can users gauge distance and path to restrooms (`WC`), exits, or water/nurse stations without asking staff?
4. **Foot-traffic exposure:** Can users tell which stations sit along high-traffic thoroughfares vs. protected corners or alcoves?

## 2. Sensory Environment (Points 5–8)

5. **Time-of-day visual accuracy:** Does the primary preview (Living Horizon) update lighting, reflection, and glare for the exact hour booked (`08:30`, `12:30`, `17:30`, `19:30`, `21:00`)?
6. **True directional POV:** When an interior or non-window station is selected, does the horizon switch to that interior view instead of falsely showing exterior scenery?
7. **Acoustic transparency:** Is each zone tagged with realistic noise levels (e.g., `50 dB` quiet window vs. `68 dB` open kitchen pass) or proximity to noise sources (elevators, galleys, speakers, waiting rooms)?
8. **Obstruction & framing disclosure:** Are window mullions, structural columns, wing boxes, balcony overhangs, or safety railings shown truthfully in the preview?

## 3. Physical & Body Fit (Points 9–12)

9. **Dimensional geometry over headcounts:** Does the data model store real physical dimensions (`lengthCm`, `depthCm`, pitch, width, doorway clearance) rather than integer seat counts alone?
10. **Stature & breadth modeling:** Can tall or broad users test whether fixed booths, banquettes, or compact seats cause knee clash or shoulder compression?
11. **Mobility & accessibility clearance:** Is there a dedicated preset/state for wheelchair bays, step-free paths, or companion seating with real width/legroom checks (e.g., `86 cm` width, `66 cm` legroom, aisle slot)?
12. **Silent-when-clean alerting:** Are fit indicators hidden when everything fits comfortably, surfacing `warn`/`bad` pills only when an actual geometric threshold is violated?

## 4. Group Dynamics (Points 13–16)

13. **Expandability & merging rules:** Can users test adding extra chairs (`maxChairs`) or merging adjacent units (`M1 + M2`, `W2 + W3`, `T2 + T3`) without breaking physical aisle paths?
14. **Per-person seat assignment:** Can heterogeneous groups place specific individuals (tall guest, wheelchair user, child, elder) onto specific open slots (`L1`, `R1`, aisle end) rather than assuming uniform seats?
15. **Deterministic smart remediation:** Whenever a group triggers an unseated guest or ergonomic clash, does the UI offer a one-click valid fix (`Add chairs`, `Merge`, `Move to open ends`)?
16. **Invalid-state gating:** When party size changes, does the UI automatically disable or deselect stations that physically cannot fit the new count?

## 5. Post-Booking Operations Handoff (Points 17–20)

17. **Exact hardware brief:** Does confirmation output exact physical setup specs (table dimensions, chair count, merged IDs) rather than just a table code?
18. **Special-clearance flags:** Are aisle placements, wide-clearance chairs, or wheelchair bay removals explicitly itemized in the Operations Handoff Brief?
19. **Sensory & time context preserved:** Does the confirmation record carry forward the booked time ambience and acoustic zone so arrival expectations stay aligned?
20. **Single-glance review:** Can both the customer and the host/ops staff verify the entire spatial commitment inside one confirmation screen without hunting across email threads?
