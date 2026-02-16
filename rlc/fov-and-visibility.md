# FOV & Visibility

The Field of View (FOV) system determines what the player (and monsters) can see at any given moment. It drives the fog of war, exploration memory, minimap rendering, and AI perception. The implementation uses Brogue-style recursive shadowcasting ported from Brian Walker's open-source algorithm, operating on a generic grid-based propagation system that also supports flood fill and distance fields.

**Key files:**

- `src/fov.c` -- FOV computation, ECS integration, dungeon reference management
- `include/rlc_fov.h` -- Component definitions (RlcFOV, RlcVisible, RlcSeen, RlcDungeonRef)
- `src/propagate.c` -- Generic grid-based propagation algorithms (shadowcasting, flood fill, distance field)
- `include/rlc_propagate.h` -- Propagation grid API
- `src/ui_panel.c` -- Minimap rendering using visibility data

---

## Visibility Components

Three ECS components work together to track what entities can see and have seen:

### RlcFOV

```c
typedef struct {
    int range;          /* Vision radius in grid tiles */
    bool needs_update;  /* Flag for recomputation */
} RlcFOV;
```

Attached to entities that need vision (player, monsters). The `needs_update` flag is the primary trigger for FOV recomputation. Movement systems set this to `true` after an entity moves, and the `RlcFOVUpdate` system clears it after computing.

Default player FOV range is 30 tiles, configurable via `player.fov_range` in `assets/config/app.cfg`.

### RlcVisible

```c
typedef struct {
    ecs_entity_t viewer;  /* Which entity can see this tile */
} RlcVisible;
```

Attached to tile entities currently visible to a viewer. This component is **ephemeral** -- it is cleared every frame via `ecs_remove_all()` and recomputed by the FOV system. The presence of this component on a tile means the tile is within the viewer's current line of sight.

### RlcSeen

```c
typedef struct {
    ecs_entity_t viewer;  /* Which entity has seen this tile */
} RlcSeen;
```

Attached to tile entities that have ever been seen by a viewer. This component is **permanent** -- it is never removed once set, persisting for the entire session. It represents the player's exploration memory: once you have seen a tile, it remains visible on the minimap and is rendered in fog of war rather than pure black.

---

## Three Visibility States

Every tile entity in the world exists in exactly one of three visibility states, determined by the presence or absence of the `RlcVisible` and `RlcSeen` components:

| State | RlcSeen | RlcVisible | Rendering | Description |
|-------|---------|------------|-----------|-------------|
| **Unexplored** | No | No | Pure black (0, 0, 0) | Player has never seen this tile. It does not appear on the minimap. |
| **Fog of War** | Yes | No | Dimmed to 25% brightness | Player has seen this tile before but cannot currently see it. Shows on minimap. |
| **Currently Visible** | Yes | Yes | Full brightness (100%) | Player can see this tile right now. Full color rendering. |

The transition flow is one-directional for `RlcSeen`: once a tile gains the component, it never loses it. `RlcVisible` cycles every frame: cleared at the start of FOV computation, then re-added to all tiles within the current field of view.

### Brightness Values

The `fog_brightness` field on tile `Appearance` components controls the dimming:

- **0.0** -- Invisible (unexplored)
- **0.25** -- Fog of war (seen but not currently visible)
- **1.0** -- Fully visible (within current FOV)

The rendering pipeline multiplies tile colors by this brightness value during the populate pass.

---

## FOV Algorithm

### Brogue-Style Recursive Shadowcasting

The FOV algorithm is a direct port of Brogue's `scanOctantFOV` function by Brian Walker. It works by scanning each of the 8 octants around the viewer, tracking shadow boundaries as it moves outward column by column.

**How it works:**

