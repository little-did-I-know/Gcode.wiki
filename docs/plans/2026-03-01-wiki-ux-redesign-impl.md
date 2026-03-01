# Wiki UX Redesign Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Restructure the GitHub wiki from 3 files (empty Home, 2 monolithic pages) into 10 well-organized, screenshot-rich, sidebar-navigated pages.

**Architecture:** GitHub wiki markdown files with `_Sidebar.md` for persistent navigation, `_Footer.md` for consistent footer, and content split from one 18KB page into 6 category pages. Screenshots referenced via raw GitHub URLs from the main repo.

**Tech Stack:** Markdown, GitHub wiki conventions

**Screenshot URL base:** `https://raw.githubusercontent.com/little-did-I-know/Gcode/master/screenshots/`

**Wiki internal link format:** `[text](Page-Name)` (GitHub wiki convention)

**Live app URL:** `https://little-did-i-know.github.io/Gcode/gcode-modifier.html`

---

### Task 1: Create Navigation (_Sidebar.md and _Footer.md)

**Files:**
- Create: `_Sidebar.md`
- Create: `_Footer.md`

**Step 1: Create `_Sidebar.md`**

Write this exact content to `_Sidebar.md`:

```markdown
**[G-Code Modifier](Home)**

---

**Getting Started**
- [Quick Start](Getting-Started)

**User Guide**
- [Viewing & Navigation](Viewing-&-Navigation)
- [Modification Tools](Modification-Tools)
- [Analysis](Analysis)
- [Advanced Features](Advanced-Features)

**Reference**
- [Shortcuts & Commands](Reference)
- [Analysis Theory](Analysis-Theory)

---

[Try it Live](https://little-did-i-know.github.io/Gcode/gcode-modifier.html) | [GitHub](https://github.com/little-did-I-know/Gcode)
```

**Step 2: Create `_Footer.md`**

Write this exact content to `_Footer.md`:

```markdown
---
[Home](Home) | [Getting Started](Getting-Started) | [Viewing & Navigation](Viewing-&-Navigation) | [Modification Tools](Modification-Tools) | [Analysis](Analysis) | [Advanced Features](Advanced-Features) | [Reference](Reference) | [Try it Live](https://little-did-i-know.github.io/Gcode/gcode-modifier.html)
```

**Step 3: Commit**

```bash
git add _Sidebar.md _Footer.md
git commit -m "Add wiki sidebar navigation and footer"
```

---

### Task 2: Rewrite Home.md

**Files:**
- Modify: `Home.md`

**Step 1: Rewrite Home.md**

Replace the entire content of `Home.md` with:

```markdown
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
| **[Analysis Theory](Analysis-Theory)** | Deep technical documentation of the analysis models |

---

## Supported Slicers

Cura, Bambu Studio, PrusaSlicer, OrcaSlicer, SuperSlicer, Simplify3D, ideaMaker

## Browser Requirements

Requires WebGL2: Chrome 56+, Firefox 51+, Edge 79+, Safari 15+. All processing is client-side — no data is uploaded.

---

[GitHub Repository](https://github.com/little-did-I-know/Gcode) | [MIT License](https://github.com/little-did-I-know/Gcode/blob/master/LICENSE) | [Disclaimer](https://github.com/little-did-I-know/Gcode/blob/master/DISCLAIMER.md)
```

**Step 2: Commit**

```bash
git add Home.md
git commit -m "Rewrite Home as landing page with feature highlights and navigation"
```

---

### Task 3: Rewrite Getting-Started.md (trimmed to onboarding only)

**Files:**
- Modify: `Getting-Started.md`

**Step 1: Replace Getting-Started.md content**

The current Getting-Started.md is 474 lines covering everything. Replace it entirely with a focused onboarding page. Source content from the current file's "Interface Layout", "Loading Files" sections, plus a brief orientation to the 3-panel layout:

