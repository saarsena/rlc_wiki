# Shared Libraries Reference

The rlc project uses a modular library architecture where core functionality is extracted into shared static libraries under the `lib/` directory. Each library has clearly defined dependencies (or none at all) and is consumed by both the rlc game and the redbull editor via CMake `add_subdirectory` with PUBLIC include propagation. This design ensures that procedural generators, mob data, ECS components, and rendering code are shared without duplication.

---

## Library Overview

| Library | Location | Dependencies | Purpose |
|---------|----------|-------------|---------|
| **libdungeon** | `lib/libdungeon/` | None (pure C) | Procedural generators: BSP, physics, overland |
| **libmobs** | `lib/libmobs/` | None (pure C11) | Mob data layer: CSV parsers, struct definitions, lookups |
| **libecs** | `lib/libecs/` | flecs + libmobs | Shared Flecs ECS types, tags, prefabs, scene IO |
| **libtilemap** | `lib/libtilemap/` | SDL3 GPU | GPU tilemap rendering |
| **libui** | `lib/libui/` | SDL3 + SDL3_ttf | Unified UI: text cache, per-size fonts, Clay renderer |

All libraries are built as static libraries and linked into consumers at compile time. The CMake pattern is consistent across all of them:

```cmake
add_subdirectory(lib/libdungeon)
target_link_libraries(my_target PRIVATE dungeon)
```

PUBLIC include propagation means consumers automatically get the library's header search paths without additional `target_include_directories` calls.

---

## libdungeon -- Procedural Generators

### Overview

- **Location**: `lib/libdungeon/`
- **Dependencies**: None. Pure algorithmic C with zero SDL or Flecs dependencies.
- **Consumed by**: Both rlc and redbull via CMake `add_subdirectory`
- **Contains**: BSP dungeon generator, physics-based dungeon generator, overland terrain generator, and the polymorphic `DungeonContext` abstraction

All three generators follow a step-based API pattern: create a builder, initialize it with settings, then either call `step()` repeatedly for incremental generation or call a one-shot generate function.

### Source Files

| File | Purpose |
|------|---------|
| `lib/libdungeon/include/dungeon_bsp.h` | BSP generator public API |
| `lib/libdungeon/src/dungeon_bsp.c` | BSP generator implementation |
| `lib/libdungeon/include/dungeon_builder.h` | Physics generator + DungeonContext abstraction |
| `lib/libdungeon/src/dungeon_builder.c` | Physics generator implementation |
| `lib/libdungeon/include/overland_gen.h` | Overland terrain generator public API |
| `lib/libdungeon/src/overland_gen.c` | Overland terrain generator implementation |
| `lib/libdungeon/CMakeLists.txt` | Static library build target |

---

### BSP Generator API (dungeon_bsp.h)

The BSP (Binary Space Partitioning) generator creates dungeons by recursively subdividing space into rooms, then connecting them with corridors.

#### Key Types

```c
typedef struct BSPSettings {
    int width, height;
    int min_leaf_size, max_leaf_size;
    int min_room_size;
    int room_padding;
    float split_ratio_min, split_ratio_max;
    uint32_t seed;
    // Fusion settings
    float fusion_probability;
    int max_fused_width, max_fused_height;
    // Erosion settings
    bool enable_erosion;
    int erosion_iterations;
    int erosion_threshold;
    int smoothing_threshold;
    // Prefab settings
    bool enable_prefabs;
    float prefab_probability;
} BSPSettings;

typedef enum BSPPhase {
    BSP_PHASE_PARTITION,
    BSP_PHASE_FUSE,
    BSP_PHASE_CARVE,
    BSP_PHASE_CONNECT,
    BSP_PHASE_EROSION,
    BSP_PHASE_CLEANUP,
    BSP_PHASE_COMPLETE
} BSPPhase;

typedef struct BSPNode { /* Binary tree node with bounds */ } BSPNode;
typedef struct BSPRoom { int x, y, w, h; } BSPRoom;
```

#### Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `bsp_settings_default` | `BSPSettings bsp_settings_default(void)` | Returns default settings struct |
| `bsp_builder_create` | `BSPBuilder* bsp_builder_create(void)` | Allocate a new BSP builder |
| `bsp_builder_destroy` | `void bsp_builder_destroy(BSPBuilder*)` | Free builder and all resources |
| `bsp_builder_init` | `void bsp_builder_init(BSPBuilder*, BSPSettings)` | Initialize with settings, prepare for generation |
| `bsp_builder_step` | `void bsp_builder_step(BSPBuilder*)` | Advance generation by one step |
| `bsp_builder_is_complete` | `bool bsp_builder_is_complete(BSPBuilder*)` | Check if generation is finished |
| `bsp_builder_get_phase` | `BSPPhase bsp_builder_get_phase(BSPBuilder*)` | Get current generation phase |
| `bsp_builder_get_floors` | `int bsp_builder_get_floors(BSPBuilder*)` | Count of floor tiles |
| `bsp_builder_get_walls` | `int bsp_builder_get_walls(BSPBuilder*)` | Count of wall tiles |
| `bsp_builder_get_tile` | `int bsp_builder_get_tile(BSPBuilder*, int x, int y)` | Get tile type at position |
| `bsp_builder_get_rooms` | `const BSPRoom* bsp_builder_get_rooms(BSPBuilder*)` | Get array of carved rooms |
| `bsp_builder_get_room_count` | `int bsp_builder_get_room_count(BSPBuilder*)` | Number of rooms |
| `bsp_builder_get_grid_width` | `int bsp_builder_get_grid_width(BSPBuilder*)` | Grid width |
| `bsp_builder_get_grid_height` | `int bsp_builder_get_grid_height(BSPBuilder*)` | Grid height |

For detailed information on BSP generation phases and algorithms, see [Dungeon Generation](/rlc/dungeon-generation).

---

### Physics Generator API (dungeon_builder.h)

The physics-based generator creates dungeons by simulating room separation physics, then connecting rooms via Delaunay triangulation and minimum spanning tree corridors.

#### Key Types

```c
typedef struct GenSettings {
    int num_cells, grid_width, grid_height;
    float mean_size, std_dev;
    int room_threshold;
    int num_walkers, walker_steps;
    int automata_iterations, automata_threshold;
    uint32_t seed;
} GenSettings;

typedef enum DungeonPhase {
    PHASE_PHYSICS,
    PHASE_GRAPH,
    PHASE_RASTER,
    PHASE_WALKERS,
    PHASE_AUTOMATA,
    PHASE_COMPLETE
} DungeonPhase;

typedef struct RoomObj { float x, y, w, h; int id; bool is_room; } RoomObj;
typedef struct Link { int a, b; } Link;
typedef struct WalkerAgent { int x, y; int steps_remaining; } WalkerAgent;
typedef struct Point { int x, y; } Point;
```

#### DungeonContext (Polymorphic Access)

The `DungeonContext` struct provides unified access to any dungeon type:

```c
typedef struct DungeonContext {
    int type;                    /* 0=physics, 1=bsp, 2=loaded (editor/xp) */
    DungeonBuilder *physics;     /* Physics dungeon (NULL if not using) */
    BSPBuilder *bsp;             /* BSP dungeon (NULL if not using) */
    int *loaded_grid;            /* For type==2: Tile array from .xp import */
    int loaded_width, loaded_height;
} DungeonContext;
```

| Context Type | Source | Description |
|-------------|--------|-------------|
| 0 | `dungeon.type = physics` | Physics-based procedural generation |
| 1 | `dungeon.type = bsp` | BSP-based procedural generation (default) |
| 2 | .xp import / hot-reload | Hand-crafted maps from redbull editor |

#### Context Functions

| Function | Description |
|----------|-------------|
| `dungeon_context_get_tile(ctx, x, y)` | Get tile type at position (works for any dungeon type) |
| `dungeon_context_get_grid_width(ctx)` | Get grid width |
| `dungeon_context_get_grid_height(ctx)` | Get grid height |

Always use context functions instead of directly calling `dungeon_builder_get_tile()` or `bsp_builder_get_tile()`. The context provides the polymorphism needed for all three dungeon types to work interchangeably.

#### Physics Builder Functions

| Function | Description |
|----------|-------------|
| `dungeon_builder_create()` | Allocate a new physics builder |
| `dungeon_builder_destroy(builder)` | Free builder and resources |
| `dungeon_builder_init(builder, settings)` | Initialize with settings |
| `dungeon_builder_step(builder)` | Advance one generation step |
| `dungeon_builder_is_complete(builder)` | Check if generation finished |
| `dungeon_builder_get_phase(builder)` | Get current phase |
| `dungeon_builder_get_rooms(builder, &count)` | Get room array and count |
| `dungeon_builder_get_links(builder, &count)` | Get connection links |
| `dungeon_builder_get_walkers(builder, &count)` | Get walker agents |
| `dungeon_builder_get_floors(builder)` | Floor tile count |
| `dungeon_builder_get_walls(builder)` | Wall tile count |
| `dungeon_builder_get_tile(builder, x, y)` | Tile type at position |
| `dungeon_builder_get_grid_width(builder)` | Grid width |
| `dungeon_builder_get_grid_height(builder)` | Grid height |

---

### Overland Generator API (overland_gen.h)

The overland generator creates outdoor terrain maps using multi-octave cellular automata for elevation, threshold-based terrain classification, river carving, and forest overlay.