1. Mark the origin (viewer position) as visible
2. For each of the 8 octants:
   - Start at column 1 (one step from origin) with full angular range
   - Scan each cell in the column, checking if it blocks light
   - When transitioning from lit to blocked: recurse to continue the lit portion with updated slope
   - When transitioning from blocked to lit: record new start slope
   - Continue outward until reaching `max_radius`
3. Use **cautious walls** mode: wall tiles are only illuminated if an adjacent visible floor tile exists, preventing light from bleeding through diagonal walls

**Key constants:**

- `FP_FACTOR = 1000` -- Fixed-point arithmetic precision
- `LOS_SLOPE_GRANULARITY = 32768` -- Slope tracking resolution
- Vision restricted to a circle using squared distance comparison

### Octant Transformation

The `between_octant_1_and_n()` function transforms coordinates between octant 1 (the reference octant) and any of the 8 octants. This allows the entire shadowcasting algorithm to be written once for octant 1 and applied to all directions through coordinate transformation.

---

## Propagation Grid System

The FOV algorithm operates on a generic `RlcPropagateGrid` structure that can be reused for multiple purposes:

```c
typedef struct {
    uint8_t *data;   /* Row-major: data[y * width + x] */
    int width;
    int height;
} RlcPropagateGrid;
```

### Grid API

```c
void rlc_grid_init(RlcPropagateGrid *grid, int width, int height);
void rlc_grid_clear(RlcPropagateGrid *grid);
void rlc_grid_free(RlcPropagateGrid *grid);
uint8_t rlc_grid_get(const RlcPropagateGrid *grid, int x, int y);
void rlc_grid_set(RlcPropagateGrid *grid, int x, int y, uint8_t value);
bool rlc_grid_in_bounds(const RlcPropagateGrid *grid, int x, int y);
```

### Available Algorithms

The propagation system supports three algorithms on the same grid type:

**1. FOV Shadowcasting**

```c
void rlc_propagate_fov(RlcPropagateGrid *grid, int origin_x, int origin_y,
                       int max_radius, RlcBlocksFunc blocks_light,
                       void *user_data, bool cautious_walls);
```

Writes 255 for visible cells, 0 for non-visible. Used by the FOV system.

**2. Flood Fill**

```c
void rlc_propagate_flood(RlcPropagateGrid *grid, int origin_x, int origin_y,
                         int max_radius, uint8_t falloff_per_step,
                         RlcBlocksFunc blocks, void *user_data);
```

BFS-based propagation with intensity falloff. Spreads from origin with intensity 255, decreasing by `falloff_per_step` each step. Does NOT require line of sight -- spreads around corners. Useful for gas, water, or scent simulation.

**3. Distance Field**

```c
void rlc_propagate_distance(RlcPropagateGrid *grid, int origin_x, int origin_y,
                            int max_radius);
```

Creates a radial distance field: 255 at center, linear falloff to 0 at `max_radius`. Uses Euclidean distance. Multiple overlapping sources use max-blending (higher intensity wins).

### Performance: Cached Grid

The FOV system maintains a static `s_fov_grid` that is reused across frames. It is only reallocated when dungeon dimensions change:

```c
if (s_fov_grid.width != grid_width || s_fov_grid.height != grid_height) {
    rlc_grid_free(&s_fov_grid);
    rlc_grid_init(&s_fov_grid, grid_width, grid_height);
}
rlc_grid_clear(&s_fov_grid);
```

This avoids per-frame memory allocation for the propagation grid.

---

## Dungeon Access: RlcDungeonRef

The FOV system needs to know which tiles block light. Rather than querying ECS components (which would be O(n) per tile), it accesses the dungeon data structures directly through a singleton component:

```c
typedef struct {
    DungeonBuilder *dungeon;     /* Physics dungeon (NULL if not using) */
    BSPBuilder *dungeon_bsp;     /* BSP dungeon (NULL if not using) */
    int dungeon_type;            /* 0 = physics, 1 = bsp, 2 = loaded */
    int *loaded_grid;            /* For type==2 (loaded maps) */
    int loaded_width, loaded_height;
} RlcDungeonRef;
```

