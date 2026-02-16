# RLC Project Overview

RLC is a sandbox roguelike built with C, SDL3, and Flecs ECS. It combines procedural dungeon generation with a live-editing pipeline: design maps in the **redbull** CP437 tile editor, press Ctrl+S to export, and watch them hot-reload into the running game. Think "Gary's Mod, the Roguelike" -- procedural generation and hand-crafted maps coexist seamlessly.

## Tech Stack

| Technology | Role |
|---|---|
| **C11** | Core language, compiled with `-Wall -Wextra -Wpedantic` |
| **SDL3** | Graphics, input, and window management (static build, Wayland) |
| **Flecs** | Entity Component System for all game logic, queries, observers, prefabs, JSON serialization, REST API |
| **stb_truetype** | TTF font rendering with Unicode and Nerd Font support |
| **zlib** | Gzip decompression for RexPaint `.xp` file import |
| **CMake** | Build system with FetchContent for SDL3 and Flecs |
| **glslc** | GLSL to SPIR-V shader compilation (Vulkan 1.0 target) |

## Companion Tool: redbull

**redbull** is a companion CP437 tile editor built on the same Flecs + SDL3 stack. It provides:

- GPU-accelerated tilemap rendering via the shared `libtilemap` library
- Multi-layer tile editing with RexPaint `.xp` export
- Integrated procedural generation (overland terrain) with a floating parameter-tuning UI panel
- Live export to RLC via Ctrl+S -- the running game detects the file change via inotify and hot-reloads the map in a single frame

## Shared Libraries

RLC uses four shared static libraries under `lib/`, each consumed by both RLC and redbull via CMake `add_subdirectory()` with PUBLIC include propagation.

| Library | Purpose | Dependencies |
|---|---|---|
| **libdungeon** | Procedural generators: BSP, physics-based, overland terrain | Zero (pure algorithmic C) |
| **libmobs** | Mob data layer: CSV parsers, struct definitions, lookup functions | Zero (pure C11) |
| **libecs** | Shared Flecs ECS components, tags, prefabs, JSON scene IO, script loading | Flecs + libmobs |
| **libtilemap** | GPU tilemap rendering | SDL3 |
| **libui** | Unified UI rendering: text cache, per-size fonts, Clay SDL3 backend | SDL3 + SDL3_ttf |

## Project Layout

| Directory | Description |
|---|---|
| `src/` | Core game systems (turn logic, FOV, pathfinding, tweens, items, gas, wall autotile) |
| `src/app/` | App lifecycle: `core.c` (init/shutdown), `input.c` (events), `render.c` (pipeline), `world.c` (dungeon init), `ui.c` |
| `include/` | All RLC headers (`rlc_*.h`) |
| `lib/libdungeon/` | Procedural generators (BSP, physics, overland) |
| `lib/libmobs/` | Mob data layer (monster database, mob groups) |
| `lib/libecs/` | Shared ECS components (Appearance, GridPosition, tags, prefabs, scene IO) |
| `lib/libtilemap/` | GPU tilemap rendering shared between RLC and redbull |
| `assets/data/` | CSV data files: `tiles.csv`, `monsters.csv`, `mob_groups.csv` |
| `assets/config/` | Runtime configuration: `app.cfg` |
| `assets/shaders/` | GLSL fragment/compute shaders (FOV, tint, scanlines, bloom, radial light, terminal) |
| `assets/fonts/` | TrueType fonts for glyph rendering |
| `assets/maps/` | `.xp` and JSON map files (hot-reload target directory) |
| `assets/prefabs/` | Flecs script files (`.flecs`) for declarative prefab definitions |
| `bench/` | Benchmarks (entity spawn throughput) |

## Quick Start

### System Dependencies (Fedora)

```bash
sudo dnf install SDL3-devel SDL3_ttf-devel SDL3_image-devel zlib-devel
```

A Vulkan-capable GPU and the `glslc` shader compiler (from the Vulkan SDK or `shaderc` package) are required for shader compilation.

### Build and Run

