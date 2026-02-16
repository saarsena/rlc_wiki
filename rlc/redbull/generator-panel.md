# Redbull Generator Panel

The generator panel is a unified floating UI within the [redbull editor](/rlc/redbull/overview) that provides access to all three procedural generators from `libdungeon`: **overland terrain**, **BSP dungeons**, and **physics dungeons**. A type selector at the top of the panel switches between generators, and the panel dynamically adapts its sliders, toggles, and generate function based on the selected type. Generated content is placed directly on the editor canvas, where it can be hand-edited and then exported to rlc for [hot-reload](/rlc/live-editing).

---

## Opening and Closing

| Action | Method |
|---|---|
| **Open (Overland)** | Click "Overland" in the left panel Generate section |
| **Open (BSP)** | Click "BSP Dungeon" in the left panel Generate section |
| **Open (Physics)** | Click "Physics Dungeon" in the left panel Generate section |
| **Open (last used)** | Press **Ctrl+G** |
| **Close** | Click the X button on the panel title bar |
| **Close** | Press **ESC** |
| **Close** | Click outside the panel area |

Clicking a specific generator button in the left panel opens the panel directly in that generator mode. Pressing Ctrl+G opens the panel with whichever generator type was last used.

---

## Panel Layout

The generator panel is a **220px fixed-width** right-side floating panel organized into the following sections from top to bottom:

1. **Title bar** showing the active generator name (e.g., "Overland Generator", "BSP Dungeon Generator", "Physics Dungeon Generator") with a close (X) button
2. **Type selector** — three radio-style buttons in a row: **Overland** | **BSP** | **Physics**. The selected type is highlighted. Clicking a type switches the panel's controls.
3. **Seed display** showing the current random seed value, with a "Random" button that re-seeds using the current system time
4. **Feature toggles section** (Overland only) — labeled checkboxes for enabling/disabling major generation features. Hidden for BSP and Physics modes.
5. **Parameter sliders section** — labeled sliders dynamically populated based on the selected generator type
6. **Generate button** at the bottom that triggers generation with the current settings

All controls update the active generator's settings struct in real time. Changes take effect on the next "Generate" click; they do not trigger automatic regeneration.

---

## Generator Types

### Overland Terrain

The default generator. Produces outdoor terrain maps using multi-octave cellular automata elevation, threshold terrain classification, river carving, forest overlay, and optional features like tectonics, erosion, climate, villages, and roads. For full algorithm details, see [Overland Terrain Generation](/rlc/overland-generation).

### BSP Dungeon

Binary Space Partitioning dungeon generator. Recursively subdivides space into rooms connected by corridors. Produces compact, well-connected dungeon layouts ideal for indoor exploration. For algorithm details, see [Dungeon Generation — BSP Generator](/rlc/dungeon-generation).

### Physics Dungeon

Physics-based dungeon generator. Scatters overlapping rooms, simulates separation physics until rooms no longer overlap, then connects them via Delaunay triangulation and minimum spanning tree corridors. Produces organic, naturally-clustered layouts. For algorithm details, see [Dungeon Generation — Physics Generator](/rlc/dungeon-generation).

---

## Type Selector

The type selector appears as three buttons in a horizontal row below the title bar:

| Button | Generator | Settings Struct |
|---|---|---|
| **Overland** | Overland terrain (CA/tectonic elevation, biomes) | `OverlandSettings` |
| **BSP** | BSP dungeon (partition, carve, connect) | `BSPSettings` |
| **Physics** | Physics dungeon (scatter, separate, graph) | `GenSettings` |

The selected button receives a bright highlight color. Switching types:
- Lazy-initializes the new type's settings if this is the first time selecting it
- Preserves settings for previously-used types (switching back restores your last configuration)
- Adapts the panel: title, toggles visibility, slider set, and generate function all change

---

## Feature Toggles (Overland Only)

The toggle section is only displayed when the Overland generator is selected. BSP and Physics generators have no toggles.

