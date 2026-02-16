# Redbull Editor Overview

Redbull is a companion CP437 tile editor purpose-built for the [rlc roguelike project](/rlc/home). It provides a GPU-accelerated canvas for designing tile-based maps that can be exported directly into the running game via a hot-reload pipeline. Built on the same core stack as rlc (C11, SDL3, Flecs ECS), redbull shares several libraries with the game, enabling seamless data interchange between editor and runtime.

---

## What It Is

Redbull is a dedicated tile editor for creating, editing, and exporting CP437-encoded maps. Its primary purpose is to serve as the design-time counterpart to rlc's runtime: you draw maps in redbull, press Ctrl+S, and the running game instantly loads your changes. This transforms rlc from a purely procedural roguelike into a sandbox where hand-crafted levels coexist with procedural generation.

Key capabilities:

- **CP437 tile editing** with full 256-character glyph palette
- **Multi-layer canvas** with transparency compositing
- **GPU-accelerated rendering** via custom SPIR-V shaders and the shared libtilemap library
- **Live export** to rlc in RexPaint .xp format, triggering automatic hot-reload
- **Integrated procedural generation** via a multi-generator panel supporting overland terrain, BSP dungeons, and physics dungeons — each with full parameter tuning UI
- **Multiple export formats**: .xp (RexPaint), PNG, ANSI, TXT
- **CRT post-processing effects**: barrel distortion, scanlines, chromatic aberration, vignette

---

## Tech Stack

| Technology | Role |
|---|---|
| **C11** | Implementation language (same as rlc) |
| **Flecs** | Entity Component System for editor state, systems, and UI |
| **SDL3** | Windowing, rendering, GPU compute, input handling. Uses Wayland on Linux. |
| **cglm** | Graphics math (vectors, matrices, transforms) |
| **stb** | Single-file utility libraries (image loading, truetype font rendering) |
| **GLSL / SPIR-V** | Shader pipeline: GLSL source compiled to SPIR-V at build time via glslc |
| **zlib** | Gzip compression for .xp file export |

---

## Shared Libraries

Redbull consumes four shared libraries from the rlc project via CMake `add_subdirectory` with PUBLIC include propagation:

| Library | Path | Purpose in Redbull |
|---|---|---|
| **libdungeon** | `lib/libdungeon/` | BSP dungeon, physics dungeon, and overland terrain generators |
| **libmobs** | `lib/libmobs/` | Mob data layer for editor mob placement previews |
| **libecs** | `lib/libecs/` | Shared Flecs component types (RlcColor, Appearance, GridPosition, tags) |
| **libtilemap** | `lib/libtilemap/` | GPU tilemap rendering (SPIR-V shaders, atlas management) |

All four libraries have zero SDL dependencies in their core (libecs links Flecs statically). This clean separation means redbull and rlc can consume the same algorithmic and data code without coupling.

---

## Core Architecture

### Application Lifecycle

The application follows a straightforward init-run-shutdown pattern:

```
main.c → AppConfig → app_init() → app_run() → app_shutdown()
```

- **`main.c`**: Entry point. Constructs an `AppConfig` struct with window dimensions, title, and initial settings, then calls into the app lifecycle functions.
- **`app_init()`**: Initializes SDL3, creates the window and renderer, sets up the Flecs world, registers all components and systems, loads the glyph atlas, and initializes global state.
- **`app_run()`**: Main loop (see below).
- **`app_shutdown()`**: Tears down the Flecs world, destroys SDL resources, and frees all allocations.

### Main Loop

The `app_run()` loop executes the following steps each frame:

1. **Update time** — Compute delta time, update frame counter
2. **Process input** — Poll SDL events, update `g_input` state (keyboard, mouse, modifiers)
3. **`ecs_progress(world, dt)`** — Advance the Flecs world; all registered systems execute during this call
4. **Clear/present renderer** — Swap buffers and display the frame

All editor logic (painting, UI, canvas manipulation, export) is implemented as Flecs systems that execute during `ecs_progress()`.

---

## Adding Components

To add a new component to the editor:

1. **Define the struct** in `include/components/` (e.g., `include/components/my_component.h`)
2. **Declare** with `ECS_COMPONENT_DECLARE(MyComponent)` in `app.c`
3. **Define** with `ECS_COMPONENT_DEFINE(world, MyComponent)` inside `app_init()`

