# Redbull Editor Guide

This guide covers every aspect of using the redbull CP437 tile editor, from basic canvas painting to multi-layer map design and live export to the [rlc roguelike](/rlc/home). Redbull is designed for rapid iteration: draw your map, press Ctrl+S, and see it running in the game within the same frame. For an architectural overview of the editor, see [Redbull Overview](/rlc/redbull/overview).

---

## Canvas

The default canvas is an **80x30 grid** of CP437 cells. Each cell stores three pieces of data:

| Field | Type | Description |
|---|---|---|
| `glyph` | u8 (0-255) | CP437 character index |
| `fg` | RGB (3 bytes) | Foreground color |
| `bg` | RGB (3 bytes) | Background color |

The CP437 glyph atlas renders each character at **8x16 pixels** natively, displayed at **16x24 pixels** on screen (2x horizontal, 1.5x vertical scaling). The canvas dimensions can be changed via the [overland generator panel](/rlc/redbull/generator-panel) (up to 512x512) or by importing an .xp file with different dimensions.

### Cell Rendering

Each cell is rendered as a colored glyph on a colored background:

- The **glyph** determines which CP437 character appears (e.g., `#` for walls, `@` for player spawn)
- The **foreground color** tints the glyph itself
- The **background color** fills the cell behind the glyph

### Transparency Convention

A cell is considered **transparent** when its glyph is space (0x20) and its background is black (0,0,0). Transparent cells on upper layers allow lower layers to show through. Layer 0 (the base layer) has no transparency; all cells on layer 0 are opaque regardless of their glyph and color values.

---

## Paint Tools

Redbull provides six paint tools, each selectable via a single keypress:

| Hotkey | Tool | Description |
|---|---|---|
| **P** | Brush | Paint individual cells with the current glyph and colors. Click and drag to paint a freehand stroke. Each cell touched during the stroke is recorded as a single undo action. |
| **L** | Line | Click to set the start point, drag to preview, release to draw a straight line. Uses Bresenham's line algorithm for pixel-perfect straight lines at any angle. |
| **R** | Rectangle | Click to set one corner, drag to set the opposite corner, release to draw a rectangular outline. Only the border cells are painted; the interior is left unchanged. |
| **F** | Fill | Flood fill starting from the clicked cell. Fills all contiguous cells that share the same glyph and colors as the target cell. Uses a standard 4-directional flood fill algorithm. |
| **I** | Picker | Click any cell on the canvas to sample its glyph, foreground color, and background color as the current brush settings. Useful for matching existing tiles without manual color entry. |
| **S** | Select | Click and drag to define a rectangular selection region. Selected regions can be copied and pasted. |

### Mouse Controls

| Button | Action |
|---|---|
| **Left-click** | Apply the current tool (paint, fill, start line/rect, pick, select) |
| **Right-click** | Quick color picker: samples the clicked cell's glyph and colors (equivalent to the Picker tool but available from any tool) |
| **Click + Drag** | Continuous painting (Brush), line/rect preview (Line/Rectangle), region definition (Select) |

---

## Layer System

Redbull supports multiple layers for organizing map content. Layers compose from bottom (layer 0) to top, with transparency allowing lower layers to show through.

### Layer Operations

| Action | Shortcut | Description |
|---|---|---|
| Switch to layer N | **Ctrl+1** through **Ctrl+9** | Activates layer N for painting. All paint operations apply to the active layer. |
| New layer | **Ctrl+N** | Creates a new empty layer above the current highest layer. All cells initialized to transparent (space + black bg). |
| Delete layer | **Ctrl+Delete** | Removes the currently active layer. Layer 0 cannot be deleted. |

### Layer Composition

Layers are composited top-down for display and export:

1. Start with the topmost layer
2. For each cell position, use the topmost non-transparent cell
3. A cell is transparent if `glyph == 0x20 (space)` AND `bg == (0,0,0) (black)`
4. Layer 0 is the base: all cells are opaque regardless of content

