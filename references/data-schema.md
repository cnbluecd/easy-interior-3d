# zx4 Generalized Data Schema, Style Config, Custom GLB Slots, Ergonomics, and Walkthrough Protocol

## Coordinate System

- **Units**: Millimeters (`mm`) in 2D data and Forma scripts (`units("mm")`); converted to meters (`m`) in Three.js via `1000 mm = 1 m`.
- **2D Axes**: `+X` right (East), `+Y` down (South). Origin `(0, 0)` is the inner top-left corner of the main floor plan bounding box.
- **3D Mapping**: `worldX = (x - OX) / 1000`, `worldZ = (y - OY) / 1000`, `worldY = height (m)` where `OX` and `OY` are auto-computed as the bounding box center of all `WALLS` and `ROOMS`.
- **Default Ceiling Height**: `H = 2.8` meters (configurable via `PLAN_META.ceilingH`).

## Data Structures

### 1. `PLAN_META`

```js
const PLAN_META = {
  title: '三室两厅 · 奶油风装修设计',
  ceilingH: 2.8,
  defaultAspect: '16:9', // '16:9' or '9:16'
  activeStyle: 'cream',  // key in STYLE_PRESETS
};
```

### 2. `STYLE_CONFIG` (Interior Style Theme)

```js
const STYLE_CONFIG = {
  id: 'cream',
  label: '法式奶油风',
  wallHex: '#f5efe6',
  ceilHex: '#fbf8f3',
  trimHex: '#e9dfd1',
  woodHex: '#d8c3a5',
  metalHex: '#c9a96e',
  accentHex: '#d9c5b2',
  wallRoughness: 0.88,
  lightColor: '#fff4e4',
  ambientInt: 0.65,
  keyInt: 1.15,
};
```

### 3. `WALLS`

Each wall segment is an axis-aligned rectangle `[x0, y0, x1, y1, kind]` with `x1 > x0` and `y1 > y0`:

- `'b'`: Load-bearing wall (black in 2D, non-demolishable). Typical thickness `240 mm`.
- `'e'`: Exterior wall (dark warm grey in 2D, non-demolishable). Typical thickness `240 mm`.
- `'n'`: Non-bearing interior partition (light warm grey in 2D, user can click to demolish/restore). Typical thickness `120-240 mm`.
- `'low'`: Half-height wall (`1.0 m` in 3D, outlined light fill in 2D).

**Critical rule**: Leave clean gaps in `WALLS` wherever `WINS`, `DOORS`, or `SLIDES` are placed. Never overlap a wall across a doorway.

### 4. `WINS` (Generalized with Sill and Head Heights)

Each window is `[x0, y0, x1, y1, sillM, headM]`:

- Normal window: `sillM = 0.9`, `headM = 2.4`
- Bay window glass: `sillM = 0.45`, `headM = 2.4`
- Bathroom / kitchen high window: `sillM = 1.4`, `headM = 2.4`
- Floor-to-ceiling window: `sillM = 0.05`, `headM = 2.65`

### 5. `DOORS`

```js
{
  name: '入户门',
  rect: [x0, y0, x1, y1], // exact gap between walls
  h: [hx, hy],            // hinge point in mm
  c: [cx, cy],            // unit vector when closed (along wall)
  o: [ox, oy],            // unit vector when 90 deg open (into room)
  len: 900,               // leaf width in mm
  entry: true             // marks main entrance for 2D arrow, 3D walk spawn, and WALK_TOUR start
}
```

### 6. `SLIDES`

```js
{
  rect: [x0, y0, x1, y1],
  v: true,     // true = vertical opening (runs along Y), false = horizontal (runs along X)
  headM: 2.4   // optional lintel height (default 2.2)
}
```

### 7. `ROOMS`

```js
{
  id: 'living',
  name: '客厅',
  poly: [[x0,y0],[x1,y0],[x1,y1],[x0,y1]], // closed polygon (net interior)
  mat: 'microcement',                      // key in MATS
  at: [cx, cy],                            // label & ceiling lamp anchor (omit for bay windows)
  counted: true                            // set false for bay windows or external lobby excluded from net area
}
```

### 8. `MATS`

Built-in flooring materials with unit price (CNY/m2, +5% waste in estimator):

