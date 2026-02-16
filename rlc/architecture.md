# Architecture Overview

RLC is built on an Entity Component System (ECS) architecture using [Flecs](https://github.com/SanderMertens/flecs), with SDL3 providing the graphics and input layer. All game logic operates in grid coordinates; pixel conversion happens only at render time. Four shared static libraries factor out reusable code consumed by both RLC and its companion editor, redbull.

## ECS Pattern (Flecs)

Flecs is a fast, full-featured ECS framework for C. RLC uses it for all game logic.

### Core Concepts

| Concept | Description |
|---|---|
| **Entity** | A unique 64-bit identifier. Entities have no inherent data -- they are containers for components. |
| **Component** | A plain C struct attached to an entity. Examples: `GridPosition`, `Appearance`, `Energy`. |
| **Tag** | A zero-size component used for classification. Examples: `Floor`, `Wall`, `Walkable`, `Player`. |
| **System** | A query-based callback that runs each frame (or on demand). Systems iterate over entities matching a specific component pattern. |
| **Query** | A reusable filter that matches entities by their component/tag composition. |
| **Prefab** | A template entity. New entities created with `EcsIsA` inherit component values from the prefab. Used for monster types. |
| **Singleton** | A component attached to its own component entity. Used for `Camera`, `TurnState`, `RlcDungeonRef`. |
| **Observer** | A callback triggered when a component is added, removed, or set on an entity. |
| **Module** | A function (`*Import(world)`) that registers a set of components, tags, and systems. `RlcSharedImport()` and `RlcFOVImport()` are modules. |

### Flecs Features Used

- **JSON Serialization**: Components with registered reflection metadata can be serialized to/from JSON via `ecs_entity_to_json()` / `ecs_entity_from_json()`. Used by the scene IO system.
- **REST API**: Enabled on port 27750. Provides the Flecs Explorer web interface for inspecting entities, components, and queries at runtime.
- **Script Loading**: `.flecs` script files provide declarative prefab definitions. Loaded via `ecs_script()` at startup from `assets/prefabs/monsters.flecs`.
- **Deferred Operations**: Within system callbacks, `ecs_set()` / `ecs_add()` are deferred until the end of the system. This is why FOV cannot be computed directly during import -- it must be deferred to the next `ecs_progress()`.

### Registration Order

```
main() -> rlc_app_init()
  -> RlcSharedImport(world)         // Shared components: Appearance, GridPosition, tags
  -> rlc_ecs_register_components()  // RLC-specific: Energy, Actor, Camera, etc.
  -> RlcFOVImport(world)            // FOV components: RlcFOV, RlcVisible, RlcSeen
  -> rlc_prefabs_register_monsters()// Monster prefabs from CSV data
  -> rlc_load_script()              // Flecs script prefabs from .flecs files
  -> [register systems]             // Turn systems, camera, interpolation
```

## Coordinate System

All game logic uses **grid coordinates** (integers: 0, 1, 2, ...). Conversion to screen pixels happens only at render time.

| Property | Space | Example |
|---|---|---|
| `GridPosition.x/y` | Grid | `(42, 15)` |
| `Camera.current_x/y` | Grid | `(59.3, 96.7)` -- float for smooth interpolation |
| `RenderPosition.x/y` | Pixels | `(672.0, 240.0)` |
| Screen output | Pixels | `x_pixels = grid_x * cell_width * zoom` |

**Critical rule**: Never use the legacy `tile_size` config value for rendering. Always use `glyph_cache->cell_width` and `glyph_cache->cell_height` from the glyph atlas.

## Core Application Flow

```
main()
  -> rlc_app_init()           // Create window, init ECS, register components/systems, generate dungeon
  -> main loop:
       process_input()         // SDL event pump, dispatch to input handler
       ecs_progress(world, dt) // Run all ECS systems (turns, AI, tweens, FOV)
       render()                // Populate terminal, run GPU shader pipeline, present
  -> rlc_app_shutdown()        // Cleanup
```

The main loop runs at display refresh rate. `ecs_progress()` executes all registered systems in their assigned phases. Rendering happens after ECS progress, reading the current state of all visible entities.

## Key ECS Components

### Shared Components (libecs -- `rlc_shared.h`)

These are registered by `RlcSharedImport()` and shared between RLC and redbull.

| Component | Fields | Description |
|---|---|---|
| `Appearance` | `uint32_t codepoint`, `RlcColor fg_color`, `RlcColor bg_color`, `float fog_brightness` | Visual properties. Codepoint is a Unicode value. |
| `GridPosition` | `int32_t x, y` | Tile-based position on the dungeon grid. |
| `Name` | `char str[64]` | Display name string. |
| `Health` | `int32_t current, max` | Hit points. |

### Shared Tags (libecs -- `rlc_shared.h`)

| Tag | Purpose |
|---|---|
| `Floor` | Marks floor tiles (walkable terrain) |
| `Wall` | Marks wall tiles (blocks movement and sight) |
| `Walkable` | Entity/tile can be moved through |
| `BlocksLight` | Tile blocks line of sight for FOV |
| `Interactable` | Entity can be interacted with |

### RLC-Specific Components (`rlc_components.h`)

| Component | Fields | Description |
|---|---|---|
| `RenderPosition` | `float x, y` | Interpolated pixel position for smooth movement animation. |
| `RenderOffset` | `float x, y` | Additive visual offset (attack lunge, knockback, shake). |
| `RenderAlpha` | `float alpha` | Opacity for fading effects (0.0 = transparent, 1.0 = opaque). |
| `RenderScale` | `float x, y` | Scale multiplier (1.0 = normal). |
| `Energy` | `int32_t accumulator, gain_per_tick` | Turn system energy. Acts when `accumulator >= ACTION_COST`. |
| `Actor` | `int speed`, `bool can_act`, `bool acted_this_round` | Turn participation state. |
| `ActionIntent` | `int action_type, dx, dy`, `ecs_entity_t target, item`, `bool pending`, `int energy_cost` | Player input queue for the turn system. |
| `Camera` | `float target_x/y, current_x/y, target_zoom/current_zoom`, `bool follow_player` | Camera singleton, tracks in grid space. |
| `TurnAction` | `int dx, dy`, `bool pending` | Legacy movement action (being replaced by ActionIntent). |

### RLC-Specific Tags

| Tag | Purpose |
|---|---|
| `Player` | Marks the player entity |
| `MyTurn` | Marks entities whose turn it is to act |
| `SmokeTag` | Marks smoke tile entities |

### FOV Components (`rlc_fov.h`)

| Component | Fields | Description |
|---|---|---|
| `RlcFOV` | `int range`, `bool needs_update` | Attached to entities that need vision (player, monsters). |
| `RlcVisible` | `ecs_entity_t viewer` | Attached to tiles currently visible. Cleared every frame, recomputed by FOV system. |
| `RlcSeen` | `ecs_entity_t viewer` | Attached to tiles ever seen. Never removed -- persists for entire session (fog of war memory). |
| `RlcDungeonRef` | pointers to dungeon data, `int dungeon_type` | Singleton that stores dungeon pointer for FOV lookups. |

### AI Components (`rlc_components.h`)

| Component | Fields | Description |
|---|---|---|
| `AiStateHunting` | `ecs_entity_t target`, `int last_known_x/y`, `bool target_visible`, `int stuck_turns` | Actively pursuing a target. |
| `AiStateInvestigating` | `int target_x/y`, `int turns_remaining` | Moving to investigate a location. |
| `AiMemory` | `int last_seen_player_x/y`, `int turns_since_player_seen` | Always present on AI entities. |

AI state tags (`AiStateIdle`, `AiStateWandering`, `AiStateFleeing`) are mutually exclusive via Flecs exclusive relationships.

## Shared Library Dependency Graph

| Library | Depends On | Provides To Consumers |
|---|---|---|
| **libdungeon** | Nothing (pure C, stdlib only) | BSP/physics/overland generators, `DungeonContext`, `Tile`, `Point` types |
| **libmobs** | Nothing (pure C11, stdlib only) | `MonsterTypeData`, `MonsterDatabase`, `MobGroupDef`, CSV parsers, lookup functions |
| **libecs** | Flecs (static) + libmobs | Shared components (`Appearance`, `GridPosition`, etc.), tags, monster prefabs, JSON scene IO, script loading |
| **libtilemap** | SDL3 | GPU tilemap renderer |
| **libui** | SDL3 + SDL3_ttf (Clay header-only) | Unified UI text cache, font handles, Clay->SDL3 renderer |
| **rlc** | All above + SDL3 + Flecs + stb + zlib | The game executable |
| **redbull** | libdungeon + libmobs + libecs + libtilemap + SDL3 + Flecs + cglm + stb | The editor executable |

### CMake Integration Pattern

Each shared library uses the same pattern:

```cmake
# In lib/libfoo/CMakeLists.txt:
add_library(foo STATIC src/foo.c)
target_include_directories(foo PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/include)

# In top-level CMakeLists.txt:
add_subdirectory(lib/libfoo)
target_link_libraries(roguelike_c PRIVATE foo)
```

The `PUBLIC` include propagation means consumers automatically get the library's headers. libecs links `flecs::flecs_static` and `mobs` as PUBLIC dependencies, so any target linking `rlc_shared` transitively gets both Flecs headers/libs and mob data headers/libs.

## Key Source Files

| File | Responsibility |
|---|---|
| `src/main.c` | Entry point |
| `src/app/core.c` | App initialization, lifecycle, prefab registration, script loading |
| `src/app/input.c` | Input event handling and dispatch |
| `src/app/render.c` | Rendering pipeline, terminal populate, floor scatter, sonar/sparkle effects |
| `src/app/world.c` | World/dungeon initialization, monster/item spawning |
| `src/systems.c` | Input handling systems, camera following, interpolation |
| `src/turn_systems.c` | Turn phases, AI behavior, action execution, energy regen |
| `src/fov.c` | Field of view computation, visibility tracking (Brogue-style shadowcasting) |
| `src/ui_panel.c` | Right panel UI with minimap (Clay framework, libui text cache + renderer) |
| `src/xp_import.c` | RexPaint `.xp` file parser and map loader |
| `src/file_watcher.c` | inotify-based file change detection for hot-reload |
| `src/map_serialization.c` | JSON map save/load via Flecs serialization |
| `src/monster_spawner.c` | Monster entity creation (prefab instantiation) |
| `src/mob_groups.c` | Mob group spawning in BSP rooms |
| `src/pathfinding.c` | A* pathfinding for AI movement |
| `src/rlc_tween_system.c` | Animation system with easing functions |
| `src/gas_system.c` | Gas cloud and smoke tile simulation |
| `src/wall_autotile.c` | Automatic wall tile selection based on neighbors |

## Common Pitfalls

### 1. Field Indices are 0-Based

In `ecs_field(&it, Component, N)`, the index `N` corresponds to the term position in the query, starting from 0:

```c
// Query with two terms:
ecs_query(world, {.terms = {
    {.id = ecs_id(RlcSeen)},       // index 0
    {.id = ecs_id(GridPosition)}    // index 1
}});

// CORRECT:
GridPosition *pos = ecs_field(&it, GridPosition, 1);

// WRONG (off-by-one):
GridPosition *pos = ecs_field(&it, GridPosition, 2);
```

### 2. Always Clean Up Queries

Call `ecs_query_fini(query)` after use to prevent memory leaks. Every ad-hoc query created with `ecs_query()` must be finalized.

### 3. Use DungeonContext, Never Direct Access

Always use `dungeon_context_get_tile(ctx, x, y)` instead of directly calling `dungeon_builder_get_tile()` or `bsp_builder_get_tile()`. The context provides polymorphism across dungeon types (physics, BSP, loaded).

### 4. Component Pointers are Unstable

Pointers to Flecs components (e.g., `GridPosition *p = ecs_get(...)`) become invalid if the entity's archetype table moves (which happens when adding/removing tags or components). Always re-fetch component pointers inside system loops or use query iterators. Never cache component pointers across frames.

### 5. Exclude Dynamic Entities from Tile Queries

Tile queries using `GridPosition + Appearance` also match player/monsters (which have both). Add `EcsNot` on `RenderPosition` to exclude dynamic entities:

```c
// CORRECT -- excludes player and monsters:
ecs_query(world, {.terms = {
    {.id = ecs_id(GridPosition)},
    {.id = ecs_id(Appearance)},
    {.id = ecs_id(RenderPosition), .oper = EcsNot}
}});
```

### 6. Never Call rlc_fov_compute() During Import

FOV computation uses `ecs_set` during query iteration, which requires system-level deferred mode. During import, set `needs_update = true` on the player's `RlcFOV` component and let the `RlcFOVUpdate` system handle it on the next `ecs_progress()`.

### 7. Floor Scatter Sentinel Codepoint

The renderer decorates floor tiles whose codepoint is `0x00B7` (middle dot) by replacing it with random decorative characters. Any other codepoint is preserved as-is. When creating floor tiles programmatically, use `0x00B7` for "generic floor" and any other value for "intentional design."

## Further Reading

- [RLC Project Overview](/rlc/home) -- Project introduction, build instructions, debug keys
- [Rendering Pipeline](/rlc/rendering) -- GPU post-processing chain, shader effects, fog of war
- [Dungeon Generation](/rlc/dungeon-generation) -- BSP and physics generators, DungeonContext, cellular automata, prefabs
