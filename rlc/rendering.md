# Rendering Pipeline

RLC uses a multi-pass GPU rendering pipeline that transforms a grid of Unicode glyphs into a visually rich terminal-style display. Characters are rendered from TrueType fonts into a cached atlas, composited onto a grid, and then processed through a chain of post-processing shaders for CRT aesthetics, bloom, and atmospheric lighting.

## TTF / Glyph Rendering

All visual output is glyph-based. Each tile on the grid is one Unicode codepoint rendered from a TrueType font.

| Property | Detail |
|---|---|
| **Font format** | TrueType (`.ttf`) via stb_truetype |
| **Unicode support** | Full range 0x0000 - 0x10FFFF, including Nerd Font icons |
| **Caching** | Glyphs rendered on demand and cached in an atlas texture |
| **Grid layout** | Each cell is `cell_width x cell_height` pixels from the glyph cache |
| **Color source** | Data-driven from `assets/data/tiles.csv` (per-tile foreground, background, fog brightness) |
| **Atlas rebuild** | Triggered on font size changes (e.g., window resize) |

The glyph cache provides `cell_width` and `cell_height` values that define the grid cell size in pixels. All rendering math uses these values -- never the legacy `tile_size` config field.

### UI Text Rendering

The Clay-based UI panels (stats panel, message log, debug info) use `lib/libui/`'s text texture cache (`rlc_text_cache_get()`) for efficient TTF text rendering. Unlike the MSDF terminal grid, UI text is rendered via SDL3_ttf's `TTF_RenderText_Blended()` with per-frame caching to avoid redundant rasterization.

| Property | Detail |
|----------|--------|
| **Library** | `lib/libui/` (shared between rlc and redbull) |
| **Caching** | FNV-1a hash map: `(text + font_size + color)` -> `SDL_Texture*` |
| **Eviction** | Amortized LRU, 300-frame max age, 1/16th table scanned per frame |
| **Font handles** | Per-size lazy creation (8-72pt) via `RlcFontSet` |
| **Hit rate** | 100% for static labels after first frame |
| **Backend** | Shared Clay->SDL3 renderer with dashed/solid border modes |

This is separate from the MSDF terminal renderer used for the game grid. The terminal uses pre-generated distance field atlases for resolution-independent rendering, while UI text uses standard TTF rasterization with texture caching for efficiency.

## GPU Post-Processing Pipeline

After the world is rendered to the base texture, a chain of GPU shader passes applies visual effects. Each effect is independently toggleable at runtime.

### Render Chain

| Stage | Input | Output | Toggle | Default |
|---|---|---|---|---|
| **World Render** | ECS entities | Base texture | -- | Always on |
| **FOV Shader** | Base texture | FOV texture | F9 | Off |
| **Floor Tint Shader** | FOV output (or base) | Tint texture | F11 | Off |
| **Scanline Shader** | Tint output | Scanline texture | F8 | On |
| **Bloom: Threshold** | Scanline output | Bright pixels texture | F10 | On |
| **Bloom: Blur** | Bright pixels | Blurred glow texture | F10 | On |
| **Bloom: Composite** | Scanline output + blurred glow | Final output | F10 | On |
| **Present** | Final output | Screen | -- | Always on |

Each shader reads from the previous stage's render target and writes to its own. When a shader is disabled, its stage is skipped and the next shader reads from the last active stage's output.

### Key Files

| File | Role |
|---|---|
| `src/app/render.c` | Main rendering: terminal populate, floor scatter, sonar/sparkle effects |
| `src/app.c` | Shader initialization, update, and destruction functions; render pipeline integration |
| `assets/shaders/fov_light.frag.glsl` | FOV masking shader |
| `assets/shaders/floor_tint.frag.glsl` | Floor tint shader |
| `assets/shaders/scanlines.frag.glsl` | CRT scanline shader |
| `assets/shaders/bloom_threshold.frag.glsl` | Bloom bright pixel extraction |
| `assets/shaders/bloom_blur.frag.glsl` | Bloom Gaussian blur |
| `assets/shaders/bloom_composite.frag.glsl` | Bloom final composite |
| `assets/shaders/radial_light.comp.glsl` | Radial lighting compute shader |
| `assets/shaders/terminal.frag.glsl` | Terminal fragment shader |