- `microcement`: 暖灰微水泥 (420)
- `wood`: 橡木地板 (320)
- `walnut`: 胡桃木地板 (380)
- `tile800`: 800 地砖 (220)
- `tile600`: 600 地砖 (160)
- `marble`: 大理石 / 洞石 (650)
- `antislip`: 300 防滑砖 (140)
- `terrazzo`: 水磨石 (280)
- `carpet`: 满铺地毯 / 剑麻毯 (200)

### 9. `FURNITURE` (Furniture, Appliances, Lighting & Electrical Fixtures)

```js
// Extended factory helper with optional height, elevation, room tag, and category:
F(type, name, cx, cy, w, d, rot, color, opts)
// opts = { h: 820, elevM: 0, room: 'living', cat: 'furniture' | 'appliance' | 'lighting' | 'decor', userReq: true }
```

- `cx, cy`: Center position in mm.
- `w`: Width along local X (front-to-front width).
- `d`: Depth along local Y (back-to-front depth).
- `rot`: Clockwise rotation in degrees (`0`: back against `-Y` top wall, `90`: back against `+X` right wall, `180`: back against `+Y` bottom wall, `270`: back against `-X` left wall).
- `opts.h`: Item height in mm (defaults to catalog standard per `type`).
- `opts.elevM`: Bottom elevation in meters above floor (`0` for floor-standing; e.g. `1.10` for wall TV, `1.55` for upper kitchen cabinet, `2.25` for wall AC, `2.05` for dining pendant, `2.58` for central AC vent).
- `opts.room`: Room ID matching `ROOMS[i].id` for manifest grouping and filtering.
- `opts.cat`: `'furniture'`, `'appliance'`, `'lighting'`, or `'decor'` for 2D/3D layer toggles (`显示电气/灯光`).
- `opts.userReq`: `true` when explicitly requested in the user's per-room text description.

### 10. `CUSTOM_SLOTS` (Forma / Local `.glb` Hot-Swap Slots)

Defines named 3D anchor slots where a user can drag-and-drop a Forma-generated `.glb` (precision cabinetry, arched niches, sculpted island, custom sofa) or external decimated `.glb` to seamlessly replace the default procedural geometry:

```js
const CUSTOM_SLOTS = [
  {
    id: 'kitchen_island',
    label: '中岛台 + 水槽开孔 (Forma)',
    room: 'kitchen',
    replacesIndex: 4,          // optional index in FURNITURE array to hide when .glb is loaded (null for architectural add-ons like arches/niches)
    cx: 6200, cy: 4300,        // anchor XY in mm
    elevM: 0.0,                // base height above floor in meters
    w: 2200, d: 900, h: 900,   // target bounding box in mm
    rot: 0,                    // clockwise rotation in degrees
    scaleMode: 'exact',        // 'exact' (1:1 meters from Forma units("mm")) or 'fit' (uniform scale to slot bbox)
    formaFile: 'kitchen_island.glb'
  }
];
```

### 11. `WALK_TOUR` (First-Person Guided Entry Walkthrough Script)

Ordered list of real-world walkthrough waypoints starting outside the `entry: true` front door and visiting every key zone through actual doorway centers (never cutting through walls):

```js
const WALK_TOUR = [
  { id:'entry',  label:'入户玄关', pos:[2850, 11050], look:[5800, 11050], move:0,   dwell:1.2, pan:12, stop:true },
  { id:'foyer',  label:'入户玄关', pos:[5600, 11050], look:[8000, 9600],  move:2.4, dwell:1.0, pan:24 },
  { id:'living', label:'全景客厅', pos:[16200, 8100], look:[15000, 5400], move:2.6, dwell:2.4, pan:55, stop:true },
];
```

## Ergonomic Clearance Rules

- **Main circulation hallway**: `>= 900 mm` clear width.
- **Bed side passage**: `>= 500 mm` on at least one side.
- **Sofa to coffee table**: `350-450 mm` gap; coffee table to TV stand: `>= 600 mm`.
- **Dining chair pullback**: `>= 750 mm` from table edge to wall.
- **Kitchen aisle**: `>= 900 mm` between opposite counters.
- **Door swing**: Never place tall floor-standing furniture inside a door's 90-degree sweep arc.
- **Elevated appliances**: Keep wall-mounted items (`elevM >= 1.1 m`) flush against walls so they never obstruct floor circulation or first-person camera transit (`y = 1.62 m`).