```bash
cmake -B cmake-build-debug -DCMAKE_BUILD_TYPE=Debug
cmake --build cmake-build-debug -j$(nproc)
./cmake-build-debug/roguelike_c
```

The build system fetches SDL3 and Flecs via CMake FetchContent (requires internet on first build). Shaders are compiled from GLSL to SPIR-V during the build, and assets are copied to the build directory automatically.

### Configuration

Runtime settings are in `assets/config/app.cfg`. Key settings include:

- `dungeon.type`: `bsp` (default) or `physics`
- Window dimensions, FOV range, and other gameplay parameters

## Debug Keys

| Key | Effect |
|---|---|
| **F3** | Trigger sonar pulse -- expanding cyan ring that reveals unexplored map |
| **F4** | Toggle sparkle effect -- random floor tiles flash white (enabled by default) |
| **F7** | Toggle radial lighting -- distance-based smoothstep falloff (enabled by default) |
| **F8** | Toggle scanline effect -- GPU CRT scanlines with phosphor glow (enabled by default) |
| **F9** | Toggle FOV shader -- field-of-view masking with scanner ring |
| **F10** | Toggle bloom effect -- bright pixel glow via 3-pass post-processing (enabled by default) |
| **F11** | Toggle floor tint -- HSV-based color overlay |
| **F12** | Dump visibility debug info |
| **Ctrl+S** | Save current map to JSON |
| **Ctrl+L** | Load map from JSON |
| **ESC** | Quit game |

### redbull Editor Keys

| Key | Effect |
|---|---|
| **Ctrl+S** | Export visible layers to `live_edit.xp` (triggers RLC hot-reload) |
| **Ctrl+G** | Open/close overland generator panel |

## Live Editing Workflow

1. Open **redbull** editor alongside **RLC** game.
2. Draw walls with `#`, leave floors empty (space), place `@` for player spawn.
3. Optionally switch to layer 1 and draw mob markers: `R` (Rat), `G` (Goblin), `O` (Orc), `B` (Bat), `S` (Skeleton).
4. Press **Ctrl+S** in redbull -- exports to `assets/maps/live_edit.xp`.
5. RLC detects the file change via inotify and hot-reloads the map.
6. Player appears at the `@` position (or first floor tile if no `@`).

What you draw in the editor is what you see in the game. Editor glyphs and colors are preserved exactly (WYSIWYG), with floor scatter only applied to the default middle-dot floor codepoint `0x00B7`.

## Design Philosophy

### Sandbox Roguelike

Procedural generation and hand-crafted maps coexist through the `DungeonContext` abstraction. The live editor pipeline lets you design in redbull, play in RLC, and iterate in seconds. The `@` spawn marker convention bridges editor intent and game mechanics.

### Responsiveness First

Input lag is eliminated through careful tween lock placement. The `PlayerActionSystem` has no tween lock, allowing instant input queuing during animations. Phase transitions block turn advancement until animations complete, but player keypresses always register immediately. All movement directions (cardinal and diagonal) have equal energy cost (100) for consistent input.

### Data-Driven Design

Tile properties are defined in CSV (`assets/data/tiles.csv`), not hardcoded. Monster stats come from `assets/data/monsters.csv`. Mob group spatial arrangements are in `assets/data/mob_groups.csv`. Per-entity fog of war brightness, configurable energy costs, and regen rates keep the game tunable without recompilation.

### Visual Clarity

Unexplored areas render as pure black. Fog of war dims tiles to 0.25 brightness. TTF font rendering provides crisp glyphs with full Unicode support. Smooth tweened movement interpolates between grid cells. A multi-pass GPU shader pipeline adds CRT scanlines, bloom, and radial lighting for atmosphere.

## Documentation

- [Architecture Overview](/rlc/architecture) -- ECS patterns, coordinate system, component reference, shared library dependency graph
- [Rendering Pipeline](/rlc/rendering) -- GPU post-processing chain, shader effects, fog of war, visual effects
- [Dungeon Generation](/rlc/dungeon-generation) -- BSP and physics generators, DungeonContext abstraction, cellular automata, prefab rooms
