<p align="center">
  <img src="assets/readme/banner.png" alt="Wobbler engine: a procedural render of the air-powered oscillating engine with part-name callouts for the flywheel, crank disk, piston, trunnion-pivoted cylinder, cylinder plate and sand-cast base" width="100%">
</p>

# Wobbler Engine

A single-cylinder, air-powered oscillating engine, machined and assembled as the final project in Manufacturing Processes at Wentworth Institute of Technology. The cylinder pivots on a trunnion pin instead of using a separate valve. It runs on compressed air through a plastic tube and was measured on a stroboscope at **2,340 RPM** after tuning.

<p>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-CC_BY_4.0-C6F432?style=flat-square&labelColor=141415" alt="License: CC BY 4.0"></a>
  <img src="https://img.shields.io/badge/materials-6061_Al_%2B_brass-A3A3A6?style=flat-square&labelColor=141415" alt="Materials: 6061 Al and brass">
  <img src="https://img.shields.io/badge/tolerances-ASME_Y14.5--2009-A3A3A6?style=flat-square&labelColor=141415" alt="Tolerances: ASME Y14.5-2009">
  <img src="https://img.shields.io/badge/measured-2%2C340_RPM-C6F432?style=flat-square&labelColor=141415" alt="Measured: 2,340 RPM">
  <img src="https://img.shields.io/badge/contributions-issues_only-A3A3A6?style=flat-square&labelColor=141415" alt="Contributions: issues only">
</p>

| Spec | Value |
|---|---|
| Type | Single-cylinder oscillating (wobbler) engine |
| Drive | Compressed air via plastic tube and a threaded coupling |
| Materials | 6061 aluminum (structural), brass (piston) |
| RPM, initial test | 1,800 |
| RPM, after tuning | 2,340 |
| Tolerance standard | ASME Y14.5-2009 |
| CAD | SolidWorks (Educational) |
| Machining | Manual lathe, manual/CNC mill, sand casting |

## See it run

<video src="wobbler-render.mp4" controls width="100%"></video>

[wobbler-render.mp4](wobbler-render.mp4): the 360° render, if the player above does not show on your client.

The 3D scan, `wobbler-render.glb`, opens interactively in the GitHub file browser. The mechanism, the port timing, the crank-pin loading at 2,340 RPM and a CalculiX FEA study of the crank disk are walked through on the portfolio page: [veer-sanghvi.github.io/wobbler-sim.html](https://veer-sanghvi.github.io/wobbler-sim.html).

## How it works

The cylinder pivots on a central pin rather than using a separate valve. As the piston reaches the end of its stroke, the cylinder rocks to align its air port with the inlet on the cylinder plate, admitting compressed air to push the piston back. That oscillation drives the crank disk, converting linear piston motion into continuous shaft rotation at the flywheel.

Air enters through a plastic tube on a coupling threaded into the cylinder plate.

## Parts and how they were made

| Part | Material | Process | Notes |
|---|---|---|---|
| Cylinder plate | 6061 Al | Mill: spot drill, progressive drill, ream, tap | Carries the pivot, the crank bearing and the tapped holes for the mounting screws and the air coupling |
| Engine body / base | 6061 Al | Two-part sand casting, then face milling | Porous skin removed by face milling, then tumbler-deburred and drilled for the cylinder plate screws |
| Crank disk | 6061 Al | Mill, eccentric hole located with a collet | Crank pin bore and center bore drilled then reamed |
| Flywheel | 6061 Al | Manual lathe: turn, face, part, ream; mill for the set screw | Every dimension in tolerance, no rework |
| Piston | Brass | Cross hole drilled in a custom holder | Low spindle speed for brass to avoid work-hardening; trimmed after assembly for full travel |
| Cylinder | 6061 Al | Mill, three attempts | Pivot bore, piston bore and air port |
| Air coupling | 6061 Al | Thread | Threaded into the cylinder plate, takes the plastic supply tube |

### Build notes

- **Cylinder plate.** Misread the "2X THRU" reaming callout on the right front holes and initially reamed only one hole per pair. Caught by re-checking the drawing and corrected.
- **Sand casting.** Packed sand mold with gating and riser, poured molten aluminum, cooled, trimmed the riser, hand sanded. The casting showed porosity and incomplete fill from gas entrapment and a low pour temperature; face milling the top and bottom removed the porous layer, then the body was tumbler-deburred and drilled for the two cylinder plate screws.
- **Crank disk.** The eccentric crank pin hole was drilled manually on the mill, using a collet to locate the offset.
- **Flywheel.** Turning, facing, parting with a diamond-tip cutter and tailstock reaming on the lathe. Every dimension came out in tolerance; no rework.
- **Piston.** It bottomed out in the cylinder before completing the stroke, which stalled the engine. Trimming and sanding the piston bottom gave it full travel in the bore.
- **Cylinder, attempt 1.** Oversized spot drill on the small air-port hole; tried flipping and drilling from the opposite face, drilled through. Scrapped.
- **Cylinder, attempt 2.** The horizontal bore broke through because the part was shorter than first measured. Scrapped.
- **Cylinder, attempt 3.** Re-measured everything, left extra safety length, double-checked each setup before cutting. Coolant kept washing off the depth-reference tape, so it was re-taped throughout.

## Assembly and testing

After the piston rework the engine ran. RPM was measured with a General Radio Co. Strobotac stroboscope.

| Test | RPM |
|---|---|
| Initial run | 1,800 |
| After piston rework | 2,340 |

## Manufacturing processes

| Process | Operations |
|---|---|
| Manual lathe | Turning, facing, parting, reaming, tailstock drilling |
| Manual/CNC mill | End milling, spot drilling, boring, reaming, threading, eccentric hole location |
| Sand casting | Two-part mold, gating and riser, post-cast face milling and tumbler deburring |
| Hand finishing | Trimming and sanding for assembly fit |

## Repository contents

| File | Description |
|---|---|
| `wobbler-blueprints.pdf` | Full 6-page engineering drawing set (ASME Y14.5-2009) |
| `wobbler-assembly.pdf` | Assembly report with test data and photos |
| `casting.pdf` | Engine body sand casting process report |
| `crank-disk.pdf` | Crank disk machining report |
| `flywheel.pdf` | Flywheel lathe machining report |
| `piston.pdf` | Piston drilling report |
| `cylinder.pdf` | Cylinder machining report (3 attempts documented) |
| `cylinder-plate.pdf` | Cylinder plate milling report |
| `wobbler-render.glb` | 3D model render (opens interactively in GitHub) |
| `wobbler-render.mp4` | 360° video render |
| `assets/readme/` | The banner above and the three.js scene that renders it (`scene/`, a procedural model, not built from the drawings) |

## Notes

- SolidWorks source files (.SLDPRT / .SLDASM) are not included. CAD produced using SolidWorks Educational.
- Tolerances follow ASME Y14.5-2009; the numbers live in the drawing set and the per-part reports, not in this README.
- The banner is a procedural illustration with part names, materials and processes only; it carries no dimensions and is not a drawing.

## Contributing

This repo is a personal archive of a build, not a community project, so it is not accepting pull requests. If you spot a factual error in the reports, open an issue and I will fix it myself with credit to you. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Rights

My write-ups, photos, the 3D scan, and renders in this repo are licensed [CC BY 4.0](LICENSE). The dimensioned drawing set is course material from the Wentworth Manufacturing Processes drawing package, included here to document what the parts were machined to; it is not covered by that license and remains its authors' work.
