# Wobbler Engine: Air-Powered Single-Cylinder Oscillating Engine

A single-cylinder air-powered wobbler engine, machined and assembled as a final project in Manufacturing Processes at Wentworth Institute of Technology. The engine runs on compressed air fed through a plastic tube and uses an oscillating cylinder mechanism to convert pneumatic pressure into rotary motion.

<video src="wobbler-render.mp4" controls width="100%"></video>

> The 3D model (`wobbler-render.glb`) renders interactively in the GitHub file browser.

---

## Overview

| Spec | Value |
|---|---|
| Type | Single-cylinder oscillating (wobbler) engine |
| Drive | Compressed air via plastic tube |
| Materials | 6061 Aluminum (structural), Brass (piston) |
| RPM, initial test | 1,800 |
| RPM, after tuning | 2,340 |
| Tolerance standard | ASME Y14.5-2009 |
| Three-place decimal | ±0.005" |
| Reamed bores | ±0.0010" |
| CAD | SolidWorks (Educational) |
| Machining | Manual lathe, manual/CNC mill, sand casting |

---

## How It Works

A wobbler engine is a simplified oscillating air engine. The cylinder itself pivots on a central pin rather than using a separate valve. As the piston reaches the end of its stroke, the cylinder rocks to align the air port with the inlet on the cylinder plate, admitting compressed air to push the piston back. This oscillation drives a crank-disk mechanism, converting linear piston motion into continuous shaft rotation.

Compressed air enters through a plastic tube connected to a 1/4-28 UNF air coupling threaded into the cylinder plate.

---

## Parts

### 1. Cylinder Plate (6061 Al)

Multi-operation milling part: spot drilling (900–1,200 RPM), progressive drilling, reaming to Ø0.2510", and tapping 1/4-20 UNC and 1/4-28 UNF.

- Key measurement: length 2.8127" (nominal 2.8125").
- Challenge: Misread the "2X THRU" reaming callout on the right front holes — initially reamed only one hole per pair. Identified and corrected by re-checking the drawing.

### 2. Engine Body / Base (Sand Casting — 6061 Al)

The structural base was produced through a two-part sand casting process.

- Process: packed sand mold with gating system and riser → poured molten aluminum → cooled → riser trimmed → hand sanded.
- Post-cast machining: face milled top and bottom surfaces (1.5" cutter), tumbler-deburred, drilled 2 mounting holes for cylinder plate screws.
- Defects: porosity (gas bubbles) and incomplete fill caused by gas entrapment and insufficient pour temperature. Face milling removed the porous surface layer and corrected both faces.
- Dimensions: ~5.927" × 2.9625".

### 3. Crank Disk (6061 Al)

Eccentric crank pin hole drilled manually on the mill using a collet to locate the offset position precisely.

- Crank pin bore: Ø0.109 drill → Ø0.1240 ream.
- Center bore: Ø0.234 drill → Ø0.2490 ream.
- Dimensions: Ø0.75" disk face, 0.95" OD, 0.22" thick.

### 4. Flywheel (6061 Al)

Fully machined from rod stock on the manual lathe.

- Operations: turning, facing, parting (diamond-tip cutter), tailstock reaming.
- Mill: center location, drilling, and tapping #8-32 UNC set screw hole.
- All dimensions within tolerance: OD 1.9561" (nominal 1.9500"), hub OD 1.0012" (nominal 1.000"), center bore Ø0.2510 REAM.
- No rework required.

### 5. Piston (Brass)

Cross hole (Ø0.136 THRU) drilled at 600 RPM in a custom holder. Low spindle speed selected for brass to prevent work-hardening.

- Assembly issue discovered: piston bottomed out in cylinder before completing the full stroke, preventing operation. Fixed by trimming and sanding the piston bottom to allow full travel within the bore.

### 6. Cylinder (6061 Al)

Most complex part. Required three attempts.

- **Attempt 1:** Oversized spot drill on the small air-port hole. Tried salvaging by flipping and drilling from the opposite face; drill-through resulted. Scrapped.
- **Attempt 2:** Horizontal bore drilled through (part shorter than initially measured). Scrapped.
- **Attempt 3 (final):** Re-measured all dimensions, left extra safety length, double-checked each setup before cutting. Additional challenge: coolant washed off depth-reference tape repeatedly, requiring re-taping throughout.
- Final dimensions: overall length 1.526" (nominal 1.4375"), top bore Ø0.2490 REAM × 0.220" deep, horizontal bore Ø0.2510 REAM × 1.250" deep, air port Ø0.09375 × 0.375" deep.

### 7. Air Coupling (6061 Al)

1/4-28 UNF air fitting threaded into the cylinder plate. Connects to the plastic air supply tube.

---

## Assembly and Testing

After initial assembly, the piston bottomed out before the compression stroke completed, stalling the engine. Fix: trimmed and sanded the piston bottom to allow full piston travel within the bore.

RPM measured using a General Radio Co. Strobotac stroboscope:

| Test | RPM |
|---|---|
| Initial run | 1,800 |
| After piston rework | 2,340 |

---

## Manufacturing Processes

| Process | Operations |
|---|---|
| Manual lathe | Turning, facing, parting, reaming, tailstock drilling |
| Manual/CNC mill | End milling, spot drilling, boring, reaming, threading, eccentric hole location |
| Sand casting | Two-part mold, gating + riser, post-cast face milling and tumbler deburring |
| Hand finishing | Trimming and sanding for assembly fit |

---

## Repository Contents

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

---

## Notes

- SolidWorks source files (.SLDPRT / .SLDASM) are not included. CAD produced using SolidWorks Educational.
- Tolerances: ASME Y14.5-2009. Three-place decimal ±0.005". Reamed bores ±0.0010".

---

## How it works, interactively

The mechanism, the port timing, the crank-pin loading at 2,340 RPM, and a CalculiX FEA study of the crank disk are walked through on the portfolio page: [veer-sanghvi.github.io/wobbler-sim.html](https://veer-sanghvi.github.io/wobbler-sim.html).

## Rights

My write-ups, photos, the 3D scan, and renders in this repo are licensed [CC BY 4.0](LICENSE). The dimensioned drawing set is course material from the Wentworth Manufacturing Processes drawing package, included here to document what the parts were machined to; it is not covered by that license and remains its authors' work.
