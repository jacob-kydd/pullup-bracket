# Doorway Pullup Bar Riser & Wide-Grip Extension

> Tool-free **0.250″ A36 laser-cut steel** riser brackets and **1″ Sch 40 pipe** weldment that elevate a standard Ø24.4 mm doorway pullup bar by **+93.7 mm (3.7″)** and extend it **+134.9 mm (5.3″)** forward — adding full-range trim clearance and **30° angled wide-grip wings** with a **4.64× safety factor at 400 lb dynamic load**.

[![Material](https://img.shields.io/badge/Material-0.250%22%20A36%20Steel-38bdf8?style=flat-square)](#parts--fabrication-specs)
[![Safety Factor](https://img.shields.io/badge/FEA%20Safety%20Factor-4.64%C3%97%20%40%20400%20lb-34d399?style=flat-square)](#structural-analysis-2d-fea)
[![SendCutSend](https://img.shields.io/badge/SendCutSend-Ready%20(%2451.74)-f59e0b?style=flat-square)](#bill-of-materials--cost)
[![License: MIT](https://img.shields.io/badge/License-MIT-94a3b8?style=flat-square)](LICENSE)

<p align="center">
  <img src="showcase/assets/hero_assembly_iso.png" alt="Full Doorway Pullup Bar Riser & Wide-Grip Extension CAD Assembly" width="880" />
</p>

### Interactive 3D CAD & FEA Engineering Showcase

This repository includes a **zero-dependency, offline WebGL 3D CAD viewer & interactive FEA stress simulator** (`16 bodies · 108,852 triangles`) with orbit/pan/zoom, doorway X-ray mode, live load scaling (`100–600 lb`), split-wipe FEA comparison, interactive BOM estimator, and assembly checklist:

- **Live (once GitHub Pages is enabled):** [`https://jacob-kydd.github.io/pullup-bracket/`](https://jacob-kydd.github.io/pullup-bracket/)
- **Local:** open [`showcase/index.html`](showcase/index.html) directly in any modern browser (no build step or server required)

---

## Engineering Highlights

| Metric | Specification | Notes |
| --- | --- | --- |
| **Bar Rise / Forward Reach** | **+93.7 mm (3.7″) up · +134.9 mm (5.3″) forward** | Clears doorway trim for full ROM & wide-grip pullups |
| **Existing Bar Compatibility** | **Ø24.4 mm doorway bar · 31.5″ doorway** | Brackets spaced **26.0″ (660.4 mm)** center-to-center |
| **Installation Kinematics** | **Tool-free 6° tilt mount** | Rigid-body clearance verified via 3-DOF BFS; zero bolts |
| **Safety Factor (400 lb dyn)** | **4.64× peak / 5.53× throat** | 2D Q4 FEA on A36 steel ($\sigma_y = 250\text{ MPa}$) |
| **Max Tip Deflection** | **0.145 mm (0.006″)** | At 400 lb total (200 lb / 890 N per bracket) |
| **Doorway Bar Bearing Stress** | **6.2 MPa** (down from 19.9 MPa) | **3.15× reduction** via welded 20 mm 1″ Sch 40 half-pipe cradles |
| **Wooden Header Pressure** | **0.86 MPa (~125 psi)** | **~6× below** soft pine crushing limit via 50×50 mm pads |
| **Laser-Cut Steel Cost** | **$51.74** (4 parts, SendCutSend) | ~**$85** total build incl. pipe, neoprene liner & end plugs |
| **Total Weldment Weight** | **~9.5 lb (4.3 kg)** | ~9.7 lb finished with rubber pads & end caps |

---

## Design Gallery

<table>
  <tr>
    <td width="50%" align="center">
      <img src="showcase/assets/bracket_subassembly_iso.png" alt="Bracket sub-assembly with slotted header pad and welded cradle" />
      <br /><sub><strong>Bracket Sub-Assembly</strong> — 0.250″ A36 arm, tab-and-slot header pad, and welded 1″ Sch 40 cradle</sub>
    </td>
    <td width="50%" align="center">
      <img src="showcase/assets/lightened_bracket_profile.png" alt="Lightened bracket side profile" />
      <br /><sub><strong>Side Profile</strong> — 52×22 mm neutral-axis lightening slot, Ø22 mm belly hole, and recessed weld tab</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="showcase/assets/cradle_assembly_closeup.png" alt="30 degree mitered wide-grip wing and trim clearance" />
      <br /><sub><strong>Wide-Grip Wing Detail</strong> — 1″ Sch 40 pipe with 7″ wings mitered 30° downward for trim clearance</sub>
    </td>
    <td width="50%" align="center">
      <img src="showcase/assets/doorway_mockup_photo.jpg" alt="Real doorway 3D-printed test fit mockup" />
      <br /><sub><strong>Real Doorway Test Fit</strong> — Full-thickness 0.25″ 3D-printed bracket, header pad &amp; 1″ pipe cradle mockup on the Ø24.4 mm bar</sub>
    </td>
  </tr>
</table>

---

## Structural Analysis (2D FEA)

Evaluated with **6,926 bilinear Q4 elements** modeling the multi-thickness welded assembly (`6.35 mm` bracket + `20 mm` welded half-pipe cradle + `50 mm` header spreader pad) with unilateral contact at the bar and door header under a **400 lb dynamic pullup load** (`200 lb / 890 N` per bracket, A36 yield $\sigma_y = 250\text{ MPa}$).

<p align="center">
  <img src="showcase/assets/fea_stress_heatmap.png" alt="2D FEA von Mises stress heatmap with welded 1 inch pipe cradle" width="880" />
</p>

### Welded 1″ Cradle vs. Bare Notch Comparison (@ 400 lb Dynamic)

| Load Zone / Metric | With Welded 1″ Cradle (Final) | No Cradle (Ø25 mm Notch) | Improvement |
| --- | --- | --- | --- |
| **Global Peak von Mises (Notch Rim)** | **53.9 MPa** (SF **4.64×**) | 71.6 MPa (SF 3.49×) | **−25% peak stress** |
| **Concave Inner Throat (Tension)** | **45.2 MPa** (SF **5.53×**) | 53.8 MPa (SF 4.65×) | **−16% throat stress** |
| **Belly Hole (Ø22) / Arm Slot** | **32.7 / 39.9 MPa** | 43.3 / 38.2 MPa | Neutral-axis cutouts |
| **Doorway Bar Bearing Pressure** | **6.2 MPa** ($R = 3{,}033\text{ N}$) | 19.9 MPa ($R = 3{,}091\text{ N}$) | **3.15× lower bar load** |
| **Header Spreader Pad Pressure** | **0.86 MPa (~125 psi)** | 0.88 MPa (~128 psi) | ~6× under pine limit |
| **Max Tip Deflection** | **0.145 mm (0.006″)** | 0.159 mm (0.006″) | Negligible flex |

> See [`showcase/assets/fea_stress_heatmap_no_cradle.png`](showcase/assets/fea_stress_heatmap_no_cradle.png) or use the interactive split-wipe slider in [`showcase/index.html`](showcase/index.html#fea) to inspect both heat maps on the same `0–80 MPa` scale.

---

## Parts & Fabrication Specs

- **0.250″ Pullup Riser Bracket (`QTY 2`)** — `240.7 × 126.9 × 6.35 mm` HRPO A36 steel (`523 g` ea). Features a `Ø34.20 mm` pipe bore (`+0.8 mm` weld slip-fit), `Ø33.80 mm` cradle notch (`+0.4 mm`), `52 × 22 mm` neutral-axis lightening slot, `Ø22 mm` carabiner/band belly hole, and a `0.5 mm` recessed male top weld tab.
- **Slotted Header Spreader Pad (`QTY 2`)** — `50.0 × 50.0 × 6.35 mm` HRPO A36 steel (`117 g` ea) with `5 mm` corner radii and a `6.60 × 20.25 mm` self-squaring slot (`+0.25 mm` fit) for a flush top plug weld. Cuts header wood bearing stress by ~10×.
- **Welded 1″ Sch 40 Bar Cradle (`QTY 2`)** — Two `20.0 mm (0.80″)` slices cut from leftover `1″ Sch 40` pipe (`Ø33.40 mm` OD / `Ø26.64 mm` ID), split into `150°` arcs. Leaves `1.12 mm` radial room around the `Ø24.4 mm` bar for a `1 mm` adhesive neoprene liner while clearing the doorway mounts by `1.85 mm`.
- **1″ Sch 40 Main Bar + 30° Wide-Grip Wings (`1 SET`)** — Standard hardware-store `1″ Sch 40` black steel pipe (`1.315″` OD × `0.133″` wall — commercial gym bar grip diameter): `28.0″` center span (`26.0″` bracket spacing) + two `7.0″` wings mitered at `15°` each side (`30°` downward bend).

---

## Bill of Materials & Cost

| Component | Specification / Source | Qty | Weight | Est. Cost |
| --- | --- | ---: | ---: | ---: |
| **Pullup Riser Bracket (1″ Pipe)** | SendCutSend · 0.250″ HRPO A36 Steel | 2 | 2.30 lb | $38.84 |
| **Slotted Header Spreader Pad** | SendCutSend · 0.250″ HRPO A36 Steel | 2 | 0.52 lb | $12.90 |
| **1″ Sch 40 Black Steel Pipe (4 ft)** | Home Depot / Lowe's · 1.315″ OD × 0.133″ wall | 1 | 6.70 lb | $18.00 |
| **Welded Half-Pipe Bar Cradles** | 2× 0.80″ slices from leftover 1″ Sch 40 pipe | 2 | 0.10 lb | $0.00 |
| **Adhesive Neoprene Rubber (1/16″)** | Header paint protection + cradle liner | 1 | 0.05 lb | $9.00 |
| **1″ Round Pipe End Plugs** | Clean capped wide-grip wing ends | 2 | 0.04 lb | $6.00 |
| *Optional: SendCutSend Deburring* | *Linear laser-edge tumbling (4 pcs)* | *4* | *—* | *$8.00* |
| **Typical Total (excl. optional deburring)** | **SendCutSend subtotal: $51.74** | | **9.71 lb** | **$84.74** |

---

## Build & Welding Summary

1. **3D-Print Zero-Support Fit Check (~45 min):** Print [`pullup_bracket_1in_pipe_0.25in.3mf`](exports/print/pullup_bracket_1in_pipe_0.25in.3mf), [`header_pad_0.25in.3mf`](exports/print/header_pad_0.25in.3mf), and [`bar_cradle_1in_pipe_20mm.3mf`](exports/print/bar_cradle_1in_pipe_20mm.3mf) flat on a Bambu A1 (or any 250 mm bed) to test-fit the bracket, header pad, and 1″ half-pipe cradle mockup on your doorway bar and verify the `6°` tilt mount before ordering steel.
2. **Order Laser-Cut Steel:** Upload [`sendcutsend_pullup_bracket_1in_pipe_0.25in.step`](exports/sendcutsend/sendcutsend_pullup_bracket_1in_pipe_0.25in.step) (`QTY 2`) and [`sendcutsend_header_pad_0.25in.step`](exports/sendcutsend/sendcutsend_header_pad_0.25in.step) (`QTY 2`) to SendCutSend in `0.250″ HRPO A36 / 1008 Mild Steel`.
3. **Cut Pipe Stock:** Cut the `28.0″` center bar (`15°` miters on both ends), two `7.0″` wings (matching `15°` miters), and two `20 mm (0.80″)` pipe rings split into `150°` cradle arcs.
4. **Weld Pads & Cradles:** Seat each `50×50 mm` header pad onto the bracket's top tab (self-squaring), plug-weld the top slot flush (grind smooth so it never digs into wood), and fillet the underside. Center and weld both half-pipe cradles into the `Ø33.8 mm` notches.
5. **Fixture & Weld Bar + Wings:** Slide the center pipe through both `Ø34.2 mm` bores at `26.0″` spacing, confirm both brackets sit square and coplanar on a flat bench, weld both sides around each bore, then weld the `30°` wings.
6. **Finish & Pad:** Degrease, paint with satin black enamel or bedliner, apply `1/16″–1/8″` adhesive neoprene to the header pads and cradle interiors, press in the wing end plugs, and mount.

---

## Repository Structure

```text
pullup-bracket/
├── index.html                                           # GitHub Pages redirect to ./showcase/
├── showcase/
│   ├── index.html                                       # Interactive WebGL 3D CAD viewer, FEA sim, BOM & checklist
│   └── assets/                                          # Embedded 3D mesh (model_data.js), renders, FEA maps & test-fit photo
├── cad/
│   └── pullup_bracket_assembly_1in_pipe.sc              # Main parametric SolidCraft assembly (16 bodies)
└── exports/
    ├── sendcutsend/                                     # Production 0.250" A36 laser-cut STEP & DXF files
    └── print/                                           # Zero-support Bambu A1 .3mf mockup & fit-check files
```

---

## Safety Disclaimer & License

This design was engineered for personal use with a specific doorway frame and Ø24.4 mm pullup bar. Doorway framing, trim fasteners, and weld quality vary widely — verify your own doorway structure, weld penetration, and load capacity before using or applying dynamic loads.

Released under the [MIT License](LICENSE).
