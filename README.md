# LFR Advanced Suction Chassis (Rev 4)

A 3D-printable suction-assisted Line Follower Robot (LFR) chassis designed in Autodesk Fusion 360 (`Rev4_Export_2026-12-19`). It combines a twin-N20 differential drive, an 8520/8523 coreless centrifugal suction unit with a PET skirt, dual elevated PCB holder paddles, and parallel straight arms sized for the **TechGeeks ARC8** 8-channel IR sensor array.

## Preview

### Isometric View
![LFR Advanced Suction Chassis - Isometric View](./1.png)

### Top View
![LFR Advanced Suction Chassis - Top View](./2.png)

### Exploded View
![LFR Advanced Suction Chassis - Exploded View](./LFR_Suction_Chassis_EXPLODED_preview.png)

## Repository Contents

| Path | Description |
| :--- | :--- |
| `LFR_Advanced_Suction_Chassis.f3d` | Editable Autodesk Fusion 360 source assembly |
| `STL/` | Ready-to-print STL files for all chassis components |
| `16_Reference_Assets/` | Reference STLs and inspection renders used for sizing/fit checks |
| `LFR_Suction_Chassis_BOM.csv` | Bill of Materials (CSV format) |
| `LFR_Suction_Chassis_BOM.xlsx` | Bill of Materials (Excel format) |
| `1.png` | Isometric CAD preview |
| `2.png` | Top-down CAD preview |
| `LFR_Suction_Chassis_EXPLODED_preview.png` | Exploded assembly preview |

## Bill of Materials (BOM)

### Printed & Cut Parts

| Item | Part | Qty | Process / Material | Mass (each) | STL File | Notes |
| :---: | :--- | :---: | :--- | :---: | :--- | :--- |
| 1 | 01 Main Chassis Beam (wide front deck + arm lugs) | 1 | PLA+ black, 3 mm, flat on bed | 16.3 g | `STL/01_Main_Chassis_Beam.stl` | Front lugs to ±49.9 mm carry straight arms; deck pilots for PCB holders |
| 2 | 03 Centrifugal Impeller, 7 swept vanes, Ø30×9 | 1 | PETG/PLA+, 0.1 mm layers, 100% infill | 1.9 g | `STL/03_Centrifugal_Impeller_7-vane.stl` | Matches TechGeeks `impeller 1mm dia.stl` [B]; bore Ø1.2 mm |
| 3 | 04 Impeller Skirt Mount (suction plate) | 1 | PETG black, plate down | 3.3 g | `STL/04_Impeller_Skirt_Mount_suction_chamber_plate.stl` | Matches TechGeeks `impeller skirt mount.stl` [B] |
| 4 | 05 Suction Motor Stand, 3-leg split collar | 1 | PETG, collar up, no supports | 2.2 g | `STL/05_Suction_Motor_Stand_8520-8523.stl` | Matches TechGeeks `8520 stand.stl` [B]; fits 8520/8523 |
| 5 | 06/07 N20 Motor Mount (L/R identical) | 2 | PLA+, flanges down | 1.3 g | `STL/06-07_N20_Motor_Mount_L-R_identical_x2.stl` | Matches TechGeeks `n20 mount.stl` [B] |
| 6 | 08/09 Drive Wheel Ø30×20 | 2 | PLA+, outer face down | 4.0 g | `STL/08-09_Drive_Wheel_L-R_identical_x2.stl` | D-bore Ø3.1/2.6 mm |
| 7 | 10 Tyre Ø26/Ø30×18, dimpled | 2 | TPU 95A (printed/cast) | 3.5 g | `STL/10_Rubber_Tyre_x2.stl` | — |
| 8 | 11 Suction Skirt Film 76×77.75 octagon | 1 | Cut from 0.3 mm clear PET | 2.2 g | `STL/11_Suction_Skirt_Film_clear_PET.stl` | Tape to skirt mount |
| 9 | 17 Sensor Arm, straight 7×3×128.5 (L, R) | 2 | PLA+, flat | 3.2 g | `STL/17_Sensor_Mounting_Arm_x2_Clamps__Sensor_Arm_L.stl` / `_R.stl` | Parallel at x = ±43.875 mm (ARC8 hole spacing 87.75 mm [A]); 9 holes @10 mm + root slot; glide skid under tip |
| 10 | 17 Arm Clamp Plate (L, R) | 2 | PLA+, flat | 0.5 g | `STL/17_Sensor_Mounting_Arm_x2_Clamps__Arm_Clamp_Plate_L.stl` / `_R.stl` | Clamps arm root to beam lug |
| 11 | 16 PCB Holder Paddle with 2 × Ø7×20 mm pillars (L, R) | 2 | PLA+, paddle face down, pillars up | 3.6 g | `STL/16_PCB_Holder_Paddles_L-R__PCB_Holder_Paddle_L.stl` / `_R.stl` | Flat top; Ø2.5 M3 pilots at 52×42 mm PCB hole pattern [A] |
| 12 | 20 USC Mounting Bracket *(optional)* | 1 | PLA+ | 1.0 g | `STL/20_USC_Mounting_Bracket.stl` | — |

> **Estimated structural mass:** Printed parts ≈ 49.8 g · Tyres 7.0 g · Skirt film 2.2 g (calculated from CAD volume × density).

### Fasteners

| Item | Specification | Qty | Location |
| :---: | :--- | :---: | :--- |
| 13 | M2×5 low-head self-tapping (Steel) | 4 | N20 clamps → beam |
| 14 | M2×10 pan head (Steel) | 3 | From below: skirt mount + beam → stand legs |
| 15 | M2×8 pan head (Steel) | 4 | Arm clamp plates + arms → beam lugs |
| 16 | M2×4 pan head (Steel) | 2 | USC bracket → beam |
| 17 | M2×8 pan head (Steel) | 1 | Stand collar pinch screw |

### Purchased Electronics & Hardware

| Item | Component | Qty | Est. Mass | Notes |
| :---: | :--- | :---: | :---: | :--- |
| 18 | N20 micro-metal gearmotor, 1000–1500 rpm, Ø3 mm D-shaft | 2 | ~9 g | [A] recommended |
| 19 | 8523 coreless motor, Ø8.5×23 mm (or 8520) | 1 | ~6 g | [A] |
| 20 | USC unidirectional speed controller | 1 | — | [A] 3–5 V logic, ~5 A, 30 kHz+ |
| 21 | TechGeeks ARC8 8-channel IR sensor array, 96.05×18.24 mm | 1 | 3 g | [A] ARC8 manual |

## Assembly & Notes

- Print the **impeller** at `0.1 mm` layer height with `100%` infill for strength and balance.
- Print the **suction motor stand** collar-up with **no supports**.
- Cut the **suction skirt film** from `0.3 mm` clear PET sheet and tape it onto the skirt mount.
- The **sensor arms** feature a root slot and 9 holes spaced at 10 mm for adjustable sensor reach, matching the ARC8 mounting spacing (`87.75 mm`).
- **Not included in the CAD model** *(removed 2026-12-19)*: skirt flaps, controller PCB, ARC8/paddle/PCB screws, spacers and standoffs, and reference ground plane.
- **Source tags**: `[A]` official TechGeeks spec/manual · `[B]` measured from TechGeeks CAD · `[C]` estimated · `[D]` assumption.
