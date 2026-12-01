# Pattern Pack: E-Commerce, Sizing & Physical Configurator UIs

**Navigation:** [SKILL.md](../../SKILL.md) · [Brainstorm Protocol](../brainstorm-protocol.md) · [20-Point Checklist](../cx-anxiety-checklist.md) · [Industry Blueprints](../industry-blueprints.md)

**Load this pack when:** designing or auditing furniture/home-goods stores, apparel/footwear sizing flows, appliance/EV-charger/HVAC buyers, custom PC/hardware builders, or multi-part product configurators where physical scale, room/doorway clearance, human body fit, or technical compatibility drives returns and abandonment.

**Repository Deep References (optional outside standalone copies):** [Decision Matrix](../../../../framework/decision-matrix.md) · [Spec 02: Ergonomic & Constraint Engine](../../../../specs/02-ergonomic-and-constraint-engine.md)

---

## 1. True-Scale Reference Silhouettes & Room/Doorway Bottleneck Checks

**CX Failure Mode:** Floating studio product renders on pure white backgrounds hide true physical bulk. A buyer falls in love with a `240 cm` sofa that dwarfs a `3.2 m` living room or physically wedges in a `76 cm` apartment stairwell on delivery day.

### Required UI Contract
- **True-Scale Reference Silhouette:** Pair furniture/appliance dimensions (`W × D × H` in `cm`/`in`) with a toggleable calibrated human silhouette (`160 cm` / `185 cm` standing or seated) and real household reference objects (`standard 80 cm interior door`, `queen bed`, `15" laptop`).
- **Delivery Pass-Through & Placement Validator:** Before checkout on bulky items, expose a lightweight 3-field pass-through check (`Front door width`, `Tightest hallway/stairwell turn`, `Elevator depth` vs. item box diagonal & smallest cross-section):
  - Compute real geometric clearance (`itemMinDepth <= doorWidth && turnDiagonal <= stairwellClearance`).
  - Stay completely **silent when it passes**; never show `"Fits your home!"` green filler badges.
  - When a bottleneck fails, flag the exact tight measurement (`"240 cm one-piece frame fails 76 cm hallway 90° turn by 5 cm"`) and surface a **1-tap deterministic fix** (`"Switch to 2-Piece Modular Frame"`, `"Select Removable-Leg Delivery"`, or `"Compare 205 cm Apartment Sofa"`).

---

## 2. Body-Dimension & Technical Compatibility Validators

### Apparel & Footwear Sizing (Killing Abstract `S / M / L`)
- Replace generic size letters with exact flat garment/last measurements + body tolerances (`chest`, `shoulder breadth`, `sleeve`, `inseam`, `foot length + forefoot width` in `cm`/`mm`), anchored directly inside the product selection surface.
- Reuse real anthropometric scaling logic (matching [Spec 02](../../../../specs/02-ergonomic-and-constraint-engine.md) principles — `heightCm` + `weightKg`/measurements + fit preference `Tailored / Standard / Relaxed`) to expose exact tension zones (`"Shoulder seam tight by 2.5 cm"`, `"Sleeve +3 cm past wrist"`).
- Pair every detected pinch/length mismatch with a **1-tap size switch** (`"Switch to XL (+3 cm shoulder)"` or `"Select Short Inseam 74 cm"`).

### Hardware, Appliances & Multi-Part Configurators
- Validate hard physical and electrical compatibility inline as parts are picked:
  - GPU length vs. case clearance (`342 mm > 330 mm max`), cooler height, PSU wattage headroom (`+20%` transient spike), VESA mount pitch, circuit breaker amperage (`32A` vs. `40A` EV charger), or sink cutout/plumbing clearance.
- Surface incompatibilities only on actual clash (`Silent-when-clean`), pairing every blocked combination with a 1-tap valid swap (`"Auto-swap to Mid-Tower ATX (+35 mm)"`).

---

## 3. Side-by-Side Variant Consequence View

**CX Failure Mode:** Swatch buttons (`Cream Boucle`, `Walnut Veneer`, `240V Hardwired`) change only a color dot and price delta while hiding real ownership, lead-time, and installation trade-offs.

### Required UI Contract
When toggling variants, surface a concise **Variant Consequence Strip** anchored right below the selector:
- **Lead-time truth:** `"Ships in 3–5 days"` vs. `"Made to order · 5–7 weeks (non-cancellable after 48h)"`.
- **Ownership & care friction:** `"Light boucle — low stain resistance; requires blot clean"` vs. `"Performance weave — washable covers"`.
- **Installation / power delta:** `"Plug-in 15A (standard outlet)"` vs. `"Hardwired 48A — requires licensed electrician"` + weight delta (`64 kg — 2-person carry`).

---

## 4. Focused Control Surface, Return-Risk Elimination & Installer Brief

- **Focused Control Surface:** Keep top navigation clean; keep dimension inputs, variant selector, live silhouette/pass-through check, price + lead-time summary, and `Add to Cart / Confirm Specs` anchored together on one calm view using one consistent font family.
- **Return-Risk Honesty Before Checkout:** State exact return/exchange terms upfront before payment (`"Free 30-day size swap with doorstep pickup"` vs. `"Bulky freight return fee: $85 if stairwell clearance not verified"`).
- **Structured Fulfillment / Installer Brief (`Order Prep Brief`):**
  - Serialize exact verified measurements and constraints onto the confirmation receipt and downstream warehouse/white-glove ticket:
    - *Furniture example:* `Delivery & White-Glove Brief: Nordic 2-Piece Sectional (240×96×74 cm, split crates: 122×96 cm). Verified access: 82 cm door, 90 cm hallway turn, freight elevator 140×200 cm. Legs detached for entry; unpack + assemble in living room.`
    - *Apparel example:* `Fit & Packing Brief: Wool Overcoat Size XL (51 cm shoulder / 65 cm sleeve for 188 cm / 104 kg relaxed fit). Return policy locked: Free 30-day size exchange.`

---

## 5. Extreme-Edge Stress Tests & Visual Proof Gate

### Mandatory Boundary Stress Tests
1. **99th-percentile stature & tight stairwell (`192 cm / 118 kg` buyer or `76 cm` pre-war stairwell):** Confirm tight shoulder or hallway turn failure lights up accurately, hides when clean, and resolves cleanly via 1-tap fix.
2. **Hardware clearance / power mismatch:** Test incompatible part pairing (`342 mm` GPU in `330 mm` case or `48A` charger on `100A` panel) and confirm blocked CTA or 1-tap valid replacement.
3. **Custom made-to-order variant switch:** Toggle to custom fabric/spec and confirm lead-time + non-cancellable cutoff warning updates immediately before checkout.
4. **Mobile viewport (`390 × 844` / `375 × 812`):** Confirm silhouette scale toggle, consequence strip, and confirmation brief render with zero horizontal overflow (`overflow none`).

### Visual Proof Gate
Capture rendered desktop (`1440 px`) and mobile (`390 px`) screenshots verifying clean default state (no green `"Good Fit"` filler badges), active doorway/sizing/compatibility clash + 1-tap fix, resolved clean state, and final Warehouse/Installer Brief with `0` console errors.