#### Terrain Types

```c
typedef enum TerrainType {
    TERRAIN_DEEP_WATER,      /* Glyph: 0x2248 (approx equal) */
    TERRAIN_SHALLOW_WATER,   /* Glyph: 0x007E (tilde) */
    TERRAIN_SAND,            /* Glyph: 0x2591 (light shade) */
    TERRAIN_PLAINS,          /* Glyph: 0x00B7 (middle dot) */
    TERRAIN_FOREST,          /* Glyph: 0x2663 (club suit) */
    TERRAIN_HILLS,           /* Glyph: 0x005E (caret) */
    TERRAIN_MOUNTAINS,       /* Glyph: 0x25B2 (triangle up) */
    TERRAIN_SNOW_PEAK        /* Glyph: 0x25B2 (triangle up) */
} TerrainType;
```

#### TerrainAppearance

```c
typedef struct TerrainAppearance {
    unsigned int codepoint;
    uint8_t fg_r, fg_g, fg_b;
    uint8_t bg_r, bg_g, bg_b;
} TerrainAppearance;
```

#### OverlandSettings

```c
typedef struct OverlandSettings {
    int width, height;
    uint32_t seed;              /* 0 = time-based */
    int smooth_passes;          /* Base octave iterations (default: 20) */
    float water_level;          /* default: 0.38 */
    float sand_level;           /* default: 0.40 */
    float plains_level;         /* default: 0.55 */
    float hills_level;          /* default: 0.65 */
    float mountain_level;       /* default: 0.78 */
    bool island_mode;           /* default: true */
    float edge_falloff;         /* default: 12% of min(w,h) */
    bool enable_rivers;         /* default: true */
    int river_count;            /* default: 3 */
    int min_river_length;       /* default: 12 */
    bool enable_forest;         /* default: true */
    float forest_density;       /* default: 0.48 */
    int forest_smooth_passes;   /* default: 4 */
} OverlandSettings;
```

#### Generation Phases

```c
typedef enum OverlandPhase {
    OVERLAND_PHASE_INIT,
    OVERLAND_PHASE_ELEVATION,
    OVERLAND_PHASE_CLASSIFY,
    OVERLAND_PHASE_RIVERS,
    OVERLAND_PHASE_FOREST,
    OVERLAND_PHASE_COMPLETE
    /* ... additional internal phases */
} OverlandPhase;
```

#### Functions

| Function | Description |
|----------|-------------|
| `overland_create()` | Allocate a new overland generator |
| `overland_destroy(gen)` | Free generator and resources |
| `overland_init(gen, settings)` | Initialize with settings |
| `overland_step(gen)` | Advance one phase |
| `overland_generate(gen)` | Run all phases to completion |
| `overland_get_phase(gen)` | Get current phase |
| `overland_is_complete(gen)` | Check if generation finished |
| `overland_get_terrain(gen, x, y)` | Get terrain type at position |
| `overland_get_elevation(gen, x, y)` | Get elevation value (0.0-1.0) at position |
| `overland_get_terrain_grid(gen)` | Get full terrain type grid |
| `overland_get_elevation_grid(gen)` | Get full elevation grid |
| `overland_get_moisture_grid(gen)` | Get moisture data grid |
| `overland_get_temperature_grid(gen)` | Get temperature data grid |
| `overland_is_walkable(type)` | Check if terrain type is passable |
| `overland_blocks_sight(type)` | Check if terrain type blocks line of sight |
| `overland_get_appearance(type)` | Get visual appearance for terrain type |
| `overland_terrain_name(type)` | Get human-readable terrain name string |
| `overland_default_settings()` | Get default settings struct |

For detailed information on overland generation algorithms, see [Overland Generation](/rlc/overland-generation).

---

## libmobs -- Mob Data Layer

### Overview

- **Location**: `lib/libmobs/`
- **Dependencies**: None. Pure C11 with only standard library headers.
- **Consumed by**: rlc (for gameplay), redbull (for editor mob placement previews), and libecs (linked PUBLIC)
- **Contains**: Monster type data structures, CSV parser for `monsters.csv`, mob group data structures, CSV parser for `mob_groups.csv`, lookup functions

This library provides the raw data layer for all monster-related information. It does **not** contain any ECS or spawning logic -- those remain in rlc-specific code (`src/monster_spawner.c`, `src/mob_groups.c`).

### Source Files

| File | Purpose |
|------|---------|
| `lib/libmobs/include/mob_database.h` | Monster type structs and database API |
| `lib/libmobs/src/mob_database.c` | CSV parser and lookup implementation |
| `lib/libmobs/include/mob_groups.h` | Mob group structs and database API |
| `lib/libmobs/src/mob_groups.c` | CSV parser, grouping, bounding box computation |
| `lib/libmobs/CMakeLists.txt` | Static library build target |

