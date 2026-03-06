# G-Code Modifier

A browser-based G-code editor and 3D print analyzer. Inspect layers, simulate prints, detect failures before they happen, and modify G-code — all without installing anything.

**[Try it live](https://little-did-i-know.github.io/Gcode/gcode-modifier.html)** — no download required.

![G-Code Modifier 3D View](https://raw.githubusercontent.com/little-did-I-know/Gcode/master/screenshots/03-visual-view.png)

---

## Highlights

| | |
|---|---|
| ![3D Visualization](https://raw.githubusercontent.com/little-did-I-know/Gcode/master/screenshots/03-visual-view.png) | **[3D Visualization](Viewing-&-Navigation)** — WebGL layer viewer with motion-type coloring, travel moves, cross-section clipping, and interactive camera controls. |
| ![Print Analysis](https://raw.githubusercontent.com/little-did-I-know/Gcode/master/screenshots/22-analysis-overlay.png) | **[Print Analysis](Analysis)** — Thermal simulation, structural analysis, and motion kinematics with 12 heatmap overlay modes. Detect failures before they happen. |
| ![Warp Prediction](https://raw.githubusercontent.com/little-did-I-know/Gcode/master/screenshots/23-warp-view.png) | **[Warp Prediction](Analysis#warp-view)** — 3D deformation mesh with material-aware failure prediction and adjustable deformation preview. |
| ![Hole Detection](https://raw.githubusercontent.com/little-did-I-know/Gcode/master/screenshots/10-hole-detection.png) | **[Hole Detection](Advanced-Features#hole-detection)** — Scan layers to find holes for magnets, threaded inserts, or nuts. Auto-calculate insert depths and add pauses. |

---

## Documentation

| Page | Description |
|---|---|
| **[Getting Started](Getting-Started)** | Load a file, select firmware, navigate the interface |
| **[Viewing & Navigation](Viewing-&-Navigation)** | 3D viewer controls, layer slider, simulation, measure tool |
| **[Modification Tools](Modification-Tools)** | Pause, filament change, Z-offset, eject, custom G-code, recovery |
| **[Analysis](Analysis)** | Thermal, structural, and motion analysis with overlay modes |
| **[Advanced Features](Advanced-Features)** | Hole detection, edit mode, material profiles |
| **[Reference](Reference)** | Keyboard shortcuts, firmware profiles, G-code commands |
| **[G-code Reference](G-code-Reference)** | Complete G-code command reference with firmware-specific sections |
| **[Analysis Theory](Analysis-Theory)** | Deep technical documentation of the analysis models |

---

## Supported Slicers

Cura, Bambu Studio, PrusaSlicer, OrcaSlicer, SuperSlicer, Simplify3D, ideaMaker

## Browser Requirements

Requires WebGL2: Chrome 56+, Firefox 51+, Edge 79+, Safari 15+. All processing is client-side — no data is uploaded.

---

[GitHub Repository](https://github.com/little-did-I-know/Gcode) | [MIT License](https://github.com/little-did-I-know/Gcode/blob/master/LICENSE) | [Disclaimer](https://github.com/little-did-I-know/Gcode/blob/master/DISCLAIMER.md)
