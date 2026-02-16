# Belief Polarization Engine

## Overview

The Belief Polarization Engine is a multi-space Schelling model integrated into the roguelike's ECS architecture. Agents hold beliefs in up to 4 independent **belief spaces** (Economic, Social, Spiritual, Tribal), where each belief is a 3D vector in [-1, +1]^3. Agents attract toward belief-similar neighbors and repel from belief-dissimilar neighbors, producing emergent polarization dynamics on the game grid.

The engine spans four layers of the codebase:

- **Pure math** (`lib/libsocial/`) -- distance, drift, and color mapping with zero dependencies
- **ECS components** (`lib/libecs/`) -- `BeliefVec` and `BeliefAgent` type/tag definitions
- **Game systems** (`src/belief_systems.c`) -- the `BeliefInteractionSystem` Flecs system and agent spawning
- **UI panel** (`src/belief_panel.c`) -- Clay-based visualization with 3D orbit view, stats, and parameter sliders

---

## Belief Spaces

Each agent carries a `BeliefVec` with up to 4 independent belief vectors. The spaces have distinct default tuning parameters, reflecting different social dynamics:

| Space | Index | Default Threshold | Default Drift | Default Weight |
|-------|:-----:|:-----------------:|:-------------:|:--------------:|
| Economic | 0 | 0.80 | 0.020 | 1.0 |
| Social | 1 | 0.90 | 0.015 | 0.8 |
| Spiritual | 2 | 0.70 | 0.010 | 0.6 |
| Tribal | 3 | 1.00 | 0.025 | 0.5 |

- **Threshold** controls the boundary between "similar" and "dissimilar" in that space.
- **Drift** controls how fast beliefs converge within clusters (echo-chamber speed).
- **Weight** controls how much that space influences physical movement on the grid.

---

## Core Algorithm (BeliefInteractionSystem)

The `BeliefInteractionSystem` runs once per round for each agent that has the `MyTurn` tag. The algorithm has four phases:

### 1. Neighbor Scan

An O(n) scan over all belief agents finds neighbors within `interaction_radius` (Manhattan distance, default 12). The system builds a snapshot array of all agents' belief vectors and grid positions at the start of each tick to avoid iterator invalidation.

### 2. Per-Space Force Accumulation

For each neighbor within range, each belief space is evaluated independently:

- **Similar** (belief distance < threshold): accumulate an **attractive** force toward the neighbor, weighted by the space's `weight` parameter.
- **Dissimilar** (belief distance >= threshold): accumulate a **repulsive** force away from the neighbor, weighted by the space's `weight` parameter.

Forces from all spaces and all neighbors are summed into a single 2D movement vector.

The nearest similar and nearest dissimilar neighbor per space are tracked for the drift phase.

### 3. Movement

The accumulated force vector is reduced to a grid step via `sign()`:

- If significant force exists (magnitude > 0.01), the agent steps one tile in the force direction.
- If no significant force exists, the agent has a **30% chance of random wander** (picks a random cardinal direction).
- Movement is validated against the dungeon grid (must be `TILE_FLOOR`) and occupancy (no stacking).

### 4. Belief Drift

After movement, beliefs evolve through a dual-drift mechanism:

- **Convergent drift**: beliefs move toward the nearest similar neighbor at `drift_rate`. This creates echo chambers where clusters of similar agents reinforce each other's beliefs.
- **Polarizing drift**: beliefs move AWAY from the nearest dissimilar neighbor at `-drift_rate * 0.5`. This prevents clusters from locking permanently.

The polarizing drift is the key to emergent dynamics. Without it, clusters converge in all spaces simultaneously and freeze. With it, agents at cluster boundaries who are similar in one space but dissimilar in another get their beliefs pushed apart, enabling siphoning between groups and ongoing instability.

```
Convergent:  self.belief += (nearest_similar.belief - self.belief) * rate
Polarizing:  self.belief += (nearest_dissimilar.belief - self.belief) * (-rate * 0.5)
```

All belief axes are clamped to [-1, +1] after drift.

---

## Key Parameters

