# GridSmith
[GRIDSMITH](./gridsmith-logo-bad.svg)

*Design it before you build it.*

---

## What Is GridSmith?

GridSmith is a mobile-first 3D block planner built for Space Engineers — and anyone else who thinks in grids. It's a digital drydock: a place where you design, rotate, iterate, and paint a build before a single weld is thrown in-game.

It lives inside [Helios](/) as a first-class tool, runs entirely in your browser with no install, and works just as well on a phone as it does on a desktop with a mouse and keyboard.

---

## Background

Space Engineers gives you an infinite canvas and a toolkit, but no sketch pad. The game's creative mode is a commitment — once you start placing, you're building. GridSmith fixes that. It started as a simple voxel placement tool and grew into something more: a full planning environment with composites, custom primitives, paint tools, and a 3D orientation system that actually handles all 48 possible cube rotations correctly.

The name is literal. You work a grid. You make something. You're a smith.

---

## What It Can Do

### Placement & Navigation
- Place blocks on a 3D grid with tap-to-place on mobile or click-to-place on desktop
- Face-snap: tap an existing block's face to place flush against it
- Mixed grid scales — Small Grid (0.5m cells) and Large Grid (1.5m cells) on the same canvas, with correct cross-scale collision detection
- Fully adjustable grid size per build (10–300 cells in X and Z)
- Three-finger tap or right-click-hold to open a quick-swap hotbar wheel
- Middle-mouse pan, scroll-wheel zoom, left-drag orbit on desktop

### Blocks & Primitives
- Starter block library: Light Armor, Hydrogen Tank, Hydrogen Thruster, Gyroscope, Cockpit, Battery, Oxygen Tank, Conveyor, Connector
- Custom primitive shapes: Half Block, Wedge (triangular prism), Round Corner (quarter-cylinder), Cylinder/Axle, 1×2 Ramp
- Air blocks for reserving clearance space inside composite designs
- Blocks organized by category (Armor, Power, Propulsion, Logistics, Cockpits, Primitives, Custom) with a drill-down palette

### Rotation & Orientation
- True 3D orientation using 3×3 signed-permutation matrices — all 48 cube orientations, composable correctly across any axis sequence
- X / Y / Z axis selector with RGB color coding
- Rotate (R), PageUp/PageDown for forward/reverse, Home/End to jump axes
- Per-block rotate-in-place and flip from the context menu
- Orientation preview panel (only shown for non-cubic shapes where it actually tells you something)

### Composite Blocks
- Select any group of placed blocks → Save as Composite → it becomes a reusable palette block
- Composites place as a group, rotate and flip as a rigid unit, and show a dashed amber bounding box
- Ungroup a placed composite → re-enters Select mode with all pieces already selected → edit → Update Composite to save changes back without rebuilding
- Composite rotation uses the same correct pivot math as group transforms — no drift, no inversion

### Paint & Color
- Per-instance color override: any block can be recolored independently of its type's default
- Eyedropper mode (I): tap a block to sample its color into the stored slot
- Paint mode (B): tap any block to apply the stored color instantly — no modal, no right-click
- Group vs Block toggle: paint the whole composite in one tap, or paint individual pieces
- Stored color swatch always visible in the topbar; tap to set manually via the native color picker
- Recolor modal shows the stored color as a one-tap quick-apply at the top

### Selection Tools
- Select mode (S): tap blocks to build a selection; tapping a composite selects the whole group
- Rotate, flip (X/Y/Z), and nudge (±½ cell) selected blocks as a group without creating a permanent composite
- Save selection as a named composite, or Update an existing one

### X-Ray Mode
- Opacity slider: fade all blocks from 100% to near-invisible to see inside enclosed structures
- Clip depth slider: hide blocks beyond N cells from the camera — functions like an MRI depth cut, rotates with your view

### Saves & Portability
- Named save slots stored on-device (persistent storage)
- Export any build as a self-contained `.json` file — one file per design, no size limits
- Import from file — replaces the current grid
- Full undo/redo (Ctrl+Z / Ctrl+Y), up to 60 steps

### Interface
- Dark / Light theme (persisted)
- RGB axis color coding on X/Y/Z buttons and the orientation gizmo (toggleable to Mono)
- F1 or Settings → toggle on-screen hints
- Hotbar: 8 slots, manual pin or auto-fill from recently used blocks; 1–8 keys on keyboard
- All core actions have keyboard shortcuts: E erase, S select, P pan, I eyedrop, B paint, R rotate, X/Y/Z axis, Esc backs out one step at a time

---

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `E` | Erase mode |
| `S` | Select mode |
| `P` | Pan mode |
| `I` | Eyedropper |
| `B` | Paint mode |
| `R` | Rotate (on active axis) |
| `X` / `Y` / `Z` | Set rotation axis |
| `PageUp` / `PageDown` | Rotate forward / backward |
| `Home` / `End` | Set axis to X / Z |
| `1`–`8` | Hotbar slot select |
| `Ctrl+Z` | Undo |
| `Ctrl+Y` / `Ctrl+Shift+Z` | Redo |
| `Esc` | Back out one step |
| `F1` | Toggle hints |

---

## What's Coming

- Conveyor and airtightness network testing
- Export to `.sbc` blueprint (Space Engineers native format)
- Custom block definitions (mod support)
- Face attachability per block type

---

*GridSmith is part of the [Helios suite](https://github.com/phrasz/HELIOS) — a Space Engineers launcher and toolset.*
# SmithForge