Components are plain C structs. Flecs manages their storage, lifetime, and query access. All component headers live under `include/components/` for organizational clarity.

---

## Adding Systems

To add a new system:

1. **Create a header** in `include/systems/` (e.g., `include/systems/my_system.h`) declaring the init function
2. **Implement** in `src/systems/` (e.g., `src/systems/my_system.c`)
3. **Call the init function** from `main.c` (or `app_init()`)
4. **Register with Flecs** using `ECS_SYSTEM(world, MySystemName, EcsOnUpdate, ...)` inside the init function

Systems are plain C functions that receive an `ecs_iter_t*` iterator. They execute during `ecs_progress()` in the phase they are registered to (typically `EcsOnUpdate`).

---

## Key Types

The file `include/core/types.h` defines shorthand type aliases used throughout the codebase:

| Alias | Underlying Type | Description |
|---|---|---|
| `i8` | `int8_t` | Signed 8-bit integer |
| `i16` | `int16_t` | Signed 16-bit integer |
| `i32` | `int32_t` | Signed 32-bit integer |
| `i64` | `int64_t` | Signed 64-bit integer |
| `u8` | `uint8_t` | Unsigned 8-bit integer |
| `u16` | `uint16_t` | Unsigned 16-bit integer |
| `u32` | `uint32_t` | Unsigned 32-bit integer |
| `u64` | `uint64_t` | Unsigned 64-bit integer |
| `f32` | `float` | 32-bit floating point |
| `f64` | `double` | 64-bit floating point |
| `Vec2` | `struct { f32 x, y; }` | 2D float vector |
| `Vec3` | `struct { f32 x, y, z; }` | 3D float vector |
| `Vec4` | `struct { f32 x, y, z, w; }` | 4D float vector |
| `Vec2i` | `struct { i32 x, y; }` | 2D integer vector |
| `Color` | `struct { u8 r, g, b, a; }` | RGBA color |

These types are used consistently across all redbull source files for clarity and brevity.

---

## GlyphMap

The `GlyphMap` (defined in `include/core/glyph_map.h`) provides an indirection layer between CP437 cell codes and atlas texture positions.

**Key principles:**

- A `Cell.glyph` field always stores a **CP437 index** (0-255), never a direct atlas coordinate.
- `glyph_map_slot(map, cp437)` resolves a CP437 code to the corresponding atlas slot index.
- **Bitmap atlas mode**: Identity mapping. CP437 index N maps directly to atlas slot N.
- **TTF atlas mode**: Slots correspond to the order of characters listed in `assets/glyphs.txt`. The glyph map translates CP437 codes to their position in the TTF-rendered atlas.

This indirection allows the editor to switch between bitmap and TTF rendering without changing any canvas data. The canvas always stores CP437; the glyph map handles the translation at render time.

---

## Global State

Three pieces of global state are maintained as static variables in `app.c`, accessible through getter functions:

| Global | Type | Accessor | Description |
|---|---|---|---|
| `g_input` | `InputState` | `app_get_input()` | Current keyboard, mouse, and modifier state |
| `g_time` | `TimeState` | `app_get_time()` | Delta time, elapsed time, frame counter |
| `g_glyph_map` | `GlyphMap` | `app_get_glyph_map()` | CP437-to-atlas slot mapping |

Systems access these through the getter functions rather than direct global references, keeping the dependency explicit.

---

## Logging

Redbull uses a lightweight logging system defined in `include/core/log.h`:

```c
LOG_DEBUG("Canvas resized to %dx%d", width, height);
LOG_INFO("Export complete: %s", filename);
LOG_WARN("Glyph not found in atlas: 0x%02X", cp437);
LOG_ERROR("Failed to create GPU pipeline: %s", SDL_GetError());
```

Each macro includes the log level, source file, and line number in the output. Log levels can be filtered at compile time for release builds.

---

## Project Layout

