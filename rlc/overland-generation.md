# Overland Terrain Generation

The overland generator is a cellular automata and simulation-based outdoor terrain system that produces world maps with continents, mountains, rivers, forests, villages, and roads. It lives in `lib/libdungeon/` as part of the shared static library with zero SDL or Flecs dependencies, making it usable by both the rlc game and the redbull editor. The generator supports two fundamentally different elevation methods (multi-octave CA and tectonic plate simulation), a full climate model with Whittaker biome classification, hydraulic erosion, and multiple overlay phases for rivers, swamps, forests, and points of interest.

All generation is driven by a deterministic PCG32 PRNG seeded from the `OverlandSettings.seed` value, meaning the same seed always produces the same map.

**Key files:**

- `lib/libdungeon/include/overland_gen.h` -- Public API and settings struct
- `lib/libdungeon/src/overland_gen.c` -- Full implementation (~1840 lines)
- `tools/overland_analyze.c` -- Diagnostic tool for per-phase elevation/terrain analysis
- `tools/overland_batch.c` -- Batch generation tool for seed sweeps

---

## Terrain Types

The generator classifies terrain into 17 distinct types, each with a unique Unicode glyph and RGB color pair for rendering. The `TerrainType` enum is defined in `overland_gen.h`.

| Enum | Name | Glyph | Unicode | FG Color (RGB) | BG Color (RGB) | Walkable | Blocks Sight |
|------|------|-------|---------|----------------|----------------|----------|--------------|
| `TERRAIN_DEEP_WATER` | Deep Water | `≈` | 0x2248 | 30, 70, 155 | 6, 15, 45 | No | No |
| `TERRAIN_SHALLOW_WATER` | Shallow Water | `~` | 0x007E | 70, 140, 215 | 12, 38, 85 | Yes | No |
| `TERRAIN_SAND` | Sand | `░` | 0x2591 | 215, 195, 135 | 130, 110, 60 | Yes | No |
| `TERRAIN_PLAINS` | Plains | `·` | 0x00B7 | 85, 168, 50 | 25, 58, 15 | Yes | No |
| `TERRAIN_FOREST` | Forest | `♣` | 0x2663 | 15, 95, 25 | 20, 52, 10 | Yes | No |
| `TERRAIN_HILLS` | Hills | `^` | 0x005E | 148, 138, 78 | 50, 72, 25 | Yes | No |
| `TERRAIN_MOUNTAINS` | Mountains | `∩` | 0x2229 | 158, 155, 150 | 78, 68, 58 | No | Yes |
| `TERRAIN_SNOW_PEAK` | Snow Peak | `▲` | 0x25B2 | 238, 242, 252 | 162, 158, 172 | No | Yes |
| `TERRAIN_SWAMP` | Swamp | `≡` | 0x2261 | 55, 120, 55 | 20, 45, 25 | Yes | No |
| `TERRAIN_JUNGLE` | Jungle | `♠` | 0x2660 | 10, 75, 20 | 8, 40, 8 | Yes | Yes |
| `TERRAIN_SHRUB` | Shrub | `τ` | 0x03C4 | 110, 155, 55 | 35, 65, 20 | Yes | No |
| `TERRAIN_VILLAGE` | Village | `⌂` | 0x2302 | 195, 160, 100 | 80, 60, 30 | Yes | No |
| `TERRAIN_RUINS` | Ruins | `Ω` | 0x03A9 | 130, 125, 120 | 60, 55, 50 | Yes | No |
| `TERRAIN_ROAD` | Road | `∙` | 0x2219 | 170, 150, 110 | 65, 55, 35 | Yes | No |
| `TERRAIN_SAVANNA` | Savanna | `,` | 0x002C | 175, 165, 60 | 55, 70, 20 | Yes | No |
| `TERRAIN_DESERT` | Desert | `▒` | 0x2592 | 210, 185, 120 | 150, 130, 70 | Yes | No |
| `TERRAIN_TUNDRA` | Tundra | `.` | 0x002E | 165, 175, 185 | 70, 80, 90 | Yes | No |

### TerrainAppearance Struct

Each terrain type has a corresponding `TerrainAppearance` entry in a static table:

```c
typedef struct {
    uint32_t codepoint;   /* Unicode / CP437-compatible glyph */
    uint8_t fg_r, fg_g, fg_b;
    uint8_t bg_r, bg_g, bg_b;
} TerrainAppearance;
```