### Layer Convention for rlc

When designing maps for [rlc hot-reload](/rlc/live-editing), follow this layer convention:

| Layer | Purpose | Contents |
|---|---|---|
| **0** | Terrain | Floor tiles (space or custom glyphs), wall tiles (`#`), player spawn (`@`) |
| **1** | Mob markers | Uppercase letters that spawn monsters: R (Rat), G (Goblin), O (Orc), B (Bat), S (Skeleton) |
| **2+** | Terrain overrides | Additional terrain details that merge into the base layer |

Layer 1 is special: rlc's .xp importer diverts it to a separate mob marker buffer rather than merging it into the terrain. Only layers 0 and 2+ contribute to the final terrain grid.

---

## Glyph Palette

The left panel displays the full **CP437 character set** (256 characters) in a grid layout. Click any glyph to select it as the current painting character.

The palette includes:

- **Control characters** (0x00-0x1F): Smiley faces, card suits, arrows, geometric shapes
- **Standard ASCII** (0x20-0x7E): Letters, numbers, punctuation
- **Extended characters** (0x7F-0xFF): Box-drawing characters, accented letters, Greek letters, mathematical symbols, block elements

### Common Glyphs for Map Design

| Glyph | CP437 | Typical Use |
|---|---|---|
| `#` | 0x23 | Walls |
| `.` | 0x2E | Detailed floors |
| `@` | 0x40 | Player spawn marker |
| `+` | 0x2B | Doors |
| `~` | 0x7E | Water |
| `^` | 0x5E | Hills / traps |
| `*` | 0x2A | Items / decorations |
| `=` | 0x3D | Bridges |
| (space) | 0x20 | Default floor (rendered as middle dot in rlc) |

When in TTF atlas mode (after loading a custom font), the palette displays characters from `assets/glyphs.txt` instead of the bitmap CP437 atlas. The glyph map translates between CP437 codes and TTF atlas positions automatically.

---

## Color System

### CGA 16-Color Palette

A quick-access palette provides the classic 16 CGA colors for rapid color selection:

| Index | Color | RGB |
|---|---|---|
| 0 | Black | (0, 0, 0) |
| 1 | Dark Blue | (0, 0, 170) |
| 2 | Dark Green | (0, 170, 0) |
| 3 | Dark Cyan | (0, 170, 170) |
| 4 | Dark Red | (170, 0, 0) |
| 5 | Dark Magenta | (170, 0, 170) |
| 6 | Brown | (170, 85, 0) |
| 7 | Light Gray | (170, 170, 170) |
| 8 | Dark Gray | (85, 85, 85) |
| 9 | Blue | (85, 85, 255) |
| 10 | Green | (85, 255, 85) |
| 11 | Cyan | (85, 255, 255) |
| 12 | Red | (255, 85, 85) |
| 13 | Magenta | (255, 85, 255) |
| 14 | Yellow | (255, 255, 85) |
| 15 | White | (255, 255, 255) |

### RGB Mixer

For precise color control, an RGB mixer allows setting exact red, green, and blue values (0-255 each) for both foreground and background independently.

### Brush Preview

The UI displays a live preview of the current brush state: the selected glyph rendered with the current foreground color on the current background color. This preview updates immediately when any brush parameter changes.

---

## Viewport Controls

The viewport can be scrolled and zoomed to navigate large canvases:

| Control | Action |
|---|---|
| **Arrow keys** | Scroll the viewport in the corresponding direction |
| **+ key** | Zoom in (increase cell display size) |
| **- key** | Zoom out (decrease cell display size) |

Scrolling and zoom are essential when working with canvases larger than the window (e.g., overland maps generated at 200x150 or larger).

---

## Keyboard Shortcuts

### File Operations