| Parameter | Range | Effect |
|-----------|-------|--------|
| `similarity_threshold` | 0.1 -- 3.5 | Below = similar (attract), above = dissimilar (repel). Low values produce many small clusters. High values produce few large clusters. At ~3.5 all agents consider each other similar, collapsing to a single cluster. |
| `drift_rate` | 0.001 -- 0.100 | Echo-chamber speed. Higher values accelerate both convergence within clusters AND polarization between clusters. |
| `weight` | 0.0 -- 2.0 | Movement influence multiplier per space. Setting to 0.0 means the space has no effect on movement (drift still operates). |
| `interaction_radius` | 1 -- 30 | Manhattan distance for the neighbor scan. Larger values create more global dynamics; smaller values create more local interactions. |

---

## Architecture

### ECS Components (lib/libecs)

Defined in `lib/libecs/include/rlc_social.h`:

```c
#define MAX_BELIEF_SPACES 4

typedef struct BeliefVec {
    float x[MAX_BELIEF_SPACES];  /* [-1.0, +1.0] per axis per space */
    float y[MAX_BELIEF_SPACES];
    float z[MAX_BELIEF_SPACES];
    int space_count;             /* Active spaces (1..MAX_BELIEF_SPACES) */
} BeliefVec;
```

- **`BeliefVec`** (component): Per-space belief vectors. Each space is a 3D point in [-1,+1]^3.
- **`BeliefAgent`** (tag): Marks entities as participants in the belief simulation.
- **`BeliefConfig`** (singleton): Global simulation parameters -- space count, interaction radius, and per-space threshold/drift/weight arrays.

### Configuration Types (include/rlc_belief_systems.h)

```c
typedef struct BeliefSpaceConfig {
    float similarity_threshold;
    float drift_rate;
    float weight;
} BeliefSpaceConfig;

typedef struct BeliefConfig {
    int space_count;
    float interaction_radius;
    BeliefSpaceConfig spaces[MAX_BELIEF_SPACES];
} BeliefConfig;
```

### Library Functions (lib/libsocial)

Pure math functions in `lib/libsocial/include/social_belief.h` with zero dependencies:

| Function | Description |
|----------|-------------|
| `social_belief_random(seed)` | Deterministic PCG32 agent initialization. Returns a `BeliefVector` with each axis in [-1,+1]. |
| `social_belief_distance(a, b)` | Euclidean distance between two belief vectors. Range: [0.0, ~3.46] (sqrt(12) for opposite corners). |
| `social_belief_drift_toward(self, other, rate)` | Linear interpolation: `self += (other - self) * rate`. Clamps to [-1,+1]. Use negative rate to drift away (polarize). |
| `social_belief_to_rgb(b, r, g, b)` | Maps [-1,+1]^3 to RGB [40,255]^3. Floor of 40 prevents invisible agents on dark backgrounds. |

### System Files

| File | Purpose |
|------|---------|
| `src/belief_systems.c` | `BeliefInteractionSystem` ECS system + `rlc_spawn_belief_agents()` spawn function |
| `src/belief_panel.c` | Clay UI panel with 3D orbit view, stats display, space tabs, and parameter sliders |
| `include/rlc_belief_systems.h` | `BeliefConfig`, `BeliefSpaceConfig` types and public API declarations |
| `include/rlc_belief_panel.h` | `BeliefPanel`, `BeliefSnapshot`, `BeliefStats`, `BeliefOrbitCamera` types |
| `lib/libsocial/include/social_belief.h` | Pure math function declarations |
| `lib/libsocial/src/social_belief.c` | Pure math implementations (PCG32, distance, drift, color) |
| `lib/libecs/include/rlc_social.h` | `BeliefVec` component and `BeliefAgent` tag declarations |

---

## Agent Spawning

`rlc_spawn_belief_agents()` places agents on random floor tiles within the arena. Each agent receives:

- **`GridPosition`** + **`RenderPosition`**: Tile location and smooth interpolation target
- **`Appearance`**: Codepoint `0x6F` (`o`), with RGB foreground color derived from Economic (space 0) beliefs via `social_belief_to_rgb()`
- **`Energy`** + **`Actor`**: Standard turn system integration (gain 100 energy per tick, speed 100)
- **`BeliefVec`**: Independently seeded per-space beliefs. Each space uses a unique seed: `base_seed + agent_index * MAX_BELIEF_SPACES + space_index`
- **`BeliefAgent`** + **`Npc`** tags

---

## Statistics and Metrics