Access via `overland_get_appearance(TerrainType type)` (returns pointer to static table, do not free) and `overland_terrain_name(TerrainType type)` for the human-readable name.

### Gameplay Properties

Two query functions classify terrain for game mechanics:

- **`overland_is_walkable(TerrainType)`** -- Returns `false` for Deep Water, Mountains, and Snow Peak. All others are walkable.
- **`overland_blocks_sight(TerrainType)`** -- Returns `true` for Mountains, Snow Peak, and Jungle. All others allow line of sight.

Note that the Plains codepoint `0x00B7` (middle dot) is the "floor scatter sentinel" used by the renderer. When rendering overland maps in the game, plains tiles will receive decorative character replacement just like dungeon floor tiles. See [Architecture](/rlc/architecture) for details on the rendering pipeline.

---

## Generation Phases

The generator executes in a fixed sequence of phases, each advancing the map from raw noise to a fully featured world. Phases are driven by the step-based API: calling `overland_step()` advances exactly one phase and returns `true` when generation is complete.

| Phase | Enum | Description |
|-------|------|-------------|
| 0 | `OVERLAND_PHASE_INIT` | Initial state, transitions to elevation |
| 1 | `OVERLAND_PHASE_ELEVATION` | Generate raw elevation grid (CA or tectonic) |
| 2 | `OVERLAND_PHASE_EROSION` | Hydraulic erosion particle simulation |
| 3 | `OVERLAND_PHASE_CLIMATE` | Temperature and moisture grid computation |
| 4 | `OVERLAND_PHASE_CLASSIFY` | Map elevation to discrete terrain types |
| 5 | `OVERLAND_PHASE_RIVERS` | Carve river paths from peaks to water |
| 6 | `OVERLAND_PHASE_SWAMP` | Generate wetlands near water edges |
| 7 | `OVERLAND_PHASE_FOREST` | Binary CA forest overlay with jungle/shrub post-processing |
| 8 | `OVERLAND_PHASE_VILLAGES` | Place villages and ruins as POIs |
| 9 | `OVERLAND_PHASE_ROADS` | Connect POIs with weighted-BFS roads |
| 10 | `OVERLAND_PHASE_COMPLETE` | Generation finished |

The full pipeline: **INIT -> ELEVATION -> EROSION -> CLIMATE -> CLASSIFY -> RIVERS -> SWAMP -> FOREST -> VILLAGES -> ROADS -> COMPLETE**

---

## Phase 1: Elevation Generation

The elevation phase produces a continuous float grid normalized to [0.0, 1.0] that serves as the foundation for all subsequent terrain classification. Two fundamentally different methods are available, selected by the `enable_tectonics` setting.

### Multi-Octave CA (Default)

When `enable_tectonics` is `false` (the default), elevation is built by combining three octaves of value-smoothed random grids:

| Octave | Weight | Smooth Passes | Feature Scale |
|--------|--------|---------------|---------------|
| 0 (base) | 55% | `smooth_passes` (default: 20) | Continent-scale landforms |
| 1 (detail) | 30% | `smooth_passes / 3` (min 1) | Highland-scale features |
| 2 (noise) | 15% | `smooth_passes / 9` (min 1) | Local variation and texture |

**Algorithm for each octave:**

1. Initialize a float grid with random values in [0, 1) using a per-octave PCG32 fork
2. Run N iterations of 3x3 neighbor averaging (value smoothing): each cell becomes the mean of itself and its 8 neighbors
3. Normalize the grid to [0, 1] range
4. Multiply by the octave weight and accumulate into the final elevation grid

After combining all three octaves, the grid is normalized again.

**Island Mode Falloff:**

When `island_mode` is enabled (default: `true`), elevation near map edges is suppressed using a smoothstep function to create natural coastlines:

1. For each cell, compute the minimum distance to any edge
2. Perturb this distance with 3-octave FBM noise (frequency ~4 bumps across the shorter axis) to create organic, non-rectangular coastlines
3. Apply smoothstep: `t = t*t*(3 - 2*t)` where `t = min(1, edge_dist / edge_falloff)`
4. Multiply cell elevation by the falloff factor
5. Re-normalize after falloff to restore full [0, 1] range

The FBM noise perturbation is scaled by edge proximity: cells near the border get guaranteed strong suppression while inland coasts remain organic.