---

### Monster Database API (mob_database.h)

#### MonsterTypeData Struct

```c
typedef struct MonsterTypeData {
    int id;
    char name[64];
    char internal_name[32];
    unsigned int codepoint;
    int fg_r, fg_g, fg_b;
    int bg_r, bg_g, bg_b;
    int max_hp;
    int attack;
    int defense;
    int speed;
    char ai_type[32];
    int perception_range;
    int flee_threshold;
    char description[128];
    unsigned int editor_glyph;
} MonsterTypeData;
```

#### MonsterDatabase Struct

```c
typedef struct MonsterDatabase {
    MonsterTypeData monsters[MAX_MONSTER_TYPES]; /* MAX: 256 */
    int count;
} MonsterDatabase;
```

#### Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `mob_database_load` | `bool mob_database_load(MonsterDatabase* db, const char* csv_path)` | Parse monsters.csv into database |
| `mob_database_find_by_id` | `const MonsterTypeData* mob_database_find_by_id(const MonsterDatabase* db, int id)` | Lookup by numeric ID |
| `mob_database_find_by_name` | `const MonsterTypeData* mob_database_find_by_name(const MonsterDatabase* db, const char* internal_name)` | Lookup by internal name string |
| `mob_database_find_by_editor_glyph` | `const MonsterTypeData* mob_database_find_by_editor_glyph(const MonsterDatabase* db, unsigned int glyph)` | Lookup by editor placement glyph |
| `mob_database_free` | `void mob_database_free(MonsterDatabase* db)` | Free database resources |

#### Limits

| Constant | Value | Description |
|----------|-------|-------------|
| `MAX_MONSTER_TYPES` | 256 | Maximum monster types in database |

---

### Mob Groups API (mob_groups.h)

#### Structs

```c
typedef struct MobGroupMember {
    char monster_name[32];  /* Matches internal_name from monsters.csv */
    int dx, dy;             /* Offset from anchor point (0,0) */
} MobGroupMember;

typedef struct MobGroupDef {
    int group_id;
    char group_name[64];
    MobGroupMember members[MAX_GROUP_MEMBERS]; /* MAX: 16 */
    int member_count;
    int width, height;      /* Auto-computed bounding box */
} MobGroupDef;

typedef struct MobGroupDatabase {
    MobGroupDef groups[MAX_MOB_GROUPS]; /* MAX: 64 */
    int count;
} MobGroupDatabase;
```

#### Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `mob_groups_load` | `bool mob_groups_load(MobGroupDatabase* db, const char* csv_path)` | Parse mob_groups.csv, group rows by ID, compute bounding boxes |
| `mob_groups_find_by_name` | `const MobGroupDef* mob_groups_find_by_name(const MobGroupDatabase* db, const char* name)` | Lookup by group name |
| `mob_groups_find_by_id` | `const MobGroupDef* mob_groups_find_by_id(const MobGroupDatabase* db, int id)` | Lookup by group ID |
| `mob_groups_free` | `void mob_groups_free(MobGroupDatabase* db)` | Free database resources |

#### Limits

| Constant | Value | Description |
|----------|-------|-------------|
| `MAX_MOB_GROUPS` | 64 | Maximum mob groups in database |
| `MAX_GROUP_MEMBERS` | 16 | Maximum members per group |

The bounding box (`width`, `height`) is auto-computed during CSV parsing by scanning all member `dx,dy` offsets. This is used by the BSP room integration to verify a group fits within a room before placement.

---

## libecs -- Shared Flecs Component Module

### Overview

- **Location**: `lib/libecs/`
- **Dependencies**: `flecs::flecs_static` and `libmobs` (both linked PUBLIC -- consumers get both transitively)
- **Consumed by**: Both rlc and redbull
- **Contains**: Unified ECS types, tile tags, monster prefab creation, JSON scene IO, Flecs script loading

libecs is the shared ECS foundation that ensures both rlc and redbull use identical component definitions. This is critical for data exchange (e.g., JSON scene files) and for the [live editing pipeline](/rlc/live-editing).

### Source Files

| File | Purpose |
|------|---------|
| `lib/libecs/include/rlc_shared.h` | Shared types, tags, module registration |
| `lib/libecs/src/rlc_shared.c` | Type registration + Flecs reflection metadata |
| `lib/libecs/include/rlc_prefabs.h` | Monster prefab creation API |
| `lib/libecs/src/rlc_prefabs.c` | Prefab creation from MonsterDatabase |
| `lib/libecs/include/rlc_scene_io.h` | JSON scene export/import API |
| `lib/libecs/src/rlc_scene_io.c` | Flecs JSON serialization implementation |
| `lib/libecs/include/rlc_script.h` | Flecs script loading API |
| `lib/libecs/src/rlc_script.c` | .flecs file loading implementation |
| `lib/libecs/CMakeLists.txt` | Static library, PUBLIC links flecs + mobs |