All GLSL shaders are compiled to SPIR-V (Vulkan 1.0 target) during the CMake build via `glslc`.

## Shader Effects

### 1. FOV Shader (F9 -- Off by Default)

Field-of-view masking with scanner ring effects. This shader applies a visual mask based on the player's computed field of view, with an optional expanding scanner ring animation.

| Property | Value |
|---|---|
| **File** | `assets/shaders/fov_light.frag.glsl` |
| **Toggle** | F9 key |
| **Default state** | Disabled (CPU-based radial lighting used instead) |
| **Effect** | Masks non-visible areas, adds animated scanner ring at FOV boundary |

### 2. Floor Tint (F11 -- Off by Default)

HSV-based color overlay applied to floor tiles. Used for game mechanic visualization such as highlighting zones, danger areas, or environmental effects.

| Property | Value |
|---|---|
| **File** | `assets/shaders/floor_tint.frag.glsl` |
| **Toggle** | F11 key |
| **Default state** | Disabled |
| **Effect** | HSV color transformation on floor surfaces |

### 3. Scanlines (F8 -- Enabled by Default)

GPU-accelerated CRT scanline effect that adds horizontal dark lines and phosphor glow for a retro terminal aesthetic.

| Property | Value |
|---|---|
| **File** | `assets/shaders/scanlines.frag.glsl` |
| **Toggle** | F8 key |
| **Default state** | Enabled |
| **Intensity** | 0.25 (configurable) |
| **Line spacing** | 2 pixels |
| **Phosphor glow** | Enabled |
| **Fallback** | CPU-based scanline rendering if GPU shader unavailable |

The scanline shader reads the previous stage's texture and outputs darkened horizontal bands with subtle glow between them, simulating a CRT monitor.

### 4. Bloom (F10 -- Enabled by Default)

A 3-pass post-processing effect that extracts bright pixels, blurs them, and composites the glow back onto the scene.

#### Pass 1: Threshold Extraction

Extracts pixels whose luminance exceeds a threshold, creating a "bright pixels only" texture.

| Parameter | Default | Description |
|---|---|---|
| `bloom_threshold` | 0.8 | Minimum luminance for extraction |
| `bloom_softness` | 0.2 | Soft transition width around threshold |
| `bloom_intensity` | 1.8 | Amplification of extracted bright pixels |

Luminance is calculated using Rec. 709 coefficients: `L = 0.2126*R + 0.7152*G + 0.0722*B`.

#### Pass 2: Gaussian Blur

Applies a 9-tap Gaussian blur kernel to the extracted bright pixels, creating a soft glow.

| Parameter | Default | Description |
|---|---|---|
| `bloom_blur_radius` | 2.5 pixels | Blur sample spread |

#### Pass 3: Additive Composite

Blends the blurred glow texture additively with the original scene.

| Parameter | Default | Description |
|---|---|---|
| `bloom_strength` | 0.5 | Final composite blend factor |

**Files**: `bloom_threshold.frag.glsl`, `bloom_blur.frag.glsl`, `bloom_composite.frag.glsl`

Bloom parameters are configurable in `src/app.c`.

## Radial Lighting

Distance-based atmospheric lighting applied per-tile based on distance from the player.

| Property | Value |
|---|---|
| **Toggle** | F7 key |
| **Default state** | Enabled |
| **Algorithm** | Smoothstep falloff based on distance from player |
| **Effect** | Tiles farther from the player appear progressively dimmer |

Radial lighting is computed on the CPU and applied during the terminal populate phase, before the GPU shader pipeline. It modifies the brightness of each tile based on its grid distance from the player entity.

## Fog of War Rendering

Fog of war is driven by the FOV system's `RlcVisible` and `RlcSeen` components. Each tile entity has a `fog_brightness` field in its `Appearance` component.

### Visibility States

| State | Components Present | Brightness | Visual |
|---|---|---|---|
| **Unexplored** | Neither `RlcSeen` nor `RlcVisible` | 0.0 | Pure black `(0, 0, 0)` |
| **Seen (fog of war)** | `RlcSeen` only | 0.25 | Dimmed -- faded silhouette of known terrain |
| **Currently visible** | Both `RlcSeen` and `RlcVisible` | 1.0 | Full brightness with all colors |

