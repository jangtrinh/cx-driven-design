# Case Study 01: SORA Rooftop (Live Reference Prototype)

[README](../README.md) | [5-Layer Framework](../framework/cx-to-ui-framework.md) | [Workflow](../workflows/cx-discovery-to-prototype.md) | [Live SORA Demo](https://jangtrinh.github.io/cx-driven-design/)

**Live Prototype:** [https://jangtrinh.github.io/cx-driven-design/](https://jangtrinh.github.io/cx-driven-design/)  
**Source Implementation:** [docs/index.html](../docs/index.html) + [docs/assets/hairline-kernel.js](../docs/assets/hairline-kernel.js)

SORA Rooftop v5 is the flagship implementation of the 5-Layer CX-to-UI Framework. It models a 28th-floor restaurant (`Fri 18 Dec · Floor 28`) across 19 physical tables, 5 distinct sensory zones, 5 lighting hours, and per-guest anthropometric seating rules.

---

## 1. Evolution from v1 to v5

| Version | Primary Milestone | CX Defect Solved |
| --- | --- | --- |
| **v1** | Initial spatial table selector | Eliminated abstract dropdowns (`Table 12`) in favor of a spatial floorplan. |
| **v2** | Added time-of-day skyline photos & table ergonomics | Fixed Static Time Blindness and exposed furniture dimensions. |
| **v3** | Consolidated scattered headers into **Bottom Command Dock** | Removed top-bar clutter; enforced single font (`"Be Vietnam Pro", sans-serif`); hid `"Comfortable"` filler badges. |
| **v4** | Dual Hairline isometric engines + `ENTRANCE`/`HOST`/`WC` wayfinding + interior POVs | Resolved arrival orientation anxiety and stopped showing skyline photos for inward-facing `kitchen` / `lounge` zones. |
| **v5** | Implemented 3D AABB `topoSortSolids(items)` & round-table radial fit checks | Eliminated all isometric Z-clipping across pedestals, banquettes, planters, chairs, and round tables (`W1`, `W4`, `M5`, `L1`, `L2`, `T1`). |

---

## 2. Spatial & Zone Architecture (19 Tables, 5 Zones)

Defined in `ZONES` and `TABLES` inside [docs/index.html](../docs/index.html):

| Zone | Table IDs | Acoustic & Sensory Tag | Deposit Rate | True Horizon Asset |
| --- | --- | --- | --- | --- |
| **Skyline Window** (`window`) | `W1`–`W5` (`W5` reserved) | `Quiet · 50 dB` · `Floor-to-ceiling city view` | `€15/guest` | `skyline-{morning,noon,sunset,twilight,night}.jpg` + window mullions |
| **Garden Terrace** (`terrace`) | `T1`–`T3` (`T2+T3` mergeable) | `Breezy · 56 dB` · `Open-air skyline terrace` | `€15/guest` | `skyline-{time}.jpg` (no interior mullions) |
| **Main Dining** (`main`) | `M1`–`M6` (`M4` reserved; `M1+M2`, `M3+M6` mergeable) | `Intimate · 58 dB` · `Velvet banquette · Skyline window` | `€10/guest` | `interior-main-dining.jpg` with time-calibrated CSS brightness/sepia/contrast filters |
| **Wine Lounge** (`lounge`) | `L1`–`L2` | `Warm · 52 dB` · `Backlit walnut wine cellar` | `€15/guest` | `interior-lounge.jpg` with time-calibrated filters |
| **Chef's Counter** (`kitchen`) | `K1`–`K3` (`K3` reserved; `K1+K2` mergeable) | `Lively · 68 dB` · `Front-row open kitchen pass` | `€10/guest` | `kitchen-pass.jpg` |

### Wayfinding Landmarks on the Isometric Hall (`fpSvg`)
`drawFloorplanHairline()` renders architectural context directly on the `760 × 360` SVG stage:
- **West Entry Vector (`ENTRANCE`):** Dashed approach arrow (`fpP(-196, 17, 0)` -> `fpP(-160, 17, 0)`), flanking columns, and the `HOST` reception desk (`x: -154..-138, y: -8..4`).
- **South-West Restroom Alcove (`WC` / `RESTROOMS`):** L-wall enclosure (`x: -182..-132.5, y: 46..84`) with a doorway gap (`y: 49.5..62`), stall divider, and approach chevron.
- **Architectural Separators:** Two-bay Main Dining banquette spine with central aisle gap (`x: -30..-12`), North window mullions, East Wine Cellar wall, South Chef's Pass counter, and three dual-box Terrace planters.

---

## 3. 3D AABB Topological Depth Sort (`topoSortSolids`)

In early isometric builds, sorting solids by bounding-box center caused nearer table tops or chairs to draw behind farther pedestals or round tables. `topoSortSolids(items)` in [docs/index.html](../docs/index.html) resolves this deterministically:

1. Every extruded solid pushes `{ box: [x0, y0, z0, x1, y1, z1], roundTop?, draw }`.
2. Pairwise relation `rel(A, B)` checks strict Z separation first (`A.box[5] <= B.box[2] + 0.05`), handles round tabletops against adjacent solids (`roundTop`), and falls back to 3D axis separation (`boxBehind(a, b)`).
3. Kahn's topological sort (`indeg`, `adj`) emits solids ordered by `prios` (`((b[0]+b[3]) + (b[1]+b[4])) * 0.5 + (b[2]+b[5]) * 0.25`) with cycle-safe fallback, ensuring pedestals never poke through tabletops and seated guests never clip behind neighboring chairs.

---

## 4. Ergonomic Fit Engine & Smart Fixes

`computeGuestMetrics(g)` and `evaluateFit()` calculate physical clearance per guest:
- **Presets:** `Standard` (`170 cm / 68 kg`), `Tall / Broad` (`188 cm / 114 kg`), `Wheelchair` (`86 cm` width, `66 cm` legroom, `needsAisle: true`, rendered with extruded side wheels).
- **Custom Anthropometrics:** `heightCm` (`150`–`205 cm`) and `weightKg` (`45`–`150 kg`) compute `widthCm` (`48`–`90 cm`) and `legroomCm` (`40 + (heightCm - 165) * 0.65`).
- **Banquette Clash Detection:** Tables `M1`–`M4` have `boothSide: "top"`, capping `maxLegroomCm` at `44 cm`. If a guest exceeds `44 cm` legroom on a booth slot (tested via `?mode=arrange&preset=broad4`), `evaluateFit()` sets `hasBoothClash = true`, marks the booth and guest in red (`sil clash`), surfaces `"Booth clash"`, and offers `Move to open ends` (`L1` / `R1`).
- **Silent-When-Clean Discipline:** `footerBadgeEl.hidden = evalRes.overall === "good"` and `bpFitPillEl.hidden = evalRes.overall === "good"`. No green `"Comfortable"` badge ever clutters clean states.

---

## 5. Operations Handoff (`Host Prep Brief`)

Clicking `Reserve · €XX` opens `#confirm-dialog` and compiles `hostSpecEl`:
```text
Host Prep Brief: Arrange 4 chairs (150×85 cm). Guest 1 (Wide clearance: 79cm / 58cm legroom); Guest 3 (Wide clearance: 73cm / 55cm legroom).
```
This closes Layer 5 without relying on truncated free-text reservation notes.

---

## 6. Verified Visual Evidence

| View | Verified State | Screenshot |
| --- | --- | --- |
| Hall Floorplan | 19 tables, `ENTRANCE`/`HOST`/`WC`, Living Horizon, clean dock | [`docs/assets/preview-hall.png`](../docs/assets/preview-hall.png) |
| Ergonomic Clash | `?mode=arrange&preset=broad4` (`M1` booth clash + `Move to open ends`) | [`docs/assets/preview-seats-clash.png`](../docs/assets/preview-seats-clash.png) |
| Round Table | `W4` (`120 × 120 cm`) radial fit + clean `topoSortSolids` rendering | [`docs/assets/preview-seats-round.png`](../docs/assets/preview-seats-round.png) |
| Interior POV | `?table=L1&mode=preview` Wine Lounge `52 dB` + mini-HUD | [`docs/assets/preview-lounge.png`](../docs/assets/preview-lounge.png) |

---

**Demos:** [01 SORA Rooftop](01-fnb-sora-rooftop.md) · [02 Hotel](02-hotel-room-preview.md) · [03 Aviation](03-aviation-seat-experience.md) · [04 Healthcare](04-healthcare-clinic-journey.md) · [05 Theater](05-theater-and-events.md)
