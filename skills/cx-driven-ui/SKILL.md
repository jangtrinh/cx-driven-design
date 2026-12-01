---
name: cx-driven-ui
description: Design and build spatial, booking, seating, room-selection, or physical-service UIs driven by real Customer Experience (CX) constraints: Living Horizon sensory proof, Single Bottom Command Dock, direct on-object isometric/Hairline manipulation with 3D AABB topological depth sorting (topoSortSolids), ergonomic fit verification, silent-when-clean warning discipline, structured operations handoff briefs, and mandatory visual screenshot verification.
---

# CX-Driven UI Engineering Skill

Use this skill whenever building or refactoring a reservation, seating, room, cabin, clinic-intake, or venue selection interface where physical geometry, time-of-day lighting, acoustics, or human body variance affect customer satisfaction.

Before writing code, ground your decisions in [`../../knowledge/00-first-principles.md`](../../knowledge/00-first-principles.md), run the 20-point pre-build audit in [`references/cx-anxiety-checklist.md`](references/cx-anxiety-checklist.md), and consult [`references/industry-blueprints.md`](references/industry-blueprints.md) for domain-specific parameters. Enforce the normative engineering contracts across [`../../specs/01-spatial-data-schema.md`](../../specs/01-spatial-data-schema.md), [`../../specs/02-ergonomic-and-constraint-engine.md`](../../specs/02-ergonomic-and-constraint-engine.md), [`../../specs/03-interaction-and-ia-spec.md`](../../specs/03-interaction-and-ia-spec.md), and [`../../specs/04-verification-and-qa-spec.md`](../../specs/04-verification-and-qa-spec.md).

---

## Non-Negotiable Architectural Rules

### 1. Living Horizon Over Stacked Photo Carousels
- **Do not** bury venue or seat imagery inside a detached marketing carousel or modal gallery.
- Anchor a persistent **Living Horizon** directly above or behind the spatial stage (`.horizon-layer`), bound reactively to both **selected time of day** (morning, noon, sunset, twilight, night) and **selected zone** (exterior window view vs. interior lounge/kitchen/aisle view).
- Toggle architectural framing cues accurately (for example, show window mullions only when the selected object faces exterior glass; hide them for interior zones).
- Pair the horizon with measurable sensory tags (decibel level, light quality, view orientation).

### 2. Single Bottom Command Dock Over Scattered Headers
- Keep top corners passive (title/date/floor identity only). **Never** scatter date pickers, guest steppers, zone filters, or mode tabs across a sticky top navbar or floating sidebars.
- Consolidate primary state controls (`party/guest count`, `time ambience trigger`, `active selection readout`, `view mode tabs`, and `primary Reserve/Confirm CTA`) inside **one unified Bottom Command Dock**.
- Anchor contextual popovers (time selector tray, guest anthropometric controls) directly to the dock trigger or tapped canvas object.

### 3. Direct On-Object Manipulation with 3D AABB `topoSortSolids`
- Users must tap directly on physical objects (tables, rooms, seats, empty floor slots) projected onto an architecturally grounded isometric or spatial canvas with explicit wayfinding landmarks (`ENTRANCE`, reception/host desk, `WC`/restrooms, aisles, barriers).
- Every extruded 3D solid in an isometric SVG/canvas scene **must** be depth-sorted via 3D Axis-Aligned Bounding Box topological sorting (`topoSortSolids`) before DOM emission. Never rely on naive center-point painter's sort, which breaks on wide tables, booths, planters, and round surfaces.
- Wire pointer hit-testing cleanly using inverse projection (`unproj`) so dragging or clicking selects the nearest valid object in world coordinates.

### 4. Silent-When-Clean Warning Discipline
- Model real physical clearances (`lengthCm`, `depthCm`, `maxLegroomCm`, shoulder `widthCm`, `needsAisle`, wheelchair bay clearance, merge compatibility).
- **Show fit/status badges ONLY when an issue exists** (`warn` for snug fit, `bad` for booth/knee clash, tight width, or unseated guests).
- **Never render a green `"Comfortable"` or `"All Good"` filler badge** when `overall === "good"`. Keep the badge element `hidden` when fit passes cleanly.
- Whenever a constraint fails, surface a deterministic one-click fix (such as `"Move to open ends"`, `"Add N chairs"`, or `"Merge A + B"`).

### 5. Single Consistent Font Family
- Enforce **one single font family** across all HTML UI text, inputs, badges, and SVG architectural labels (`svg text { font-family: var(--font); }`). Never mix monospace technical labels with sans-serif dock controls.

### 6. Real Host / Operations Handoff Output
- Every confirmation view must serialize user layout and ergonomic choices into a structured **Operations Handoff Brief** (exact chair/seat count, merged unit IDs, physical dimensions, acoustic zone, worst clearance margin, and individual aisle/mobility notes).
- Never drop spatial adjustments into a generic `"Booking confirmed"` screen or unstructured text box.

### 7. Visual Evidence Proof Mandate
- A spatial UI is **incomplete** until verified with real rendered browser screenshots across:
  1. Default spatial hall/map view (confirming landmarks, Living Horizon, and clean dock with zero filler badges).
  2. Active constraint clash state (confirming red clash highlight and actionable smart-fix button).
  3. Complex geometry state (round object or merged layout confirming zero `topoSortSolids` Z-clipping).
  4. Interior/zone POV switch and mobile viewport (`390 × 844`) check with zero horizontal overflow.

---

## Pre-Ship Verification Checklist

1. Inspect `index.html` / UI code: top header has zero interactive buttons; all primary controls live in one bottom dock.
2. Verify `topoSortSolids` is applied to every 3D solid list in isometric stages.
3. Confirm status badge is `hidden` in comfortable/clean states and visible in clash/tight/unseated states.
4. Confirm confirmation modal displays a concrete Operations Prep Brief reflecting live state.
5. Capture real browser screenshots of all key states and verify zero console/runtime errors.