Eight toggles control which overland generation features are active:

| Toggle | Setting Field | Default | Description |
|---|---|---|---|
| **Island** | `island_mode` | true | Applies a smoothstep edge falloff from map borders, creating natural coastlines with water surrounding a central landmass. The falloff distance is controlled by the "Falloff" slider. |
| **Rivers** | `enable_rivers` | true | Enables biased downhill random walk river carving from high-elevation cells. Rivers start above the hills elevation threshold and flow toward water. Controlled by "Rivers" and "Riv. Len" sliders. |
| **Forest** | `enable_forest` | true | Enables binary cellular automata (B5/S4 rules) forest overlay on eligible terrain (plains and hills only). Controlled by "Forest" and "For. CA" sliders. |
| **Swamp** | `enable_swamp` | true | Generates wetland terrain around water edges where elevation is near the water level threshold. Controlled by the "Swamp" slider for spread radius. |
| **Villages** | `enable_villages` | true | Places point-of-interest markers on suitable terrain. When enabled, also generates roads connecting villages. Controlled by "Villages" and "Vil.Dist" sliders. |
| **Tectonic** | `enable_tectonics` | false | Replaces the standard multi-octave cellular automata elevation generation with a Voronoi plate tectonic simulation. Produces more geologically realistic landforms. See the Tectonic vs CA Mode section below. |
| **Erosion** | `enable_erosion` | true | Applies particle-based hydraulic erosion to the elevation map after initial generation. Simulates water flow carving valleys and depositing sediment. Controlled by the "Erosion" slider. |
| **Climate** | `enable_climate` | true | Computes temperature and moisture grids after elevation, then uses Whittaker biome classification rules for terrain assignment. See the Climate Effects section below. |

### Toggle Interactions

Some toggles affect the behavior of other features:

- **Villages** implicitly enables road generation between placed villages
- **Tectonic** changes the meaning of the "Smooth", "Plates", and "Contin." sliders
- **Climate** overrides pure elevation-band terrain classification with biome-aware rules
- **Forest** density is modulated by local moisture when **Climate** is enabled

---

## Parameter Sliders

The slider section adapts based on the selected generator type. Each slider has a label, min/max bounds, and an integer or float value type.

### Overland Sliders (19 sliders)

| # | Label | Min | Max | Default | Setting Field | Description |
|---|---|---|---|---|---|---|
| 0 | **Width** | 20 | 512 | varies | Canvas width | Width of the generated terrain grid. Defaults to the current canvas width. |
| 1 | **Height** | 20 | 512 | varies | Canvas height | Height of the generated terrain grid. Defaults to the current canvas height. |
| 2 | **Smooth** | 5 | 40 | 20 | `smooth_passes` | Number of 3x3 neighbor averaging iterations for the base elevation octave. More passes produce smoother, larger landforms. |
| 3 | **Water** | 0.0 | 1.0 | 0.38 | `water_level` | Elevation threshold below which terrain is classified as water. |
| 4 | **Sand** | 0.0 | 1.0 | 0.40 | `sand_level` | Elevation threshold for the narrow beach/desert band between water and plains. |
| 5 | **Plains** | 0.0 | 1.0 | 0.55 | `plains_level` | Upper elevation threshold for grassland terrain. |
| 6 | **Hills** | 0.0 | 1.0 | ~0.67-0.80 | `hills_level` | Elevation threshold for rolling hills terrain. Size-adaptive default. |
| 7 | **Mountain** | 0.0 | 1.0 | ~0.72-0.80 | `mountain_level` | Elevation threshold for mountain terrain. Size-adaptive default. |
| 8 | **Falloff** | 1.0 | 60.0 | 22% of min dim | `edge_falloff` | Distance in cells from map edges for island mode smoothstep falloff. |
| 9 | **Rivers** | 0 | 20 | 3 | `river_count` | Number of river sources to attempt. |
| 10 | **Riv. Len** | 3 | 50 | 12 | `min_river_length` | Minimum length in cells for a river to be kept. |
| 11 | **Forest** | 0.0 | 1.0 | 0.48 | `forest_density` | Initial random fill probability for the forest cellular automata. |
| 12 | **For. CA** | 1 | 8 | 4 | `forest_smooth_passes` | Number of cellular automata iterations for forest generation. |
| 13 | **Swamp** | 0.0 | 1.0 | 0.40 | `swamp_spread` | Controls how far swamp terrain extends from water edges. |
| 14 | **Villages** | 0 | 10 | 3 | `village_count` | Number of village POIs to place. |
| 15 | **Vil.Dist** | 5 | 50 | 20 | `min_village_distance` | Minimum distance in cells between village POIs. |
| 16 | **Plates** | 3 | 20 | 8 | `plate_count` | Number of tectonic plates (only active when Tectonic toggle is enabled). |
| 17 | **Erosion** | 100 | 20000 | 5000 | `erosion_drops` | Number of simulated water droplets for hydraulic erosion. |
| 18 | **Contin.** | 0 | 8 | 3 | `continent_count` | Number of distinct continents when Tectonic mode is active. |