**Large Map Sharpening:**

On maps larger than 100x100, the CA smoothing kernel compresses the elevation distribution tail, resulting in fewer peaks and valleys. To compensate, a power curve is applied: `e' = e^0.85`. This gamma < 1 pulls the distribution toward extremes, restoring mountain and deep water coverage. The grid is re-normalized afterward.

### Tectonic Plates (Alternative)

When `enable_tectonics` is `true`, elevation is generated through a Voronoi-based plate simulation that produces more geologically realistic terrain:

**Step 1: Plate Setup**

- Seed N plate centers (default: 8) at random positions with random unit drift vectors
- Place continent anchors via rejection sampling: N anchors (default: 3) inset from edges with minimum distance constraints
- Classify each plate as continental or oceanic based on proximity to anchors:
  - Plates near the map border (within 20% of shorter dimension) are always oceanic
  - Plates within anchor radius of any continent anchor are continental
  - Continental plates: base elevation 0.38-0.63
  - Oceanic plates: base elevation 0.18-0.30

**Step 2: Voronoi Assignment**

- Assign each cell to its nearest plate center (squared Euclidean distance)

**Step 3: Boundary Detection and Convergence**

- Identify cells adjacent to a different plate
- Compute convergence factor: dot product of relative drift with boundary normal
  - Positive convergence = colliding plates -> mountain uplift
  - Negative convergence = diverging plates -> rift/trench

**Step 4: BFS Influence Propagation**

- Propagate boundary convergence values inland via BFS
- Spread radius = `min(w, h) / 8`, clamped to [4, 20]
- Smoothstep falloff from boundary: full influence at boundary, tapering to zero at spread radius

**Step 5: Elevation Computation**

```
elevation = base + smoothstep(boundary_influence) * 0.25 * convergence + FBM_detail
```

- FBM detail: 4-octave value noise at 8x frequency, scaled by 0.45, centered at 0
- Provides varied plate interiors

**Step 6: Post-Processing**

- 8 passes of value smoothing to soften Voronoi edges
- Island falloff (same as CA path) if enabled
- Normalize to [0, 1]
- Hard edge guarantee: if using continent anchors, force 6-cell border below `water_level * 0.7` with smoothstep transition

---

## Phase 2: Hydraulic Erosion

Particle-based water flow simulation refines the elevation grid by eroding high points and depositing sediment in valleys. This creates natural-looking river valleys and smoother coastlines.

**Algorithm:**

Thousands of virtual water droplets traverse the elevation grid. Each droplet:

1. Start at a random position within the grid
2. Compute bilinear gradient from the 2x2 neighborhood
3. Update direction with inertia blending: `dir = dir * inertia - gradient * (1 - inertia)`
4. Move one step in the computed direction
5. Based on height difference and sediment capacity:
   - If carrying excess sediment: deposit on the current cell
   - If under capacity: erode the current cell
6. Update speed from height difference, evaporate water
7. Repeat for up to 48 steps or until leaving the grid

**Internal Constants:**

| Parameter | Value | Description |
|-----------|-------|-------------|
| `inertia` | 0.3 | Direction persistence between steps |
| `capacity` | 0.2 | Sediment transport capacity multiplier |
| `erosion_rate` | 0.02 | Rate of terrain removal |
| `deposition_rate` | 0.02 | Rate of sediment settling |
| `evaporation` | 0.02 | Water loss per step |
| `max_delta` | 0.002 | Maximum elevation change per step |
| `max_total_change` | 0.03 | Maximum cumulative change per cell |
| `max_steps` | 48 | Maximum steps per droplet |

**Drop Count Scaling:**

The `erosion_drops` setting (default: 5000) targets a 160x80 reference map (12,800 cells). Actual drop count is scaled proportionally to the map area:

```
scaled_drops = drops * (map_area / 12800)
```

Minimum 100 drops regardless of map size.

**Safeguards:**

- Per-step cap (`max_delta = 0.002`) prevents deep channel gouging
- Per-cell cumulative cap (`max_total_change = 0.03`) prevents channel convergence from creating deep gouges
- Final clamp to [0, 1] without re-normalization preserves the elevation distribution

---

## Phase 3: Climate Simulation

When `enable_climate` is `true` (default), temperature and moisture grids are computed to drive Whittaker biome classification in the terrain classification phase.

### Temperature

Latitude-based with altitude lapse rate:

- **Base temperature**: Linear gradient from equator (1.0) to poles (0.3)
  - `base_temp = 1.0 - latitude * 0.7` where latitude is 0 at equator, 1 at poles
- **Altitude lapse**: `-0.3` per unit elevation
  - `temp = base_temp - elevation * 0.3`
- **Range**: Clamped to [0.0, 1.0]

The soft exponent ensures only extreme poles are truly cold, allowing most of the map to have biome variety.

### Moisture

Dual-wind sweep with orographic rain shadow effects:

**Pass 1: West-to-East (primary wind, 65% weight)**

- Start each row at moisture = 0.65
- Over water: gain +0.08 per cell (up to 1.0)
- Over land: gradual decay (multiply by 0.998)
- Uphill slopes: lose moisture proportional to slope and rain coefficient (2.0)
  - `moisture -= moisture * rain_coeff * slope`
  - With typical cell-to-cell slopes of 0.01-0.05, each uphill step drains ~2-10%
  - A 15-cell mountain range reduces moisture by ~50%
- Downhill: slight recovery (+0.002)

**Pass 2: North-to-South (secondary wind, 35% weight)**

- Weaker version of the W-E sweep (start at 0.5, weaker orographic effect at 0.7x)
- Breaks horizontal banding that a single sweep creates

**Blending:**

```
moisture = west_east * 0.65 + north_south * 0.35
```

**FBM Noise Overlay:**

- 3-octave FBM at frequency 5.0, scaled to +/-0.15
- Creates irregular biome patches and natural-looking boundaries

**Smoothing:**

- 3 passes of 3x3 neighbor averaging
- Removes harsh edges while preserving detail

---

## Phase 4: Terrain Classification

Maps continuous elevation to discrete terrain types. The algorithm differs based on whether climate simulation is enabled.

### Water and Extreme Terrain (Always Elevation-Based)

| Condition | Terrain |
|-----------|---------|
| `elevation < water_level * 0.82` | Deep Water |
| `elevation < water_level` | Shallow Water |
| `elevation < sand_level` | Sand |
| `elevation >= mountain_level + 50% of remaining` | Snow Peak |
| `elevation >= mountain_level` | Mountains |
| `elevation >= hills_level` | Hills |

Hills are always classified by elevation regardless of climate, ensuring high-elevation cells are not absorbed into savanna or forest by moisture rules.

### Size-Adaptive Mountain Threshold

The `mountain_level` default is not fixed -- it adapts to map size:

```
t = (min_dimension - 64) / (512 - 64)   // 0.0 at 64px, 1.0 at 512px
mountain_level = 0.80 - t * 0.08         // 0.80 at 64px, 0.72 at 512px
hills_level = mountain_level - 0.13      // maintains ~13% gap
```

This compensates for the CA smoothing kernel compressing the elevation tail on larger maps.

### Whittaker Biome Classification (Climate Enabled)

For mid-range elevations (between sand and hills), temperature and moisture drive biome selection:

| Condition | Terrain |
|-----------|---------|
| `temp < 0.25` | Tundra |
| `temp < 0.35 AND moist < 0.35` | Tundra |
| `temp >= 0.6 AND moist < 0.2` | Desert |
| `temp >= 0.5 AND moist < 0.15` | Desert |
| `temp >= 0.5 AND moist < 0.3` | Savanna |
| `moist < 0.2` (any warm temp) | Savanna |
| `moist >= 0.40` | Forest |
| Everything else | Plains |

### Pure Elevation Bands (Climate Disabled)

When climate is off, mid-range elevation uses simple bands:

| Condition | Terrain |
|-----------|---------|
| `elevation < plains_level` | Plains |
| `elevation < hills_level` | Hills |
| Otherwise | Mountains |

---

## Phase 5: River Carving

Rivers start from high-elevation cells and walk downhill with a random bias, creating natural meandering paths.

**Algorithm:**

1. Find a random source cell above `hills_level` (up to 300 attempts)
2. Walk downhill, recording the path:
   - At each step, collect all 8 unvisited neighbors
   - Sort by ascending elevation (insertion sort, max 8 elements)
   - Pick with bias: 60% chance of absolute lowest, 40% pick randomly from top 3