| Directory | Contents |
|---|---|
| `src/core/` | App lifecycle, input handling, time management, CP437 utilities, glyph_map, history (undo/redo), simulation snapshot |
| `src/systems/` | ECS systems: movement, render, canvas, paint, UI, font loading, export, gpu_tilemap, water animation |
| `include/components/` | Component struct definitions (Position, Velocity, Sprite, Canvas, Cell, etc.) |
| `include/core/` | Core utility headers (types, log, glyph_map, history, etc.) |
| `include/systems/` | System function declarations |
| `assets/` | Game assets: textures, fonts, shaders, audio |
| `assets/glyphs.txt` | UTF-8 glyph set defining the palette order for TTF atlas mode |
| `assets/shaders/` | GLSL fragment/vertex shaders (compiled to SPIR-V at build time) |

---

## Build Commands

### Building from Source

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Debug && cmake --build build -j$(nproc)
./build/redbull
```

For a release build:

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release && cmake --build build -j$(nproc)
```

### System Dependencies (Fedora)

```bash
sudo dnf install SDL3-devel SDL3_ttf-devel SDL3_image-devel
```

Additional dependencies (glslc for shader compilation, zlib for .xp export) are typically already available on development systems. The shared libraries (libdungeon, libmobs, libecs, libtilemap) are built automatically via CMake `add_subdirectory`.

---

## Implemented Modules

### Delta-Based Undo/Redo

A 256-depth ring buffer of `HistoryAction` entries, each containing an array of `CellDelta` records. Every paint operation is wrapped with `history_begin_action()` / `history_end_action()`. Each delta records the layer, x, y position, old cell state, and new cell state. Per-cell deduplication within an action prevents redundant deltas when painting over the same cell multiple times in a single stroke.

- **Undo**: Ctrl+Z (restores old cell states from the current action)
- **Redo**: Ctrl+Y (re-applies new cell states)
- **Supported operations**: Paint, line, rectangle, fill, layer clear

### Simulation Snapshot

Saves and restores all `CanvasGrid` data when toggling simulation mode (Ctrl+Space). Supports up to 16 layer snapshots. This allows experimenting with destructive operations (flood fill, generation) while preserving the ability to revert to the pre-simulation state.

### GPU Tilemap Rendering

Custom SPIR-V shader pipeline with three texture samplers:

1. **Glyph + Foreground**: Combined glyph atlas with foreground color data
2. **Background**: Per-cell background color texture
3. **Atlas**: The glyph atlas texture (bitmap or TTF-rendered)

Render state creation is deferred until the first frame to ensure SDL3 GPU resources are available. Falls back to `SDL_CreateRenderer()` software path if GPU initialization fails.

### Hot-Reload Shader Pipeline

Linux inotify watcher monitors `.glsl` source files in `assets/shaders/`. When a shader file is modified:

1. inotify triggers a change event
2. `popen("glslc ...")` compiles the GLSL to SPIR-V
3. The GPU pipeline is recreated with the new shader bytecode
4. Changes appear immediately without restarting the editor

This enables live shader development alongside map editing.

### CRT Post-Processing

A full-screen post-processing pass that applies retro CRT monitor effects:

- **Barrel distortion**: Curved screen edges
- **Scanlines**: Horizontal darkening bands
- **Chromatic aberration**: RGB channel offset at screen edges
- **Vignette**: Corner darkening

Toggle with **Ctrl+P**. All effect parameters are tunable in the shader source.

---

## Current State Summary

Redbull is a functional tile editor with GPU-accelerated tilemap rendering, an 80x30 default canvas (resizable via the generator panel or .xp import), full CP437 atlas support, paint tools (brush, line, rectangle, fill, picker, select), 256-depth undo/redo, multi-layer support, viewport scrolling and zoom, multiple export formats (.xp, PNG, ANSI, TXT), TTF font loading for custom glyph rendering, and CRT post-processing effects. The integrated multi-generator panel supports overland terrain, BSP dungeons, and physics dungeons, providing a bridge between procedural and hand-crafted content.

---

## See Also

- [Redbull Editor Guide](/rlc/redbull/editor-guide) — Detailed guide to all editor tools, shortcuts, and workflows
- [Redbull Generator Panel](/rlc/redbull/generator-panel) — Multi-generator panel: overland terrain, BSP dungeon, and physics dungeon parameters
- [RLC Project Overview](/rlc/home) — The parent roguelike project that redbull targets
- [Live Editing Pipeline](/rlc/live-editing) — How redbull's exports hot-reload into the running game
- [Data Formats](/rlc/data-formats) — .xp file format, CP437 encoding, and CSV data specifications