### BSP Dungeon Sliders (6 sliders)

| # | Label | Min | Max | Default | Setting Field | Description |
|---|---|---|---|---|---|---|
| 0 | **Width** | 20 | 300 | 100 | `grid_width` | Width of the dungeon grid in tiles. |
| 1 | **Height** | 10 | 200 | 32 | `grid_height` | Height of the dungeon grid in tiles. |
| 2 | **Min Room** | 3 | 15 | 5 | `min_room_size` | Minimum dimension for generated rooms. Smaller values allow tiny closets; larger values ensure spacious rooms. |
| 3 | **Max Room** | 5 | 30 | 12 | `max_room_size` | Maximum dimension for generated rooms. Controls how large individual rooms can grow. |
| 4 | **Splits** | 2 | 12 | 6 | `max_splits` | BSP recursion depth. More splits create more, smaller rooms. Fewer splits create fewer, larger spaces. |
| 5 | **Padding** | 0 | 4 | 1 | `room_padding` | Padding between rooms and their BSP leaf edges. Higher values create more corridor space between rooms. |

### Physics Dungeon Sliders (5 sliders)

| # | Label | Min | Max | Default | Setting Field | Description |
|---|---|---|---|---|---|---|
| 0 | **Width** | 50 | 400 | 200 | `grid_width` | Width of the dungeon grid in tiles. Physics dungeons are typically larger than BSP. |
| 1 | **Height** | 30 | 300 | 170 | `grid_height` | Height of the dungeon grid in tiles. |
| 2 | **Rooms** | 10 | 500 | 150 | `room_count` | Number of rooms to scatter. More rooms create denser, more complex dungeons. |
| 3 | **Spread** | 10.0 | 100.0 | 40.0 | `spread_radius` | Initial scatter radius for room placement. Larger values spread rooms further apart before physics separation. |
| 4 | **Walkers** | 10 | 1000 | 300 | `walker_count` | Number of random walk agents that carve organic connecting passages after the main corridors are placed. |

---

## Generate Workflow

Clicking the "Generate" button executes a workflow that depends on the selected generator type.

### Common Steps (All Generators)

1. **Read parameters**: All slider values (and toggle states for overland) are read from the panel UI.
2. **Canvas resize**: If the Width or Height sliders differ from the current canvas dimensions, the canvas is automatically recreated:
   - All existing canvas entities are deleted
   - A new canvas is created at the generator's dimensions
   - A single layer ("Layer 0") is created
   - **Cell size**: All generators use **8x8 pixel** square cells (compact display optimized for map overview)
   - **Auto-fit zoom**: Zoom is automatically calculated to fill the available viewport area