3. Stop when reaching water, a visited cell, or running out of candidates
4. If path length >= `min_river_length` (default: 12), carve the path:
   - Set all path cells to `TERRAIN_SHALLOW_WATER`
   - Lower elevation to `water_level * 0.8` so rivers sit correctly in the landscape
5. Discard short rivers

The 60/40 bias creates natural meanders without losing the overall downhill flow direction.

**Configuration:**

| Setting | Default | Description |
|---------|---------|-------------|
| `enable_rivers` | `true` | Enable river carving |
| `river_count` | 3 | Number of river carving attempts |
| `min_river_length` | 12 | Minimum path length to keep a river |

---

## Phase 6: Swamp Generation

Creates marshy wetlands around water edges using binary cellular automata.

**Algorithm:**

1. **Build eligibility mask**: Only `TERRAIN_PLAINS` cells within 3 tiles of any water (deep or shallow)
2. **Random fill**: Seed eligible cells at `swamp_spread` probability (default: 0.4)
3. **CA smoothing**: B4/S3 rules (birth at 4+ neighbors, survive at 3+ neighbors), run for `swamp_smooth_passes` iterations (default: 3)
4. **Re-mask**: After each CA iteration, clear any swamp that drifted to ineligible cells
5. **Apply**: Set surviving cells to `TERRAIN_SWAMP`

The B4/S3 rule set produces natural, blobby marshlands that cling to coastlines and river banks.

**Configuration:**

| Setting | Default | Description |
|---------|---------|-------------|
| `enable_swamp` | `true` | Enable swamp generation |
| `swamp_spread` | 0.4 | Initial fill probability on eligible cells |
| `swamp_smooth_passes` | 3 | Number of CA iterations |

---

## Phase 7: Forest Overlay

Binary cellular automata overlay on eligible terrain, with jungle and shrub post-processing.

### Forest Generation

1. **Eligible terrain**: Plains, Hills, and Savanna cells only
2. **Initial seeding**:
   - Base density from `forest_density` (default: 0.48, boosted to 0.55 on small maps < 96px)
   - When climate is enabled: density modulated by local moisture: `density * (0.6 + 0.4 * moisture)`
3. **CA smoothing**: B5/S4 rules (birth at 5+ neighbors, survive at 4+), run for `forest_smooth_passes` iterations (default: 4)
4. **Re-masking**: After each iteration, clear forest on ineligible terrain to prevent spread into water, sand, or mountains
5. **Apply**: Set surviving cells to `TERRAIN_FOREST`

### Post-Processing: Jungle

When `enable_jungle` is `true` (default):

- Any `TERRAIN_FOREST` cell within 2 tiles of water (deep, shallow) or swamp is upgraded to `TERRAIN_JUNGLE`
- Jungle blocks line of sight, unlike regular forest

### Post-Processing: Shrub

When `enable_shrubs` is `true` (default):

- Forest cells with fewer than 3 dense neighbors (forest or jungle) in their 8-cell neighborhood are downgraded to `TERRAIN_SHRUB`
- Creates natural sparse vegetation edges around dense forest clusters

**Configuration:**

| Setting | Default | Description |
|---------|---------|-------------|
| `enable_forest` | `true` | Enable forest generation |
| `forest_density` | 0.48 | Initial fill ratio (0.55 on small maps) |
| `forest_smooth_passes` | 4 | Number of CA iterations |
| `enable_jungle` | `true` | Upgrade forest near water to jungle |
| `enable_shrubs` | `true` | Downgrade sparse forest edges to shrub |

---

## Phase 8: Villages and Ruins

Scatter rare points of interest on eligible terrain, serving as anchor points for the road network.

### Village Placement

1. **Build candidate list**: All cells that are:
   - `TERRAIN_PLAINS`, `TERRAIN_SHRUB`, or `TERRAIN_SAVANNA`
   - At least 10 tiles from any map edge
   - At least 8 tiles from any water (deep or shallow)
2. **Fisher-Yates shuffle** the candidate list for randomness
3. **Place villages** with distance constraint: each village must be at least `min_village_distance` tiles (default: 20, Euclidean) from all previously placed villages
4. Up to `village_count` (default: 3) villages placed

### Ruins Placement

After villages:

- Target: 1-2 ruins (proportional to village count)
- Eligible terrain: `TERRAIN_HILLS` only
- Very sparse: only 0.5% of eligible cells considered
- Same minimum distance constraint from all POIs (villages + other ruins)

### POI Storage