The belief panel computes two metrics per space, refreshed every 0.5 seconds:

### Cluster Counting

Uses BFS flood-fill in belief space. Two agents belong to the same cluster if a chain of agents connects them where every consecutive pair has belief distance below the space's similarity threshold.

The algorithm iterates unvisited agents, BFS-expands to all reachable similar agents, and counts connected components. Complexity is O(n^2) per space.

### Average Distance

Sampled from 200 random pairs (or all pairs if fewer than 20 agents) to avoid O(n^2) exhaustive computation. Reports the mean Euclidean distance in the selected belief space.

---

## UI Panel

The belief panel is a floating Clay UI element on the right side of the screen (340px wide). It contains:

- **Space tabs**: Switch between Economic, Social, Spiritual, and Tribal views. Stats and sliders update per-space; the 3D view shows agents colored by the selected space.
- **3D orbit view**: A 260px-tall custom render element showing a wireframe [-1,+1]^3 cube with RGB axis lines and agent dots. Supports mouse drag to orbit and scroll to zoom. Auto-rotates when not dragging.
- **Speed controls**: 7 preset speed levels (Paused, 0.25x, 0.5x, 1.0x, 2.0x, 4.0x, 8.0x).
- **Stats section**: Agent count, cluster count, average distance, and round number.
- **Parameter sliders**: Similarity threshold, drift rate, weight (per-space), and interaction radius (global). Changes are pushed to the `BeliefConfig` ECS singleton every frame.

---

## Arena Mode (Dungeon Type 4)

The belief simulation uses a dedicated `ArenaBuilder` from `lib/libdungeon/`. An arena is a simple bounded rectangle: all interior cells are floor, all edge cells are walls.

- **DungeonContext type**: 4
- **Builder**: `ArenaBuilder` (completes in 1 step)
- **Default size**: 120 x 40
- **Auto-enables**: Daylight mode and free camera

The arena provides the spatial grid that agents move on. The `BeliefInteractionSystem` queries the `DungeonContext` (retrieved via `ecs_get_ctx()`) to validate movement targets as `TILE_FLOOR`.

---

## Headless Test Harness (tools/belief_test.c)

A standalone command-line tool that runs the real `BeliefInteractionSystem` without SDL or graphics. It exercises the exact same ECS code path as the game, making it suitable for regression testing and parameter exploration.

**Build:**

```bash
cmake --build cmake-build-debug --target belief_test
```

### How It Works

1. Creates a headless Flecs world (no REST API, no stats)
2. Registers all game components via `rlc_ecs_register_components_only()`
3. Registers the real `BeliefInteractionSystem` via `rlc_belief_systems_register()`
4. Creates an `ArenaBuilder` for the spatial grid
5. Spawns agents via the real `rlc_spawn_belief_agents()`
6. Each round: manually grants `Energy` (accumulator = ACTION_COST) and `MyTurn` tags, then calls `ecs_progress()` to run the system
7. At configured intervals, snapshots belief vectors from ECS, computes BFS cluster stats, and outputs a CSV row

### CLI Options

| Flag | Default | Description |
|------|---------|-------------|
| `--agents N` | 400 | Agent count |
| `--rounds N` | 1000 | Simulation rounds |
| `--seed N` | 42 | RNG seed (deterministic) |
| `--width N` | 120 | Grid width |
| `--height N` | 40 | Grid height |
| `--spaces N` | 4 | Active belief spaces (1-4) |
| `--radius V` | 12.0 | Interaction radius |
| `--threshold S V` | per-space defaults | Set space S similarity threshold |
| `--drift S V` | per-space defaults | Set space S drift rate |
| `--weight S V` | per-space defaults | Set space S weight |
| `--interval N` | 10 | Print stats every N rounds |
| `--sweep PARAM=MIN:MAX:STEP` | none | Parameter sweep (up to 2 dimensions) |
| `--no-header` | false | Suppress CSV header |
| `--progress` | false | Print progress to stderr |

### CSV Output Format

Standard mode outputs one row per interval with per-space cluster counts and average distances:

```
round,eco_clusters,eco_dist,soc_clusters,soc_dist,spi_clusters,spi_dist,tri_clusters,tri_dist
0,1,1.331,1,1.263,1,1.337,1,1.309
100,2,1.817,1,1.754,1,1.613,3,2.065
```