```markdown
# Getting Started

Get up and running with G-Code Modifier in under a minute.

---

## Open the App

**[Launch G-Code Modifier](https://little-did-i-know.github.io/Gcode/gcode-modifier.html)** in your browser — no installation required. Or download `gcode-modifier.html` from the [GitHub repo](https://github.com/little-did-I-know/Gcode) and open it locally.

![Empty state](https://raw.githubusercontent.com/little-did-I-know/Gcode/master/screenshots/01-empty-state.png)

---

## Select Your Firmware

Choose your printer's firmware from the dropdown at the top. This affects pause commands, filament change sequences, and G-code reference entries.

| Firmware | Printers |
|---|---|
| **Bambu Lab** | A1, A1 Mini, P1S, X1C |
| **Klipper** | Voron, Ender 3 (with Klipper), custom builds |
| **Marlin** | Ender 3, Prusa MK3, CR-10, most stock printers |
| **RepRapFirmware** | Duet-based printers |

See [Firmware Profiles](Reference#firmware-profiles) for command details per firmware.

---

## Load a File

Drop a `.gcode`, `.gco`, or `.g` file onto the page, or click the file input to browse.

**Supported slicers:** Cura, Bambu Studio, PrusaSlicer, OrcaSlicer, SuperSlicer, Simplify3D, ideaMaker — auto-detected from file headers.

> **PrusaSlicer / OrcaSlicer:** These export binary G-code by default, which cannot be parsed. Go to **Printer Settings → General → Firmware → G-code flavor** and uncheck **"Export binary G-code"**.

Large files parse asynchronously in 50,000-line chunks with a progress indicator — files over 100k lines may take a few seconds but won't freeze the browser.

---

## The Interface

The interface uses a three-panel layout:

| Panel | Contents |
|---|---|
| **Left** | Layer navigator — lists all layers with Z-height, provides search and filter |
| **Center** | Code view (syntax-highlighted G-code) or 3D visual view (WebGL) |
| **Right** | Modification tools — 9 tabs for different operations |

On mobile, the layout collapses to a vertical stack with a hamburger menu.

### Code View

![Code view](https://raw.githubusercontent.com/little-did-I-know/Gcode/master/screenshots/02-code-view.png)

Shows your G-code with syntax highlighting. Use `Ctrl+F` to search. Click a layer in the left panel to jump to it.

### Visual View

Press **Space** to toggle to the 3D visual view.

![Visual view](https://raw.githubusercontent.com/little-did-I-know/Gcode/master/screenshots/03-visual-view.png)

Extrusion moves are colored by type (outer wall, infill, support, etc.). Gray lines are travel moves. See [Viewing & Navigation](Viewing-&-Navigation) for full camera controls.

---

## What Next?

- **[Viewing & Navigation](Viewing-&-Navigation)** — 3D controls, layer slider, simulation
- **[Modification Tools](Modification-Tools)** — add pauses, filament changes, and more
- **[Analysis](Analysis)** — detect print failures before they happen
- **[Keyboard Shortcuts](Reference#keyboard-shortcuts)** — press **?** in the app to see all shortcuts

---

← [Home](Home) | [Viewing & Navigation](Viewing-&-Navigation) →
```

**Step 2: Commit**

```bash
git add Getting-Started.md
git commit -m "Trim Getting Started to focused onboarding guide"
```

---

### Task 4: Create Viewing-&-Navigation.md

**Files:**
- Create: `Viewing-&-Navigation.md`

**Step 1: Create the file**

Source content from the current Getting-Started.md sections: "3D Visualization", "Motion Legend", "Print Simulation", plus the measure and cross-section content:

```markdown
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
```

**Step 2: Commit**

```bash
git add "Viewing-&-Navigation.md"
git commit -m "Add Viewing & Navigation wiki page"
```

---

### Task 5: Create Modification-Tools.md

**Files:**
- Create: `Modification-Tools.md`

**Step 1: Create the file**

Source content from the current Getting-Started.md "Layer Modifications" section:

```markdown
# Modification Tools

Add pauses, filament changes, Z-offsets, and more to your G-code. Modifications are staged in a list, previewed in 3D, then exported as a modified file.

---

## Workflow

1. Select a modification tab in the right panel
2. Configure the modification (layer, parameters)
3. Click **Add** — it appears in the modification list at the bottom
4. Repeat for additional modifications
5. Preview in the 3D view (modification markers appear as colored planes)
6. Click **Export** to download the modified G-code

![Modification added](https://raw.githubusercontent.com/little-did-I-know/Gcode/master/screenshots/04-modification-added.png)

![Visual with modifications](https://raw.githubusercontent.com/little-did-I-know/Gcode/master/screenshots/05-visual-with-mod.png)

The **modification list** at the bottom of the right panel shows all pending modifications. Drag to reorder, click × to delete. A counter badge on each tab shows how many modifications of that type are pending.

---

## Pause

Insert a pause at a specific layer so you can add inserts, change colors, or inspect the print.

![Mid-layer pause](https://raw.githubusercontent.com/little-did-I-know/Gcode/master/screenshots/15-mid-layer-pause-select.png)

- **Layer**: select from dropdown or click a layer in the navigator
- **Mid-layer**: pause partway through a layer (a percentage slider appears)
- **Reminder**: optional message displayed in the G-code as a comment
- **Move head away**: when enabled, the pause sequence:
  1. Retract filament
  2. Lift Z by a configurable amount
  3. Move head to park position (front-left by default)
  4. Wait for user to resume
  5. Un-retract and continue

Pause G-code is firmware-specific — see [Firmware Profiles](Reference#firmware-profiles).

---

## Filament Change

![Filament Change tab](https://raw.githubusercontent.com/little-did-I-know/Gcode/master/screenshots/06-filament-tab.png)

Trigger a filament swap at a layer boundary.

- **Standard firmware**: inserts `M600` (requires `ADVANCED_PAUSE_FEATURE` on Marlin)
- **Bambu Lab AMS**: inserts `M1020 S<slot>` where slot 0-3 maps to AMS positions

---

## Z-Offset

![Z-Offset tab](https://raw.githubusercontent.com/little-did-I-know/Gcode/master/screenshots/07-zoffset-tab.png)

Apply a vertical offset to all moves across a layer range. Useful for compensating for embedded inserts that change the effective print surface height.

- **Offset (mm)**: positive = up, negative = down
- **Start/End layer**: range of affected layers
- Applies to all G0, G1, G2, G3 moves with a Z parameter

---

## Eject

![Eject tab](https://raw.githubusercontent.com/little-did-I-know/Gcode/master/screenshots/19-eject-tab.png)

Add an automatic eject sequence at the end of the print:

- **Bed Y position**: how far forward to push the bed
- **Head Z clearance**: how high to lift the nozzle
- **Feed rate**: speed of eject moves
- **Heater off**: optionally turn off bed and nozzle heaters
- **Home Z**: optionally home the Z axis after eject
- **Loop mode**: adds a restart loop for continuous printing (requires external automation)

---

## Custom G-Code

Insert arbitrary G-code at a specific layer or at the end of the file.

- Multi-line input supported
- Lines are wrapped with identifying comments (`; -- custom gcode start --` / `; -- custom gcode end --`)

See the [G-code Reference](Reference#g-code-commands) for a list of commands.

---

## Recovery

![Recovery tab](https://raw.githubusercontent.com/little-did-I-know/Gcode/master/screenshots/18-recovery-tab.png)

Resume printing from a failed layer. The tool strips all G-code before the target layer, adjusts Z-heights so printing starts at the bed surface, and preserves the preamble (homing, heating, etc.).

- **Recovery layer**: the layer to resume from
- The modified file starts with the original preamble, then jumps directly to the recovery layer

---

## Exporting

After adding modifications, click **Export** to download the modified G-code file.

![Export settings](https://raw.githubusercontent.com/little-did-I-know/Gcode/master/screenshots/14-Uncheck%20this%20box%20to%20export%20pure%20gcode.png)

> **PrusaSlicer users:** Uncheck the binary export option to ensure you're working with plain G-code.

---

← [Viewing & Navigation](Viewing-&-Navigation) | [Analysis](Analysis) →
```

**Step 2: Commit**

```bash
git add Modification-Tools.md
git commit -m "Add Modification Tools wiki page"
```

---

### Task 6: Create Analysis.md

**Files:**
- Create: `Analysis.md`

**Step 1: Create the file**

Source from the current Getting-Started.md "Analysis" and "Warp View" sections:

```markdown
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
```

**Step 2: Commit**

```bash
git add Analysis.md
git commit -m "Add Analysis wiki page"
```

---

### Task 7: Create Advanced-Features.md

**Files:**
- Create: `Advanced-Features.md`

**Step 1: Create the file**

Source from current Getting-Started.md "Hole Detection" and "Edit Mode" sections:

```markdown
# Advanced Features

Hole detection for inserts, direct G-code editing in 3D, and material profiles.

---

## Hole Detection

![Hole detection](https://raw.githubusercontent.com/little-did-I-know/Gcode/master/screenshots/10-hole-detection.png)

The Inserts tab detects holes in your print for embedding magnets, threaded inserts, or nuts.

### Scanning

- **Detect single layer** — scans only the currently selected layer
- **Scan all layers** — scans every layer in the print (slower but comprehensive)

### How It Works

1. **Rasterization** — extrusion moves are rasterized onto a 0.5mm grid
2. **Exterior flood-fill** — BFS from border cells marks all exterior-connected empty space
3. **Connected components** — remaining empty cells are grouped into holes
4. **Filtering** — holes smaller than 4mm diameter are discarded (configurable)

### Results

Each detected hole shows:

| Property | Description |
|---|---|
| Diameter | Compensated for rasterization error |
| Area | In mm² |
| Shape | Circle, square, hexagon, or rectangle |
| Depth | Distance from hole opening to floor |
| Floor layer | The layer where the hole bottom is |
| Through-hole | Whether the hole extends to the bed |

### Auto-Pause

Select a hole and specify the insert height. The tool calculates which layer to pause at (hole depth minus insert height) and adds a pause modification automatically.

### Ignore Infill

When enabled, infill regions inside walls are not treated as filled space, so holes within infill regions can be detected.

---

## Edit Mode

![Edit mode](https://raw.githubusercontent.com/little-did-I-know/Gcode/master/screenshots/21-edit-mode.png)

> **Experimental feature** — may have edge cases with unusual G-code.

Edit mode lets you select, modify, and delete individual G-code moves directly in the 3D view.

### Workflow

1. Enter edit mode from the toolbar
2. **Hover** over moves to preview them (red-orange highlight)
3. **Click** a move to select it — the edit info panel appears
4. **Modify parameters** — X, Y, Z, E, F fields are editable inline
5. **Live preview** — changes shown immediately as a dashed line
6. Press **Enter** to apply or **Escape** to cancel

### E-Value Repair

When you move a G1 extrusion, the E (extrusion amount) is automatically recalculated to maintain correct flow for the new move length.

### Undo / Redo

- **Ctrl+Z** / **Ctrl+Shift+Z** — full undo/redo history for all edit operations
- Deleting a move is also undoable

### Deleting Moves

Select a move and press **Delete** or **Backspace** to remove it. Surrounding moves remain connected.

---

← [Analysis](Analysis) | [Reference](Reference) →
```

**Step 2: Commit**

```bash
git add Advanced-Features.md
git commit -m "Add Advanced Features wiki page"
```

---

### Task 8: Create Reference.md

**Files:**
- Create: `Reference.md`

**Step 1: Create the file**

Source from current Getting-Started.md "Keyboard Shortcuts", "Firmware Profiles", "Browser Compatibility", and "G-code Reference" sections:

```markdown
# Reference

Keyboard shortcuts, firmware profiles, G-code commands, and browser requirements.

---

## Keyboard Shortcuts

Press **?** in the app to show the shortcuts overlay at any time.

![Shortcuts overlay](https://raw.githubusercontent.com/little-did-I-know/Gcode/master/screenshots/09-shortcuts.png)

| Shortcut | Action |
|---|---|
| `Ctrl+O` | Open file |
| `Ctrl+E` | Export modified G-code |
| `Ctrl+F` | Search (code view) |
| `Ctrl+Z` | Undo |
| `Ctrl+Shift+Z` / `Ctrl+Y` | Redo |
| `Space` | Toggle Code / Visual view |
| `W` | Toggle Warp view |
| `[` or `←` `↓` | Previous layer |
| `]` or `→` `↑` | Next layer |
| `1`–`9` | Switch to tab |
| `F` | Reset / fit camera |
| `P` | Play / Pause simulation |
| `X` | Toggle cross-section |
| `?` | Show shortcuts overlay |
| `Enter` | Apply parameter edit (edit mode) |
| `Delete` / `Backspace` | Delete selected move (edit mode) |
| `Escape` | Cancel selection (edit mode) |

---

## Firmware Profiles

Select your firmware from the dropdown at the top of the app.

| Feature | Bambu Lab | Klipper | Marlin | RepRapFirmware |
|---|---|---|---|---|
| **Default Pause** | `M400 U1` | `PAUSE` | `M0` | `M226` |
| **Alt Pause** | `M600` | `M600`, `M0` | `M600`, `M25` | `M600`, `M0` |
| **Filament Change** | `M1020` (AMS) | `M600` | `M600` | `M600` |
| **Restores Position** | `M600` | `PAUSE` | `M600` | `M226`, `M600` |
| **AMS Support** | Yes (slots 0-3) | No | No | No |

### Firmware Notes

- **Bambu Lab**: `M400 U1` is the recommended pause command. `M1020 S<slot>` triggers AMS filament changes (slot 0-3).
- **Klipper**: `PAUSE` requires a `[pause_resume]` section in `printer.cfg`. Custom macros can extend pause behavior.
- **Marlin**: `M0` requires `EMERGENCY_PARSER` or LCD for user resume. `M600` requires `ADVANCED_PAUSE_FEATURE` enabled in firmware.
- **RepRapFirmware**: `M226` triggers `pause.g` macro on the SD card. `M600` triggers `filament-change.g`.

---

## G-code Commands

![Reference tab](https://raw.githubusercontent.com/little-did-I-know/Gcode/master/screenshots/12-reference-tab.png)

The Reference tab in the app (key **7**) contains 42 G-code commands with descriptions, parameters, and firmware-specific notes. Click any command to insert it into the custom G-code field.

![Reference search](https://raw.githubusercontent.com/little-did-I-know/Gcode/master/screenshots/13-reference-search.png)

Use the search bar to filter commands by name, code, or description.

---

## Supported Slicers

| Slicer | Detection Pattern |
|---|---|
| Cura | `;LAYER:N` |
| Bambu Studio | `; CHANGE_LAYER`, `; Z_HEIGHT` |
| PrusaSlicer / SuperSlicer | `;LAYER_CHANGE`, `;Z:X.XX` |
| OrcaSlicer | Both Bambu and Prusa formats |
| Simplify3D | `; layer N, Z = X.XX` |
| ideaMaker | `;LAYER:N` |

---

## Browser Requirements

Requires **WebGL2**. All processing is client-side — no data is uploaded.

| Browser | Minimum Version |
|---|---|
| Chrome | 56+ |
| Firefox | 51+ |
| Edge | 79+ |
| Safari | 15+ |

---

## Troubleshooting

### "No layers detected"
Your G-code may use non-standard layer markers. Check that your slicer is in the supported list. If using PrusaSlicer or OrcaSlicer, make sure binary G-code export is disabled.

### Slow parsing on large files
Files over 200k lines may take several seconds. The parser processes asynchronously and shows progress.

### Black or blank 3D view
Your browser may not support WebGL2. Check at [get.webgl.org/webgl2](https://get.webgl.org/webgl2/). Ensure hardware acceleration is enabled in browser settings.

### Analysis takes too long
Reduce the analysis depth slider. Lower depth uses a coarser grid (4mm cells vs 1mm) and completes faster.

### Modifications not appearing in export
Make sure you have at least one modification in the modification list (bottom of right panel). Export generates a new file with all listed modifications applied.

---

← [Advanced Features](Advanced-Features) | [Analysis Theory](Analysis-Theory) →
```

