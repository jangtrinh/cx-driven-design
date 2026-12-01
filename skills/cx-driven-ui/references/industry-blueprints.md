# Cross-Industry Blueprints & Pattern Pack Matrix

**Navigation:** [SKILL.md](../SKILL.md) · [Brainstorm Protocol](brainstorm-protocol.md) · [20-Point Checklist](cx-anxiety-checklist.md) · **Pattern Packs:** [Spatial & Booking](patterns/spatial-and-booking.md) · [Financial & Risk](patterns/financial-and-risk.md) · [Temporal & Service](patterns/temporal-and-service.md) · [E-Commerce & Config](patterns/ecommerce-and-config.md) · **Repo Docs:** [CX-to-UI Framework](../../../framework/cx-to-ui-framework.md) · [Decision Matrix](../../../framework/decision-matrix.md)

Use this index to map any product domain to its primary Anxiety Archetypes, governing Pattern Pack, verification invariants, and repository case studies.

---

## 1. Universal Domain-to-Pattern-Pack Matrix (All Industries)

| Domain / Vertical | Primary Anxiety Archetypes | Load Pattern Pack | Proof Before Commitment | Silent-When-Clean Gate + 1-Tap Fix | Structured Handoff Brief |
| --- | --- | --- | --- | --- | --- |
| **Fintech, FX & BNPL** | Temporal (`B`) + Financial/Risk (`C`) | [Financial & Risk](patterns/financial-and-risk.md) | Total-cost truth table (`FX spread`, fees, net received) + repayment/cutoff simulator | Hidden on clear rails; warns on weekend cutoff or fee spike + 1-tap `Instant Rail` switch | Itemized Settlement & Fee Lock Receipt + rollback window timestamp |
| **B2B SaaS Billing & IAM/RBAC** | Financial/Risk (`C`) + Cognitive (`D`) | [Financial & Risk](patterns/financial-and-risk.md) | Dry-run blast-radius diff (`3 admins lose SSO`, `2 webhooks pause`, retention delta) | Hidden when zero breakages; warns on orphan owner or broken key + 1-tap `Assign Backup` | Immutable Admin Change Audit Brief + 24h soft-rollback token |
| **E-Commerce Furniture & Apparel** | Spatial (`A`) + Financial (`C`) + Cognitive (`D`) | [E-Commerce & Config](patterns/ecommerce-and-config.md) | True-scale human silhouette (`160`/`185 cm`) + flat garment/furniture dimensions + variant consequence delta | Hidden when doorway/body passes; flags `76 cm turn fail` or tight chest + 1-tap `2-Piece Variant` / `Size XL` | Warehouse & White-Glove Installer Brief (`stairwell limit`, dimensions, return pickup terms) |
| **Logistics, Couriers & Support SLAs** | Temporal (`B`) + Cognitive (`D`) | [Temporal & Service](patterns/temporal-and-service.md) | Calibrated `min–median–p90` ETA band + causal bottleneck & prerequisite gate (`ID`, `curb signature`) | Hidden inside nominal window; triggers `p90 breach` alert + 1-tap `Reroute to Locker` / `Escalate` | Dispatch & Courier Exception Brief (`gate code`, cold-chain timer, safe-drop rule) |
| **Healthcare Outpatient Clinics** | Spatial (`A`) + Temporal (`B`) | [Temporal & Service](patterns/temporal-and-service.md) + [Spatial & Booking](patterns/spatial-and-booking.md) | Curb-to-exam step-free route + waiting room `dB`/light load + `08:00` vs. `10:30` delay band | Hidden on clean match; flags `64 dB peak wait` or `< 150 cm` bay + 1-tap `Quiet Bay / Car Check-in` | Intake & Nurse Prep Brief (`Suite 104`, `32 m` walk, low hydraulic table, caregiver chair) |
| **F&B, Hotels, Air, Rail & Live Events** | Spatial (`A`) + Temporal (`B`) + Cognitive (`D`) | [Spatial & Booking](patterns/spatial-and-booking.md) | Persistent Living Horizon (`time` + `zone POV`) + Hairline/isometric object map + `dB` & direction vectors | Hidden on fit pass; flags `44 cm` booth clash, `reverse seat`, or overflow + 1-tap `Move` / `Merge` / `Forward` | Host / Cabin / Usher / Train Attendant Prep Brief (`chair count`, `cm` table, merges, side lock) |

---

## 2. Physical-Service Blueprint Matrix (5 Framework Layers × 6 Verticals)

This matrix maps how the [5-Layer CX-to-UI Framework](../../../framework/cx-to-ui-framework.md) translates across six physical-service verticals (governed by [Spatial & Booking](patterns/spatial-and-booking.md) and [Temporal & Service](patterns/temporal-and-service.md)), including the community rail case study by Tùng Đường.

