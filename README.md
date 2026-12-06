# Wemos D1 Mini Enclosure

A fully parametric, 3D-print-ready enclosure for the Wemos D1 Mini (ESP8266),
designed in [SolidCraft](https://getartcraft.com/apps/solidcraft) in **inch units**
and driven end-to-end by a local LLM over MCP (see
[Designed by a local LLM](#designed-by-a-local-llm)).

![layout](d1mini_enclosure.sc)
<img width="1218" height="705" alt="image" src="https://github.com/user-attachments/assets/da70f2b0-e370-42c9-a1d2-7363d76d0a57" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ce7d8156-79f1-4afb-b29b-b1e768e67285" />

## Parts

| File | Description |
|---|---|
| `d1mini_enclosure.sc` | Parametric SolidCraft design (base + lid + PCB reference + screw models) |
| `d1mini_base.stl` | Base — print as modeled, no supports |
| `d1mini_lid.stl` | Lid with countersunk screw holes and engraved "D1 MINI" |

## Specifications

Designed against web-sourced board dimensions (wemos.cc / Xem Studio):

| Property | Value |
|---|---|
| PCB | 34.2 × 25.6 mm (1.35″ × 1.01″), 1.6 mm thick |
| Mounting pattern | 2 holes, 20.4 mm apart (v4) — standoffs match |
| Outer size | 49.5 × 30.7 × 11.2 mm (1.95″ × 1.21″ × 0.44″) |
| Wall / floor / lid | 2.0 mm (0.08″) |
| Corner radius | 1.5 mm on base and lid |
| Standoffs | 2 × Ø5.1 mm × 3.0 mm tall, 20.4 mm apart, top edges radiused 0.4 mm |
| Screw posts | 2 × Ø4.1 mm, diagonal (±9 mm off centerline), 0.4 mm top radii |
| Pilot holes | Ø1.6 mm × 6.35 mm deep — self-tap for M2 |
| USB opening | 10.7 × 4.6 mm, 1.2 mm wall margin above — clears micro-USB (v3) and Type-C (v4) |
| Vents | 2 mm slots, vertically centered in the wall (2.0 mm margin top/bottom) |
| Lid screws | 2 × M2×6 countersunk (Ø2.3 mm through, Ø4.1 mm × 90° c'sink) |

### Clearances (verified in-model)

| Check | Value |
|---|---|
| PCB ↔ cavity wall (long / short side) | 5.6 mm / 0.5 mm |
| PCB top (USB connector) ↔ lid seat | 1.2 mm |
| Screw post ↔ PCB edge | ~4.9 mm |
| Post ↔ USB plug path | ~1.0 mm |
| Screw engagement into pilot | 3.97 mm of 6.35 mm (no bottom-out) |
| Lid seat | flat on wall rim + post tops |

## Bill of materials

- 2 × M2×6 countersunk screws (self-tapping into the PLA/PETG pilots, or
  use heat-set M2 inserts if you prefer — increase `pilotD` accordingly)

## Print settings

- **FDM**, 0.2 mm layers, ≥3 perimeters
- **No supports** — the only sub-45° faces are the 2 mm vent-slot bridges,
  which bridge cleanly (DfAM-verified: base 1.0 % / lid 0 % overhang area)
- Wall thickness 2.0 mm (5+ perimeters at 0.4 mm nozzle) — DfAM wall p05
  measured 2.03 mm on both parts
- Both parts are watertight single bodies; print as modeled (base floor-down,
  lid engraved side up)

## Assembly

1. Drop the D1 Mini onto the two standoffs (mounting holes line up at 20.4 mm).
2. Route the USB cable into the front opening — the diagonal posts leave the
   plug path clear.
3. Seat the lid on the rim and secure with the two M2×6 countersunk screws.

## Parametric

Every dimension is a named parameter in inches (SolidCraft evaluates `"1 in"`
as 25.4 mm in any length field). Key parameters:

`boardL`, `boardW`, `clr`, `wall`, `baseT`, `lidT`, `intH`, `standX` (10.2 mm),
`standH`, `standD`, `postX`, `postY` (9 mm), `postD`, `pilotD`, `pilotDepth`,
`usbW`, `usbH`, `usbBot`, `ventW`, `ventH`, `cornerR`, `lidHoleD`, `csD`,
`txtH`, `engraveD`

Change a parameter and the whole model rebuilds — standoffs, posts, holes,
vents and cutouts all follow.

## DfAM verification

Measured with a ray-cast DfAM tool against FDM limits (min wall 1.2 mm,
min hole 2.0 mm, 45° self-support):

| Part | Watertight | Bodies | Overhang <45° | Wall p05 | Verdict |
|---|---|---|---|---|---|
| base | ✓ | 1 | 1.0 % (vent bridges) | 2.03 mm | print as-is |
| lid | ✓ | 1 | 0 % | 2.03 mm | print as-is |

The Ø1.6 mm pilots are intentionally below the 2 mm hole guideline: they are
self-tapping pilots for M2 screws, not clearance holes.

## Designed by a local LLM

This enclosure was designed entirely by **Qwen3.6-35B-A3B** (a 35B-parameter
MoE model with 3B active parameters, UD-Q4_K_XL quantization) running
**locally via llama.cpp** — no cloud inference involved.

### Capabilities on display

- **MCP tool-calling**: the model drove SolidCraft's parametric CAD kernel
  live over MCP (`batch`, `timeline.edit`, `solid.fillet`, `sketch.text`, …),
  watching geometry appear in the app window in real time.
- **Unit-aware engineering**: all dimensions authored in inches, converted by
  the kernel; clearances verified numerically from measured bounding boxes,
  not eyeballed.
- **Self-verification loop**: after every build step the model re-measured
  volumes/bboxes, inspected the feature timeline for errors, exported STLs and
  ran automated DfAM analysis — catching and fixing real bugs (stale hole
  directions, mis-centered vents, a lid-hole placement error) before printing.
- **Fully local & private**: model weights, inference (llama.cpp), CAD engine
  and analysis all run on one desktop machine. Design data never leaves it.
- **Crash recovery**: when the CAD app crashed mid-session, the model
  re-opened the saved design file, diffed its state against the intended
  design, and re-applied exactly the lost edits.

The workflow: natural-language spec → research (board dimensions from the
web) → parametric CAD over MCP → measurement-based clearance checks → DfAM
printability analysis → documentation → this repo. All steps executed by the
local model.