---

### Shared Types (rlc_shared.h)

#### Core Components

```c
typedef struct RlcColor {
    uint8_t r, g, b, a;
} RlcColor;

typedef struct Appearance {
    uint32_t codepoint;
    RlcColor fg_color;
    RlcColor bg_color;
    float fog_brightness;
} Appearance;

typedef struct GridPosition {
    int32_t x, y;
} GridPosition;

typedef struct Name {
    char str[64];
} Name;

typedef struct Health {
    int32_t current, max;
} Health;
```

`RlcColor` replaces `SDL_Color` in component definitions. It is ABI-compatible with `SDL_Color`, allowing zero-cost casts between the two types. This eliminates the SDL dependency from the shared library.

#### Tile Tags

Tags are zero-size components used to categorize entities:

| Tag | Purpose |
|-----|---------|
| `Floor` | Marks floor tiles (walkable terrain) |
| `Wall` | Marks wall tiles (blocks movement and sight) |
| `Walkable` | Entity can be moved through |
| `BlocksLight` | Tile blocks line of sight for FOV |
| `Interactable` | Entity can be interacted with |

#### Module Registration

```c
void RlcSharedImport(ecs_world_t *world);
```

This function registers all shared types and tags with the Flecs world, including reflection metadata needed for JSON serialization. It must be called before any shared components are used. Both rlc and redbull call this during initialization.

---

### Prefabs (rlc_prefabs.h)

The prefab system creates Flecs prefab entities from the MonsterDatabase CSV data. Prefabs act as templates that new monster instances can inherit from.

#### Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `rlc_prefabs_register_monsters` | `void rlc_prefabs_register_monsters(ecs_world_t* world, const MonsterDatabase* db)` | Create named `EcsPrefab` entities from database |
| `rlc_prefab_find_monster` | `ecs_entity_t rlc_prefab_find_monster(ecs_world_t* world, const char* internal_name)` | Look up prefab by name via `ecs_lookup()` |

#### How Prefab Instantiation Works

When `rlc_prefabs_register_monsters()` is called, it iterates through the `MonsterDatabase` and creates a prefab entity for each monster type. Each prefab carries `Appearance`, `Name`, and `Health` components.

Monster spawning then uses `ecs_new_w_pair(world, EcsIsA, prefab)` to create instances that inherit these components from the prefab. Instance-specific components (`GridPosition`, `Energy`, `Actor`, `AI`, pathfinding data) are set per-instance.

If prefabs are not registered (e.g., in a minimal test setup), the spawner falls back to manual component setup.

---

### Scene IO (rlc_scene_io.h)

JSON-based scene serialization using Flecs' built-in JSON support.

#### Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `rlc_scene_export_json` | `char* rlc_scene_export_json(ecs_world_t* world, int* count)` | Serialize all GridPosition+Appearance entities to JSON string |
| `rlc_scene_import_json` | `int rlc_scene_import_json(ecs_world_t* world, const char* json)` | Create entities from JSON array, returns entity count |
| `rlc_scene_save` | `bool rlc_scene_save(ecs_world_t* world, const char* path)` | Export to JSON file |
| `rlc_scene_load` | `int rlc_scene_load(ecs_world_t* world, const char* path)` | Import from JSON file |

The file convenience wrappers (`rlc_scene_save`/`rlc_scene_load`) handle file I/O around the core JSON operations. The rlc-specific `map_serialization.c` wraps these with additional post-load logic for dungeon grid rebuilding, pathfinding initialization, FOV recomputation, and camera repositioning.

---

### Script Loading (rlc_script.h)

Support for Flecs' declarative script format (`.flecs` files).

#### Functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `rlc_load_script` | `bool rlc_load_script(ecs_world_t* world, const char* path)` | Read and execute a .flecs script file via `ecs_script()` |

The primary use case is loading monster prefab definitions from `assets/prefabs/monsters.flecs`, which defines the same prefabs as the CSV-based approach but in Flecs' native declarative syntax. This is loaded at startup in `src/app/core.c`.

---



## libsocial -- Social Data Layer

### Overview

- **Location**: `lib/libsocial/`
- **Dependencies**: None. Pure C11 with only standard library headers.
- **Consumed by**: rlc (for NPC spawning), libecs (for ECS component integration)
- **Contains**: Faction data structures, NPC template data, personality model, family generation, CSV parsers