3. **Generation**: The selected generator runs through all its phases to completion.
4. **Canvas population**: Each generated tile is converted to a canvas cell with appropriate glyph and colors.
5. **Status message**: Displayed in the editor status bar (e.g., "Overland generated").

### Overland Generation

The overland generator runs through its phases (INIT, ELEVATION, CLASSIFY, RIVERS, FOREST, COMPLETE). Each terrain cell is converted:
- `overland_get_terrain(gen, x, y)` retrieves the terrain type
- The terrain type's `TerrainAppearance` provides a Unicode codepoint and RGB colors
- `unicode_to_cp437()` converts the codepoint to a CP437 index for canvas storage
- The cell's foreground and background colors are set from the terrain appearance

### BSP Dungeon Generation

The BSP generator runs through PARTITION, CARVE, CONNECT, CLEANUP, COMPLETE. The tile grid is mapped to canvas cells:

| Tile | CP437 Glyph | FG Color (RGB) | BG Color (RGB) | Description |
|---|---|---|---|---|
| `TILE_FLOOR` | `0xFA` (middle dot) | 102, 102, 102 | 54, 58, 83 | Walkable floor (blue-gray background) |
| `TILE_WALL` | `0x23` (#) | 139, 116, 88 | 40, 26, 13 | Wall (brown tones) |
| `TILE_EMPTY` | `0x20` (space) | 0, 0, 0 | 0, 0, 0 | Empty/void (black) |

These colors match the game's `tiles.csv` definitions, so the editor preview looks identical to in-game rendering.

### Physics Dungeon Generation

The physics generator runs through PHYSICS, GRAPH, RASTER, WALKERS, AUTOMATA, COMPLETE. Uses the same tile-to-cell color mapping as BSP (floor, wall, empty).

**Note**: Physics generation is slower than BSP because it requires the physics simulation to converge (all room overlaps must be resolved). On larger room counts (300+), generation may take a noticeable fraction of a second.

---

## Canvas Resize Behavior

When any generator's Width/Height parameters differ from the current canvas:

| Property | Behavior |
|---|---|
| Cell width | Set to **8px** (compact square cells) |
| Cell height | Set to **8px** (compact square cells) |
| Zoom level | **Auto-fit** calculated to fill viewport |
| Existing canvas data | Deleted entirely |
| Layer count | Reset to 1 (Layer 0 only) |
| Viewport position | Reset to origin |

This is a destructive operation: all existing canvas content is lost. If you need to preserve your current work, export it first (Ctrl+S or Ctrl+E) before generating at a different size.

The 8x8 pixel cell size (compared to the default 16x24 text-editing cells) provides a compact map overview where dungeon and terrain layouts are clearly visible without excessive spacing between tiles.

---

## Post-Generation Editing

After generation, the content exists as ordinary canvas cells. You have full access to all [editor tools](/rlc/redbull/editor-guide):

- **Hand-edit terrain/dungeons**: Use the brush tool to modify individual cells, add custom rooms, carve passages, or place decorative elements
- **Add decorative details**: Draw custom glyphs with specific colors for points of interest, landmarks, or dungeon entrances
- **Place mob markers**: Switch to layer 1 and draw uppercase letters (R, G, O, B, S) to spawn monsters at specific locations in rlc
- **Place player spawn**: Draw `@` on layer 0 to mark where the player appears in rlc
- **Export to rlc**: Press Ctrl+S to write the .xp file and trigger hot-reload

This workflow bridges procedural and hand-crafted content: generate a base layout, then refine it with manual edits before sending it to the game.

### Typical Dungeon-to-Game Workflow

1. Open the generator panel (Ctrl+G)
2. Select **BSP** or **Physics** from the type selector
3. Set desired dungeon dimensions (e.g., 100x32 for BSP, 200x170 for physics)
4. Tweak room parameters (min/max room size, splits, etc.)
5. Click "Generate"
6. Hand-edit: add secret rooms, traps, treasure alcoves, or architectural details
7. Place `@` for player spawn on a floor tile
8. Optionally add mob markers on layer 1 (R, G, O, B, S)
9. Ctrl+S to export and play in rlc

### Typical Overland-to-Game Workflow

1. Open the generator panel (Ctrl+G)
2. Select **Overland** from the type selector (or it may already be selected)
3. Set desired map dimensions (e.g., 150x100 for a medium overland map)
4. Enable/disable features (Island, Rivers, Forest, etc.)
5. Tweak terrain thresholds to taste
6. Click "Generate"
7. Hand-edit: add dungeon entrances, roads, towns, or special features
8. Place `@` for player spawn on a plains or sand tile
9. Optionally add mob markers on layer 1
10. Ctrl+S to export and play in rlc

---

## Tectonic vs CA Mode (Overland Only)

The overland generator supports two fundamentally different elevation generation algorithms, controlled by the **Tectonic** toggle:

### Standard CA Mode (Tectonic OFF)

The default mode uses multi-octave value-smoothed cellular automata:

- Three octaves of random float grids are independently smoothed
- Octave 1 (base): 20 smooth passes, 55% weight -- large continental features
- Octave 2 (detail): 6 smooth passes, 30% weight -- medium terrain variation
- Octave 3 (noise): 2 smooth passes, 15% weight -- fine detail
- Octaves are combined and normalized to 0.0-1.0

**Advantages**: Fast, simple parameter control, produces organic-looking terrain.

**Key sliders**: "Smooth" controls the base octave's pass count. Higher values create smoother, more gradual terrain; lower values produce rougher, more fractured landscapes.

### Tectonic Mode (Tectonic ON)

When enabled, elevation generation uses a Voronoi plate tectonic simulation:

- Random seed points define plate boundaries via Voronoi tessellation
- Each plate is assigned a type (continental or oceanic) and a drift direction
- Convergent plate boundaries (plates moving toward each other) produce mountain ranges
- Divergent boundaries produce rift valleys
- The "Contin." slider controls how many plates are designated as continental (forming distinct landmasses)

**Advantages**: Produces more geologically realistic terrain with natural mountain chains along plate boundaries, realistic continental shapes, and rift valleys.

**Key sliders**:
- "Plates" controls the number of tectonic plates (more plates create more complex boundaries)
- "Contin." controls the number of continents (0 reverts to legacy random assignment)

**Trade-off**: Slower than CA mode, especially on large maps. The Voronoi computation and plate simulation add overhead.

---

## Climate Effects (Overland Only)

When the **Climate** toggle is enabled, terrain classification goes beyond pure elevation bands:

### Temperature and Moisture

After elevation generation, the climate system computes two additional grids:

- **Temperature**: Based on latitude (distance from map center in Y) and elevation. Higher elevation and higher latitude produce colder temperatures.
- **Moisture**: Based on proximity to water and prevailing wind simulation. Coastal areas and downwind slopes receive more moisture.

### Whittaker Biome Classification

Instead of classifying terrain purely by elevation thresholds, the climate system uses a simplified Whittaker diagram:

| Temperature | Low Moisture | Medium Moisture | High Moisture |
|---|---|---|---|
| **Hot** | Desert (sand) | Savanna (plains) | Tropical forest |
| **Warm** | Grassland (plains) | Temperate forest | Dense forest |
| **Cool** | Steppe (plains) | Boreal forest | Taiga |
| **Cold** | Tundra | Snow plains | Ice |

### Effects on Other Features

- **Forest density** is modulated by local moisture: wetter areas support denser forests, drier areas have sparse or no tree cover
- **River placement** is influenced by moisture patterns: rivers are more likely to form in high-moisture regions
- **Terrain colors** may shift based on biome type (e.g., tropical forest uses different greens than boreal forest)

### When Climate Is Disabled

With the Climate toggle off, terrain classification uses pure elevation-band thresholds:

- Below `water_level` -- water (deep/shallow)
- `water_level` to `sand_level` -- sand
- `sand_level` to `plains_level` -- plains
- `plains_level` to `hills_level` -- hills
- `hills_level` to `mountain_level` -- mountains
- Above `mountain_level` -- snow peaks

This is simpler and faster but produces less varied biome distribution.

---

## Terrain and Tile Reference

### Overland Terrain Types

| Terrain | Glyph | Unicode | Description |
|---|---|---|---|
| Deep Water | `APPROX EQUAL` | U+2248 | Deep ocean, impassable |
| Shallow Water | `~` | U+007E | Shallow water, impassable |
| Sand | `LIGHT SHADE` | U+2591 | Beach or desert band |
| Plains | `MIDDLE DOT` | U+00B7 | Open grassland |
| Forest | `CLUB SUIT` | U+2663 | Dense forest, blocks sight |
| Hills | `^` | U+005E | Rolling hills |
| Mountains | `BLACK UP TRIANGLE` | U+25B2 | Mountain range, impassable |
| Snow Peak | `BLACK UP TRIANGLE` | U+25B2 | Snow-capped peak, impassable (white coloring) |

Each terrain type has a `TerrainAppearance` struct with Unicode codepoint + RGB foreground/background colors.

### Dungeon Tile Types (BSP and Physics)

| Tile | CP437 | Hex | FG (RGB) | BG (RGB) | Description |
|---|---|---|---|---|---|
| Floor | Middle dot | `0xFA` | 102, 102, 102 | 54, 58, 83 | Walkable floor tile |
| Wall | `#` | `0x23` | 139, 116, 88 | 40, 26, 13 | Impassable wall |
| Empty | Space | `0x20` | 0, 0, 0 | 0, 0, 0 | Void / unused space |

These colors are sourced from rlc's `assets/data/tiles.csv` to ensure the editor preview matches in-game appearance.

### CP437 Round-Trip

The editor stores all cell data as CP437 indices. The conversion chain:

- **Overland**: Generator Unicode codepoint -> `unicode_to_cp437()` -> canvas CP437 -> `.xp` export -> rlc `cp437_to_unicode[]` -> game rendering
- **Dungeon**: Generator `Tile` enum -> direct CP437 mapping (floor=0xFA, wall=0x23, empty=0x20) -> canvas -> `.xp` export -> rlc import

This round-trip preserves terrain and tile identity through the export/import pipeline.

---

## Performance Considerations

Generation time depends on the generator type, map size, and enabled features:

| Generator | Typical Time | Notes |
|---|---|---|
| BSP (100x32) | Nearly instantaneous | 20-30 steps, very fast |
| BSP (300x200) | Sub-second | Scales linearly with area |
| Physics (200x170, 150 rooms) | ~0.5-2 seconds | Physics simulation must converge |
| Physics (400x300, 500 rooms) | Several seconds | Large room counts slow convergence |
| Overland CA (80x30) | Nearly instantaneous | Base CA is very fast |
| Overland CA (300x200) | Sub-second | Scales with area |
| Overland Tectonic (300x200) | Noticeable delay | Voronoi computation overhead |
| Overland + Erosion (10000+ drops) | Additional delay | Scales with drop count |

The editor remains responsive during generation; all operations are synchronous but typically fast enough to feel immediate.

---

## See Also

- [Dungeon Generation](/rlc/dungeon-generation) -- BSP and physics generator algorithms, DungeonContext abstraction
- [Overland Terrain Generation](/rlc/overland-generation) -- Detailed algorithm documentation for the overland generator
- [Redbull Editor Guide](/rlc/redbull/editor-guide) -- Complete guide to editor tools, shortcuts, and workflows
- [Redbull Overview](/rlc/redbull/overview) -- Architecture and tech stack overview
- [Live Editing Pipeline](/rlc/live-editing) -- How exported .xp files hot-reload into rlc
