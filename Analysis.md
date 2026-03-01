# Analysis

Run thermal, structural, and motion analysis on your G-code to detect potential failures before printing.

---

## Running Analysis

![Analysis overlay](https://raw.githubusercontent.com/little-did-I-know/Gcode/master/screenshots/22-analysis-overlay.png)

1. Switch to the **Analysis** tab (key **9**)
2. Select your **material** from the dropdown (PLA, PETG, ABS, ASA, TPU, PC, and more)
3. Select your **chamber type** (open, enclosed, or heated)
4. Set the **analysis depth** slider (higher = finer grid, more detail, slower)
5. Click **Run Analysis**

| Depth | Grid Resolution | Approx. Time |
|---|---|---|
| Low (≤ 33%) | 4mm per cell | ~1 second |
| Medium (34–66%) | 2mm per cell | ~4 seconds |
| High (> 66%) | 1mm per cell | ~10 seconds |

---

## Overlay Modes

After analysis completes, select an overlay mode from the dropdown to colorize the 3D view:

| Overlay | What it shows | Scale |
|---|---|---|
| Cooling Time | Time until next extrusion on each cell | Seconds |
| Heat Accumulation | Temperature above glass transition | 0–100% |
| Cooling Effectiveness | How much filament has cooled from deposition temp | 0–100% |
| Temperature | Absolute temperature at each cell | °C |
| Warping Risk | Predicted deformation per cell | mm |
| Layer Bond | Overlap with previous layer | 0–100% |
| Extrusion Consistency | Deviation from mean flow rate | 0–100% score |
| Max Velocity | Achievable speed at each move | mm/s |

---

## Findings

Findings appear as cards below the overlay selector. Click a finding to navigate to the affected layer and location.

| Severity | Meaning |
|---|---|
| **Critical** (red) | Likely print failure |
| **Warning** (yellow) | Potential issue, may succeed |
| **Info** (blue) | Analysis complete, no issues |

Each finding includes:
- Description of the issue
- Measured value vs. threshold
- Suggestions for fixing the issue

### Finding Categories

| Category | Source | Example |
|---|---|---|
| Cooling time | Thermal | "Layer cools for only 2.1s — minimum is 8s for PLA" |
| Heat accumulation | Thermal | "Heat buildup at 85% — risk of sagging" |
| Cooling effectiveness | Thermal | "Poor cooling at 23% — material stays hot too long" |
| Warp failure | Thermal | "Print likely to fail — warp exceeds bed adhesion" |
| Layer bond | Structural | "Only 8% overlap with previous layer — weak bond" |
| Seam | Structural | "Extrusion consistency drops to 45% at seam" |
| Velocity | Motion | "Requested 150mm/s but max achievable is 89mm/s" |
| Acceleration | Motion | "Acceleration exceeds printer capability" |

---

## Warp View

![Warp view](https://raw.githubusercontent.com/little-did-I-know/Gcode/master/screenshots/23-warp-view.png)

Press **W** to switch to warp view. This shows a 3D deformation mesh over the print footprint.

- **Color** indicates thermal warp risk (blue = low, red = high)
- **Z deformation** shows how edges lift relative to the center
- **Scale slider** adjusts the deformation exaggeration for visibility (does not change underlying data)

Warp prediction requires running analysis first. The model accounts for:
- Material CTE (coefficient of thermal expansion)
- Glass transition temperature
- Local material density (sparse structures warp less)
- Distance from part centroid (edges lift more)
- Chamber type (heated chambers reduce warp)

For the full math, see [Analysis Theory](Analysis-Theory).

---

## Material Selection

Select your filament material before running analysis. The material choice affects thermal thresholds, warp prediction, and cooling requirements.

**Available materials:** PLA, PETG, ABS, ASA, TPU, PC, PLA-CF, PETG-CF, ABS-GF, ASA-CF, PC-FR, PET-CF, PA-CF, PA6-CF, PA6-GF, PPA-CF, PPS-CF, Nylon

See [Analysis Theory — Material Properties](Analysis-Theory#material-properties-reference) for the full properties table.

---

← [Modification Tools](Modification-Tools) | [Advanced Features](Advanced-Features) →