This library provides the raw data layer for the NPC social simulation. It defines the data structures and CSV parsers for factions, NPC templates, personalities, and families. Like libmobs, it has **zero dependencies** on SDL, Flecs, or any game-specific code.

### Source Files

| File | Purpose |
|------|---------| 
| `lib/libsocial/include/social_faction.h` | Faction definitions and disposition system |
| `lib/libsocial/src/social_faction.c` | Faction CSV parser and lookup functions |
| `lib/libsocial/include/social_npc_template.h` | NPC template data and role enum |
| `lib/libsocial/src/social_npc_template.c` | NPC template CSV parser |
| `lib/libsocial/include/social_personality.h` | Five-axis personality model |
| `lib/libsocial/src/social_personality.c` | Deterministic personality generation |
| `lib/libsocial/include/social_family.h` | Family structure and generation |
| `lib/libsocial/src/social_family.c` | Procedural family generation |
| `lib/libsocial/CMakeLists.txt` | Static library build target |

---

### Faction System (social_faction.h)

#### Types



#### Functions

| Function | Signature | Description |
|----------|-----------|-------------|
|  |  | Parse factions.csv |
|  |  | Parse faction_relations.csv (call after factions_load) |
|  |  | Lookup by numeric ID |
|  |  | Lookup by internal name |
|  |  | Get disposition between two factions (symmetric) |
|  |  | Free resources |

#### Built-in Factions

| ID | Name | Player Disposition | Description |
|----|------|--------------------|-------------|
| 1 | Townfolk | Friendly (+1) | General population |
| 2 | Merchants Guild | Friendly (+1) | Trading community |
| 3 | Town Guard | Neutral (0) | Law enforcement |
| 4 | Thieves Guild | Unfriendly (-1) | Criminal element |
| 5 | Wilderness | Hostile (-2) | Wild creatures |

---

### NPC Templates (social_npc_template.h)

#### Types



#### Functions

| Function | Description |
|----------|-------------|
|  | Parse npc_templates.csv |
|  | Lookup by numeric ID |
|  | Lookup by internal name |
|  | Lookup by editor placement glyph |
|  | Free resources |

#### Built-in NPC Templates

| ID | Name | Role | Faction | Codepoint | Speed |
|----|------|------|---------|-----------|-------|
| 1 | Farmer | Farmer | Townfolk | f (0x66) | 80 |
| 2 | Blacksmith | Blacksmith | Townfolk | B (0x42) | 90 |
| 3 | Merchant | Merchant | Merchants Guild | $ (0x24) | 85 |
| 4 | Guard | Guard | Town Guard | g (0x67) | 100 |
| 5 | Innkeeper | Innkeeper | Townfolk | i (0x69) | 75 |
| 6 | Priest | Priest | Townfolk | P (0x50) | 70 |
| 7 | Elder | Elder | Townfolk | e (0x65) | 60 |

---

### Personality Model (social_personality.h)

A five-axis personality model that drives NPC behavior through the schedule-based AI system.



#### Functions

| Function | Description |
|----------|-------------|
|  | Generate deterministic personality from PCG32 seed |
|  | Get name of the highest absolute-value trait |

Personality traits influence NPC schedule durations: high diligence means longer work periods, high sociability means longer socializing periods, etc.

---

### Family System (social_family.h)

Procedurally generates family units from NPC templates, creating relationship hierarchies.



#### Functions

| Function | Description |
|----------|-------------|
|  | Generate families from templates (PCG32-seeded) |
|  | Lookup by family ID |
|  | Lookup by family name |
|  | Free resources |

#### Limits

| Constant | Value |
|----------|-------|
|  | 32 |
|  | 8 |
|  | 32 |
|  | 128 |
|  | 64 |

---

## libtilemap -- GPU Tilemap Rendering

### Overview

- **Location**: `lib/libtilemap/`
- **Dependencies**: SDL3 GPU renderer
- **Consumed by**: Both rlc and redbull
- **Purpose**: GPU-accelerated tilemap rendering using SDL3's GPU API

libtilemap provides the MSDF (Multi-channel Signed Distance Field) terminal renderer that both applications use to display character grids efficiently on the GPU. It handles glyph atlas management, GPU data texture creation (glyph, color, light layers), and the rendering pipeline for drawing the character grid.

When a map with different dimensions is loaded via the [live editing pipeline](/rlc/live-editing), `rlc_app_render_reinit_terminal()` destroys and recreates the libtilemap renderer to match the new grid size.

---

## CMake Integration Pattern

All shared libraries follow the same CMake integration pattern:

```cmake
# In lib/libfoo/CMakeLists.txt
add_library(foo STATIC src/foo.c)
target_include_directories(foo PUBLIC include)
# Optional: link dependencies PUBLIC so consumers get them transitively
target_link_libraries(foo PUBLIC some_dep)

# In top-level CMakeLists.txt (or consumer)
add_subdirectory(lib/libfoo)
target_link_libraries(rlc PRIVATE foo)
```