The `RlcVisible` component is cleared every frame via `ecs_remove_all()` and recomputed by the FOV system. The `RlcSeen` component is never removed, providing permanent exploration memory.

### FOV Algorithm

The FOV system uses Brogue-style recursive shadowcasting with grid-based propagation. It queries the `RlcDungeonRef` singleton to determine wall/floor status for line-of-sight calculations.

| Property | Value |
|---|---|
| **Method** | Recursive shadowcasting (Brogue-style) |
| **Files** | `src/fov.c`, `src/rlc_propagate.c` |
| **Performance** | Reuses cached propagation grid across frames |
| **Recomputation** | Triggered by `RlcFOV.needs_update = true` flag |
| **Dungeon access** | Via `RlcDungeonRef` singleton (supports all dungeon types) |

For details on the visibility component lifecycle and pitfalls, see [Architecture Overview](/rlc/architecture).

## Visual Effects

### Sonar Pulse (F3)

An expanding cyan ring that reveals unexplored map areas as it passes over them. Triggered from the player's current position.

| Property | Value |
|---|---|
| **Trigger** | F3 key |
| **Duration** | 3 seconds |
| **Max radius** | 60 tiles |
| **Animation** | Cubic ease-out (fast expansion that decelerates) |
| **Wavefront** | Bright cyan ring at the expanding edge |
| **Revealed tiles** | Dim cyan silhouettes (distinct from normal fog of war) |
| **Code location** | `src/app/render.c` -- sonar calculation and rendering |
| **Storage** | `RlcApp` struct fields `fov_scanner_*` in `include/rlc_app.h` |

The sonar pulse is a purely visual effect. Tiles revealed by sonar appear as dim cyan outlines, visually distinct from tiles revealed by normal FOV (which use the tile's actual colors).

### Sparkle Effect (F4 -- Enabled by Default)

Random floor tiles briefly flash white for ambient atmosphere. Creates a subtle "living world" feel.

| Property | Value |
|---|---|
| **Toggle** | F4 key |
| **Default state** | Enabled |
| **Spawn rate** | New sparkle every 150ms |
| **Max active** | 20 simultaneous sparkles |
| **Duration** | 0.3 - 0.8 seconds per sparkle |
| **Animation** | Sine wave intensity for smooth fade-in/fade-out |
| **Spawn area** | Within the camera's visible area |
| **Code location** | `src/app/render.c` -- spawn/expire logic and rendering |
| **Storage** | `sparkle_tiles[]` array in `include/rlc_app.h` |

## Floor Scatter

The renderer applies a "floor scatter" decoration to generic floor tiles, replacing them with randomized decorative characters for visual variety.

| Original Codepoint | Replacement | Behavior |
|---|---|---|
| `0x00B7` (middle dot) | Random choice of `*` , `.` , `,` , space | Decorated -- this is the default floor glyph |
| Any other codepoint | Preserved as-is | WYSIWYG -- intentionally placed by editor or generator |

This "sentinel codepoint" pattern means:
- Use `0x00B7` when creating generic floor tiles programmatically (they will be decorated).
- Use any other codepoint to signal "this glyph was intentionally designed and must be preserved."

This is critical for the live-editing pipeline: glyphs drawn in the redbull editor are preserved exactly in-game, while procedurally generated floors get visual variety.

## Terminal Renderer Reinitialization

When a map with different dimensions is loaded (via `.xp` import or JSON load), the MSDF terminal renderer must be destroyed and recreated. `rlc_app_render_reinit_terminal()` handles this:

1. Destroys the existing terminal renderer.
2. Recreates GPU data textures (glyph, color, light) sized to the new grid dimensions.
3. Re-registers all CP437 extended codepoints in the atlas.

This ensures the GPU tilemap renderer always matches the current dungeon dimensions.

## Further Reading

- [RLC Project Overview](/rlc/home) -- Build instructions, debug keys, live editing workflow
- [Architecture Overview](/rlc/architecture) -- ECS components, coordinate system, common pitfalls
- [Dungeon Generation](/rlc/dungeon-generation) -- How the terrain data that feeds the renderer is created
