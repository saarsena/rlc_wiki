# Live Editing Pipeline

The rlc roguelike supports a hot-reload workflow with the **redbull** CP437 tile editor. Design maps in the editor, press Ctrl+S, and the running game instantly loads the new map. This transforms rlc from a pure procedural roguelike into a sandbox where hand-crafted levels coexist with procedural generation. The entire reload completes in a single frame with no loading screens.

---

## Overview

The live editing pipeline bridges two applications: the **redbull** tile editor (where you draw maps) and the **rlc** game (where you play them). The connection is a single file on disk, `live_edit.xp`, written by redbull and watched by rlc via Linux inotify. When the file changes, rlc tears down the current world state, parses the new map, and rebuilds everything from scratch in one frame.

This architecture means that procedural dungeons (BSP, physics) and hand-crafted maps share the same runtime systems: FOV, pathfinding, turn processing, and rendering all work identically regardless of how the map was created. The `DungeonContext` abstraction (type 2 for loaded maps) ensures polymorphic access to tile data.

**Key source files:**

| File | Purpose |
|------|---------|
| `src/xp_import.c` | RexPaint .xp file parser and map loader |
| `include/rlc_xp_import.h` | Public API for .xp import |
| `src/file_watcher.c` | inotify-based file change detection |
| `include/rlc_file_watcher.h` | Public API for file watcher |
| `src/map_serialization.c` | JSON map save/load via Flecs serialization |
| `include/rlc_map_serialization.h` | Public API for map serialization |

---

## Pipeline Flow

The hot-reload pipeline follows a linear path from editor export to in-game map replacement:

1. **redbull editor** exports visible layers when the user presses **Ctrl+S**
2. `export_to_xp()` writes the map to `../../rlc/cmake-build-debug/assets/maps/live_edit.xp` in RexPaint .xp format
3. **rlc**'s inotify file watcher (`src/file_watcher.c`) detects the `IN_CLOSE_WRITE` event
4. `rlc_xp_load_from_file()` replaces the current dungeon with the editor's map
5. Player respawns, FOV recomputes, camera snaps to new position -- all in one frame

The entire pipeline is automatic after the initial Ctrl+S. There is no manual reload step in rlc.

---

## RexPaint .xp Format

The .xp format is a gzip-compressed binary format originally designed for the RexPaint ASCII art editor. It supports multiple layers of colored character cells.

### Binary Structure

- **Compression**: Entire file is gzip-compressed
- **Version header**: 4 bytes (int32), file format version
- **Layer count**: 4 bytes (int32), number of layers in the file
- **Per-layer data**: Each layer contains:
  - Width (int32) + Height (int32) header
  - `width * height` cells in **column-major order** (x outer loop, y inner loop)

### Cell Format

Each cell is exactly 10 bytes:

| Offset | Size | Field | Description |
|--------|------|-------|-------------|
| 0 | 4 bytes | Glyph | CP437 character code (int32) |
| 4 | 1 byte | fg_r | Foreground red component |
| 5 | 1 byte | fg_g | Foreground green component |
| 6 | 1 byte | fg_b | Foreground blue component |
| 7 | 1 byte | bg_r | Background red component |
| 8 | 1 byte | bg_g | Background green component |
| 9 | 1 byte | bg_b | Background blue component |

### Transparency Convention

A cell is considered transparent (see-through) when `glyph == 32` (space) and `bg == (0, 0, 0)` (black background). This convention applies **only to layers 1 and above**. Layer 0 is the base layer and has no transparency -- every cell on layer 0 creates a real tile entity.

---

## Layer Convention

The .xp file uses a layered system where each layer serves a distinct purpose:

| Layer | Purpose | Description |
|-------|---------|-------------|
| 0 | Terrain | Floor/wall tiles (base layer, no transparency -- all cells become tiles) |
| 1 | Mob markers | Uppercase letters spawn monsters (R=Rat, G=Goblin, O=Orc, B=Bat, S=Skeleton) |
| 2+ | Terrain overrides | Override terrain cells (merged into layer 0 data) |

Layer 1 is special: it is **not** merged into the terrain. Instead, its cells are diverted to a separate `mob_markers` buffer during import. Only layers 0 and 2+ contribute to the final terrain `cells[]` array. See the [Data Formats](/rlc/data-formats) page for the full .xp binary specification.

---

## Special Characters

Certain characters in the editor have special meaning during import:

| Character | CP437 Code | Effect in Game |
|-----------|------------|----------------|
| `@` | 0x40 | **Player spawn marker** -- creates a floor tile at this position, places the player here |
| `#` | 0x23 | **Wall** -- blocks movement and line of sight |
| ` ` (space) | 0x20 | **Default floor** -- rendered as middle dot (0x00B7) with `tiles.csv` colors |
| Everything else | varies | **WYSIWYG floor** -- preserved exactly as drawn, with the editor's foreground and background colors |

---

## Tile Classification Logic

When the importer processes each cell, it classifies tiles in this priority order:

1. **Walls**: Characters `#` (0x23) or full block `\u2588` (0xDB) become wall tiles. They receive `Wall` and `BlocksLight` tags, blocking both movement and line of sight.

2. **Spawn marker**: The `@` character (0x40) becomes a floor tile (rendered as middle dot with standard floor colors). The importer records this position as the player spawn point.

3. **Default empty**: A space character (0x20) with black background becomes a standard floor tile. It uses the default floor appearance from `tiles.csv` (foreground: 102,102,102 gray; background: 54,58,83 blue-gray).

4. **Custom floor**: Any other character becomes a floor tile that preserves the editor's exact glyph and colors. This is the WYSIWYG behavior that makes hand-crafted maps look exactly as designed.

---

## CP437 to Unicode Conversion

The importer uses a 256-entry `cp437_to_unicode[]` lookup table to convert CP437 character codes from the .xp file into Unicode codepoints used internally by the game.

- **ASCII range** (0x20-0x7E): Identity-mapped. Standard printable ASCII characters have the same value in both CP437 and Unicode.
- **Extended range** (0x80-0xFF): Mapped to Unicode equivalents. This includes box-drawing characters, accented letters, mathematical symbols, and other CP437-specific glyphs.
- **Control range** (0x00-0x1F): Mapped to CP437-specific symbols (smiley faces, card suits, arrows, etc.) that differ from Unicode control characters.

The reverse mapping (`unicode_to_cp437()`) is used in the redbull editor when the overland generator stores Unicode codepoints internally but needs to write them to the CP437-based canvas.

---

## Import Cleanup Sequence

When a new map is loaded via `rlc_xp_load_from_file()`, the importer performs a complete teardown of all existing game state. This cleanup sequence runs in a specific order to avoid dangling references:

1. `ecs_remove_all(RlcVisible)` -- clear current visibility markers
2. `ecs_remove_all(RlcSeen)` -- clear exploration memory
3. `ecs_remove_all(MyTurn)` -- clear stale turn tags
4. `delete_tile_entities()` -- remove tile entities (entities with `GridPosition` + `Appearance` but no `RenderPosition`)
5. `delete_legacy_tiles()` -- remove old `Position`-based tiles from earlier code
6. `delete_monsters()` -- remove `Actor` entities
7. `delete_world_items()` -- remove `WorldItem` entities
8. Delete and recreate the player entity
9. Reset `TurnState` (clear action queues, reset round counter)

Missing any category in this cleanup leaves "ghost entities" from the old map. The cleanup chain in `rlc_xp_load_from_file()` is the authoritative reference for the correct order.

---

## WYSIWYG Rendering

The renderer's **floor scatter** feature normally replaces floor codepoints with decorative characters for visual variety. Random selections from `\u00B7`, `.`, `,`, and spaces create a natural-looking floor texture.

To preserve editor-designed glyphs, floor scatter uses a **sentinel codepoint** pattern:

- Codepoint `0x00B7` (middle dot) means **"decorate me"** -- the renderer replaces it with random decorative characters
- **Any other codepoint** means **"leave me alone"** -- the renderer preserves it exactly as-is

This means that when you draw a specific character in the redbull editor (say, a tilde `~` for water or a period `.` for dirt), it appears in the game exactly as you drew it. Only the default floor glyph (middle dot) gets the scatter treatment.

When creating floor tiles programmatically, use codepoint `0x00B7` for generic floors that should receive scatter decoration, and any other codepoint for intentionally designed tiles.

---

## File Watcher

The file watcher provides automatic hot-reload by monitoring the filesystem for changes to the live edit file.

### Implementation Details

- **Backend**: Linux **inotify** with `O_NONBLOCK` for non-blocking operation
- **Poll frequency**: `file_watcher_poll()` is called once per frame in the main game loop
- **Watch target**: `assets/maps/live_edit.xp`
- **Event filter**: `IN_CLOSE_WRITE` -- triggers only when a file write is fully complete (not on partial writes)
- **Callback**: On detection, calls `rlc_xp_load_from_file()` to reload the map

### Source Files

| File | Purpose |
|------|---------|
| `src/file_watcher.c` | inotify setup, poll loop, event dispatch |
| `include/rlc_file_watcher.h` | Public API: create, destroy, poll, set callback |

The non-blocking design ensures the file watcher never stalls the game loop. If no file change has occurred, `file_watcher_poll()` returns immediately with zero overhead.

---

## Map Serialization (JSON)

An alternative map persistence mechanism uses Flecs JSON serialization instead of the .xp binary format.

### API

| Function | Description |
|----------|-------------|
| `rlc_map_save_to_file()` | Queries all tile entities, serializes to JSON via `rlc_scene_export_json()` |
| `rlc_map_load_from_file()` | Deserializes JSON, rebuilds `loaded_grid`, sets DungeonContext type==2 |

### Hotkeys

| Key | Action |
|-----|--------|
| Ctrl+S | Save current map state to JSON |
| Ctrl+L | Load map from JSON file |

### Source Files

| File | Purpose |
|------|---------|
| `src/map_serialization.c` | App-specific save/load with post-load logic (dungeon grid, pathfinding, FOV, camera) |
| `include/rlc_map_serialization.h` | Public API |

