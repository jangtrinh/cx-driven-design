# 6-Phase Workflow: From CX Discovery to Verified Prototype

[English](cx-discovery-to-prototype.md) | [Tiếng Việt](cx-discovery-to-prototype.vi.md)

**Navigation:** [README](../README.md) · [5-Layer Framework](../framework/cx-to-ui-framework.md) · [Decision Matrix](../framework/decision-matrix.md) · [Live SORA Demo](https://jangtrinh.github.io/cx-driven-design/)

This workflow traces the exact engineering path used to evolve an initial abstract restaurant booking concept (Inspora analysis) through five iterations (`v1` to `v5`) into the live [SORA Rooftop reference prototype](../docs/index.html).

---

## Phase 1 — Deconstruct Real Physical Friction

**Input:** Domain research, venue layout constraints, and guest complaints.  
**Output:** Ranked anxiety map and zone inventory.

1. Audit what fails in the physical world rather than copying competitor booking screens.
2. During the Inspora-to-SORA discovery pass, four real frictions surfaced:
   - Guests booking `"Rooftop"` could not tell whether they faced the East River skyline, the interior dining room, or the open kitchen pass.
   - Guests could not orient tables relative to the `ENTRANCE`, `HOST` stand, or `WC` restrooms.
   - Parties of `4`–`7` frequently broke seating comfort when fixed banquette depth (`44 cm`) met taller guests or unmerged small tables.
   - Hosts lacked structured setup specs at service time.

---

## Phase 2 — Model Sensory & Temporal Reality

**Input:** Zone inventory + service schedule.  
**Output:** Living Horizon asset matrix and acoustic/view metadata.

1. Reject stacked marketing carousels. Anchor one persistent visual horizon (`.horizon-layer`) directly above the floorplan stage.
2. Pair every exterior time slot (`08:30`, `12:30`, `17:30`, `19:30`, `21:00`) with time-accurate skyline assets ([skyline-morning.jpg](../docs/assets/skyline-morning.jpg) through [skyline-night.jpg](../docs/assets/skyline-night.jpg)).
3. Pair inward-facing zones with authentic interior views ([kitchen-pass.jpg](../docs/assets/kitchen-pass.jpg), [interior-main-dining.jpg](../docs/assets/interior-main-dining.jpg), [interior-lounge.jpg](../docs/assets/interior-lounge.jpg)) and hide glass mullions when the selected zone has no exterior glass.
4. Attach measurable acoustic tags (`Quiet · 50 dB` to `Lively · 68 dB`) to every zone record.

---

## Phase 3 — Consolidate to a Single Command Dock

**Input:** Global booking parameters (`guests`, `time`, `mode`, `reserve`) and per-table actions.  
**Output:** Single Bottom Command Dock layout (`v2` -> `v3` refinement).

1. Early prototypes (`v1`/`v2`) scattered date, guest stepper, zone pills, and view switchers across top headers and floating sidebars—crowding `1280 × 800` viewports and splitting gaze.
2. In `v3`, move all top header corners to passive identity (`brand-mark` only) and consolidate `guests-dec/inc`, `time-trigger-btn`, `footer-title`, `footer-badge`, `mode-tabs` (`Hall`, `Table Seats`, `Full View`), and `reserve-btn` into one `.bottom-dock`.
3. Enforce **one single font family** across HTML and SVG (`"Be Vietnam Pro", sans-serif`) and keep status badges hidden whenever `evalRes.overall === "good"`.

---

## Phase 4 — Enforce Geometric & Z-Order Accuracy

**Input:** Physical furniture dimensions (`lengthCm`, `depthCm`, `boothSide`, `shape`) and anthropometric rules.  
**Output:** Dual Hairline isometric engines with 3D AABB topological sorting (`v4` -> `v5`).

1. Build Mode 1 (`fpSvg`: 19 tables across 5 zones + `ENTRANCE` + `HOST` + `WC`) and Mode 2 (`arSvg`: interactive table, chairs, booth, candle, guests, wheelchair wheels, and open floor circles).
2. During `v4` visual verification, painter's-algorithm approximations caused clipping on round tables (`W4`, `M5`, `L1`), banquette backs, and adjacent chairs.
3. Implement `topoSortSolids(items)` in `v5` using 3D Axis-Aligned Bounding Boxes (`[x0, y0, z0, x1, y1, z1]`) with explicit `roundTop` splitting and deterministic tie-breaking, eliminating every Z-clipping artifact.
4. Wire direct canvas pointer hit-testing via `unproj(...)` and connect anthropometric clash checks (`evaluateFit()`) to one-click remediation (`getSmartFixAction()`).

---

## Phase 5 — Capture Real Visual Proof

**Input:** Running local build of [docs/index.html](../docs/index.html) ([Live Demo](https://jangtrinh.github.io/cx-driven-design/)).  
**Output:** Verified screenshots across critical states ([preview-hall.png](../docs/assets/preview-hall.png), [preview-seats-clash.png](../docs/assets/preview-seats-clash.png), [preview-seats-round.png](../docs/assets/preview-seats-round.png), [preview-lounge.png](../docs/assets/preview-lounge.png)).

1. Never rely on code inspection or unit assertions alone. Render the live page in a real browser across every key state:
   - [preview-hall.png](../docs/assets/preview-hall.png): Default `Hall` view showing 19-table floorplan, `ENTRANCE`/`WC` landmarks, Living Horizon, and clean dock without filler badges.
   - [preview-seats-clash.png](../docs/assets/preview-seats-clash.png): `?mode=arrange&preset=broad4` proving red `Booth clash` detection on `M1` and visible `Move to open ends` smart-fix button.
   - [preview-seats-round.png](../docs/assets/preview-seats-round.png): Round table `W4` proving clean radial Z-ordering (`topoSortSolids`) and zero warning badges when comfortable.
   - [preview-lounge.png](../docs/assets/preview-lounge.png): `?table=L1&mode=preview` proving interior POV swap ([interior-lounge.jpg](../docs/assets/interior-lounge.jpg)), `52 dB` sensory chip, and compact mini-HUD.
2. Verify mobile responsiveness (`390 × 844`), zero console errors, and readable `Host Prep Brief` output in `confirm-dialog`.

---

## Phase 6 — Package & Ship Showcase

**Input:** Verified [docs/index.html](../docs/index.html), [docs/framework.html](../docs/framework.html), media assets ([docs/assets/hairline-kernel.js](../docs/assets/hairline-kernel.js), [preview-hall.png](../docs/assets/preview-hall.png)), and [5-Layer Framework](../framework/cx-to-ui-framework.md).  
**Output:** Self-contained static deployment ([docs/index.html](../docs/index.html)) and portable [cx-driven-ui](../skills/cx-driven-ui/SKILL.md) skill.

1. Keep `docs/` free of bundler traps (`.nojekyll`, relative `assets/*` paths) so GitHub Pages serves identically to local `http.server`.
2. Sync reusable engineering rules into [skills/cx-driven-ui/SKILL.md](../skills/cx-driven-ui/SKILL.md) and publish walkthrough artifacts alongside the [Live SORA Demo](https://jangtrinh.github.io/cx-driven-design/) and [Case Study 01](../demos/01-fnb-sora-rooftop.md).