| Shortcut | Action |
|---|---|
| **Ctrl+S** | Export to .xp file (triggers rlc hot-reload) |
| **Ctrl+O** | Open / load an existing .xp file |
| **Ctrl+E** | Export canvas as PNG image |
| **Ctrl+A** | Export canvas as ANSI terminal-compatible colored text |
| **Ctrl+T** | Export canvas as plain TXT (glyphs only, no color) |

### Edit Operations

| Shortcut | Action |
|---|---|
| **Ctrl+Z** | Undo last paint action |
| **Ctrl+Y** | Redo last undone action |

### Layer Management

| Shortcut | Action |
|---|---|
| **Ctrl+N** | Create new layer |
| **Ctrl+Delete** | Delete current layer |
| **Ctrl+1** through **Ctrl+9** | Switch to layer N |

### Tool Selection

| Shortcut | Tool |
|---|---|
| **P** | Brush (paint) |
| **L** | Line |
| **R** | Rectangle |
| **F** | Fill (flood fill) |
| **I** | Picker (eyedropper) |
| **S** | Select |

### View and Effects

| Shortcut | Action |
|---|---|
| **Arrow keys** | Scroll viewport |
| **+** / **-** | Zoom in / out |
| **Ctrl+P** | Toggle CRT post-processing (barrel distortion, scanlines, chromatic aberration, vignette) |
| **Ctrl+Space** | Toggle simulation snapshot (save/restore canvas state) |

### Generation

| Shortcut | Action |
|---|---|
| **Ctrl+G** | Open / close the [generator panel](/rlc/redbull/generator-panel) (overland terrain, BSP dungeon, or physics dungeon) |

---

## Export Formats

### RexPaint .xp (Primary Format)

The default export format and the one used for rlc hot-reload. The .xp format is a gzip-compressed binary containing:

- 4-byte version header
- Layer count
- Per-layer: width, height, then cells in **column-major order** (x outer loop, y inner loop)
- Per-cell: 4 bytes for glyph (CP437 index) + 3 bytes foreground RGB + 3 bytes background RGB

**Export path**: `../../rlc/cmake-build-debug/assets/maps/live_edit.xp`

This path is relative to the redbull build directory and targets the rlc assets folder directly. When rlc's inotify file watcher detects the write, it triggers an automatic map reload.

### PNG

Renders the canvas to a pixel image at the current display resolution. Each cell is rendered as its glyph with foreground/background colors. Useful for sharing map designs or documentation.

### ANSI

Exports the canvas as ANSI escape code-formatted text compatible with terminal emulators. Foreground and background colors are encoded using ANSI color sequences. Useful for previewing maps in a terminal.

### TXT

Plain text export containing only the glyph characters, one row per line. No color information is preserved. Useful for ASCII art extraction or text-based documentation.

---

## TTF Font Loading

Redbull supports loading custom TrueType fonts to replace the default bitmap CP437 atlas:

1. Use the UI file picker to select a `.ttf` font file
2. The editor renders each character listed in `assets/glyphs.txt` using the TTF font
3. A new glyph atlas texture is generated from the rendered characters
4. The `GlyphMap` is updated to map CP437 codes to TTF atlas slot positions

### assets/glyphs.txt

This file defines which UTF-8 characters are included in the TTF atlas and their order. Each line contains characters that map to sequential atlas slots. The glyph map bridges the gap between CP437 cell codes and the TTF atlas positions.

### Known Issue

After loading a TTF font, some paint tools may render wrong glyphs due to a CP437 index mismatch between bitmap and TTF modes. The `GlyphMap` translation handles most cases, but edge cases exist where the tool preview shows the bitmap glyph rather than the TTF-rendered equivalent.

---

## Undo/Redo System

The editor maintains a **256-depth ring buffer** of undo history. Each entry is a `HistoryAction` containing an array of `CellDelta` records.

### CellDelta Structure

Each delta records a single cell change:

| Field | Description |
|---|---|
| `layer` | Which layer was modified |
| `x` | Cell X position |
| `y` | Cell Y position |
| `old_cell` | Complete cell state before the change (glyph + fg + bg) |
| `new_cell` | Complete cell state after the change |

