---
name: zx4
description: Turn floor plan images, sketches, or text plus a target interior style and per-room furniture/appliance/electrical checklists into a one-click standalone HTML5 2D SVG + Three.js 3D interior design, first-person guided entry walkthrough (入户参观), and zero-UI 16:9 / 9:16 .webm video studio with an optional Forma CLI add-on. Applies style-matched materials, lighting, finishes, and room-by-room furniture, wall/ceiling appliances, and electrical fixtures with local .glb hot-swap slots and optional Forma-Pipe CSG millwork, forma lint, QEM decimation, SVG blueprints, and .step/.3mf export. Use whenever the user invokes zx4 or ZX4, uploads a floor plan with a target style and room item descriptions for one-click generation (一键生成装修风格与陈设), or asks for 2D/3D interior walkthroughs and videos.
---

# zx4

Transform any floor plan image, hand-drawn sketch, or text description — paired with a target **interior design style** and **per-room furniture, appliance, and electrical item descriptions** — into a self-contained single-file HTML5 studio featuring three integrated views (**2D SVG Plan Editor**, **Three.js r160 3D Scene**, and **First-Person Guided Entry Walkthrough `入户参观`**) plus a Route A **Forma Hybrid Add-On** for local `.glb` hot-swapping, 3D collision linting, mesh decimation, and engineering blueprint/CAD delivery.

## When to Use

- User invokes `zx4` or `ZX4`.
- User provides a floor plan (image, sketch, or dimensions) along with a desired interior style (such as cream style, wabi-sabi, modern minimalist, Japandi, French vintage, new Chinese, light luxury, Nordic, or custom) and a text list of furniture, appliances, and electrical items per zone/room, and wants **one-click generation** (`一键生成`) of the styled interior and furnishings.
- User wants an interactive 2D/3D studio with first-person entry tour (`入户参观`), custom `.glb` hot-swap slots, or 16:9 / 9:16 zero-UI `.webm` video export.
- User wants Forma-powered precision interior millwork/furniture `.glb` files, `forma lint` 3D collision checks, `.glb` decimation, or `forma draw` SVG blueprints / `.step` / `.3mf` exports.

## Required References

Before compiling any HTML output or Forma companion scripts, read the relevant reference files using `skills:get_skill_resources`:

- `references/style-and-catalog.md`: Curated interior style presets (`STYLE_PRESETS`), expanded furniture/appliance/electrical object catalog (floor, wall-mounted, and ceiling-mounted with default millimeter dimensions and mounting elevations), and room-by-room text inventory parsing rules.
- `references/data-schema.md`: Millimeter data schema (`PLAN_META`, `STYLE_CONFIG`, `WALLS`, `WINS`, `DOORS`, `SLIDES`, `ROOMS`, `MATS`, `FURNITURE`, `WALK_TOUR`, `CUSTOM_SLOTS`) and ergonomic clearances.
- `references/engine-template.md`: De-hardcoded single-file HTML5 3-mode engine (`2D 平面` / `3D 场景` / `入户参观`), style-driven PBR lighting/materials, elevated appliance rendering, live style switcher, local `.glb` hot-swap slot loader, 2D mini-map radar, and 16:9 / 9:16 zero-UI `.webm` video studio.
- `references/forma-addon.md`: Optional Forma CLI (`forma` / `npx -y forma-3d`) companion workflow for `units("mm")` CSG millwork `.glb` generation, `forma lint` 3D collision checks, `decimate` mesh optimization, `forma draw` SVG blueprints, and `.step` / `.3mf` export.

## Core Workflow

### Phase 1: Multimodal Spatial, Style, and Room-Inventory Parsing

Extract structured millimeter geometry, interior style tokens, and every user-specified item from the prompt:

1. **Establish Scale & Closed Geometry (mm)**:

   - Use explicit dimensions when visible; otherwise anchor scale via standard wall thickness (`240 mm` exterior/bearing, `120-200 mm` partition), doors (`800-900 mm`), and beds (`1500/1800x2000 mm`).
   - Origin `(0, 0)` at inner top-left corner; `+X` right, `+Y` down.
   - Define `ROOMS`, `WALLS` (with clean doorway/window gaps), `WINS`, `DOORS` (marking main entrance with `entry: true`), and `SLIDES`.

2. **Compile Interior Style (`STYLE_CONFIG`)**:

   - Map the user's requested style (e.g., 奶油风, 侘寂风, 意式极简, 日式原木, 复古法式, 新中式, 现代轻奢, 工业风, 北欧风, or any custom/hybrid palette) to `STYLE_CONFIG` using `references/style-and-catalog.md`.
   - Set cohesive room floor `MATS`, wall/ceiling paint hex & roughness, wood/cabinet tone, hardware metallic accent, fabric palette, and lighting temperature (warm `2700-3500K` vs neutral `4000K`).

3. **Parse Per-Room Furniture, Appliances & Electrical Fixtures (`FURNITURE`)**:

   - Parse every room/zone checklist provided by the user and map each named item to the expanded catalog in `references/style-and-catalog.md` (covering furniture, kitchen/bath appliances, HVAC, smart home, and lighting fixtures).
   - Assign realistic millimeter `(w, d, h)`, floor or wall/ceiling elevation (`elevM`, e.g. `1.1 m` wall TV, `1.55 m` upper cabinet, `2.25 m` wall AC, `2.1 m` dining pendant, `2.75 m` central AC vent / linear track light), wall-back orientation (`rot = 0/90/180/270`), and style-coordinated colors.
   - **Zero-Omission Rule**: Never silently drop a user-requested item. If an item is bespoke or outside the standard presets (e.g., 猫爬架, 鱼缸, 麻将机, 电竞双屏桌, 管线机, 蒸烤一体高柜), synthesize a clean composite 3D procedural representation in the HTML engine AND register hero bespoke items in `CUSTOM_SLOTS` for optional `.glb` upgrade.

