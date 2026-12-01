# Model files

[RechargeAdapter.3mf](RechargeAdapter.3mf) contains the three printed parts, plate layout, and slicer settings.

The 3MF uses millimetres and was saved in Bambu Studio 2.8.2.61. It contains the three custom parts below. The original battery box in the CAD view is reference geometry.

| Object name in the 3MF | Part | Overall X × Y × Z, mm |
| --- | --- | --- |
| `Adapter.stl` | Module carrier | 91.10 × 67.95 × 12.00 |
| `Overlay.stl` | Outer frame | 93.10 × 46.90 × 29.22 |
| `Battery Connector.stl` | Dummy battery insert | 44.78 × 50.41 × 10.02 |

These are mesh bounds before the saved print rotations, rounded to 0.01 mm. The `.stl` names are object labels inside the 3MF, not separate downloads. Hole dimensions, fit tolerances, and individual STL files are not included yet.

<img src="../assets/images/16-print-layout.png" alt="Three parts arranged on the saved print plate" width="512">

## Printing

Open the 3MF as a project in Bambu Studio to keep its orientations and settings. It is set for a Bambu Lab A1, a 0.4 mm nozzle, 0.20 mm layers, and white Generic PLA High Speed. Check the by-object print order and supports before slicing for your printer.

The [build guide](../docs/build-guide.md) covers assembly. [Back to the project](../README.md).

## Files and dimensions still to add

- Editable native CAD source and design revision.
- STEP and individual STL exports.
- Fit dimensions, M2 screw lengths, and M2 insert outside dimensions.
