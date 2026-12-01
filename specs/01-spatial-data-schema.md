# Spatial Data Schema Specification

[README](../README.md) | [First Principles](../knowledge/00-first-principles.md) | [5-Layer Framework](../framework/cx-to-ui-framework.md) | [Live SORA Demo](https://jangtrinh.github.io/cx-driven-design/)

**Status:** Normative  
**Reference Implementation:** [`docs/index.html`](../docs/index.html) (`ZONES`, `TABLES`, `TIMES`, `state`, `drawFloorplanHairline`, `reserveBtn`) · [`docs/framework.html`](../docs/framework.html)  
**Cross-Industry Generalizations:** [Hotel (`02`)](../demos/02-hotel-room-preview.md) · [Aviation (`03`)](../demos/03-aviation-seat-experience.md) · [Healthcare (`04`)](../demos/04-healthcare-clinic-journey.md) · [Theater (`05`)](../demos/05-theater-and-events.md) · [Heritage Train (`06`)](../demos/06-heritage-train-hue-danang.md)

---

## 1. Design Principle

Conventional booking engines model inventory as flat key-value pairs (`{ id: "T14", seats: 4 }`) stripped of environmental context, centimeter geometry, and spatial landmarks. This schema replaces abstract identifiers with a strongly typed spatial, sensory, anthropometric, and operational data model.

Every normative field listed against SORA Rooftop matches the live structures in [`docs/index.html`](../docs/index.html) verbatim. Cross-industry extension fields are explicitly typed as optional (`?`) so any domain (`hotel`, `aviation`, `healthcare`, `theater`, `rail`) validates against the same contract.

---

## 2. Core TypeScript Interfaces

```ts
export type ServiceVertical =
  | "fnb"
  | "hotel"
  | "aviation"
  | "healthcare"
  | "theater"
  | "rail";

export type TimeKey = "08:30" | "12:30" | "17:30" | "19:30" | "21:00";

export type ZoneId =
  | "window"
  | "terrace"
  | "main"
  | "lounge"
  | "kitchen"
  | (string & {});

export type UnitShape = "rect" | "round";
export type BoothSide = "none" | "top" | "bottom" | "left" | "right";
export type GuestPreset = "standard" | "extra" | "wheelchair" | "custom";

export type LandmarkKind =
  | "entrance"
  | "host"
  | "wc"
  | "divider"
  | "kitchen_pass"
  | "wine_wall"
  | "terrace_planter"
  | "sea_side"
  | "mountain_side"
  | "stage";

/** 3D Axis-Aligned Bounding Box in world coordinates: [x0, y0, z0, x1, y1, z1]. */
export type WorldBounds3D = [
  x0: number,
  y0: number,
  z0: number,
  x1: number,
  y1: number,
  z1: number
];

export interface VenueConfig {
  id: string;
  name: string;
  vertical: ServiceVertical;
  serviceDateLabel: string;
  levelLabel: string;
  currencySymbol: string;
  guestCountRange: { min: number; max: number };
  defaultTime: TimeKey;
  defaultUnitId: string;
  /** Normalized route or travel bearing vector for directional transit/stage UIs. */
  travelDirectionVector?: [dx: number, dy: number];
  zones: Record<ZoneId, ZoneSpec>;
  times: Record<TimeKey, TimeAmbienceSpec>;
  units: PhysicalUnit[];
  landmarks: WayfindingLandmark[];
}

export interface ZoneSpec {
  id: ZoneId;
  name: string;
  short: string;
  rate: number;
  noiseLabel: string;
  viewChip: string;
  /** Optional cross-domain extensions for non-window interiors and acoustics. */
  interiorAsset?: string;
  showExteriorMullions?: boolean;
  noiseFloorDb?: number;
  solarBearing?: "N" | "E" | "S" | "W";
  scenicSide?: "sea" | "mountain";
}

export interface TimeAmbienceSpec {
  time: TimeKey;
  label: string;
  chip: string;
  src: string;
  /** Optional CSS filter overrides for interior zones under shifting daylight. */
  interiorFilters?: Record<string, string>;
}

export interface PhysicalUnit {
  id: string;
  zone: ZoneId;
  shape: UnitShape;
  baseSeats: number;
  maxChairs: number;
  lengthCm: number;
  depthCm: number;
  mergeWith: string | null;
  boothSide: BoothSide;
  /** World coordinates in the primary Hairline isometric stage (fpSvg). */
  wx: number;
  wy: number;
  /** Planar layout coordinates mapped to the Mode 3 mini-HUD (mini-svg). */
  x: number;
  y: number;
  reserved: boolean;
  /** Normalized horizontal camera pan seed in [-1, 1]; SORA multiplies by -110 px. */
  panOffset: number;

  /** Cross-domain optional fields (rail, hotel, aviation, healthcare, theater). */
  orientationDeg?: number;
  floorElevation?: number;
  seatPitchCm?: number;
  effectiveWidthCm?: number;
  movableAisleArmrest?: boolean;
  windowOffsetCm?: number;
  overWing?: boolean;
  turningRadiusCm?: number;
  corridorDistanceM?: number;
  riserHeightCm?: number;
  pairedCompanionId?: string | null;
  sideRail?: "sea" | "mountain";
}

export interface WayfindingLandmark {
  id: string;
  kind: LandmarkKind;
  label: string;
  /** Non-overlapping 3D solid bounds [x0, y0, z0, x1, y1, z1] used by topoSortSolids. */
  bounds: WorldBounds3D;
  cornerRadius?: number;
  creaseInset?: number;
  strokeClass?: "sil" | "lo" | "hi";
  /** Optional sub-volumes for stacked landmarks (e.g. terrace_planter drum + crown). */
  subBounds?: WorldBounds3D[];
  /** Optional ground approach vector [x0, y0, z0] -> [x1, y1, z1] on z = 0. */
  approachVector?: [[number, number, number], [number, number, number]];
  labelAnchor?: [number, number, number];
}

export interface GuestProfile {
  id: number;
  preset: GuestPreset;
  /** Clamped [150, 205] cm in SORA custom stepper (step 2 cm). */
  heightCm: number;
  /** Clamped [45, 150] kg in SORA custom stepper (step 4 kg). */
  weightKg: number;
}

export interface GuestSpecialClearance {
  guestId: number;
  label: string;
  widthCm: number;
  legroomCm: number;
  needsAisle: boolean;
  assignedSlotId: string | null;
}

export interface OperationsHandoffBrief {
  bookingContext: {
    venueName: string;
    dateAmbience: string;
    timeKey: TimeKey;
    zoneId: ZoneId;
    zoneName: string;
    acousticZone: string;
  };
  partySetup: {
    guestsCount: number;
    activeChairCount: number;
    unitId: string;
    mergedPartnerId: string | null;
    tableSetupLabel: string;
    dimensionsCm: { lengthCm: number; depthCm: number };
    depositTotal: number;
    currencySymbol: string;
  };
  ergonomicSummary: {
    overall: "good" | "warn" | "bad";
    verdictLabel: string;
    worstMarginCm: number;
    specialClearances: GuestSpecialClearance[];
  };
  /** Deterministic single-line brief rendered directly to staff / confirm dialog. */
  hostPrepText: string;
}
```

---

## 3. Verified Reference Instance: SORA Rooftop (`fnb`)

In [`docs/index.html`](../docs/index.html) (lines 1244–1284), SORA Rooftop models `Fri 18 Dec · Floor 28`, party sizes `1`–`10`, `5` zones, `5` time slots, `19` physical units (`W1`–`W5`, `M1`–`M6`, `K1`–`K3`, `L1`–`L2`, `T1`–`T3`), and `9` landmark groups.

### 3.1 `VenueConfig`, `ZoneSpec`, and `TimeAmbienceSpec`

```json
{
  "id": "sora-rooftop",
  "name": "SORA Rooftop",
  "vertical": "fnb",
  "serviceDateLabel": "Fri 18 Dec",
  "levelLabel": "Floor 28",
  "currencySymbol": "€",
  "guestCountRange": { "min": 1, "max": 10 },
  "defaultTime": "19:30",
  "defaultUnitId": "W2",
  "zones": {
    "window": {
      "id": "window",
      "name": "Skyline Window",
      "short": "Window",
      "rate": 15,
      "noiseLabel": "Quiet · 50 dB",
      "viewChip": "Floor-to-ceiling city view",
      "showExteriorMullions": true,
      "noiseFloorDb": 50
    },
    "terrace": {
      "id": "terrace",
      "name": "Garden Terrace",
      "short": "Terrace",
      "rate": 15,
      "noiseLabel": "Breezy · 56 dB",
      "viewChip": "Open-air skyline terrace",
      "showExteriorMullions": false,
      "noiseFloorDb": 56
    },
    "main": {
      "id": "main",
      "name": "Main Dining",
      "short": "Main",
      "rate": 10,
      "noiseLabel": "Intimate · 58 dB",
      "viewChip": "Velvet banquette · Skyline window",
      "interiorAsset": "assets/interior-main-dining.jpg",
      "showExteriorMullions": false,
      "noiseFloorDb": 58
    },
    "lounge": {
      "id": "lounge",
      "name": "Wine Lounge",
      "short": "Lounge",
      "rate": 15,
      "noiseLabel": "Warm · 52 dB",
      "viewChip": "Backlit walnut wine cellar",
      "interiorAsset": "assets/interior-lounge.jpg",
      "showExteriorMullions": false,
      "noiseFloorDb": 52
    },
    "kitchen": {
      "id": "kitchen",
      "name": "Chef's Counter",
      "short": "Kitchen",
      "rate": 10,
      "noiseLabel": "Lively · 68 dB",
      "viewChip": "Front-row open kitchen pass",
      "interiorAsset": "assets/kitchen-pass.jpg",
      "showExteriorMullions": false,
      "noiseFloorDb": 68
    }
  },
  "times": {
    "08:30": {
      "time": "08:30",
      "label": "08:30 Morning",
      "chip": "Morning sunrise light",
      "src": "assets/skyline-morning.jpg",
      "interiorFilters": {
        "main": "brightness(1.18) saturate(0.95)",
        "lounge": "brightness(1.14)"
      }
    },
    "12:30": {
      "time": "12:30",
      "label": "12:30 Noon",
      "chip": "Clear midday daylight",
      "src": "assets/skyline-noon.jpg",
      "interiorFilters": {
        "main": "brightness(1.18) saturate(0.95)",
        "lounge": "brightness(1.14)"
      }
    },
    "17:30": {
      "time": "17:30",
      "label": "17:30 Sunset",
      "chip": "Golden hour waterfront",
      "src": "assets/skyline-sunset.jpg",
      "interiorFilters": {
        "main": "sepia(0.14) saturate(1.15) brightness(1.06)"
      }
    },
    "19:30": {
      "time": "19:30",
      "label": "19:30 Twilight",
      "chip": "Blue-hour horizon",
      "src": "assets/skyline-twilight.jpg"
    },
    "21:00": {
      "time": "21:00",
      "label": "21:00 Night",
      "chip": "Illuminated skyline",
      "src": "assets/skyline-night.jpg",
      "interiorFilters": {
        "main": "brightness(0.86) contrast(1.08)",
        "lounge": "brightness(0.88) contrast(1.08)"
      }
    }
  }
}
```

### 3.2 `PhysicalUnit` Examples (SORA + Cross-Industry)

Representative physical units spanning rectangular mergeable tables, round tables, fixed banquettes, hotel suites, aircraft seats, clinic bays, theater boxes, and heritage rail carriages:

```json
[
  {
    "id": "W1",
    "zone": "window",
    "shape": "round",
    "baseSeats": 2,
    "maxChairs": 3,
    "lengthCm": 92,
    "depthCm": 92,
    "mergeWith": null,
    "boothSide": "none",
    "wx": -134,
    "wy": -58,
    "x": 118,
    "y": 112,
    "reserved": false,
    "panOffset": -0.45
  },
  {
    "id": "M1",
    "zone": "main",
    "shape": "rect",
    "baseSeats": 4,
    "maxChairs": 6,
    "lengthCm": 150,
    "depthCm": 85,
    "mergeWith": "M2",
    "boothSide": "top",
    "wx": -84,
    "wy": -4,
    "x": 204,
    "y": 230,
    "reserved": false,
    "panOffset": -0.35
  },
  {
    "id": "L1",
    "zone": "lounge",
    "shape": "round",
    "baseSeats": 4,
    "maxChairs": 5,
    "lengthCm": 120,
    "depthCm": 120,
    "mergeWith": null,
    "boothSide": "none",
    "wx": 86,
    "wy": 28,
    "x": 502,
    "y": 312,
    "reserved": false,
    "panOffset": 0.05
  },
  {
    "id": "RM-1208",
    "zone": "courtyard-wing",
    "shape": "rect",
    "baseSeats": 2,
    "maxChairs": 3,
    "lengthCm": 210,
    "depthCm": 200,
    "mergeWith": null,
    "boothSide": "none",
    "wx": 40,
    "wy": -18,
    "x": 380,
    "y": 190,
    "reserved": false,
    "panOffset": -0.15,
    "orientationDeg": 270,
    "floorElevation": 12,
    "turningRadiusCm": 150
  },
  {
    "id": "AV-14A",
    "zone": "over-wing",
    "shape": "rect",
    "baseSeats": 1,
    "maxChairs": 1,
    "lengthCm": 46,
    "depthCm": 74,
    "mergeWith": null,
    "boothSide": "top",
    "wx": -62,
    "wy": -28,
    "x": 240,
    "y": 140,
    "reserved": false,
    "panOffset": 0.0,
    "orientationDeg": 0,
    "seatPitchCm": 74,
    "effectiveWidthCm": 45.5,
    "movableAisleArmrest": false,
    "windowOffsetCm": -14,
    "overWing": true
  },
  {
    "id": "CL-104",
    "zone": "quiet-bay",
    "shape": "rect",
    "baseSeats": 2,
    "maxChairs": 3,
    "lengthCm": 220,
    "depthCm": 190,
    "mergeWith": null,
    "boothSide": "none",
    "wx": -40,
    "wy": 12,
    "x": 280,
    "y": 240,
    "reserved": false,
    "panOffset": 0.0,
    "floorElevation": 1,
    "turningRadiusCm": 150,
    "corridorDistanceM": 32
  },
  {
    "id": "TH-G14",
    "zone": "center-orchestra",
    "shape": "rect",
    "baseSeats": 1,
    "maxChairs": 1,
    "lengthCm": 52,
    "depthCm": 82,
    "mergeWith": "TH-G15",
    "boothSide": "top",
    "wx": -16,
    "wy": 18,
    "x": 320,
    "y": 260,
    "reserved": false,
    "panOffset": -0.08,
    "orientationDeg": 0,
    "floorElevation": 1,
    "riserHeightCm": 14,
    "movableAisleArmrest": true,
    "pairedCompanionId": "TH-G15"
  },
  {
    "id": "HD2-24",
    "zone": "sea-forward",
    "shape": "rect",
    "baseSeats": 1,
    "maxChairs": 1,
    "lengthCm": 52,
    "depthCm": 88,
    "mergeWith": null,
    "boothSide": "top",
    "wx": -24,
    "wy": -22,
    "x": 300,
    "y": 150,
    "reserved": false,
    "panOffset": -0.1,
    "orientationDeg": 180,
    "sideRail": "sea"
  }
]
```

### 3.3 `WayfindingLandmark` Bounds Inventory

All 10 normative landmark kinds map to explicit 3D world bounds `[x0, y0, z0, x1, y1, z1]` matching `drawFloorplanHairline()` (lines 1748–1876) and cross-industry layouts ([`05-theater`](../demos/05-theater-and-events.md), [`06-heritage-train`](../demos/06-heritage-train-hue-danang.md)):

```json
[
  {
    "id": "lm-entrance",
    "kind": "entrance",
    "label": "ENTRANCE",
    "bounds": [-182, -2, 0, -179, 36, 22],
    "subBounds": [
      [-182, -2, 0, -179, 2, 22],
      [-182, 32, 0, -179, 36, 22]
    ],
    "cornerRadius": 0.9,
    "creaseInset": 0.35,
    "approachVector": [[-196, 17, 0], [-160, 17, 0]],
    "labelAnchor": [-192, 10, 0]
  },
  {
    "id": "lm-host",
    "kind": "host",
    "label": "HOST",
    "bounds": [-154, -8, 0, -138, 4, 13],
    "cornerRadius": 2.5,
    "creaseInset": 0.9,
    "strokeClass": "sil",
    "labelAnchor": [-146, -2, 18]
  },
  {
    "id": "lm-wc",
    "kind": "wc",
    "label": "WC",
    "bounds": [-182, 46, 0, -132.5, 84, 16],
    "subBounds": [
      [-182, 46, 0, -135, 49.5, 16],
      [-136, 62, 0, -132.5, 84, 16],
      [-164, 68, 0, -161.5, 82, 12]
    ],
    "cornerRadius": 1.4,
    "creaseInset": 0.5,
    "approachVector": [[-116, 56, 0], [-134, 56, 0]],
    "labelAnchor": [-156, 62, 6]
  },
  {
    "id": "lm-divider-banquette",
    "kind": "divider",
    "label": "MAIN DINING",
    "bounds": [-114, -28, 0, 74, -19, 14],
    "subBounds": [
      [-114, -28, 0, -30, -19, 14],
      [-12, -28, 0, 74, -19, 14]
    ],
    "cornerRadius": 2.8,
    "creaseInset": 1.0,
    "labelAnchor": [-12, 24, 0]
  },
  {
    "id": "lm-kitchen-pass",
    "kind": "kitchen_pass",
    "label": "CHEF PASS",
    "bounds": [-114, 68, 0, 18, 78, 12],
    "cornerRadius": 3.0,
    "creaseInset": 1.1,
    "labelAnchor": [-54, 96, 0]
  },
  {
    "id": "lm-wine-wall",
    "kind": "wine_wall",
    "label": "WINE LOUNGE",
    "bounds": [112, 16, 0, 118, 76, 20],
    "cornerRadius": 2.0,
    "creaseInset": 0.8,
    "labelAnchor": [86, 90, 0]
  },
  {
    "id": "lm-terrace-planter-1",
    "kind": "terrace_planter",
    "label": "TERRACE",
    "bounds": [167.2, -64.8, 0, 180.8, -51.2, 16.5],
    "subBounds": [
      [167.2, -64.8, 0, 180.8, -51.2, 10],
      [167.2, -64.8, 10.1, 180.8, -51.2, 16.5]
    ],
    "labelAnchor": [154, -90, 0]
  },
  {
    "id": "lm-sea-side",
    "kind": "sea_side",
    "label": "SEA SIDE",
    "bounds": [-180, -48, 0, 180, -42, 6],
    "labelAnchor": [0, -56, 0]
  },
  {
    "id": "lm-mountain-side",
    "kind": "mountain_side",
    "label": "MOUNTAIN SIDE",
    "bounds": [-180, 42, 0, 180, 48, 6],
    "labelAnchor": [0, 56, 0]
  },
  {
    "id": "lm-stage-apron",
    "kind": "stage",
    "label": "STAGE EDGE",
    "bounds": [-160, -96, 0, 160, -44, 18],
    "cornerRadius": 4.0,
    "creaseInset": 1.2,
    "labelAnchor": [0, -70, 20]
  }
]
```

**Strict Z-Separation Invariant:** Whenever a single visual landmark stacks two solids vertically (such as `terrace_planter` drum `[0..10]` and crown `[10.1..16.5]`), `subBounds` MUST maintain `>= 0.05` world-unit clearance between `upper.z0` and `lower.z1` so `topoSortSolids()` establishes a cycle-free partial order.

---

## 4. `GuestProfile` & `OperationsHandoffBrief` Serialization

### 4.1 `GuestProfile` Array Example (`broad4` Preset)

From `applyPreset("broad4")` (`docs/index.html` lines 1645–1663):

```json
[
  { "id": 1, "preset": "extra", "heightCm": 192, "weightKg": 118 },
  { "id": 2, "preset": "standard", "heightCm": 168, "weightKg": 62 },
  { "id": 3, "preset": "extra", "heightCm": 188, "weightKg": 108 },
  { "id": 4, "preset": "standard", "heightCm": 165, "weightKg": 58 }
]
```

Supported preset defaults (`docs/index.html` lines 1361, 1365, 2435–2438):
- `"standard"`: `heightCm: 170`, `weightKg: 68`
- `"extra"` (UI label `Tall / Broad`): `heightCm: 188`, `weightKg: 114`
- `"wheelchair"`: `heightCm: 170`, `weightKg: 72` (evaluates fixed `86 × 66 cm` wheelchair bay)
- `"custom"`: stepper bounds `heightCm ∈ [150, 205]` (`±2 cm`), `weightKg ∈ [45, 150]` (`±4 kg`)

### 4.2 Serialized `OperationsHandoffBrief` (JSON + Staff Text)

Matches `reserveBtn` handler in [`docs/index.html`](../docs/index.html) lines 2504–2523 after running `Move to open ends` on `M1` (`broad4`):

```json
{
  "bookingContext": {
    "venueName": "SORA Rooftop",
    "dateAmbience": "Fri 18 Dec · 19:30 Twilight",
    "timeKey": "19:30",
    "zoneId": "main",
    "zoneName": "Main Dining",
    "acousticZone": "Intimate · 58 dB"
  },
  "partySetup": {
    "guestsCount": 4,
    "activeChairCount": 4,
    "unitId": "M1",
    "mergedPartnerId": null,
    "tableSetupLabel": "M1 · Main Dining",
    "dimensionsCm": { "lengthCm": 150, "depthCm": 85 },
    "depositTotal": 40,
    "currencySymbol": "€"
  },
  "ergonomicSummary": {
    "overall": "good",
    "verdictLabel": "Comfortable",
    "worstMarginCm": 12,
    "specialClearances": [
      {
        "guestId": 1,
        "label": "Wide clearance",
        "widthCm": 81,
        "legroomCm": 58,
        "needsAisle": true,
        "assignedSlotId": "L1"
      },
      {
        "guestId": 3,
        "label": "Wide clearance",
        "widthCm": 76,
        "legroomCm": 55,
        "needsAisle": true,
        "assignedSlotId": "R1"
      }
    ]
  },
  "hostPrepText": "Host Prep Brief: Arrange 4 chairs (150×85 cm). Guest 1 (Wide clearance: 81cm / 58cm legroom); Guest 3 (Wide clearance: 76cm / 55cm legroom)."
}
```

### 4.3 Cross-Domain `hostPrepText` Templates

| Vertical | Deterministic Output Pattern |
| --- | --- |
| **F&B (`SORA Rooftop`)** | `Host Prep Brief: Arrange {activeChairCount} chairs ({lengthCm}×{depthCm} cm). {specialList \| "Standard ergonomic spacing."}` |
| **Hotel (`02-hotel`)** | `Housekeeping Prep Brief: Room {unitId} ({zoneName} · {noiseFloorDb} dB). {bedFrameRule}; clear {turningRadiusCm} cm turning radius; {furniturePrep}.` |
| **Aviation (`03-aviation`)** | `Cabin & Gate Brief: Seat {unitId} ({armrestRule}, {seatPitchCm} cm pitch). {mobilityTransferRule}; {ifeStowageNote}.` |
| **Healthcare (`04-healthcare`)** | `Intake Prep Brief: {unitId} (Step-free, {corridorDistanceM} m from Drop-off). {examTableRule}; route via {zoneName}; {caregiverChairCount} caregiver chair.` |
| **Theater (`05-theater`)** | `Usher Prep Brief: {zoneName} {unitId} ({accessibilityRoute}). {armrestOrBoosterRule}; wheelchair stowage at {bayId}.` |
| **Heritage Train (`06-rail`)** | `Carriage Attendant Brief: Coach {coachId}, Seat {unitId} (Forward-facing, {sideRail} Side). Lock orientation check before departure.` |

---

**Specs:** [01 Spatial Data Schema](01-spatial-data-schema.md) · [02 Ergonomic & Constraint Engine](02-ergonomic-and-constraint-engine.md) · [03 Interaction & IA Spec](03-interaction-and-ia-spec.md) · [04 Verification & QA Spec](04-verification-and-qa-spec.md)