All placed POI positions are stored in the builder's `poi_x[]`/`poi_y[]` arrays (max 32 entries) for use by the road phase.

---

## Phase 9: Road Network

Connects villages and ruins with cost-weighted trails using bucket-queue BFS pathfinding.

### Terrain Movement Costs

| Cost | Terrain Types |
|------|---------------|
| 1 | Plains, Sand, Road, Savanna |
| 2 | Shrub, Tundra |
| 3 | Hills, Ruins, Desert |
| 4 | Forest, Jungle |
| Impassable | Deep Water, Shallow Water, Mountains, Snow Peak, Swamp, Village |

### Algorithm

1. **MST-like connectivity**: Start with the first POI connected
2. Repeatedly find the nearest unconnected POI to any connected POI (squared Euclidean)
3. Connect them using bucket-queue BFS (Dijkstra approximation with integer costs):
   - Max cost per step is 4, so `4 * (w + h)` buckets suffice
   - Standard priority-queue BFS with terrain costs
4. Trace the shortest path and set cells to `TERRAIN_ROAD`
5. Roads do not overwrite: villages, ruins, water, mountains, snow peaks, or swamp

This produces a minimum spanning tree of roads connecting all POIs.

---

## OverlandSettings Reference

Complete settings struct with all configurable parameters:

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `width` | `int` | (required) | Map width in cells |
| `height` | `int` | (required) | Map height in cells |
| `seed` | `uint32_t` | 0 (time-based) | PRNG seed for deterministic generation |
| `smooth_passes` | `int` | 20 | Base octave CA iterations (more = smoother) |
| `water_level` | `float` | 0.38 | Elevation below which is water |
| `sand_level` | `float` | 0.40 | Narrow beach band threshold |
| `plains_level` | `float` | 0.55 | Grassland ceiling (climate disabled) |
| `hills_level` | `float` | size-adaptive | Rolling hills ceiling (mountain_level - 0.13) |
| `mountain_level` | `float` | size-adaptive | Mountain threshold (0.80 at 64px, 0.72 at 512px) |
| `island_mode` | `bool` | `true` | Apply edge falloff for natural coastlines |
| `edge_falloff` | `float` | 22% of min(w,h) | Cells before full falloff at edges |
| `enable_rivers` | `bool` | `true` | Enable river carving |
| `river_count` | `int` | 3 | Number of river carving attempts |
| `min_river_length` | `int` | 12 | Discard rivers shorter than this |
| `enable_forest` | `bool` | `true` | Enable forest CA overlay |
| `forest_density` | `float` | 0.48 (0.55 small) | Initial fill ratio for forest CA |
| `forest_smooth_passes` | `int` | 4 | Forest CA iterations |
| `enable_swamp` | `bool` | `true` | Enable swamp generation |
| `swamp_spread` | `float` | 0.4 | Swamp initial fill probability |
| `swamp_smooth_passes` | `int` | 3 | Swamp CA iterations |
| `enable_jungle` | `bool` | `true` | Upgrade forest near water to jungle |
| `enable_shrubs` | `bool` | `true` | Downgrade sparse forest edges to shrub |
| `enable_villages` | `bool` | `true` | Enable village/ruins placement |
| `village_count` | `int` | 3 | Maximum village placement attempts |
| `min_village_distance` | `int` | 20 | Minimum tiles between villages |
| `enable_roads` | `bool` | `true` | Connect POIs with roads |
| `enable_tectonics` | `bool` | `false` | Use tectonic plate elevation (vs CA) |
| `plate_count` | `int` | 8 | Number of tectonic plates |
| `continent_count` | `int` | 3 | Number of continent anchors (0 = legacy random) |
| `enable_erosion` | `bool` | `true` | Enable hydraulic erosion |
| `erosion_drops` | `int` | 5000 | Erosion particle count (scaled by map area) |
| `enable_climate` | `bool` | `true` | Enable temperature/moisture simulation |

Use `overland_default_settings(width, height)` to get a fully initialized settings struct with sensible defaults for the given dimensions.

---

## API Reference

### Lifecycle

```c
/* Get default settings for given dimensions */
OverlandSettings overland_default_settings(int width, int height);

/* Create a new builder with the given settings */
OverlandBuilder *overland_create(OverlandSettings settings);

/* Destroy builder and free all memory */
void overland_destroy(OverlandBuilder *b);

/* Re-initialize with new settings (reuses allocation if same size) */
void overland_init(OverlandBuilder *b, OverlandSettings settings);
```

