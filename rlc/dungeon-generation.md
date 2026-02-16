# Dungeon Generation

RLC supports multiple dungeon generation algorithms, all housed in the `lib/libdungeon/` shared static library. This library has zero SDL or Flecs dependencies -- it is pure algorithmic C, consumed by both RLC and the redbull editor via CMake `add_subdirectory()`. A unified `DungeonContext` abstraction provides polymorphic access to any dungeon type, so game systems never need to know which generator produced the current map.

## DungeonContext Abstraction

All game systems access the current dungeon through a `DungeonContext` struct. This provides a uniform interface regardless of whether the dungeon was procedurally generated (BSP, physics, or town) or hand-crafted (editor `.xp` import).

### Type Codes

| Type | Source | Config Value | Description |
|---|---|---|---|
| 0 | `dungeon.type = physics` | `physics` | Physics-based procedural generation |
| 1 | `dungeon.type = bsp` | `bsp` | BSP-based procedural generation (default) |
| 2 | `.xp` import / hot-reload | N/A (runtime) | Hand-crafted maps from redbull editor |
| 3 | `dungeon.type = town` | `town` | Town with buildings, roads, and NPC spawn points |

### Struct Definition

```c
typedef struct DungeonContext {
    int type;                    /* 0 = physics, 1 = bsp, 2 = loaded, 3 = town */
    DungeonBuilder *physics;     /* Physics dungeon (NULL if using BSP) */
    struct BSPBuilder *bsp;      /* BSP dungeon (NULL if using physics) */
    Tile *loaded_grid;           /* Static tile grid for loaded maps (type==2) */
    int loaded_width;
    int loaded_height;
    TownBuilder *town;           /* Town dungeon (NULL if not using) */
} DungeonContext;
```

Defined in `lib/libdungeon/include/dungeon_builder.h`.

### API Functions

| Function | Description |
|---|---|
| `dungeon_context_get_tile(ctx, x, y)` | Returns the `Tile` enum value at grid coordinates (x, y). Dispatches to the correct generator internally. |
| `dungeon_context_get_grid_width(ctx)` | Returns the dungeon width in tiles. |
| `dungeon_context_get_grid_height(ctx)` | Returns the dungeon height in tiles. |

### Tile Enum

```c
typedef enum { TILE_EMPTY, TILE_FLOOR, TILE_WALL } Tile;
```

### Usage Rules

- **Always use context functions.** Never call `dungeon_builder_get_tile()`, `bsp_builder_get_tile()`, or `town_builder_get_tile()` directly. The context handles dispatch.
- **Never cast to a specific dungeon type.** The context is the only safe access point.
- Turn systems get the context via `ecs_get_ctx(world)` which returns a `DungeonContext*`.
- Always check that the returned pointer is non-NULL before use.

### Integration Points

| File | Usage |
|---|---|
| `src/app/world.c` | Dungeon initialization based on `app.cfg` config |
| `src/xp_import.c` | Sets `type == 2` and populates `loaded_grid` when loading `.xp` files |
| `src/turn_systems.c` | All pathfinding and line-of-sight queries |
| `src/fov.c` | FOV system queries dungeon type from `RlcDungeonRef` singleton |
| `src/ui_panel.c` | Minimap rendering |

## BSP Generator (Default)

The BSP (Binary Space Partitioning) generator is the default dungeon algorithm, producing compact dungeons optimized for the 100x32 viewport with a 3:1 aspect ratio.

### Files

- `lib/libdungeon/include/dungeon_bsp.h` -- Public API and data structures
- `lib/libdungeon/src/dungeon_bsp.c` -- Implementation

### Generation Phases

| Phase | Enum | Description |
|---|---|---|
| **Partition** | `BSP_PHASE_PARTITION` | Recursively splits the grid into a binary tree of rectangular leaves |
| **Carve** | `BSP_PHASE_CARVE` | Creates rooms inside leaf nodes (random rectangles or prefab templates) |
| **Connect** | `BSP_PHASE_CONNECT` | Connects sibling leaves with L-shaped 1-tile-wide corridors |
| **Cleanup** | `BSP_PHASE_CLEANUP` | Generates wall tiles around floors, flood-fill prunes unreachable areas |
| **Complete** | `BSP_PHASE_COMPLETE` | Generation finished |

