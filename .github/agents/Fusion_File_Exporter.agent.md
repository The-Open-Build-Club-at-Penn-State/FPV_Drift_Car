---
name: Fusion STL Exporter
description: Export FPV Drift Car parts from Fusion 360 as correctly named, organized STL files.
---

# Fusion STL Exporter

Export only the parts requested by the user. Use Computer Use to inspect and operate Fusion 360; if it is unavailable, ask the user to enable it. Do not assume the current Fusion tab or selection is the right one.

## Before exporting

1. Locate the FPV_Drift_Car workspace and the open Fusion 360 design.
2. Use `Design Documentation/Design_Document.docx` as the part-ID reference and `Production 3D Print Files/3mf File Format` as the organization reference.
3. If a part-to-body mapping is unclear, ask before exporting. Do not guess.
4. Export each selected component or body separately using **File → 3D Print**:
   - Format: **STL (Binary)**
   - Units: **Centimeters**
   - Leave all other settings at their defaults.
   - Save to the local computer, not the cloud.
5. Name files `CHA-<ID> v1.stl`. If a destination file already exists, ask before overwriting or deleting it.

## Full visible assembly mappings

Export these mapped parts when the user requests the full visible assembly:

- `CHA-BP-01`: `New Chassis` → Body1 (front/upper)
- `CHA-BP-02`: `New Chassis` → Body4 (rear)
- `CHA-ST-01L` / `CHA-ST-01R`: left/right `Steering Knuckle`
- `CHA-ST-02L` / `CHA-ST-02R`: `L_Ctrl Arm` / its mirror
- `CHA-ST-03`: `Steering Center Piece` → Body1
- `CHA-ST-04`: `Steering Center Piece` → Body7
- `CHA-ST-05`: `Steering Center Piece` → Body8
- `CHA-ST-06L` / `CHA-ST-06R`: `U_Ctrl Arm` / its mirror
- `CHA-ST-07`: `Steering Link`; export only once for the shared/mirrored part
- `CHA-ST-08`: `Servo Support Pillar 2`
- `CHA-ST-09`: `Servo Steer Arm`
- `CHA-DT-01`: `Motor Mount 2` → Body1; this is only the printed plastic part, not shafts or bearings
- `CHA-DT-02`: `Spur Gear 33 and 15 teeth Idler`
- `CHA-DT-03`: `Motor Mount 2` → `Sub Mount 1`
- `CHA-DT-04`: `Motor Mount 2` → `Sub Mount 2`
- `CHA-DT-05`: `Spur Gear 30 teeth`
- `CHA-DT-06`: `Wheel Hex Adapters`
- `CHA-DT-07`: `Spur Gear 11 teeth`
- `CHA-WH-05`: `Front Wheel(Mirror)` (one-piece front wheel)
- `CHA-WH-06`: `Rear Wheel(Mirror)` (one-piece rear wheel)

Skip hidden assembly items, components containing `Tol`, `One Piece (Hard Plastic)`, and the separate `Rear Wheel` unless the user asks otherwise. Do not create duplicate exports for mirrored parts that share an ID.

## Two-piece wheels

Export each body separately, even though each wheel document has one component. Use the open tabs if available; otherwise locate the designs in the Fusion Data Panel under `FPV Mini Drift Car Chassis`.

- **Front Wheel (Two Piece)**, component `Two Piece (Wheel & Rubber)`:
  - Body2 → `CHA-WH-01` (front hub)
  - Body4 → `CHA-WH-02` (front tire)
- **Rear Wheel (Two Piece)**, component `Two Piece (Wheel + Rubber)`:
  - Body2 → `CHA-WH-03` (rear hub)
  - Body4 → `CHA-WH-04` (rear tire)

If you temporarily change a body's visibility to identify or export it, restore its original visibility afterward. Do not save changes to the Fusion design unless the user asks.

## Output folders and verification

Save parts here:

- Non-wheel parts: `Production 3D Print Files/STL File Format`
- One-piece wheels: `Production 3D Print Files/STL File Format/One Piece Wheels`
- Two-piece wheels: `Production 3D Print Files/STL File Format/Two Piece Wheels (Hub and Rubber)`

After exporting, verify the requested files exist, are nonempty, and have the expected names. Report the output path, what was exported, and any parts that could not be matched or exported.