The `PUBLIC` keyword on `target_include_directories` is key: it means that any target linking against the library automatically gets the library's include directory in its search path. Similarly, `PUBLIC` on `target_link_libraries` propagates transitive dependencies.

This pattern is used identically for libdungeon, libmobs, libecs, and libtilemap. The result is that adding a new consumer (like redbull) requires only:

```cmake
add_subdirectory(../../rlc/lib/libdungeon libdungeon)
target_link_libraries(redbull PRIVATE dungeon)
```

---


---

## libui -- Unified UI Rendering

### Overview

- **Location**: `lib/libui/`
- **Dependencies**: SDL3, SDL3_ttf, Clay (header-only, passed via `CLAY_INCLUDE_DIR`)
- **Consumed by**: Both rlc and redbull via CMake `add_subdirectory`
- **Purpose**: Unified UI rendering infrastructure that eliminates per-frame TTF texture creation overhead

Prior to libui, both rlc and redbull created and destroyed SDL textures for every text element every frame via `TTF_RenderText_Blended`. In redbull, ~136 text renders/frame caused 68k+ `lseek` syscalls/sec, driving CPU to 91% / 96C. After extraction into libui, CPU temp dropped to 56C with near-zero TTF disk I/O after cache warmup.

### Source Files

| File | Purpose |
|------|---------|
| `include/rlc_ui_text_cache.h` | Text texture cache header |
| `src/rlc_ui_text_cache.c` | FNV-1a hash map with open-addressing and amortized LRU eviction |
| `include/rlc_ui_font.h` | Per-size font handle manager header |
| `src/rlc_ui_font.c` | Lazy TTF_Font handle creation per point size (8-72pt) |
| `include/rlc_ui_clay_renderer.h` | Clay SDL3 render backend header |
| `src/rlc_ui_clay_renderer.c` | Unified Clay command dispatch (RECTANGLE/TEXT/BORDER/SCISSOR/CUSTOM) |
| `CMakeLists.txt` | Static library target, PUBLIC links SDL3 + SDL3_ttf |

### Text Cache API (`rlc_ui_text_cache.h`)

| Function | Signature | Description |
|----------|-----------|-------------|
| `rlc_text_cache_create` | `(SDL_Renderer *renderer, int max_entries) -> RlcTextCache*` | Create cache. `max_entries` should be power of two (default: 512) |
| `rlc_text_cache_destroy` | `(RlcTextCache *cache)` | Destroy cache and all owned textures |
| `rlc_text_cache_get` | `(cache, font, text, text_len, color, *out_w, *out_h) -> SDL_Texture*` | Get cached texture (creates on miss). Returned texture is owned by the cache -- do NOT destroy it |
| `rlc_text_cache_frame_tick` | `(RlcTextCache *cache)` | Call once per frame. Amortized LRU eviction (1/16th table scanned, 300-frame max age) |
| `rlc_text_cache_clear` | `(RlcTextCache *cache)` | Force-clear all cached textures (e.g. on font change) |

Cache key: FNV-1a hash of `(text bytes + font_size as 4 bytes + color RGBA as 4 bytes)`. Open-addressing with linear probing for collision resolution.

### Font Set API (`rlc_ui_font.h`)

| Function | Signature | Description |
|----------|-----------|-------------|
| `rlc_font_set_create` | `(const char *font_path, float default_size) -> RlcFontSet*` | Create font set, opens font at default_size immediately to validate path |
| `rlc_font_set_destroy` | `(RlcFontSet *set)` | Destroy all cached font handles and free the set |
| `rlc_font_set_get` | `(RlcFontSet *set, int size) -> TTF_Font*` | Get font handle for specific point size (lazy-created, cached). Clamped to [8, 72] |
| `rlc_font_set_default` | `(RlcFontSet *set) -> TTF_Font*` | Get the default-size font handle |
| `rlc_font_set_get_path` | `(const RlcFontSet *set) -> const char*` | Get the stored font file path |

Internally, font handles are stored in a flat array indexed by `(size - RLC_FONT_SIZE_MIN)` for O(1) lookup.

### Clay Renderer API (`rlc_ui_clay_renderer.h`)

**Configuration struct:**

```c
typedef struct {
    SDL_Renderer          *renderer;
    RlcTextCache          *text_cache;      // Required
    RlcFontSet            *font_set;        // Required
    bool                   dashed_borders;  // false=solid (rlc), true=dashed (redbull)
    RlcClayCustomRenderFn  custom_render;   // Optional callback
    void                  *custom_user_data;
} RlcClayRendererConfig;
```