4. **Plan Collision-Free `WALK_TOUR` & `CUSTOM_SLOTS`**:

   - Route `WALK_TOUR` from outside the `entry: true` front door through actual doorway centers into every key room, with gentle arrival pans (`dwell` + `pan`).
   - Register 2-5 focal furniture/millwork items in `CUSTOM_SLOTS` for local `.glb` replacement.

### Phase 2: Smart Confirmation Gate (Auto-Skip for One-Click Full Briefs)

- **One-Click Fast Path (`一键生成` / Complete Brief)**: If the user already supplied the floor plan + target style + per-room furniture/appliance descriptions (or explicitly asks to generate directly / `一键生成`), **skip waiting for confirmation** and proceed straight to Phase 3 and Phase 4 so the user gets their runnable `.html` in one turn.
- **Interactive Confirmation Path (Underspecified Brief)**: If the user only uploads a bare floor plan without specifying style or room items, present a concise summary (estimated net area, room table, proposed style + room-by-room furniture/appliance plan, entry tour sequence) and wait for confirmation before compiling.

### Phase 3: Lightweight Non-Crashing Geometry, Path & Inventory Validation

Run a compact Python check via `google:ds_python_interpreter` on `ROOMS`, `WALLS`, `WINS`, `DOORS`, `SLIDES`, `FURNITURE`, `WALK_TOUR`, and `CUSTOM_SLOTS`:

- Verify every room polygon has at least 3 vertices and positive area.
- Verify zero overlaps between `DOORS`/`SLIDES`/`WINS` and `WALLS`.
- **Verify zero wall collisions along every `WALK_TOUR` segment** (sample each segment every `80 mm` with an `80 mm` safety margin against all `WALLS`).
- **Verify zero-omission coverage**: Check that every user-requested room item is present in `FURNITURE` with valid dimensions and elevation (`elevM >= 0`).
- Verify every `CUSTOM_SLOTS` entry references valid bounds and optional `replacesIndex`.
- **CRITICAL - Never use `assert` or raise exceptions**: Collect issues into `errors = []` and `print("Errors:", errors)`. Fix any conflicts and re-run until `Errors: []`.
- **CRITICAL - Never write the full HTML file inside Python**: Keep Python strictly for lightweight validation; output the complete HTML directly in the chat response.

### Phase 4: Direct Single-File Compilation + Optional Forma Companion Pack

1. **Standalone Single-File `.html` (~36-54 KB)** output directly in one fenced `html` code block with zero truncation:

   - **Style-Matched Interior & Live Style Switcher**: Opens immediately in the user's requested style (matching wall finishes, floors, cabinetry, fabrics, and lighting ambiance) and includes a compact style selector to preview alternate presets without losing the user's furniture/appliance layout.
   - **Full Room-by-Room Furniture, Appliances & Electrical Layer**: Renders floor-standing furniture, wall-mounted appliances (`elevM`), and ceiling lighting/HVAC accurately in 3D, with a 2D plan legend/layer toggle (`家具` / `电气设备`) and room item checklist.
   - **Three-Mode Top Bar (`2D 平面` | `3D 场景` | `入户参观`)**: `T` toggles 2D/3D; `W` launches the first-person guided entry tour with full-height walls, ceiling, proximity auto-opening doors (`dist < 2.3 m`), bottom playback HUD, and 2D mini-map radar.
   - **Local `.glb` Custom Slot Hot-Swap Drawer (`GLB 构件`)**: Works offline with local files via `GLTFLoader` + `URL.createObjectURL(file)`, auto-aligning millimeter dimensions, floor/wall elevation, and rotation.
   - **Dual-Aspect (16:9 & 9:16) Zero-UI `.webm` Export**: Temporarily hides `#tourHud`, `#minimap`, `#slotDrawer`, `#stylePanel`, room labels, and selection gizmos during capture so the downloaded `.webm` (1920x1080 or 1080x1920) is 100% clean.

2. **Optional Forma Companion Pack** (included after the HTML block when requested or when bespoke curved/boolean millwork is part of the design):

   - Ready-to-run `npx -y forma-3d` (or local `forma`) commands using `units("mm")` and style-matched PBR colors for hero custom millwork `.glb`, `forma lint` 3D collision check, external `.glb` QEM `decimate`, `forma draw` SVG blueprints, and `.step` / `.3mf` export.

## Gotchas

- **Keep HTML Zero-Dependency (Do Not Bundle WASM Inline)**: Never base64-embed `forma.wasm` into the single-file `.html`. Keep Forma strictly as an optional local CLI / `npx -y forma-3d` companion workflow feeding `.glb` files into `CUSTOM_SLOTS`.
- **Respect Mounting Elevations (`elevM`)**: Wall-mounted TVs, range hoods, upper cabinets, mirror cabinets, wall ACs, sconces, and ceiling vents/lights MUST use their proper `elevM` in meters so they never spawn on the floor or block walking paths.
- **No Silent Item Drops**: Always verify that every furniture, appliance, and electrical item listed in the user's room notes is placed inside the correct room polygon with proper wall-back rotation (`rot`) and clearance.
- **No `assert` in Python Validation**: Always append issues to `errors = []` and print them cleanly so validation never aborts a turn.
- **First-Person Doorway Clearance & Portrait FOV**: Route `WALK_TOUR` straight through doorway centers (~700 mm before and after), and use ~`68 deg` vertical FOV for `9:16` portrait recording (vs `56 deg` for `16:9`).
- **Zero-UI Recording Hygiene**: Explicitly hide `#slotDrawer`, `#stylePanel`, `#tourHud`, `#minimap`, and labels during `.webm` capture and restore them afterward.