Sweep mode prepends the swept parameter columns:

```
round,drift_rate,eco_clusters,eco_dist,...
```

### Parameter Sweeps

The `--sweep` flag accepts `PARAM=MIN:MAX:STEP` syntax. Up to 2 sweep dimensions can be combined (Cartesian product). Sweepable parameters: `drift_rate`, `threshold`, `weight`, `radius`, `agents`, `spaces`. Sweep values apply uniformly to all spaces.

### Verified Behaviors (from test results)

| Test | Observation |
|------|-------------|
| **Threshold sweep (0.3 to 3.0)** | Low threshold (0.3): 33-58 clusters. Medium (0.9): 2-7 clusters. High (3.0): 1 cluster with distances converging to ~1.0. |
| **Drift rate sweep (0.005 to 0.050)** | Higher drift produces more clusters AND larger inter-cluster distances. Polarization accelerates with drift rate. At 0.050: 10-13 clusters vs 1-3 at 0.005. |
| **Weight isolation (eco=2.0, rest=0)** | Movement driven only by Economic space. Cluster count in eco (11) much higher than zero-weight spaces (1-4). Drift still operates on all spaces regardless of weight. |
| **Single space mode (--spaces 1)** | Clear cluster formation: 1 cluster at round 0 grows to ~11 clusters over 500 rounds. |

### Example Workflows

```bash
# Basic run with progress
./belief_test --rounds 500 --agents 200 --interval 50 --progress

# Single-space regression test
./belief_test --spaces 1 --rounds 500 > single_space.csv

# Drift rate parameter sweep
./belief_test --sweep drift_rate=0.005:0.050:0.005 --rounds 300

# 2D sweep: drift vs threshold
./belief_test --sweep drift_rate=0.01:0.05:0.01 --sweep threshold=0.5:2.0:0.25

# Pipe to Python for plotting
./belief_test --rounds 1000 > results.csv
python3 -c "import pandas as pd; pd.read_csv('results.csv').plot(x='round', y='eco_clusters')"
```

---

## CMake Target

```cmake
add_executable(belief_test
    tools/belief_test.c
    src/ecs_components.c
    src/appearance.c
    src/tile_components.c
    src/items.c
    src/belief_systems.c
    src/turn_manager.c
)
target_include_directories(belief_test PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/include
    ${CMAKE_CURRENT_SOURCE_DIR}/src
)
target_link_libraries(belief_test PRIVATE
    rlc_shared dungeon social flecs::flecs_static m
)
```

Link dependencies:

| Library | Purpose |
|---------|---------|
| `rlc_shared` | Flecs component module (BeliefVec, GridPosition, Energy, etc.) |
| `dungeon` | ArenaBuilder for the spatial grid |
| `social` | Belief math functions (distance, drift, color) |
| `flecs::flecs_static` | ECS runtime |
| `m` | Math library (sqrt, fabs) |

The target follows the same pattern as `bench_spawn`: it compiles a minimal set of `.c` files from `src/` that provide component registration and system logic, linked against the shared libraries.

---

## Implementation Notes

### Turn System Integration

Belief agents use the standard energy/turn system. Each agent has `Energy { .accumulator = 0, .gain_per_tick = 100 }` and `Actor { .speed = 100 }`. The `BeliefInteractionSystem` checks for the `MyTurn` tag and consumes `ACTION_COST` (1200) energy per action. In the headless harness, turns are granted manually by setting `accumulator = ACTION_COST` and adding the `MyTurn` tag.

### Occupancy Checking

Movement validation includes an O(n) occupancy scan over the agent snapshot array. This prevents agents from stacking on the same tile. The scan uses the snapshot (not live ECS queries) to avoid iterator invalidation during the system callback.

### Agent Appearance

Agents render as `o` (codepoint 0x6F, always in the CP437 atlas). Foreground color is derived from the Economic space (space 0) belief vector via `social_belief_to_rgb()`, which maps [-1,+1]^3 to RGB [40,255]^3. The floor of 40 prevents agents from being invisible on dark backgrounds.

### Belief Independence

Each belief space is seeded independently: `seed + agent_index * 4 + space_index`. This ensures that agents with similar Economic beliefs do not automatically have similar Social beliefs, which is essential for cross-space tension to emerge.