### Generation

```c
/* Advance one phase, return true when complete */
bool overland_step(OverlandBuilder *b);

/* Run all phases to completion */
void overland_generate(OverlandBuilder *b);
```

### Phase Query

```c
/* Get current generation phase */
OverlandPhase overland_get_phase(const OverlandBuilder *b);

/* Check if generation is complete */
bool overland_is_complete(const OverlandBuilder *b);
```

### Accessors

```c
/* Get terrain type at position (returns TERRAIN_DEEP_WATER if out of bounds) */
TerrainType overland_get_terrain(const OverlandBuilder *b, int x, int y);

/* Get elevation at position (returns 0.0 if out of bounds) */
float overland_get_elevation(const OverlandBuilder *b, int x, int y);

/* Get map dimensions */
int overland_get_width(const OverlandBuilder *b);
int overland_get_height(const OverlandBuilder *b);

/* Direct grid pointers (width * height elements, row-major) */
const TerrainType *overland_get_terrain_grid(const OverlandBuilder *b);
const float *overland_get_elevation_grid(const OverlandBuilder *b);

/* Climate grids (NULL if climate disabled or not yet computed) */
const float *overland_get_moisture_grid(const OverlandBuilder *b);
const float *overland_get_temperature_grid(const OverlandBuilder *b);
```

### Gameplay Queries

```c
/* Returns false for Deep Water, Mountains, Snow Peak */
bool overland_is_walkable(TerrainType type);

/* Returns true for Mountains, Snow Peak, Jungle */
bool overland_blocks_sight(TerrainType type);
```

### Visual Appearance

```c
/* Returns pointer to static appearance table entry (do not free) */
const TerrainAppearance *overland_get_appearance(TerrainType type);

/* Returns human-readable terrain name */
const char *overland_terrain_name(TerrainType type);
```

---

## Usage Example

```c
/* Create default settings for a 160x80 map */
OverlandSettings settings = overland_default_settings(160, 80);
settings.seed = 42;
settings.enable_tectonics = true;
settings.river_count = 5;

/* One-shot generation */
OverlandBuilder *builder = overland_create(settings);
overland_generate(builder);

/* Access results */
for (int y = 0; y < 80; y++) {
    for (int x = 0; x < 160; x++) {
        TerrainType t = overland_get_terrain(builder, x, y);
        const TerrainAppearance *app = overland_get_appearance(t);
        /* render with app->codepoint, app->fg_r/g/b, app->bg_r/g/b */
    }
}

/* Or step-by-step for progress display */
OverlandBuilder *b2 = overland_create(settings);
while (!overland_step(b2)) {
    printf("Phase: %d\n", overland_get_phase(b2));
}

overland_destroy(builder);
overland_destroy(b2);
```

---

## Diagnostic Tools

Two standalone tools are available for analyzing and tuning the overland generator:

- **`overland_analyze`** -- Captures per-phase elevation/terrain snapshots, scores against target distributions, aggregates across seeds, and prints actionable tuning advice. Build with `cmake --build <dir> --target overland_analyze`.

- **`overland_batch`** -- Batch generation tool for seed sweeps, useful for validating that parameter changes produce consistently good maps across many seeds.

---

## Redbull Editor Integration

The overland generator is accessible in the redbull editor via a floating parameter panel. See the redbull documentation for details on the editor workflow.

- Open the generator panel: click "Overland" in the left panel Generate section, or press `Ctrl+G`
- Adjust parameters via sliders: width/height (20-300 / 20-200), seed, all thresholds, feature toggles
- Generate: fills the active canvas layer with terrain; canvas auto-resizes if dimensions differ
- Hand-edit the generated terrain in the editor, then `Ctrl+S` to export to rlc for hot-reload

The CP437 round-trip is handled automatically: the generator stores Unicode codepoints internally, `unicode_to_cp437()` converts for the editor canvas, and rlc's `.xp` importer converts back via `cp437_to_unicode[]`.

---

## Related Pages

- [Dungeon Generation](/rlc/dungeon-generation) -- BSP and physics dungeon generators in the same library
- [Architecture](/rlc/architecture) -- System overview, rendering pipeline, coordinate system
- [Turn System](/rlc/turn-system) -- Gameplay mechanics and mob spawning