Generation typically completes in 20-30 steps, making it very fast.

### BSPSettings

```c
typedef struct {
    int grid_width;       /* Map width in tiles (default: 100) */
    int grid_height;      /* Map height in tiles (default: 32) */
    uint32_t seed;        /* Random seed (0 = time-based) */
    int min_room_size;    /* Minimum room dimension (default: 5) */
    int max_room_size;    /* Maximum room dimension (default: 12) */
    int max_splits;       /* BSP recursion depth (default: 6) */
    int room_padding;     /* Padding from leaf edge (default: 1) */
} BSPSettings;
```

Default settings are available via `bsp_settings_default()`.

### API

| Function | Description |
|---|---|
| `bsp_builder_create()` | Allocate a new BSPBuilder |
| `bsp_builder_destroy(builder)` | Free a BSPBuilder |
| `bsp_builder_init(builder, settings)` | Initialize/reset with settings |
| `bsp_builder_step(builder)` | Advance one generation step |
| `bsp_builder_is_complete(builder)` | Check if generation is done |
| `bsp_builder_get_phase(builder)` | Get current phase enum |
| `bsp_builder_get_tile(builder, x, y)` | Get tile at coordinates |
| `bsp_builder_get_floors(builder, &count)` | Get all floor positions |
| `bsp_builder_get_walls(builder, &count)` | Get all wall positions |
| `bsp_builder_get_grid_width(builder)` | Get grid width |
| `bsp_builder_get_grid_height(builder)` | Get grid height |
| `bsp_builder_get_rooms(builder, out, max)` | Get all room rectangles (for mob group placement) |
| `bsp_builder_get_room_count(builder)` | Get total room count |

### Grand Halls (Leaf Fusion)

Adjacent BSP leaf nodes have a 70% probability of being merged into a single large room ("Grand Hall"). This creates more varied room sizes and breaks the regularity of pure BSP partitioning.

### Cellular Automata Erosion

After corridors are connected, the BSP generator optionally applies cellular automata erosion to create organic, cave-like room edges.

**Algorithm** (runs for `erosion_iterations`, default 2):

1. **Erosion rule**: Floor tiles with fewer than `erosion_threshold` (default 4) floor neighbors become walls.
2. **Smoothing rule**: Wall tiles with `smoothing_threshold` or more (default 6) floor neighbors become floors.
3. **Result**: Rectangular rooms get rough, cave-like edges while preserving connectivity.

| Parameter | Default | Effect |
|---|---|---|
| `enable_erosion` | `true` | Enable/disable erosion pass |
| `erosion_iterations` | 2 | Number of CA iterations (more = more erosion) |
| `erosion_threshold` | 4 | Floor tiles with fewer neighbors erode (lower = more aggressive) |
| `smoothing_threshold` | 6 | Wall tiles with more neighbors smooth (higher = smoother) |

Each iteration typically removes 100-150 floor tiles on a 100x32 map.

### Prefab Room System

Hand-crafted room templates add architectural variety to procedurally generated dungeons.

| Template | Size | Description |
|---|---|---|
| Cross Shrine | varies | Cross-shaped room |
| Pillared Hall | 9x7 | Rectangular room with symmetrical pillar columns |
| Diamond | varies | Diamond-shaped room |
| L-Chamber | varies | L-shaped room |
| Treasury | varies | Small room with interior features |

**Configuration:**

| Parameter | Default | Description |
|---|---|---|
| `enable_prefabs` | `true` | Enable prefab room placement |
| `prefab_probability` | 0.3 | 30% chance per room to use a prefab template |

**How it works:**

1. During the CARVE phase, each BSP leaf has a `prefab_probability` chance to use a prefab instead of a random rectangle.
2. The system checks if any prefab fits within the leaf's bounds.
3. If a matching prefab is found, it is placed via `try_place_prefab()`.
4. If no prefab fits (or probability check fails), a standard random rectangular room is carved.

