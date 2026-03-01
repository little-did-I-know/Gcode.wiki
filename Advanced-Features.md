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