| Framework Layer | F&B Dining (`SORA Rooftop`) | Hotels (`Room Preview`) | Aviation (`Seat Experience`) | Healthcare (`Clinic Journey`) | Live Events (`Theater & Venues`) | Rail (`Hue–Da Nang Heritage Train`) |
| --- | --- | --- | --- | --- | --- | --- |
| **Primary Pattern Pack** | [Spatial & Booking](patterns/spatial-and-booking.md) | [Spatial & Booking](patterns/spatial-and-booking.md) | [Spatial & Booking](patterns/spatial-and-booking.md) | [Temporal & Service](patterns/temporal-and-service.md) + [Spatial & Booking](patterns/spatial-and-booking.md) | [Spatial & Booking](patterns/spatial-and-booking.md) | [Spatial & Booking](patterns/spatial-and-booking.md) |
| **1. Anxiety & Expectation Audit** | Skyline vs. kitchen pass confusion; `ENTRANCE` & `WC` distance; party overflow | Elevator/bar noise; street vs. courtyard exposure; morning vs. afternoon sun | Wing-over-window occlusion; lavatory/galley odor & traffic; tight pitch | Parking-to-exam step count; waiting room crowding; sensory overload; delay bands | Stage sightline cutoffs; balcony overhang; tall-neighbor blockage; acoustic dead spots | Fixed opposing-half carriage seats causing ~50% backward-riding risk; unknown travel direction; Sea vs. Mountain side confusion |
| **2. Sensory & Temporal Proof** | Living Horizon across `08:30`–`21:00` + 3 interior POVs (`kitchen`, `main`, `lounge`) + `50`–`68 dB` chips | Floor-level real window photo + solar angle slider (`07:00`–`22:00`) + `dB` heatmap | Fuselage window alignment check + solar glare calculator by flight bearing + cabin `dB` zone | Step-by-step arrival corridor photos + waiting room decibel/light load + step-free badge + `min–p90` wait band | Seat-height 3D stage sightline cone + PA speaker dispersion zone + intermission `WC` distance | Live route travel-direction arrow + explicit **Sea side** / **Mountain side** rail labels + **"Ngồi thử"** 3D eye-level carriage camera |
| **3. Direct On-Object Manipulation** | 19-table Hairline isometric hall (`topoSortSolids`) + per-chair isometric stage + Bottom Command Dock | Isometric floor wing + interactive room furniture footprint + Bottom Command Dock | Fuselage cabin map + isometric seat-pitch/recline cross-section + Bottom Command Dock | Campus-to-exam path diagram + accessible bay selector + Bottom Command Dock | Tiered auditorium isometric bowl + interactive row/seat picker + Bottom Command Dock | Interactive carriage diagram with per-seat forward/reverse glyphs + click-to-fly **"Ngồi thử"** 3D drag look-around |
| **4. Physical & Ergonomic Constraints** | Height/weight -> `widthCm` & `legroomCm`; `44 cm` booth clash; wheelchair bay (`86×66 cm`); `Merge` & `Move to open ends` | Bed length (`200` vs `210 cm`), desk knee clearance, wheelchair turning circle (`150 cm`), rollaway bed clash | Passenger height/hip width vs. `29"`–`34"` pitch, immovable armrest width, bulkhead legroom, bassinet slot | Mobility aid width (`90 cm` door), bariatric exam chair clearance, low-stimulation quiet bay | Tall-person occlusion check in front row, wheelchair bay + adjacent companion lock, transfer-arm aisle seat | Seat-facing vector vs. travel direction check; instant reverse-seat warning when clicked + **1-tap switch** to equivalent forward seat |
| **5. Operations Handoff Brief** | `Host Prep Brief`: exact chair count, `lengthCm × depthCm`, merged IDs, aisle/wheelchair flags | `Housekeeping & Front Desk Brief`: bed configuration, crib/rollaway placement, quiet-wing lock | `Cabin & Gate Brief`: seat belt extender, bulkhead stowage, wheelchair boarding pre-stage | `Intake & Nurse Prep Brief`: step-free entrance escort, quiet room pre-rooming, wider chair staging | `Usher & Box Office Brief`: wheelchair bay lock + companion seat pairing, aisle transfer prep | Confirmed carriage ID, seat number, forward/reverse orientation, and Sea/Mountain side lock eliminating onboard swap friction |

---

## 3. Detailed Vertical Specifications

- [01 — F&B: SORA Rooftop Live Case Study](../../../demos/01-fnb-sora-rooftop.md)
- [02 — Hotels: Room & Sensory Preview Blueprint](../../../demos/02-hotel-room-preview.md)
- [03 — Aviation: Seat Clearance & Fuselage Blueprint](../../../demos/03-aviation-seat-experience.md)
- [04 — Healthcare: Clinic Arrival-to-Exam Blueprint](../../../demos/04-healthcare-clinic-journey.md)
- [05 — Live Events: Stage Sightlines & Acoustic Blueprint](../../../demos/05-theater-and-events.md)
- [06 — Rail: Hue–Da Nang Heritage Train (Community Demo by Tùng Đường)](../../../demos/06-heritage-train-hue-danang.md) ([Watch Demo Reel](https://www.facebook.com/reel/1417221887150284))
