# Interaction & Information Architecture (IA) Specification

[README](../README.md) | [First Principles](../knowledge/00-first-principles.md) | [5-Layer Framework](../framework/cx-to-ui-framework.md) | [Live SORA Demo](https://jangtrinh.github.io/cx-driven-design/)

**Status:** Normative  
**Reference Implementation:** [`docs/index.html`](../docs/index.html) lines 19–1234, 1666–2502 · [`docs/assets/hairline-kernel.js`](../docs/assets/hairline-kernel.js)

---

## 1. Layout Shell & Top Corner IA Contract

The viewport is a zero-scroll full-height spatial canvas (`width: 100%; height: 100dvh; overflow: clip; background: var(--bg)`). Primary interaction stays at the bottom and directly on canvas objects; top corners never accumulate navigation bars, filters, or steppers.

### 1.1 Passive Top-Left Brand Identity (`.brand-mark`)

- Positioned `top: 0; left: 0; padding: 16px 36px 20px 20px; z-index: 30; pointer-events: none;`.
- Soft readability gradient (`radial-gradient(ellipse at 18% 18%, rgba(10, 10, 13, 0.72) 0%, rgba(10, 10, 13, 0) 74%)`) ensures contrast across morning, sunset, and night horizons without rendering a hard card box.
- Contains `<h1 class="brand-title">` (`.brand-dot` + venue title) and `<div class="caption-text" id="brand-sub">` (`Fri 18 Dec · Floor 28 · 19:30 Twilight`).
- **Prohibited:** Interactive buttons, dropdowns, date pickers, or links inside `.brand-mark`.

### 1.2 Top-Right Horizon Action Pills (`.horizon-actions`)

- Positioned `top: 16px; right: 20px; z-index: 30; display: flex; gap: 8px;` (`top: 10px; right: 12px; gap: 6px;` at `@media (max-width: 860px)`).
- Contains at most two `.horizon-pill` controls (`min-width: 44px; min-height: 44px; border-radius: var(--r-pill); backdrop-filter: blur(12px)`):
  1. `a.horizon-pill.playbook-link` (`CX Playbook`, linking to `framework.html`). On `<= 860px`, `.horizon-pill.playbook-link span { display: none; }` collapses text to icon-only while retaining `>= 44 × 44 px` target bounds (`padding: 8px 10px; min-width: 44px; min-height: 44px`).
  2. `button.horizon-pill.expand-btn` (`#expand-skyline-btn`) displaying dynamic POV label (`#horizon-pill-text`):
     - `kitchen` -> `Kitchen view · {id}`
     - `lounge` -> `Lounge view · {id}`
     - `main` -> `Dining hall · {id}`
     - `window` / `terrace` -> `View from {id}`
     - Hidden in full view (`.app.mode-preview .horizon-pill.expand-btn { display: none; }`).

---

## 2. Living Horizon Layer

`.horizon-layer` anchors real environmental proof continuously above or behind the spatial stage without page jumps or modal galleries (`docs/index.html` lines 183–312, 943–953, 2256–2293, 2486–2501).

### 2.1 Mode Geometry & GPU Transform Contract

All reveals animate strictly via GPU-composited `clip-path` (`560ms cubic-bezier(0.22, 1, 0.36, 1)`) and `transform: translate3d(...) scale(...)` on `.horizon-pan` (`will-change: transform`)—never animating layout properties (`height`, `top`, `margin`).

| App Mode | Viewport Breakpoint | `.horizon-layer` `clip-path` | `.horizon-pan` `transform` | `.horizon-scrim` Stop |
| --- | --- | --- | --- | --- |
| `mode-floorplan` | `> 860px` | `inset(0 0 68% 0)` (top `32%` visible) | `translate3d(0px, -31%, 0) scale(1.06)` | Opaque `#0a0a0d` at `32%` |
| `mode-floorplan` | `<= 860px` | `inset(0 0 72% 0)` (top `28%` visible) | `translate3d(0px, -31%, 0) scale(1.06)` | Opaque `#0a0a0d` at `28%` |
| `mode-arrange` | `> 860px` | `inset(0 0 78% 0)` (top `22%` visible) | `translate3d(0px, -37%, 0) scale(1.06)` | Opaque `#0a0a0d` at `22%` |
| `mode-arrange` | `<= 860px` | `inset(0 0 82% 0)` (top `18%` visible) | `translate3d(0px, -37%, 0) scale(1.06)` | Opaque `#0a0a0d` at `28%` (mobile rule) |
| `mode-preview` | All widths | `inset(0 0 0% 0)` (`100%` full-bleed) | `translate3d(${panX}px, ${panY}px, 0) scale(1.16)` | Edge vignette (`0.56` top -> `0` -> `0.88` bottom) |

### 2.2 Pointer Pan Bounds (`mode-preview`)

- Selecting a table seeds `state.panX = tbl.panOffset * -110` and `state.panY = 0`.
- Active pointer drag on `#horizon-layer` sets `touch-action: none`, disables transition (`povPanLayerEl.style.transition = state.panDragging ? "none" : ""`), and clamps:
  - `state.panX = clamp(state.panX + dx * 0.45, -110, 110)`
  - `state.panY = clamp(state.panY + dy * 0.3, -36, 36)`
- Foreground seated rim (`.pov-foreground`, `bottom: 72px; height: 160px`) fades in (`opacity: 1`) exclusively in `mode-preview`.

### 2.3 Mullions & Zone POV Rule

- `.horizon-mullions` renders three `5px`-wide dark vertical dividers spaced across `padding: 0 18%` at `opacity: 0.75`.
- Visibility rule (`docs/index.html` line 2284):
  ```js
  povMullionsEl.classList.toggle("hidden", zone !== "window");
  ```
- Interior zones (`main`, `lounge`, `kitchen`) and open-air `terrace` MUST hide mullions (`opacity: 0`). When `zone === "main"` or `zone === "lounge"`, `povPhotoEl.style.filter` applies time-calibrated lighting filters (`brightness`, `saturate`, `sepia`, `contrast`).

---

## 3. Single Bottom Command Dock & Contextual Surfaces

All primary controls live in one pill dock (`.bottom-dock`, `bottom: 14px`, `width: min(1180px, calc(100% - 24px))`, `z-index: 30`, `backdrop-filter: blur(22px)`).

### 3.1 Three-Group Dock Topology

| Region | Class | Exact Elements | Responsive Mobile Rule (`<= 860px`) |
| --- | --- | --- | --- |
| **Left** | `.dock-who-when` | `#guests-dec`, `#guests-label` (`1`–`10`), `#guests-inc`, `#time-trigger-btn` (`aria-expanded`, `aria-controls="time-tray"`) | `width: 100%; justify-content: space-between;` top row of stacked dock (`border-radius: var(--r-lg)`) |
| **Center** | `.dock-table-meta` | `#footer-title` (`{zone.short} · {setupTag}`, `text-overflow: ellipsis`) + conditional `#footer-badge.fit-pill` | `justify-content: space-between` middle row |
| **Right** | `.dock-right` | `nav.mode-tabs[role="tablist"]` (`Hall` -> `floorplan`, `Table Seats` -> `arrange`, `Full View` -> `preview`) + `#reserve-btn.btn-primary` | `.mode-tabs` full row (`flex: 1 1 100%`), `#reserve-btn` full width below (`width: 100%`) |

### 3.2 Anchored `#time-tray` & Overlap Guard

- `#time-tray` floats directly above the bottom dock (`bottom: 84px` desktop; `bottom: 186px`, `left: 8px; right: 8px` on `<= 860px`) containing the 5 `.time-opt` buttons (`08:30`, `12:30`, `17:30`, `19:30`, `21:00`).
- **Overlap Guard (`docs/index.html` lines 557–560):**
  ```css
  .app.time-tray-open .table-quick-bar {
    opacity: 0;
    pointer-events: none;
  }
  ```
  Prevents `.table-quick-bar` in `mode-arrange` from visually colliding with or intercepting clicks meant for `#time-tray`.
- Clicking outside `#time-tray` / `#time-trigger-btn` or pressing `Escape` closes the tray cleanly.

### 3.3 Mode-Specific Secondary Surfaces

1. **Mode 1 (`floorplan-stage`):** Hairline SVG stage (`#hl-floorplan-stage`) + 4-swatch `.floor-hint-row` legend (`Available`, `Expandable or merge`, `Reserved`, `Selected`).
2. **Mode 2 (`arrange-stage`):**
   - Header `.arrange-head`: `#bp-title`, `#bp-sub` (hidden on `<= 860px`), conditional `#bp-fit-pill`.
   - Stage `.blueprint-stage`: `#hl-arrange-stage` inside `.hl-arrange-shift` (shifts `translateX(-140px)` on `> 960px` when `#seat-popover` opens) + `#seat-popover` (`width: 280px` desktop, fixed `bottom: 186px; left: 12px; right: 12px` sheet on `<= 960px`).
   - Action row `.table-quick-bar`: chair stepper (`#chair-rem-btn`, `#chair-count-label`, `#chair-add-btn`), conditional `#merge-btn`, conditional `#smart-fix-btn`.
3. **Mode 3 (`preview-hud-stage`):**
   - `.sensory-chips` (`top: 74px; left: 20px`): 3 zone/time telemetry chips (`viewChip`, `noiseLabel`, `timeInfo.chip`).
   - `.mini-hud` (`width: 260px; bottom: 92px` desktop, `bottom: 190px` mobile): `#mini-svg` (`viewBox="0 0 264 88"`) plotting normalized `tbl.x` / `tbl.y` coordinates (`mx = 22 + ((tbl.x - 80) / 570) * 222`, `my = 12 + ((tbl.y - 80) / 340) * 64`) for instant cross-table switching while staying inside Full View.
4. **Confirmation Modal (`dialog#confirm-dialog`):** Native `<dialog>` opened via `.showModal()`, moves focus to `#modal-close-btn`, and restores focus to `lastTrigger` (`#reserve-btn`) on close.

---

## 4. Isometric Geometry, Hit-Testing & 3D Depth Contract

### 4.1 Hairline Camera Projection (`Cam`, `proj`, `unproj`)

Defined in [`docs/assets/hairline-kernel.js`](../docs/assets/hairline-kernel.js) lines 157–169:

```js
const Cam = (azDeg, k, S) => ({ az: rad(azDeg), k, S, ox: 0, oy: 0 });
// proj(C): zf = sqrt(1 - k^2)
// X = x * cos(az) - y * sin(az)
// Y = x * sin(az) + y * cos(az)
// screen = [ox + S * X, oy + S * (Y * k - z * zf)]

// unproj(C, sx, sy, z):
// X = (sx - ox) / S
// Y = ((sy - oy) / S + z * zf) / k
// world = [X * cos(az) + Y * sin(az), -X * sin(az) + Y * cos(az)]
```

| Stage | ViewBox | Camera `Cam(az, k, S)` | Fit Target `(cx, cy)` | Unproject Plane `z` | Hit Threshold (`minD`) |
| --- | --- | --- | --- | --- | --- |
| **Mode 1 (`fpSvg`)** | `0 0 760 360` | `Cam(32, 0.48, 1.66)` | `(380, 184)` | `z = 10` | `minD < 26` (`pointerdown` + drag `pointermove`) |
| **Mode 2 (`arSvg`)** | `0 0 400 320` | `Cam(45, 0.5, clamp(320 / (L + 56), 1.45, 2.35))` | `(200, 174)` | `z = 14` | `minD < 22` (`pointerdown` on `arHitTargets`) |

Both stages scale pointer coordinates to viewBox units prior to calling `unproj`:
- `fpHost`: `sx = ((clientX - rect.left) / rect.width) * 760`, `sy = ((clientY - rect.top) / rect.height) * 360`
- `arHost`: `sx = ((clientX - rect.left) / rect.width) * 400`, `sy = ((clientY - rect.top) / rect.height) * 320`

### 4.2 Non-Overlapping Z-Bounds & `topoSortSolids(items)`

Every extruded solid pushed to `items` MUST declare disjoint vertical `z0..z1` bounds (`gap >= 0.05` world units) whenever one object rests atop another:

- **Floorplan (`fpSvg`):** pedestal `[0, 7.9 + lift * 0.45]`, tabletop `[8.05 + lift, 11.5 + lift]`, planter drum `[0, 10]`, planter crown `[10.1, 16.5]`.
- **Arrange (`arSvg`):** booth back `[0, 22]`, booth seat `[0, 8]`, table legs `[0, 14.0]`, tabletop `[14.05, 17.5]`, candle `[17.55, 22]`, chair `[0, 8.5 + liftZ]` (or booth cushion `[8.1, 9.0 + liftZ]`), torso `[9.1 + liftZ, 22 + liftZ]`, head `[22.3 + liftZ, 29.5 + liftZ]`, wheelchair wheels `[1, 15]`.

`topoSortSolids(items)` (`docs/index.html` lines 1669–1723) orders solids deterministically before SVG emission:

```js
const boxBehind = (a, b) =>
  a[3] <= b[0] + 0.05 || a[4] <= b[1] + 0.05 || a[5] <= b[2] + 0.05;

const rel = (A, B) => {
  if (A.box[5] <= B.box[2] + 0.05) return 1;
  if (B.box[5] <= A.box[2] + 0.05) return -1;
  if (A.roundTop && !B.roundTop) {
    const bx = (B.box[0] + B.box[3]) * 0.5;
    const by = (B.box[1] + B.box[4]) * 0.5;
    return bx + by >= 0 ? 1 : -1;
  }
  if (B.roundTop && !A.roundTop) {
    const ax = (A.box[0] + A.box[3]) * 0.5;
    const ay = (A.box[1] + A.box[4]) * 0.5;
    return ax + ay <= 0 ? 1 : -1;
  }
  const ab = boxBehind(A.box, B.box);
  const ba = boxBehind(B.box, A.box);
  if (ab && !ba) return 1;
  if (ba && !ab) return -1;
  return 0;
};
```

- **Why `roundTop` is normative:** A round tabletop's AABB (`[-R, -R, 14.05, R, R, 17.5]`) encloses corner pockets of world space where radial rear/front chairs sit outside the actual circle radius. Checking `(bx + by >= 0) ? 1 : -1` forces rear chairs/guests (`ax + ay <= 0`) to paint behind the disc and foreground chairs/guests (`bx + by >= 0`) to paint in front of it, eliminating Z-clipping on round tables (`W1`, `W4`, `M5`, `L1`, `L2`, `T1`).
- Kahn's topological loop resolves remaining ties and rare cycles via ascending depth priority:
  `prios[i] = ((b[0] + b[3]) + (b[1] + b[4])) * 0.5 + (b[2] + b[5]) * 0.25`.

---

## 5. Typography, Hover Guards & Accessibility Floors

| Requirement | Normative Rule in `docs/index.html` |
| --- | --- |
| **Single Font Family** | `--font: "Be Vietnam Pro", sans-serif` applied to `html, body`, `button` (`inherit`), and `svg text { font-family: var(--font); }`. Never mix monospace or secondary sans faces inside the interactive booking app. |
| **Hover Media Guard** | Every `:hover` selector MUST sit inside `@media (hover: hover) { ... }` (lines 893–906) so touch devices never latch sticky hover states. |
| **Reduced Motion** | Honor `@media (prefers-reduced-motion: reduce)` (`transition: none !important` on `.horizon-layer, .stage, .hl-plate-wrap, .seat-popover, .time-tray, .pov-foreground`), `?static=1` (`appEl.classList.add("no-anim"); HL.setReducedMotion(true)`), and `hairline-kernel.js` `matchMedia("(prefers-reduced-motion: reduce)")`. |
| **Reduced Transparency** | `@media (prefers-reduced-transparency: reduce)` disables `backdrop-filter` across `.bottom-dock, .seat-popover, .mini-hud, .time-tray, .horizon-pill` and sets `background: var(--surface-solid)`. |
| **High Contrast** | `@media (prefers-contrast: more)` raises ring outline to `0 0 0 1.5px rgba(242, 242, 245, 0.45)`. |
| **Tap Targets & Zoom** | All interactive buttons, pills, tabs, preset buttons, time options, and close controls enforce `min-height: 44px` (`44 × 44 px` on `.icon-btn`, `.pop-close`, `.horizon-pill`). `<meta name="viewport" content="width=device-width, initial-scale=1.0" />` never locks zoom. |
| **Semantic & Screen Reader** | One `<main>`, `<header>`, `<footer>`, native `<dialog>`, `.skip-link`, `#live-status[aria-live="polite"]`, `aria-expanded` + `aria-controls` on triggers, `:focus-visible` (`2px solid var(--accent)`), and `font-variant-numeric: tabular-nums` on dynamic metrics. |

---

**Specs:** [01 Spatial Data Schema](01-spatial-data-schema.md) · [02 Ergonomic & Constraint Engine](02-ergonomic-and-constraint-engine.md) · [03 Interaction & IA Spec](03-interaction-and-ia-spec.md) · [04 Verification & QA Spec](04-verification-and-qa-spec.md)
