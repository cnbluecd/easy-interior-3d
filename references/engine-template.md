# zx4 Single-File HTML5 Engine, Style System, Elevated Appliances, Local GLB Slots, Entry Walkthrough, and Video Studio

Use this architecture when compiling the standalone `.html` deliverable directly in the chat response. Keep the output self-contained (~36-54 KB), zero-backend, and free of hardcoded coordinates from any example apartment.

## 1. Non-Crashing Lightweight Python Validation Snippet

Before outputting the final HTML, run this non-crashing check on the geometry arrays, `FURNITURE`, `WALK_TOUR`, `CUSTOM_SLOTS`, and `USER_REQUIRED_ITEMS` in `google:ds_python_interpreter`. Never use `assert`:

```python
import math

def overlap(a, b):
    return min(a[2], b[2]) - max(a[0], b[0]) > 5 and min(a[3], b[3]) - max(a[1], b[1]) > 5

def poly_area(p):
    return abs(sum(p[i][0]*p[(i+1)%len(p)][1] - p[(i+1)%len(p)][0]*p[i][1] for i in range(len(p)))) / 2e6

def seg_hits_rect(p1, p2, r, margin=80):
    x0, y0, x1, y1 = r[0]-margin, r[1]-margin, r[2]+margin, r[3]+margin
    steps = max(20, int(math.hypot(p2[0]-p1[0], p2[1]-p1[1]) / 80))
    for k in range(steps + 1):
        t = k / steps
        x = p1[0] + (p2[0] - p1[0]) * t
        y = p1[1] + (p2[1] - p1[1]) * t
        if x0 < x < x1 and y0 < y < y1:
            return (round(x), round(y))
    return None

errors = []
room_ids = {r["id"] for r in ROOMS}
for r in ROOMS:
    if len(r["poly"]) < 3 or poly_area(r["poly"]) <= 0:
        errors.append(f"Invalid room polygon: {r['id']}")
for i, w in enumerate(WALLS):
    if not (w[2] > w[0] and w[3] > w[1]):
        errors.append(f"Wall {i} invalid: {w}")
for i, w in enumerate(WINS):
    if not (w[2] > w[0] and w[3] > w[1]):
        errors.append(f"Win {i} invalid: {w}")
    for j, wl in enumerate(WALLS):
        if overlap(w, wl):
            errors.append(f"Win {i} overlaps Wall {j}")
for d in DOORS:
    for j, wl in enumerate(WALLS):
        if overlap(d["rect"], wl):
            errors.append(f"Door {d['name']} overlaps Wall {j}: {wl}")
for s in SLIDES:
    for j, wl in enumerate(WALLS):
        if overlap(s["rect"], wl):
            errors.append(f"Slide {s['rect']} overlaps Wall {j}: {wl}")
for idx in range(1, len(WALK_TOUR)):
    p1, p2 = WALK_TOUR[idx-1]["pos"], WALK_TOUR[idx]["pos"]
    for wi, wl in enumerate(WALLS):
        hit = seg_hits_rect(p1, p2, wl, margin=80)
        if hit:
            errors.append(f"Walk seg {idx-1}->{idx} hits wall {wi} at {hit}")
for i, f in enumerate(FURNITURE):
    if f["w"] <= 0 or f["d"] <= 0 or f.get("elevM", 0) < 0:
        errors.append(f"Furniture {i} ({f['name']}) invalid bounds/elevM")
    if f.get("room") and f["room"] not in room_ids:
        errors.append(f"Furniture {i} ({f['name']}) unknown room {f['room']}")
# Zero-omission check against user-specified items (list of expected keywords/names)
placed_names = " ".join(f["name"] for f in FURNITURE)
for req in USER_REQUIRED_ITEMS:
    if req not in placed_names:
        errors.append(f"Missing user-requested item: {req}")
for sl in CUSTOM_SLOTS:
    if sl["w"] <= 0 or sl["d"] <= 0 or sl["h"] <= 0:
        errors.append(f"Slot {sl['id']} invalid dimensions")
    ri = sl.get("replacesIndex")
    if ri is not None and not (0 <= ri < len(FURNITURE)):
        errors.append(f"Slot {sl['id']} replacesIndex {ri} out of range")

print("Errors:", errors)
```

Fix any reported conflicts and re-run until `Errors: []`. Never write the HTML file inside Python; output it directly in the chat response.

## 2. Style-Driven PBR Materials, Lighting & Live Style Switcher (`#stylePanel`)

