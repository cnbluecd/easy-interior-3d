# zx4 Optional Forma CLI Companion Workflow (Route A)

Use this reference when generating optional **Forma** (`forma` native binary or `npx -y forma-3d` WASM CLI) companion scripts alongside the standalone `zx4` single-file HTML5 studio.

## Core Design Principle

- **Separation of Concerns**: Keep the `zx4` `.html` file lightweight (~32-48 KB) and zero-dependency. Run Forma locally via `npx -y forma-3d` (zero-install Node/WASM) or the native `forma` binary (~1.7 MB) to generate watertight `.glb` millwork, run 3D collision/clearance lint, decimate heavy external furniture, or export CAD/blueprint deliverables.
- **Millimeter Parity**: Always declare `units("mm")` at the top of every `.forma` script (or pass `--unit mm`). Forma automatically scales exported `.glb` files to meters (glTF 2.0 Y-up), so they drop into `zx4` `CUSTOM_SLOTS` at exact `1:1` real-world scale.

## 1. Precision CSG Millwork & Bespoke Furniture (`.forma` -> `.glb`)

Generate clean declarative `Forma-Pipe` scripts for architectural elements that are tedious to hand-code in raw Three.js:

- **L-Shaped Kitchen Island with Recessed Sink Cutout & Beveled Stone Countertop**:

```bash
npx -y forma-3d eval --strict --critique --out kitchen_island.glb --render kitchen_island.png <<'EOF'
units("mm")

base = box(2200, 860, 840)
  | mat("warm_oak", color=(0.68, 0.56, 0.43), metallic=0.0, roughness=0.65)

counter = box(2240, 900, 40)
  | bevel(8, select="top_rim")
  | on(base)
  | cut(box(680, 440, 120) | translate(420, 0, 860))
  | mat("travertine", color=(0.86, 0.83, 0.78), metallic=0.0, roughness=0.35)

sink_basin = box(680, 440, 210)
  | shell(12, open="top")
  | translate(420, 0, 670)
  | mat("brushed_steel", color=(0.72, 0.74, 0.76), metallic=0.85, roughness=0.28)
EOF
```

- **Arched Doorway / Recessed Feature Niche**:

```bash
npx -y forma-3d eval --strict --critique --out arch_portal.glb <<'EOF'
units("mm")

wall_block = box(1600, 240, 2800)
  | mat("microcement", color=(0.88, 0.86, 0.82), metallic=0.0, roughness=0.82)

arch_cut = box(960, 320, 1800)
  | union(cyl(480, 320) | rotate_x(90) | translate(0, 0, 1800))
  | translate(0, 0, 0)

portal = wall_block | cut(arch_cut) | bevel(6, select="outer_rim")
EOF
```

After running the command, drag `kitchen_island.glb` or `arch_portal.glb` into the matching slot inside `zx4`'s `GLB 构件` drawer (`scaleMode: 'exact'`).

## 2. 3D Assembly Collision & Clearance Lint (`forma lint`)

When verifying tight spaces (such as door swing vs vanity, upper cabinet vs range hood, or corridor net width), export a lightweight bounding-box `.forma` assembly and run `forma lint --json` + `clearance(a, b)`:

```bash
npx -y forma-3d lint --json apartment_check.forma
```

- Forma computes a deterministic pairwise contact graph classifying every pair as `INTERSECTING`, `CONTACT`, `NEAR_GAP`, or `DISJOINT`.
- `eval --strict --critique` emits zero extra output on clean builds and immediately flags intersecting solids or wall-thickness anomalies.
- Use `clearance(part_a, part_b)` inside `.forma` to verify minimum 3D gap (for example, `>= 900 mm` kitchen aisle or `>= 500 mm` bed side passage).

## 3. External Heavy `.glb` / `.obj` / `.stl` Furniture Decimation

When the user downloads high-poly 3D furniture models (or generates them via Hunyuan3D / Meshy / Tripo) that would slow down browser walkthroughs and 1080p `.webm` recording, decimate them cleanly with Forma's topology-preserving QEM reducer:

```bash
npx -y forma-3d eval --strict --out sofa_light.glb <<'EOF'
sofa = load("sofa_raw.glb") | decimate(0.30)
EOF
```

- Adjust `decimate(ratio)` between `0.20` and `0.50` depending on source triangle count so each furniture piece stays nimble in desktop Chrome/Edge.
- Inspect mesh health before/after with `npx -y forma-3d inspect sofa_light.glb`.

## 4. Dimensioned SVG Engineering Blueprints & CAD / 3D-Print Delivery

From the exact same millimeter `.forma` model (either a bespoke cabinet assembly or a full floorplan wall shell), generate construction/print deliverables in milliseconds:

- **1200x900 Dimensioned Vector Engineering Blueprint (`.svg`)**:

```bash
npx -y forma-3d draw --out cabinet_blueprint.svg kitchen_island.forma
```

- **Zero-GPU 4-View Studio Preview (`.png`)**:

```bash
npx -y forma-3d render --out cabinet_quad.png kitchen_island.forma
```

- **CAD Exchange (`.step`) & 3D-Printed Architectural Scale Model (`.3mf` / `.stl`)**:

```bash
npx -y forma-3d eval --strict --out floorplan_shell.step --out floorplan_shell.3mf floorplan_shell.forma
```

Because `units("mm")` is declared in the script, `.3mf` and `.step` preserve exact millimeter dimensions automatically.