### Action Lifecycle

1. **`history_begin_action()`** — Called before a paint operation starts (e.g., mouse down)
2. **Cell modifications** — Each cell change is recorded as a `CellDelta`
3. **Per-cell deduplication** — If the same cell is modified multiple times within one action (e.g., dragging the brush back and forth over the same cell), only the first `old_cell` and last `new_cell` are kept
4. **`history_end_action()`** — Called when the operation ends (e.g., mouse up). The action is pushed onto the ring buffer.

### Supported Operations

All paint tools are wrapped with begin/end action calls:

- Brush strokes (all cells in a single drag)
- Line drawing
- Rectangle drawing
- Flood fill
- Layer clear

### Undo/Redo Behavior

- **Undo (Ctrl+Z)**: Restores all cells in the current action to their `old_cell` states. Moves the action to the redo stack.
- **Redo (Ctrl+Y)**: Re-applies all `new_cell` states. Moves the action back to the undo stack.
- **History overflow**: When the 256-entry ring buffer is full, the oldest action is discarded to make room for the new one.
- **Redo invalidation**: Any new paint operation after an undo clears the redo stack (standard behavior).

---

## Live Editing Workflow

The primary workflow for redbull is designing maps that hot-reload into the running rlc game. For full details on the pipeline architecture, see [Live Editing Pipeline](/rlc/live-editing).

### Step-by-Step

1. **Launch both applications**: Open redbull and rlc side by side
2. **Design terrain on layer 0**:
   - Draw walls with `#` (creates impassable, light-blocking tiles)
   - Leave cells empty (space) for default floors (rendered as middle dots in rlc)
   - Use custom glyphs for decorative floors (preserved as-is in rlc via WYSIWYG rendering)
   - Place exactly one `@` character to mark the player spawn point
3. **Place mob markers on layer 1** (optional):
   - Switch to layer 1 with Ctrl+2 (layers are 0-indexed internally but 1-indexed in shortcuts)
   - Draw uppercase letters to spawn monsters:

   | Letter | Monster |
   |---|---|
   | **R** | Rat |
   | **G** | Goblin |
   | **O** | Orc |
   | **B** | Bat |
   | **S** | Skeleton |

   - Floor tiles are auto-created under mob markers if layer 0 is empty at that position
4. **Export with Ctrl+S**: Writes the .xp file to rlc's assets/maps directory
5. **Observe in rlc**: The game's inotify watcher detects the file change and reloads the map. The player appears at the `@` position, mobs spawn at their marker positions, and FOV/pathfinding reinitialize automatically.
6. **Iterate**: Make changes in redbull, Ctrl+S again, see results instantly in rlc

### Tips for Effective Editing

- **Always place an `@`**: Without a spawn marker, rlc places the player at the first floor tile found, which may not be where you intend.
- **Test pathfinding**: Ensure all walkable areas are connected. Isolated rooms without corridors will trap monsters.
- **Use layer 2+ for overlays**: If you want to add decorative elements on top of terrain without interfering with mob markers on layer 1.
- **Canvas resize**: Use the [generator panel](/rlc/redbull/generator-panel) to create canvases at the right dimensions for overland maps or dungeons. Dungeon generators use compact 8x8 pixel cells with auto-fit zoom for optimal display.

---

## See Also

- [Redbull Overview](/rlc/redbull/overview) — Architecture, tech stack, and project structure
- [Redbull Generator Panel](/rlc/redbull/generator-panel) — Multi-generator panel: overland terrain, BSP dungeon, physics dungeon
- [Live Editing Pipeline](/rlc/live-editing) — How .xp exports hot-reload into rlc
- [Data Formats](/rlc/data-formats) — .xp file format, CP437 encoding, CSV data specifications
- [Overland Terrain Generation](/rlc/overland-generation) — Algorithm details for the terrain generator