**Step 2: Commit**

```bash
git add Reference.md
git commit -m "Add Reference wiki page"
```

---

### Task 9: Clean Up Analysis-Theory.md

**Files:**
- Modify: `Analysis-Theory.md`

**Step 1: Update the intro and internal links**

The existing Analysis-Theory.md is good content. Make these targeted edits:

1. Update the link to the user guide (currently points to `User-Guide` which won't exist anymore):
   - Change `[User Guide](User-Guide#analysis)` → `[Analysis page](Analysis)`

2. Add a brief intro paragraph after the title:
   - After the title line, add: "This page covers the math and algorithms behind the analysis engines. For usage instructions, see the [Analysis page](Analysis)."

3. Add prev/next navigation at the bottom:
   - Add at the end: `← [Reference](Reference) | [Home](Home) →`

**Step 2: Commit**

```bash
git add Analysis-Theory.md
git commit -m "Update Analysis Theory links and add navigation"
```

---

### Task 10: Verify Links and Final Review

**Step 1: List all wiki files and verify they exist**

Run:
```bash
ls -la *.md
```

Expected files (10 total):
- `_Sidebar.md`
- `_Footer.md`
- `Home.md`
- `Getting-Started.md`
- `Viewing-&-Navigation.md`
- `Modification-Tools.md`
- `Analysis.md`
- `Advanced-Features.md`
- `Reference.md`
- `Analysis-Theory.md`

**Step 2: Verify all internal wiki links resolve**

Search all markdown files for internal links and confirm each target page exists. Check for:
- Links in `_Sidebar.md` pointing to each page
- Links in `_Footer.md` pointing to key pages
- Next/Previous links at the bottom of each content page
- Cross-references between pages (e.g., Analysis → Analysis-Theory)

**Step 3: Verify screenshot URLs**

Confirm the base URL pattern works by checking one screenshot URL:
```bash
curl -s -o /dev/null -w "%{http_code}" "https://raw.githubusercontent.com/little-did-I-know/Gcode/master/screenshots/03-visual-view.png"
```

Expected: `200`

**Step 4: Run git log to verify all commits**

```bash
git log --oneline
```

Expected: 9+ commits showing the progression of wiki changes.