The JSON serialization delegates the core serialize/deserialize operations to the [shared libecs library](/rlc/shared-libraries) (`rlc_scene_export_json` / `rlc_scene_import_json`) while keeping application-specific post-load logic (dungeon grid rebuild, pathfinding initialization, FOV recomputation, camera repositioning) in the rlc-specific `map_serialization.c`.

---

## Technical Details

### FOV After Map Load

FOV is **not** computed directly during the import process. This is a deliberate design decision:

- Calling `rlc_fov_compute()` during import would use `ecs_set` during query iteration
- This requires system-level deferred mode, which is not available during manual import code
- Direct FOV computation during import **corrupts ECS state**

Instead, the player entity is created with `needs_update = true` on its `RlcFOV` component. The `RlcFOVUpdate` system detects this flag and fires the FOV computation on the next `ecs_progress()` call, which runs within proper system context with deferred mode enabled.

### Terminal Renderer Reinitialization

When a loaded map has different dimensions than the current grid, the MSDF terminal renderer must be rebuilt:

- `rlc_app_render_reinit_terminal()` destroys the existing terminal renderer
- A new renderer is created sized to the new grid dimensions
- GPU data textures (glyph, color, light) are rebuilt at the new size
- All CP437 extended codepoints are re-registered in the glyph atlas

This ensures the rendering pipeline correctly handles maps of any size, whether they come from the editor or procedural generation.

### DungeonContext Type 2

Loaded maps use `DungeonContext` with `type == 2`, which stores map data differently from procedural dungeons:

| Context Type | Storage | Source |
|-------------|---------|--------|
| 0 (physics) | `DungeonBuilder*` pointer | Procedural physics generator |
| 1 (bsp) | `BSPBuilder*` pointer | Procedural BSP generator |
| 2 (loaded) | `loaded_grid` (flat `Tile*` array) | .xp import or JSON load |

The `loaded_grid` is built by querying all tile entities after import and marking each cell as `TILE_FLOOR` or `TILE_WALL`. This grid is then used by the [FOV system](/rlc/fov-and-visibility) (via `RlcDungeonRef` singleton) and pathfinding queries, identically to how procedural dungeons are accessed.

---

## Live Editing Workflow

Step-by-step guide for using the live editing pipeline:

1. **Open both applications**: Launch the **redbull** editor alongside the **rlc** game
2. **Draw terrain on layer 0**: Use `#` for walls, leave cells empty (space) for floors. Place `@` where you want the player to spawn.
3. **Optionally add mob markers on layer 1**: Switch to layer 1 in redbull and draw uppercase letters to place monsters:
   - `R` -- Rat
   - `G` -- Goblin
   - `O` -- Orc
   - `B` -- Bat
   - `S` -- Skeleton
4. **Export**: Press **Ctrl+S** in redbull. This writes the map to `assets/maps/live_edit.xp`.
5. **Automatic reload**: rlc detects the file change via inotify and hot-reloads the map instantly.
6. **Play**: The player appears at the `@` position. If no `@` marker was placed, the player spawns at the first available floor tile.

You can iterate freely: make changes in redbull, Ctrl+S, and the game updates immediately. There is no need to restart rlc.

---

## Common Pitfalls

### Import-Related Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| Ghost entities from old map | Incomplete cleanup sequence | Ensure all entity categories are deleted (see Import Cleanup Sequence above) |
| FOV corruption on load | Calling `rlc_fov_compute()` during import | Set `needs_update=true` instead; let `RlcFOVUpdate` system handle it |
| Missing floor under mob | Mob marker on layer 1 with no terrain on layer 0 | The importer auto-creates a default floor tile; verify layer 0 is populated |
| Editor glyphs replaced | Floor scatter overwriting custom characters | Only codepoint 0x00B7 receives scatter; use any other codepoint for intentional design |
| Layer 0 transparency ignored | Treating space+black as transparent on base layer | Layer 0 has no transparency; all cells become real tile entities |

### Editor Workflow Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| Map not reloading | inotify not watching correct path | Verify redbull exports to `../../rlc/cmake-build-debug/assets/maps/live_edit.xp` |
| Player spawns at wrong position | Multiple `@` markers or no `@` marker | Place exactly one `@` on layer 0; if none, player uses first floor tile |
| Mobs not appearing | Mob markers on wrong layer | Mob markers must be on layer 1 (not layer 0 or 2+) |
| Wrong monster type | Incorrect letter used | Use uppercase only: R (Rat), G (Goblin), O (Orc), B (Bat), S (Skeleton) |

---

## Related Pages

- [Redbull Editor Guide](/rlc/redbull/editor-guide) -- Detailed guide to the redbull tile editor
- [Data Formats](/rlc/data-formats) -- Complete specification of all data file formats including .xp
- [FOV & Visibility](/rlc/fov-and-visibility) -- How the FOV system interacts with loaded maps
- [Shared Libraries](/rlc/shared-libraries) -- libecs scene IO used by map serialization