| Function | Signature | Description |
|----------|-----------|-------------|
| `rlc_clay_renderer_create` | `(RlcClayRendererConfig config) -> RlcClayRenderer*` | Create renderer with given config |
| `rlc_clay_renderer_destroy` | `(RlcClayRenderer *renderer)` | Destroy renderer (does NOT destroy cache or font set) |
| `rlc_clay_renderer_render` | `(renderer, Clay_RenderCommandArray commands)` | Render a Clay command array |
| `rlc_clay_measure_text` | `(text, config, userData) -> Clay_Dimensions` | MeasureText callback for Clay. Register with `Clay_SetMeasureTextFunction(rlc_clay_measure_text, renderer)` |

### Integration Patterns

**rlc (lazy-init in `src/ui_panel.c`):**
```c
// First call to rlc_ui_render() creates all libui objects
if (!g_font_set) {
    g_font_set = rlc_font_set_create(font_path, 16.0f);
    g_text_cache = rlc_text_cache_create(renderer, 512);
    RlcClayRendererConfig cfg = {
        .renderer = renderer, .text_cache = g_text_cache,
        .font_set = g_font_set, .dashed_borders = false
    };
    g_clay_renderer = rlc_clay_renderer_create(cfg);
    Clay_SetMeasureTextFunction(rlc_clay_measure_text, g_clay_renderer);
}
```

**redbull (direct init in `src/systems/ui_system.c`):**
```c
g_font_set = rlc_font_set_create(font_path, 16.0f);
g_text_cache = rlc_text_cache_create(renderer, 512);
RlcClayRendererConfig cfg = {
    .renderer = renderer, .text_cache = g_text_cache,
    .font_set = g_font_set, .dashed_borders = true,
    .custom_render = glyph_atlas_custom_render,
    .custom_user_data = &g_atlas_render_ctx
};
g_clay_renderer = rlc_clay_renderer_create(cfg);
```

**Destruction order (critical):**
```c
rlc_clay_renderer_destroy(g_clay_renderer);  // First: holds pointers to cache + fonts
rlc_text_cache_destroy(g_text_cache);         // Second: owns SDL textures
rlc_font_set_destroy(g_font_set);             // Last: owns TTF_Font handles
```

### Performance Impact

| Metric | Before libui | After libui |
|--------|-------------|-------------|
| Text renders/frame (redbull) | ~136 create+destroy cycles | ~136 cache lookups (near-instant) |
| `lseek` syscalls/sec | 68,000+ | Near zero after warmup |
| CPU usage (redbull) | 91% | Normal |
| CPU temperature | 96C | 56C |
| Cache hit rate (static labels) | N/A | 100% after first frame |

---

## Dependency Graph

The dependency relationships between libraries:

| Library | Depends On | Depended On By |
|---------|-----------|----------------|
| libdungeon | (none) | rlc, redbull |
| libmobs | (none) | libecs, rlc, redbull |
| libsocial | (none) | rlc |
| libecs | flecs, libmobs | rlc, redbull |
| libtilemap | SDL3 GPU | rlc, redbull |

Note that libecs links both flecs and libmobs as PUBLIC dependencies. This means any target linking against libecs automatically gets access to both Flecs headers/libraries and libmobs headers/libraries without needing to explicitly link them.

---

## Design Principles

### Zero Game Dependencies
libdungeon and libmobs have zero dependencies on game-specific code (SDL, Flecs, ECS components). This ensures they can be consumed by any application, including:
- The rlc game
- The redbull editor
- Command-line analysis tools (`tools/overland_analyze.c`, `tools/overland_batch.c`)
- Future test harnesses

### Shared Type Definitions
libecs provides the single source of truth for ECS component types. Before libecs, both rlc and redbull defined their own `Appearance`, `GridPosition`, etc., which led to subtle ABI mismatches. Now both applications import types from the same shared header.

### Backward Compatibility
When libmobs was extracted from rlc's `src/monster_spawner.c`, backward-compatible `#define` aliases were added in `include/rlc_monster_spawner.h` and `include/rlc_mob_groups.h`. This meant zero call-site changes were required in existing rlc code. The old function names (`rlc_monster_database_load`, etc.) still work via preprocessor macros that expand to the new lib-style names (`mob_database_load`, etc.).

---

## Related Pages

- [Architecture](/rlc/architecture) -- Overall system architecture and how libraries fit together
- [Dungeon Generation](/rlc/dungeon-generation) -- Detailed BSP and physics generator documentation
- [Overland Generation](/rlc/overland-generation) -- Overland terrain generator algorithms
- [Data Formats](/rlc/data-formats) -- CSV and configuration file specifications consumed by these libraries