The blocking callback dispatches based on dungeon type:

```c
static bool fov_blocks_light(int x, int y, void *user_data) {
    FovBlockContext *ctx = (FovBlockContext *)user_data;
    Tile t;
    if (ctx->dungeon_type == 2 && ctx->loaded_grid)
        t = (Tile)ctx->loaded_grid[y * ctx->loaded_width + x];
    else if (ctx->dungeon_type == 1 && ctx->dungeon_bsp)
        t = bsp_builder_get_tile(ctx->dungeon_bsp, x, y);
    else if (ctx->dungeon)
        t = dungeon_builder_get_tile(ctx->dungeon, x, y);
    else
        return true;
    return t == TILE_WALL || t == TILE_EMPTY;
}
```

Three setter functions configure the singleton for each dungeon type:

| Function | Dungeon Type |
|----------|-------------|
| `rlc_fov_set_dungeon()` | Physics dungeon (type 0) |
| `rlc_fov_set_dungeon_bsp()` | BSP dungeon (type 1) |
| `rlc_fov_set_dungeon_loaded()` | Loaded/editor map (type 2) |

---

## FOV Computation Flow

### rlc_fov_compute()

The main computation function performs these steps:

1. **Get entity position and FOV range** from `GridPosition` and `RlcFOV` components
2. **Get dungeon reference** from the `RlcDungeonRef` singleton
3. **Determine grid dimensions** based on dungeon type (physics, BSP, or loaded)
4. **Initialize/resize** the cached propagation grid if dimensions changed
5. **Clear the grid** to all zeros
6. **Run Brogue shadowcasting** with the blocking callback and cautious walls enabled
7. **Clear old visibility** via `ecs_remove_all(world, ecs_id(RlcVisible))`
8. **Update ECS components**: Query all entities with `GridPosition + Appearance`, check the propagation grid at their coordinates, and add `RlcVisible` and `RlcSeen` components to visible tiles
9. **Mark FOV as updated**: Set `needs_update = false`

### RlcFOVUpdate System

The `RlcFOVUpdate` system runs during `EcsOnUpdate` and checks all entities with `GridPosition + RlcFOV`:

```c
static void RlcFOVUpdate(ecs_iter_t *it) {
    RlcFOV *fov = ecs_field(it, RlcFOV, 1);
    for (int i = 0; i < it->count; i++) {
        if (fov[i].needs_update) {
            rlc_fov_compute(it->world, it->entities[i]);
        }
    }
}
```

Only entities with `needs_update = true` trigger recomputation. Movement systems set this flag after position changes.

---

## Critical Implementation Detail: Deferred FOV

**FOV must NOT be computed directly during map import or entity creation outside of a system.**

The `rlc_fov_compute()` function uses `ecs_set()` to add `RlcVisible` and `RlcSeen` components to tile entities while iterating over them via a query. This operation requires Flecs' deferred mode (automatic when running inside a system) to avoid corrupting the ECS world state.

Calling `rlc_fov_compute()` outside of a system (e.g., during `.xp` import) would call `ecs_set` during query iteration without deferred mode, causing undefined behavior.

**The correct pattern:**

```c
/* WRONG -- corrupts ECS state */
rlc_fov_compute(world, player);

/* CORRECT -- let the system handle it */
RlcFOV *fov = ecs_get_mut(world, player, RlcFOV);
fov->needs_update = true;
ecs_modified(world, player, RlcFOV);
/* RlcFOVUpdate system fires on next ecs_progress() */
```

This deferred pattern is used everywhere: the player is created with `needs_update = true`, and FOV computes on the first `ecs_progress()` call after initialization.

---

## Radial Lighting

In addition to the binary FOV (visible/not visible), the renderer applies distance-based radial lighting with smoothstep falloff:

- Enabled by default (toggle: F7 key)
- Applied during the rendering pass, not during FOV computation
- Tiles closer to the player are brighter; tiles at the edge of FOV are dimmer
- Uses smoothstep for natural-looking light falloff rather than a harsh circle edge

This is a purely visual effect that does not affect gameplay (the FOV system treats all tiles within range as equally "visible").

---

## Minimap Integration

The minimap in the right UI panel (rendered by `src/ui_panel.c`) displays only tiles that have been explored:

```c
ecs_query_t *seen_query = ecs_query(world, {
    .terms = {
        {.id = ecs_id(RlcSeen)},
        {.id = ecs_id(GridPosition)}
    }
});
```

### Minimap Rendering Details

- Queries tile entities with `RlcSeen + GridPosition` (only explored tiles)
- Distinguishes floor and wall using `Floor` and `Wall` tags from `rlc_tile_components.h`
- Floor tiles rendered as gray dots, wall tiles as brown dots
- Player position rendered as a bright yellow dot
- Scales dynamically to fit within a 180x180 pixel panel area
- Works with all dungeon types (BSP, physics, loaded) via the same ECS query

### Query Patterns

The minimap query demonstrates the correct ECS field indexing pattern:

```c
/* Field indices are 0-based in ecs_field() */
GridPosition *pos = ecs_field(&it, GridPosition, 1);  /* Second term = index 1 */
```

A common pitfall is using 1-based indexing. In the `ecs_field()` call, the index corresponds to the position of the term in the query's `.terms` array, starting from 0. See the [Architecture](/rlc/architecture) page for more on ECS query patterns.

Always call `ecs_query_fini(query)` after use to prevent memory leaks.

---

## Visual Effects Using FOV

### Sonar Pulse (F3)

An expanding cyan ring that reveals unexplored map areas as it passes:

- Triggered from player position, expands over 3 seconds to 60-tile radius
- Uses cubic ease-out animation for smooth deceleration
- Tiles revealed only by sonar appear as dim cyan silhouettes (not full brightness)
- Bright cyan wavefront ring at the expanding edge
- Does not permanently add `RlcSeen` -- purely visual reveal

### Fog of War Shader

An optional GPU shader (`assets/shaders/fov_light.frag.glsl`) provides additional FOV masking with scanner ring effects. This is separate from the CPU-based FOV computation and is toggled via F9.

---

## Interaction with Other Systems

### Turn System

The [Turn System](/rlc/turn-system) triggers FOV recomputation after movement:

1. `execute_move_immediate()` updates `GridPosition`
2. Sets `RlcFOV.needs_update = true`
3. `RlcFOVUpdate` system fires during the next `ecs_progress()`
4. New visibility is computed, `RlcVisible` components updated

### Monster AI

Monster perception uses the same dungeon access path as FOV but with a simpler algorithm:

- `can_see_entity()` uses Bresenham's line algorithm for line-of-sight checks
- Perception range is 8 tiles (hardcoded, separate from the player's FOV range)
- Queries `RlcDungeonRef` singleton for dungeon data
- Builds a temporary `DungeonContext` for the `has_line_of_sight()` function

### Map Import

When loading new maps (`.xp` hot-reload or JSON load):

1. All `RlcVisible` components are removed (`ecs_remove_all`)
2. All `RlcSeen` components are removed (`ecs_remove_all`)
3. New tile entities are created
4. Player is created with `needs_update = true`
5. FOV recomputes on next frame via the `RlcFOVUpdate` system

The complete cleanup is essential -- leaving stale `RlcSeen` components from a previous map would cause ghost tiles to appear on the minimap.



---

## Daylight Mode

Daylight mode is a shader-based rendering toggle that makes the entire map visible at full brightness, as if illuminated by sunlight. It is designed for outdoor environments like the [town generator](/rlc/dungeon-generation#town-generator) where dungeon-crawling fog of war feels wrong.

### How It Works

Daylight mode uses a **GPU push constant** approach: a single float flag (`fov_params.w`) is passed to the fragment shader. This is a pure visual change -- zero gameplay systems are modified. FOV still runs for AI targeting and entity visibility; only the rendering changes.

**Why shader-only?**
- Zero CPU overhead (no ECS queries to mark all tiles as seen)
- Instant toggle (no frame of black while tiles get marked)
- One float in push constants, a few `if` checks in GLSL

### Shader Implementation

The daylight flag is read from the push constants in `assets/shaders/terminal.frag.glsl`:

```glsl
float daylight_mode = pc.fov_params.w;  // 1.0 = daylight, 0.0 = dungeon
```

Four shader behaviors change based on this flag:

1. **Unexplored tile blackout**: Normally, tiles without `RlcSeen` render as pure black. In daylight mode, this blackout is skipped -- all tiles are visible.

2. **Brightness calculation**: Instead of fog-of-war dimming (20%) and torch radial falloff, daylight mode uses ambient brightness:
   - Tiles in direct line of sight: 1.0 (full brightness)
   - Tiles behind walls: 0.75 (subtle shadow)
   - `brightness = mix(0.75, 1.0, vis_factor)`

3. **Torch radial light**: The distance-based torch glow is disabled entirely in daylight mode. No radial falloff circle around the player.

4. **Warm tint**: The amber torch warmth is suppressed: `warmth *= (1.0 - daylight_mode)`.

### CPU Fallback Path

The legacy CPU rendering path in `rlc_app_render_legacy_path()` also respects daylight mode:

```c
const bool use_fov = app->player != 0 && !app->daylight_mode;
```

When daylight mode is active, the CPU path skips all FOV-based visibility checks and renders all tiles at full brightness.

### Visibility States in Daylight Mode

| State | Dungeon Mode | Daylight Mode |
|-------|-------------|---------------|
| Unexplored tiles | Black (invisible) | Visible at 0.75 brightness |
| Seen but not in FOV | Dimmed to 25% | Visible at 0.75 brightness |
| In player FOV | Full brightness + torch glow | Full brightness (1.0) |
| Behind walls | Not visible | Subtle shadow (0.75) |
| Torch warm tint | Amber glow | Disabled |
| Radial light falloff | Yes | No |
| Entities behind walls | Hidden | Hidden (FOV still runs for gameplay) |

### Controls

- **Toggle**: `Ctrl+D` (configurable in `assets/config/input.cfg`)
- **Auto-enable**: Towns (`dungeon.type = town`) automatically enable daylight mode in `src/app/world.c`
- **Default for BSP/Physics**: Off (standard fog of war)

### Push Constants Struct

The daylight flag occupies the previously unused `fov_pad2` field in the push constants:

```c
// In include/rlc_terminal_renderer.h
typedef struct {
    // ... other fields ...
    float fov_range;
    float daylight_mode;  // 0.0 = dungeon, 1.0 = daylight
} RlcTerminalPushConstants;
```

### Files

| File | Change |
|------|--------|
| `include/rlc_app.h` | `bool daylight_mode` field on app state |
| `include/rlc_terminal_renderer.h` | `float daylight_mode` in push constants struct |
| `assets/shaders/terminal.frag.glsl` | Shader branching on `pc.fov_params.w` |
| `src/app/render.c` | Pass flag in push constants + CPU fallback |
| `src/app/world.c` | Auto-enable for town type 3 |
| `src/app/input.c` | Toggle handler for `Ctrl+D` |
| `src/app/core.c` | Default initialization |
| `assets/config/input.cfg` | Key binding |


---

## Related Pages

- [Architecture](/rlc/architecture) -- System overview, ECS patterns, rendering pipeline
- [Turn System](/rlc/turn-system) -- Energy system, AI perception, movement mechanics
- [Overland Generation](/rlc/overland-generation) -- Terrain sight-blocking properties
