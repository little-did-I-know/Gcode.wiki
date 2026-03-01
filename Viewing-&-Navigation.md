# Viewing & Navigation

Controls for the 3D viewer, layer navigation, print simulation, and visual tools.

---

## 3D Viewer

Switch to the 3D view with **Space** or the Code/Visual toggle.

![3D Visual View](https://raw.githubusercontent.com/little-did-I-know/Gcode/master/screenshots/03-visual-view.png)

### Camera Controls

| Action | Mouse | Touch |
|---|---|---|
| Orbit | Left-click drag | One-finger drag |
| Pan | Right-click drag | Two-finger drag |
| Zoom | Scroll wheel | Pinch |
| Reset | Press **F** | Press **F** |

### What You See

- **Colored lines** — extrusion moves colored by motion type (outer wall, inner wall, infill, support, bridge, overhang, etc.)
- **Gray lines** — travel moves (non-extruding repositions)
- **Layer opacity** — lower layers render semi-transparent; the current layer is fully opaque
- **10mm bed grid** — reference grid on the build plate
- **Modification markers** — translucent colored planes at modification Z-heights:
  - Yellow = pause
  - Purple = filament change
  - Orange = Z-offset
  - Cyan = custom G-code

---

## Layer Slider

The slider at the bottom scrubs through layers in cumulative view — all layers from 0 up to the selected layer are shown. Use **[** and **]** or arrow keys for single-layer steps.

---

## Cross-Section Clipping

Press **X** to enable cross-section mode. Controls appear:

- **Rotation** — angle of the clipping plane around Z
- **Tilt** — vertical angle of the clipping plane
- **Sweep** — position of the clipping plane along the cut axis
- **Flip** — reverse which side is visible
- **Reset** — return to default orientation

---

## Motion Legend

![Motion Legend](https://raw.githubusercontent.com/little-did-I-know/Gcode/master/screenshots/17-motion-legend.png)

The motion legend panel (collapsible) shows all motion types detected in the current file:

- Toggle the **eye icon** to show/hide individual motion types
- Click the **color swatch** to change a motion type's color
- **Reset** returns all colors to defaults

| Type | Default Color |
|---|---|
| Outer Wall | Orange |
| Inner Wall | Green |
| Infill | Yellow |
| Support | Cyan |
| Bridge | Red |
| Overhang | Magenta |
| Top Solid | Light Blue |
| Bottom Solid | Brown |
| Travel | Gray |

---

## Measure Tool

Click two points in the 3D view to measure the straight-line distance between them. The measurement is displayed in millimeters.

---

## Print Simulation

![Print Simulation](https://raw.githubusercontent.com/little-did-I-know/Gcode/master/screenshots/16-playback.png)

The playback controls (visible in visual view) simulate the print move by move.

- **Play/Pause** — press **P** or click the play button
- **Speed slider** — controls moves per second
- **Progress bar** — click to seek; yellow tick marks show pause locations
- **Auto-advance** — when a layer completes, automatically advances to the next
- **Pause detection** — when simulation reaches a pause modification, the view flashes and playback stops

---

## Theme

![Light theme](https://raw.githubusercontent.com/little-did-I-know/Gcode/master/screenshots/08-light-theme.png)

Toggle between dark and light themes using the theme button in the toolbar.

---

← [Getting Started](Getting-Started) | [Modification Tools](Modification-Tools) →