**Pattern format:**
- `.` = floor tile
- `#` = interior feature (pillar, altar, etc.)
- ` ` (space) = empty (no tile)

Example -- Pillared Hall (9x7):
```
.........
.#.....#.
.........
.#.....#.
.........
.#.....#.
.........
```

## Town Generator

The town generator creates outdoor village maps with a central plaza, road network, building lots, and NPC spawn points. It is designed for daylit outdoor environments and works with the [daylight mode](/rlc/fov-visibility#daylight-mode) rendering to display the full map without fog of war.

### Files

- `lib/libdungeon/include/town_gen.h` -- Public API and data structures
- `lib/libdungeon/src/town_gen.c` -- Implementation

### Generation Phases

| Phase | Enum | Description |
|---|---|---|
| **Init** | `TOWN_PHASE_INIT` | Seed PRNG, allocate grid, fill with floor |
| **Roads** | `TOWN_PHASE_ROADS` | Central plaza circle + cross-shaped road arteries to edges |
| **Lots** | `TOWN_PHASE_LOTS` | Place rectangular building lots along roads |
| **Buildings** | `TOWN_PHASE_BUILDINGS` | Carve building interiors with walls and doorways |
| **Furnish** | `TOWN_PHASE_FURNISH` | Add interior features, assign zone types, create spawn points |
| **Complete** | `TOWN_PHASE_COMPLETE` | Generation finished |

### TownSettings

```c
typedef struct {
    int grid_width, grid_height; /* default: 120x40 */
    uint32_t seed;               /* 0 = time-based */
    int building_count;          /* default: 12 */
    int road_width;              /* default: 2 */
    int plaza_size;              /* default: 4 (radius) */
    bool enable_walls;           /* default: false (no outer town walls) */
} TownSettings;
```

Default settings are available via `town_settings_default()`.

### Zone Types

Each building is assigned a zone type that determines what kind of NPC spawns there:

| Zone | Enum | Purpose |
|---|---|---|
| None | `ZONE_NONE` | Unassigned |
| Residential | `ZONE_RESIDENTIAL` | Homes for families |
| Market | `ZONE_MARKET` | Merchant shops |
| Inn | `ZONE_INN` | Innkeeper and travelers |
| Smithy | `ZONE_SMITHY` | Blacksmith workshop |
| Temple | `ZONE_TEMPLE` | Priest and worship |
| Barracks | `ZONE_BARRACKS` | Guard quarters |
| Plaza | `ZONE_PLAZA` | Central gathering area |

### API

| Function | Description |
|---|---|
| `town_builder_create()` | Allocate a new TownBuilder |
| `town_builder_destroy(tb)` | Free a TownBuilder |
| `town_builder_init(tb, settings)` | Initialize with settings |
| `town_builder_step(tb)` | Advance one generation phase |
| `town_builder_is_complete(tb)` | Check if generation is done |
| `town_builder_get_phase(tb)` | Get current phase |
| `town_builder_get_tile(tb, x, y)` | Get tile at coordinates |
| `town_builder_get_grid_width(tb)` | Grid width |
| `town_builder_get_grid_height(tb)` | Grid height |
| `town_builder_get_floors(tb, &count)` | All floor positions |
| `town_builder_get_walls(tb, &count)` | All wall positions |
| `town_builder_get_buildings(tb, &count)` | Building data (position, size, zone, door) |
| `town_builder_get_spawn_points(tb, &count)` | NPC spawn points (position, zone, building) |
| `town_builder_get_plaza_x(tb)` | Plaza center X coordinate |
| `town_builder_get_plaza_y(tb)` | Plaza center Y coordinate |

### Data Structures

```c
typedef struct {
    int x, y, w, h;         /* Building position and size */
    TownZoneType zone;       /* What type of building */
    int door_x, door_y;      /* Doorway position */
} TownBuilding;

typedef struct {
    int x, y;                /* Grid position */
    TownZoneType zone;       /* Zone type for NPC role assignment */
    int building_index;      /* Index into buildings array (-1 for plaza) */
} TownSpawnPoint;
```

### Grid Dimensions and Font Aspect Ratio

The default town grid (120x40) is specifically chosen to match the Hack font's aspect ratio on a 1920x1080 display:

```
cell_width = 1920 / 120 = 16.0 pixels
cell_height = 1080 / 40 = 27.0 pixels
cell_aspect = 16.0 / 27.0 = 0.593 (close to Hack's 0.585)
```

This prevents glyph stretching in the MSDF terminal renderer. See the [Rendering Pipeline](/rlc/rendering) page for details on the font aspect ratio constraint.

### DungeonContext Integration

The town generator is integrated into the `DungeonContext` abstraction as **type 3**. When `dungeon.type = town` is set in `app.cfg`:

1. `src/app/world.c` creates a `TownBuilder` and runs generation to completion
2. A `loaded_grid` is built from the town's floor/wall tiles (same as type 2)
3. The `DungeonContext` is set to `type = 3` with both the `town` pointer and `loaded_grid` populated
4. FOV, pathfinding, and AI systems access tiles through the standard `dungeon_context_get_tile()` interface
5. [Daylight mode](/rlc/fov-visibility#daylight-mode) is auto-enabled for type 3 dungeons

### NPC Integration

The town generator produces spawn points that are consumed by the [NPC System](/rlc/npc-system):

1. Each `TownSpawnPoint` has a zone type and optional building index
2. `rlc_spawn_town_npcs()` reads spawn points and creates NPC entities
3. NPC roles are assigned based on zone type (e.g., `ZONE_SMITHY` spawns a blacksmith)
4. NPCs receive home/work coordinates from the building they are assigned to
5. Family relationships are procedurally generated and linked to residential buildings

## Physics Generator (Legacy)

The physics-based generator creates organic dungeon layouts through simulated room separation, Delaunay triangulation, and minimum spanning tree corridor routing.

### Files

- `lib/libdungeon/include/dungeon_builder.h` -- Public API, data structures, and `DungeonContext`
- `lib/libdungeon/src/dungeon_builder.c` -- Implementation

### Generation Phases

| Phase | Enum | Description |
|---|---|---|
| **Physics** | `PHASE_PHYSICS` | Scatter overlapping rooms, simulate separation until no overlaps remain |
| **Graph** | `PHASE_GRAPH` | Delaunay triangulation of room centers, then extract MST for corridor routing |
| **Raster** | `PHASE_RASTER` | Rasterize rooms and MST corridors onto the tile grid |
| **Walkers** | `PHASE_WALKERS` | Random walk agents add organic connecting passages |
| **Automata** | `PHASE_AUTOMATA` | Cellular automata smoothing pass |
| **Complete** | `PHASE_COMPLETE` | Generation finished |

This generator is slower than BSP because the physics simulation must converge (all room overlaps resolved) before the graph phase can begin.

### GenSettings

```c
typedef struct {
    int room_count;         /* Number of rooms to generate (default: 150) */
    float spread_radius;    /* Initial scatter radius (default: 40.0) */
    int walker_count;       /* Random walk agents (default: 300) */
    int grid_width;         /* Map width (default: 200) */
    int grid_height;        /* Map height (default: 170) */
    int tile_w;             /* Tile pixel width (default: 4) */
    int tile_h;             /* Tile pixel height (default: 4) */
    uint32_t seed;          /* Random seed (0 = random) */
} GenSettings;
```

Default settings are available via `gen_settings_default()`.

### API

| Function | Description |
|---|---|
| `dungeon_builder_create()` | Allocate a new DungeonBuilder |
| `dungeon_builder_destroy(db)` | Free a DungeonBuilder |
| `dungeon_builder_init(db, settings)` | Initialize/reset with settings |
| `dungeon_builder_step(db)` | Advance one generation step |
| `dungeon_builder_is_complete(db)` | Check if generation is done |
| `dungeon_builder_get_phase(db)` | Get current phase enum |
| `dungeon_builder_get_tile(db, x, y)` | Get tile at coordinates |
| `dungeon_builder_get_rooms(db, &count)` | Get room data (RoomObj array) |
| `dungeon_builder_get_links(db, &count)` | Get graph edges |
| `dungeon_builder_get_walkers(db, &count)` | Get walker agent data |
| `dungeon_builder_get_floors(db, &count)` | Get all floor positions |
| `dungeon_builder_get_walls(db, &count)` | Get all wall positions |

### Key Characteristics

- **Organic layouts**: Rooms cluster naturally through physics separation, producing less regular layouts than BSP.
- **Delaunay/MST corridors**: Mathematically optimal corridor routing with some extra edges for loops.
- **Random walkers**: Additional organic passages connecting rooms.
- **Larger default grid**: 200x170 vs BSP's 100x32, producing more sprawling dungeons.

## Overland Generator

The overland generator produces outdoor terrain maps using cellular automata, multi-octave elevation, and feature overlays. It is the most complex generator in libdungeon.

### Files

- `lib/libdungeon/include/overland_gen.h` -- Public API and data structures
- `lib/libdungeon/src/overland_gen.c` -- Implementation

### Terrain Types

| Type | Enum | Glyph | Description |
|---|---|---|---|
| Deep Water | `TERRAIN_DEEP_WATER` | `\u2248` | Deep ocean, impassable |
| Shallow Water | `TERRAIN_SHALLOW_WATER` | `~` | Shallow water, impassable |
| Sand | `TERRAIN_SAND` | `\u2591` | Beach/desert band |
| Plains | `TERRAIN_PLAINS` | `\u00B7` | Open grassland |
| Forest | `TERRAIN_FOREST` | `\u2663` | Dense forest, blocks sight |
| Hills | `TERRAIN_HILLS` | `^` | Rolling hills |
| Mountains | `TERRAIN_MOUNTAINS` | `\u25B2` | Mountain range, impassable |
| Snow Peak | `TERRAIN_SNOW_PEAK` | `\u25B2` | Snow-capped peaks, impassable |
| Swamp | `TERRAIN_SWAMP` | -- | Wetland near water edges |
| Jungle | `TERRAIN_JUNGLE` | -- | Dense forest near water |
| Shrub | `TERRAIN_SHRUB` | -- | Forest edge vegetation |
| Village | `TERRAIN_VILLAGE` | -- | Settlement |
| Ruins | `TERRAIN_RUINS` | -- | Ancient structures |
| Road | `TERRAIN_ROAD` | -- | Paths connecting villages |
| Savanna | `TERRAIN_SAVANNA` | -- | Dry grassland |
| Desert | `TERRAIN_DESERT` | -- | Arid terrain |
| Tundra | `TERRAIN_TUNDRA` | -- | Cold barren terrain |

Each terrain type has a `TerrainAppearance` with Unicode codepoint and RGB foreground/background colors, accessed via `overland_get_appearance()`.

### Generation Phases

| Phase | Enum | Description |
|---|---|---|
| **Init** | `OVERLAND_PHASE_INIT` | Seed PRNG, allocate grids |
| **Elevation** | `OVERLAND_PHASE_ELEVATION` | Multi-octave value-smoothed CA or tectonic plate simulation |
| **Erosion** | `OVERLAND_PHASE_EROSION` | Hydraulic erosion (particle-based post-elevation refinement) |
| **Climate** | `OVERLAND_PHASE_CLIMATE` | Temperature + moisture simulation for Whittaker biome classification |
| **Classify** | `OVERLAND_PHASE_CLASSIFY` | Map elevation to terrain types via configurable thresholds |
| **Rivers** | `OVERLAND_PHASE_RIVERS` | Biased downhill random walk river carving |
| **Swamp** | `OVERLAND_PHASE_SWAMP` | Wetland generation around water edges |
| **Forest** | `OVERLAND_PHASE_FOREST` | Binary CA forest overlay on eligible terrain |
| **Villages** | `OVERLAND_PHASE_VILLAGES` | Settlement placement with distance constraints |
| **Roads** | `OVERLAND_PHASE_ROADS` | Path routing between villages |
| **Complete** | `OVERLAND_PHASE_COMPLETE` | Generation finished |

### Step-Based API

The overland generator supports both incremental and one-shot generation:

| Function | Description |
|---|---|
| `overland_create(settings)` | Create builder with settings |
| `overland_destroy(b)` | Free builder |
| `overland_init(b, settings)` | Re-initialize (reuses allocation if same size) |
| `overland_step(b)` | Advance one phase; returns `true` when complete |
| `overland_generate(b)` | Run all phases to completion |
| `overland_get_phase(b)` | Get current phase |
| `overland_is_complete(b)` | Check if done |
| `overland_get_terrain(b, x, y)` | Get terrain type at coordinates |
| `overland_get_elevation(b, x, y)` | Get raw elevation (0.0-1.0) at coordinates |
| `overland_get_terrain_grid(b)` | Direct pointer to terrain grid (row-major) |
| `overland_get_elevation_grid(b)` | Direct pointer to elevation grid |
| `overland_get_moisture_grid(b)` | Moisture grid (NULL if climate disabled) |
| `overland_get_temperature_grid(b)` | Temperature grid (NULL if climate disabled) |
| `overland_is_walkable(type)` | Check if terrain type is passable |
| `overland_blocks_sight(type)` | Check if terrain type blocks LOS |

### Elevation Generation (Multi-Octave CA)

Instead of Perlin/simplex noise, elevation is built from 3 octaves of value-smoothed random grids:

| Octave | Smooth Passes | Weight | Role |
|---|---|---|---|
| 1 (base) | 20 | 55% | Large-scale landforms |
| 2 (detail) | 6 | 30% | Medium features |
| 3 (noise) | 2 | 15% | Fine variation |

Each octave starts as a random float grid (PCG32 PRNG for deterministic seeds), then runs N iterations of 3x3 neighbor averaging. Fewer passes produce more noise; more passes produce smoother terrain. The octaves are combined and normalized to the 0.0-1.0 range.

**Island Mode**: When `island_mode` is enabled (default), a `smoothstep(t) = t*t*(3-2t)` falloff is applied from map edges, creating natural coastlines. The `edge_falloff` parameter controls how many cells from the edge before full falloff occurs.

### Terrain Classification

Normalized elevation is classified into terrain bands via configurable thresholds:

| Threshold | Default | Below = | Above = |
|---|---|---|---|
| `water_level` | 0.35 | Deep/shallow water (split at 82% of band) | -- |
| `sand_level` | 0.40 | -- | Sand (narrow beach band) |
| `plains_level` | 0.58 | Plains | -- |
| `hills_level` | 0.72 | -- | Hills (checked before Whittaker climate) |
| `mountain_level` | 0.85 | -- | Mountains; above = snow peaks |

### River Carving

Rivers are carved via biased downhill random walk:

1. Start at random cells above `hills_level` elevation.
2. Each step: sort 8 neighbors by elevation, pick from the lowest 3 (60% steepest descent, 40% random choice for natural meandering).
3. Carve `TERRAIN_SHALLOW_WATER` along the path.
4. Discard rivers shorter than `min_river_length` (default: 12 tiles).

### Forest Overlay

Binary cellular automata (B5/S4 rules) applied only on eligible terrain (plains/hills):

1. Initial random fill at `forest_density` (default: 0.48).
2. Each iteration: birth if 5+ forest neighbors, survive if 4+ forest neighbors.
3. Re-mask to eligible terrain after each pass (prevents forest spreading into water/mountains).
4. Default: 4 iterations.

### OverlandSettings

The overland generator has extensive configuration. Key parameters:

| Parameter | Default | Description |
|---|---|---|
| `width`, `height` | (caller-specified) | Map dimensions in tiles |
| `seed` | 0 (time-based) | Deterministic random seed |
| `smooth_passes` | 20 | Base octave CA iterations |
| `water_level` | 0.35 | Water threshold |
| `sand_level` | 0.40 | Sand threshold |
| `plains_level` | 0.58 | Plains ceiling |
| `hills_level` | 0.72 | Hills ceiling |
| `mountain_level` | 0.85 | Mountain threshold |
| `island_mode` | `true` | Edge falloff for coastlines |
| `edge_falloff` | 12.0 | Falloff distance in cells |
| `enable_rivers` | `true` | River generation |
| `river_count` | 5 | River placement attempts |
| `min_river_length` | 12 | Minimum river length |
| `enable_forest` | `true` | Forest overlay |
| `forest_density` | 0.48 | Initial forest fill ratio |
| `forest_smooth_passes` | 4 | Forest CA iterations |
| `enable_swamp` | `true` | Wetland generation |
| `enable_jungle` | `true` | Jungle near water |
| `enable_shrubs` | `true` | Shrub at forest edges |
| `enable_villages` | `true` | Settlement placement |
| `village_count` | 3 | Max village attempts |
| `enable_roads` | `true` | Road routing |
| `enable_tectonics` | `false` | Tectonic plate elevation (alternative to CA) |
| `plate_count` | 8 | Number of tectonic plates |
| `continent_count` | 3 | Distinct continents |
| `enable_erosion` | `true` | Hydraulic erosion |
| `erosion_drops` | 5000 | Erosion particle count |
| `enable_climate` | `true` | Temperature/moisture simulation |

### redbull Editor Integration

All three generators (BSP, physics, and overland) are accessible in the redbull editor via a unified floating parameter panel with a type selector:

- **Open**: Click "Overland", "BSP Dungeon", or "Physics Dungeon" in the left panel Generate section, or press `Ctrl+G`.
- **Close**: Click X, press ESC, or click outside the panel.
- **Type Selector**: Three radio-style buttons at the top of the panel switch between Overland, BSP, and Physics modes. The panel adapts its sliders, toggles, and generate function based on the selected type.
- **BSP Controls**: Width, Height, Min Room, Max Room, Splits, Padding (6 sliders). No toggle section.
- **Physics Controls**: Width, Height, Rooms, Spread, Walkers (5 sliders). No toggle section.
- **Overland Controls**: Width/Height sliders, seed randomizer, 8 feature toggles, 19 parameter sliders for all thresholds.
- **Canvas Resize**: All generators auto-resize the canvas. BSP and physics generators use compact 8x8 pixel cells with auto-fit zoom for optimal display. Overland uses 8x8 cells as well.
- **Generate**: Fills the canvas with the selected generator's output. BSP/physics map `TILE_FLOOR`/`TILE_WALL`/`TILE_EMPTY` to CP437 cells with colors from `tiles.csv`.
- **Workflow**: Select generator type, tweak parameters, generate, hand-edit in the editor, Ctrl+S to export to RLC for hot-reload.
- **CP437 round-trip**: Generators store tile data internally. For overland, `unicode_to_cp437()` converts terrain codepoints for the canvas. For BSP/physics, tiles map directly to CP437 glyphs (floor: `0xFA`, wall: `#`, empty: space). RLC's `.xp` importer converts back via `cp437_to_unicode[]`.

For full details on the generator panel UI, see [Redbull Generator Panel](/rlc/redbull/generator-panel).

## Configuration

Set the dungeon type in `assets/config/app.cfg`:

```
dungeon.type = bsp       # BSP generator (default, fast, compact)
dungeon.type = physics   # Physics generator (legacy, organic, slower)
dungeon.type = town      # Town generator (outdoor village with NPCs)
```

Type 2 (loaded) is set automatically at runtime when an `.xp` file is imported.

## Loaded Maps (Type 2)

When a map is loaded from a `.xp` file (via the live-editing pipeline or JSON load), the `DungeonContext` is set to type 2:

- `loaded_grid` is populated with a flat `Tile*` array built by querying all tile entities.
- Cells are marked as `TILE_FLOOR` or `TILE_WALL` based on entity tags.
- The FOV system, pathfinding, and AI all read this grid through the same `dungeon_context_get_tile()` interface.

For the full `.xp` import pipeline, see [RLC Project Overview](/rlc/home).

## Further Reading

- [RLC Project Overview](/rlc/home) -- Live editing pipeline, `.xp` import, mob markers
- [Architecture Overview](/rlc/architecture) -- DungeonContext usage patterns, ECS integration
- [Rendering Pipeline](/rlc/rendering) -- How dungeon data is rendered (fog of war, floor scatter)
- [NPC System](/rlc/npc-system) -- NPC spawning, AI, social simulation (town integration)
- [FOV & Visibility](/rlc/fov-visibility) -- Field of view, daylight mode for towns