Initialize the Three.js scene directly from `STYLE_CONFIG` (matched to the user's requested interior style) and expose a compact `风格 & 清单` drawer (`#stylePanel`) in `3D 场景`:

- **Instant Style Application (`applyStylePreset(styleKey)`)**:
  - Updates wall paint material (`wallMat.color`, `wallMat.roughness`), ceiling material (`ceilMat.color`), baseboard/trim material (`trimMat.color`), ambient/directional light color & intensity, and room floor defaults while preserving every placed furniture, appliance, and electrical item.
  - Allows the user to compare their requested style against 4-6 built-in presets (such as `奶油风`, `侘寂风`, `现代极简`, `日式原木`, `复古法式`, `现代轻奢`) with one click.
- **Room-by-Room Manifest & Layer Toggle**:
  - Lists items grouped by room (`客厅`, `餐厅`, `厨房`, `主卧`, `卫生间`, etc.) with category badges (`家具` / `电器` / `灯光`).
  - Clicking an item focuses/highlights it in 2D or 3D; toggling `电气/灯光图层` cleanly shows or hides appliances and lighting fixtures.

## 3. Procedural Builder for Furniture, Wall-Mounted Appliances & Ceiling Fixtures

Every item in `FURNITURE` is wrapped in a `THREE.Group()` positioned at:

```js
group.position.set((item.cx - OX) / 1000, item.elevM || 0, (item.cy - OY) / 1000);
group.rotation.y = -(item.rot || 0) * Math.PI / 180;
```

Build clean, recognizable multi-part procedural silhouettes by `item.type`:

- **Appliances & Electrical**:
  - `tv` / `projector_screen`: slim dark bezel frame + slight gloss screen (`roughness: 0.15`) mounted at `elevM`.
  - `ac_wall` / `ac_central` / `fresh_air`: clean white matte housing with recessed dark louver vent slot at ceiling/upper-wall height.
  - `ac_cabinet`: tall cylindrical or slim tower housing with top air-outlet grille and subtle LED display strip.
  - `fridge` / `ovencol` / `washer_dryer_stack`: brushed metal or matte cabinet body with recessed door seams, glass oven/drum circular window, and thin handles.
  - `hood`: inverted T-shape or angled range hood over `stove` at `elevM = 1.58`.
  - `mirror_cab`: slim cabinet box with reflective front mirror (`metalness: 0.85, roughness: 0.08`) and warm backlit rim strip (`emissive`).
  - `robot_vac`: compact docking tower + low cylindrical disc tucked at base.
  - `chandelier` / `pendant` / `linear_light` / `wall_sconce`: metal stem/track + warm glowing emissive diffuser (`emissiveIntensity: 1.4`) plus optional subtle local `PointLight` on hero rooms (keep total dynamic `PointLight` count <= 6 for smooth 60fps recording).
- **2D SVG Plan Clarity**:
  - Render floor furniture with solid outlines, and render wall-mounted/ceiling items (`elevM >= 1.1` or `cat === 'lighting'`) with clean dashed outlines or compact electrical symbols so they never clutter floor circulation in 2D view.

## 4. Three-Mode Header Switcher (`2D 平面` | `3D 场景` | `入户参观`) + Drawers

- `data-view="2d"` (`2D 平面`): Full millimeter SVG editor + layer toggles (`家具` / `电气`).
- `data-view="3d"` (`3D 场景`): Orbit / WASD / cutaway walls / `#stylePanel` / `#slotDrawer` / Video Studio.
- `data-view="tour"` (`入户参观`, shortcut `W`): Dedicated first-person guided entry walkthrough sharing the exact same Three.js PBR scene (including active style, all appliances/lighting, and any user-loaded `.glb` models).

## 5. Local `.glb` Custom Slot Hot-Swap Module (`#slotDrawer`)

Import `GLTFLoader` from the Three.js r160 importmap:

```js
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
```

- Zero-server local loading via `<input type="file" accept=".glb,.gltf">` or drag-and-drop using `URL.createObjectURL(file)` (revoked after parse).
- Auto-centers XZ, rests bottom at `y = 0`, supports `1:1 真实尺寸` (`scaleMode: 'exact'` for Forma `units("mm")` exports) and `自动适配槽位` (`scaleMode: 'fit'`), applies `elevM` and `rot`, hides `furnMeshes[slot.replacesIndex]` when loaded, and provides `旋转 90°` + `恢复默认`.

## 6. First-Person Guided Entry Walkthrough (`入户参观`) & Zero-UI `.webm` Export

```js
const VIDEO_PROFILES = {
  '16:9': { w: 1920, h: 1080, fov: 42, tourFov: 56, pull: 1.0 },
  '9:16': { w: 1080, h: 1920, fov: 50, tourFov: 68, pull: 1.35 },
};
```

- Smooth 1.62 m eye-level glide, gentle walking head-bob, room-arrival look-around pans, proximity auto-opening doors (`dist < 2.3 m`), full-height walls & ceiling, floating playback HUD (`#tourHud`), and toggleable 2D mini-map radar (`#minimap`).
- During `.webm` recording, hide `#tourHud`, `#minimap`, `#slotDrawer`, `#stylePanel`, `#hint3d`, `labelG`, and `selHelper` completely so exported `1920x1080` or `1080x1920` `.webm` video is **100% Zero-UI clean footage**.

## 7. Three.js Importmap

```html
<script type="importmap">
{"imports":{
  "three":"https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js",
  "three/addons/":"https://cdn.jsdelivr.net/npm/three@0.160.0/examples/jsm/"
}}
</script>
```
