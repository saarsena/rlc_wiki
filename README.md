# RLC Technical Manual

> **A sandbox roguelike where procedural generation, hand-crafted design, and social simulation converge.**
> Built with C11, SDL3, and Flecs ECS. Design maps in the redbull tile editor, Ctrl+S, and watch them hot-reload into the running game. Then populate them with NPCs who form families, follow schedules, and hold polarizing beliefs.

`~55,000 lines of C | 6 shared libraries | 9 GPU shaders | 5 dungeon generators`

---

## Quick Start

```bash
# Dependencies (Fedora)
sudo dnf install SDL3-devel SDL3_ttf-devel SDL3_image-devel zlib-devel

# Build
cmake -B cmake-build-debug -DCMAKE_BUILD_TYPE=Debug
cmake --build cmake-build-debug -j$(nproc)

# Run
./cmake-build-debug/roguelike_c
```

---

## State of the Project

### Single Draw Call Rendering

The entire visible grid — glyphs, foreground colors, background colors, lighting — is packed into three streaming data textures uploaded once per frame. A single fullscreen quad draws everything: the MSDF fragment shader reads atlas UVs from glyph indices, applies per-cell colors, and composites lighting in one pass. Five font families (Hack, Terminus, 0xProto, 3270, ProggyClean) are hot-swappable because the atlas layout is data-driven — swap the PNG + JSON metadata, reinitialize the terminal renderer, and the grid redraws at the new aspect ratio automatically via `rlc_config_compute_grid_height()`.

Post-processing (bloom, scanlines, FOV masking, floor tint) chains as additional shader passes on the same render target. The CPU never touches per-tile rendering — it only writes to the data textures. This architecture means visual effects are free to compose: enable bloom + scanlines + radial lighting simultaneously with zero per-tile overhead.

### The Editor-Engine Loop

Redbull (the CP437 tile editor) and rlc (the game) share three libraries: libdungeon for procedural generation, libecs for ECS type definitions, and libtilemap for GPU rendering. When you press Ctrl+S in redbull, it exports a `.xp` file. An inotify file watcher in rlc detects the write and triggers a full game state rebuild — tile entities destroyed and recreated, player respawned, FOV recomputed, camera snapped — all within a single frame. No loading screen.

WYSIWYG fidelity comes from a sentinel codepoint convention: floor tiles with codepoint `0x00B7` (middle dot) get decorative scatter treatment; every other codepoint renders exactly as drawn in the editor. This means procedural BSP rooms and hand-painted editor rooms are visually indistinguishable in-game. The overland generator in redbull lets you tweak 13 terrain parameters with live sliders, generate, hand-edit the result, and export — blending procedural and authored content at the tile level.

### Shared Library Architecture

Six libraries with strict dependency boundaries:

| Layer | Library | Dependencies | Purpose |
|:------|:--------|:-------------|:--------|
| Bottom | **libdungeon** | *none* | BSP, physics, town, arena, overland generators |
| Bottom | **libmobs** | *none* | Monster CSV database, mob group prefabs |
| Bottom | **libsocial** | *none* | Factions, personalities, families, belief math |
| Top | **libecs** | flecs, libmobs | Shared ECS types, prefabs, JSON scene IO |
| Top | **libtilemap** | SDL3 | GPU tilemap rendering |
| Top | **libui** | SDL3, SDL3_ttf | Text cache, per-size font handles, Clay renderer |

The bottom three are pure C11 with zero SDL or Flecs dependencies. This means they compile in headless test harnesses — the belief simulation test tool (`tools/belief_test.c`) exercises the real `BeliefInteractionSystem` through Flecs ECS without ever initializing a window. The top three provide rendering and ECS glue consumed by both rlc and redbull through CMake `add_subdirectory` with PUBLIC include propagation.

### Belief Polarization as a Petri Dish

Arena mode (dungeon type 4) drops 400 agents onto a bounded rectangle and runs a multi-space Schelling model inside the same ECS turn pipeline that drives combat. Each agent holds belief vectors in 4 independent spaces (Economic, Social, Spiritual, Tribal) — 3D points in [-1, +1]^3. Similar neighbors attract, dissimilar repel. Dual drift (convergent toward similar + polarizing away from dissimilar) prevents permanent cluster lock.

This isn't bolted on. Agents use the same `Energy` component, the same `MyTurn` tag, the same `ecs_progress()` loop as combat monsters. The belief panel renders a 3D wireframe orbit view of belief space with live parameter sliders — adjust similarity threshold and watch clusters split or merge in real time. The headless test harness supports 2D parameter sweeps, outputting CSV stats for analysis.

### What Is Missing

The engine is strong. The gameplay is thin.

- **Combat**: `damage = 1 + rand() % 3` with a 10% critical chance (`src/turn_systems.c:969`). Equipment has `attack_bonus` and `defense_bonus` fields, but they're never read during damage calculation.
- **Items**: 9 item types exist (sword, armor, health potion, scrolls, gold) but there are no shops, no crafting, no random drops. Items spawn in fixed inventory slots at player creation.
- **NPCs**: Town NPCs follow schedules (idle → work → socialize → home), have faction affiliations and personality traits, but they don't speak, don't give quests, and don't react to the player beyond pathfinding.
- **Belief Engine**: Produces emergent polarization dynamics but doesn't yet influence NPC behavior, prices, or quest availability. The petri dish works; it hasn't been connected to the terrarium.

Everything below is about closing that gap.

---

## Roadmap

### Milestone 1: "Sharp Edges" — Combat & Equipment

> Make the numbers matter.

- **Equipment bonuses**: Read `Equipment.attack_bonus` and `Equipment.defense_bonus` during damage calculation. The fields exist; they just need wiring.
- **Hit/miss rolls**: Replace raw damage with `attack_roll = d20 + attack_bonus` vs `defense = base_ac + defense_bonus`. Miss → no damage, graze → half damage.
- **Damage types**: Physical, fire, poison as ECS tags. Resistance/vulnerability modifiers on armor. Tag-based, so new types are just new tags + CSV entries.
- **Death drops**: Monsters drop items on death from CSV-defined loot tables. The `WorldItem` tag and floor-placement logic already exist.
- **Combat log**: Message log expanded with damage breakdown (`Goblin hits you for 4 physical (blocked 2)`). Current log supports colored messages and stacking.
- **Ranged attacks**: Projectile animation using existing `TweenPosition` system. Line-of-sight check via FOV propagation grid (already computed).

### Milestone 2: "Merchants & Altars" — Item Ecology

> Give the player reasons to explore.

- **Shop system**: NPC merchants in town buildings. Interaction opens buy/sell panel. Gold coin (item id 5) already exists as currency.
- **Consumable expansion**: Poison, invisibility, haste scrolls. The `ConsumableEffect` enum is designed for extension — add enum value, add CSV row, add effect handler.
- **Crafting prototype**: Combine items at workbench tiles. Recipe definitions in CSV. Start with potions (herb + vial → health potion).
- **Item identification**: `CONSUMABLE_EFFECT_IDENTIFY` already exists in the enum but has no implementation. Unidentified items show generic names until identified.
- **Altar interaction**: Temple zone tiles (`ZONE_TEMPLE`) trigger faction reputation events. Give offerings to shift dispositions using existing `faction_relations.csv` infrastructure.
- **Encumbrance**: `Item.weight` field exists but is unused. Movement energy cost scales with carried weight.

### Milestone 3: "Living Town" — NPC Depth & Quests

> Make NPCs worth talking to.

- **Dialogue system**: Tree-based dialogue driven by NPC role, faction, and personality. Template responses with variable substitution (`"We {faction_name} don't trust outsiders"`).
- **Quest framework**: Fetch/kill/deliver quest types with journal tracking. Quest state as ECS components. Quest-givers are NPC entities with `QuestGiver` tag.
- **Faction reputation**: Player actions (combat, dialogue, offerings) shift faction dispositions. The `FactionDatabase` and `faction_relations.csv` infrastructure already handles disposition lookups — extend with player-specific overrides.
- **NPC memory**: `NpcMemory` component records player interactions. NPCs who witnessed violence become hostile; NPCs helped in quests become friendly.
- **Schedule-to-quest bridge**: Quest-givers available only during work hours (existing `NpcScheduleSystem` already tracks state). Temple priests give quests during day; tavern contacts at night.
- **Belief influence on dialogue**: NPC belief vectors affect dialogue tone and available options. High economic-belief NPCs offer trade quests; high spiritual NPCs offer temple quests.

### Milestone 4: "The Long Game" — Progression & Persistence

> Give the player a reason to survive.

- **XP and leveling**: Combat kills grant XP. Level thresholds increase HP, energy regen, and FOV range.
- **Skill system**: 4-6 active abilities with cooldowns (dash, shield bash, fireball, sneak). Energy-cost variants of movement actions.
- **Dungeon depth**: Staircase tiles connecting BSP levels with scaling difficulty. Each level is a fresh BSP generation with increased monster density and loot quality.
- **Save/load**: Full game state persistence. `rlc_scene_export_map_json()` / `rlc_scene_import_map_json()` already handle tile serialization with metadata envelopes — extend to include player state, inventory, and quest progress.
- **Death and permadeath**: Game over screen with score summary. Optional permadeath toggle — hardcore mode deletes save on death.
- **Statistics tracking**: Kills, rooms explored, items crafted, quests completed. Displayed on death screen and in UI panel.

### Milestone 5: "Petri Dish Meets Roguelike" — Belief Integration

> Connect the simulation to the game.

- **Belief components on town NPCs**: Generate initial belief vectors from faction + personality. Merchants guild NPCs cluster in economic space; temple priests in spiritual space.
- **Opinion dynamics during socialize phase**: When NPCs enter `NpcStateSocialize`, run belief interaction on nearby NPC pairs. Town belief landscape evolves over in-game days.
- **Emergent political factions**: Belief clusters → named political factions that affect trade prices, quest availability, and NPC hostility. A market crash when the economic cluster polarizes; faction war when tribal threshold is exceeded.
- **Player belief stance**: Dialogue choices shift player's belief vector. Alignment with NPC factions unlocks quests and discounts; misalignment triggers hostility.
- **World events**: Polarization thresholds trigger scripted events — market crash, religious schism, tribal war. These generate quests and reshape town layout (barricades, closed shops, refugee NPCs).
- **Arena as tuning workbench**: Use arena mode to tune belief parameters, then deploy to town simulation. Same system, different context — the petri dish informs the terrarium.

---

## Navigation

### Engine & Rendering

| Page | Description |
|:-----|:------------|
| [**RLC Project Overview**](/rlc/home) | Tech stack, project layout, build instructions, design philosophy |
| [**Architecture Overview**](/rlc/architecture) | ECS pattern, coordinate system, shared library graph, CMake dependency tree |
| [**Rendering Pipeline**](/rlc/rendering) | GPU shader chain (FOV, tint, scanlines, bloom), MSDF terminal renderer, radial lighting, fog of war |
| [**FOV & Visibility**](/rlc/fov-and-visibility) | Brogue-style shadowcasting, RlcVisible/RlcSeen lifecycle, propagation grid, minimap |

### World Generation

| Page | Description |
|:-----|:------------|
| [**Dungeon Generation**](/rlc/dungeon-generation) | BSP generator (erosion, prefab rooms), physics generator, town generator, arena generator, DungeonContext abstraction |
| [**Overland Terrain Generation**](/rlc/overland-generation) | 17 terrain types, multi-octave CA, tectonic plates, hydraulic erosion, Whittaker climate, rivers, villages, roads |

### Game Systems

| Page | Description |
|:-----|:------------|
| [**Turn System & Gameplay**](/rlc/turn-system) | Energy-based turns, input responsiveness, monster AI, animation system, mob spawning |
| [**NPC System**](/rlc/npc-system) | Town generator integration, schedule-based AI, factions, families, personality model |
| [**Belief Polarization Engine**](/rlc/belief-simulation) | Multi-space Schelling model, 3D belief vectors, dual drift, arena mode, headless test harness |

### Tooling & Pipeline

| Page | Description |
|:-----|:------------|
| [**Live Editing Pipeline**](/rlc/live-editing) | redbull-to-rlc hot-reload, .xp format, inotify watcher, layer conventions, WYSIWYG rendering |
| [**Shared Libraries Reference**](/rlc/shared-libraries) | libdungeon, libmobs, libsocial, libecs, libtilemap, libui — full API signatures, structs, integration patterns |
| [**Data Formats & Configuration**](/rlc/data-formats) | CSV schemas (tiles, monsters, mob groups, NPCs, factions), app.cfg reference, .xp binary format, .flecs scripts, JSON scene IO |

### Redbull Editor

| Page | Description |
|:-----|:------------|
| [**Editor Overview**](/rlc/redbull/overview) | Architecture, ECS systems, GPU tilemap rendering, CRT post-processing, build system |
| [**Editor Guide**](/rlc/redbull/editor-guide) | Paint tools, layers, keyboard shortcuts, glyph palette, color system, export formats |
| [**Generator Panel**](/rlc/redbull/generator-panel) | Multi-generator UI — Overland (8 toggles, 19 sliders), BSP Dungeon (6 sliders), Physics Dungeon (5 sliders), canvas resize |

---

## At a Glance

### Tech Stack

| Component | Technology | Role |
|:----------|:-----------|:-----|
| Language | **C11** | Core language for both rlc and redbull |
| ECS | **Flecs** | Entity Component System — queries, prefabs, JSON serialization, REST API (port 27750) |
| Graphics | **SDL3** | Windowing, GPU rendering, input handling (Wayland on Linux) |
| Font Rendering | **MSDF Atlas** | Multi-channel signed distance field glyphs — resolution-independent, 5 font families, 256 glyph slots per atlas |
| UI Framework | **Clay** | Immediate-mode UI layout — right panel, minimap, belief panel, generator sliders |
| Fonts | **stb_truetype** | TTF glyph cache for CPU-side metrics and text measurement |
| Compression | **zlib** | Gzip decompression for RexPaint .xp file import |
| Build | **CMake** | Cross-project build with shared library propagation |

### Shared Libraries

| Library | Dependencies | Contents |
|:--------|:-------------|:---------|
| **libdungeon** | *none* | BSP dungeon, physics dungeon, town, arena, overland terrain generator |
| **libmobs** | *none* | Monster CSV database, mob group CSV prefabs |
| **libsocial** | *none* | Factions, personalities, families, belief math (distance, drift, PCG32, color mapping) |
| **libecs** | flecs, libmobs | Shared ECS types (Appearance, GridPosition, Name, Health), tile tags, social components, monster/NPC prefabs, JSON scene IO |
| **libtilemap** | SDL3 | GPU-accelerated tilemap rendering for both rlc and redbull |
| **libui** | SDL3, SDL3_ttf | Text texture cache (FNV-1a hash, LRU eviction), per-size font handles, Clay SDL3 render backend |

---

## Keyboard Reference

### rlc (Game)

#### Gameplay

| Key | Action |
|:----|:-------|
| Arrow keys | Move player (cardinal) |
| Numpad / vi keys | Move player (diagonal) |
| Ctrl+S | Save map (JSON) |
| Ctrl+L | Load map (JSON) |
| Ctrl+E | Export rich map JSON (metadata envelope) |
| ESC | Quit |

#### Visual Effects

| Key | Action |
|:----|:-------|
| F3 | Sonar pulse (expanding cyan ring) |
| F4 | Toggle sparkle effect |
| F7 | Toggle radial lighting |
| F8 | Toggle CRT scanlines |
| F9 | Toggle FOV shader |
| F10 | Toggle bloom |
| F11 | Toggle floor tint |
| Ctrl+D | Toggle daylight mode (auto-enabled for towns) |

#### Debug & Belief Simulation

| Key | Action |
|:----|:-------|
| Ctrl+B | Toggle belief panel (arena mode: 3D orbit view + stats + sliders) |
| F12 | Dump visibility debug info |

### redbull (Editor)

| Key | Action |
|:----|:-------|
| P / L / R / F / I / S | Tool select (Brush, Line, Rect, Fill, Picker, Select) |
| Ctrl+S | Export .xp (triggers rlc hot-reload) |
| Ctrl+O | Open .xp file |
| Ctrl+Z / Ctrl+Y | Undo / Redo |
| Ctrl+G | Toggle overland generator panel |
| Ctrl+P | Toggle CRT post-processing |
| Ctrl+E / A / T | Export PNG / ANSI / TXT |
| Arrow keys | Scroll viewport |
| +/- | Zoom |

---

## Live Editing Workflow

The signature feature of rlc is the **live editing pipeline** — a two-app workflow where hand-crafted maps coexist with procedural generation:

1. **Open both apps** — run `rlc` (game) and `redbull` (editor) side by side
2. **Design your map** — draw walls (`#`), leave floors empty, place `@` for player spawn
3. **Add monsters** — switch to layer 1, draw mob markers: `R` (Rat), `G` (Goblin), `O` (Orc), `B` (Bat), `S` (Skeleton)
4. **Generate terrain** — press `Ctrl+G` in redbull to open the overland generator, tweak parameters, click Generate
5. **Export** — press `Ctrl+S` in redbull to write `live_edit.xp`
6. **Play** — rlc detects the file change via inotify and hot-reloads the map in a single frame

See [Live Editing Pipeline](/rlc/live-editing) for full technical details and [Editor Guide](/rlc/redbull/editor-guide) for tools and shortcuts.

---

## Project Structure

```
rlc/
  src/              Core game systems
  src/app/          App lifecycle (core, input, render, world)
  include/          Headers
  lib/
    libdungeon/     Procedural generators (BSP, physics, town, arena, overland)
    libmobs/        Mob data layer (CSV parsers, lookups)
    libsocial/      Social data layer (factions, families, personalities, belief math)
    libecs/         Shared Flecs components, prefabs, scene IO
    libtilemap/     GPU tilemap rendering
    libui/          UI infrastructure (text cache, font manager, Clay renderer)
  tools/
    belief_test.c   Headless belief simulation test harness
  assets/
    data/           CSV data (tiles, monsters, mob_groups, npc_templates, factions)
    config/         Runtime config (app.cfg, input.cfg)
    shaders/        GLSL fragment shaders (9 files)
    fonts/          TTF fonts + MSDF atlas PNG/JSON (5 families)
    maps/           .xp and JSON map files
    prefabs/        Flecs script files (.flecs)

redbull/
  src/core/         App lifecycle, input, glyph map, history
  src/systems/      ECS systems (canvas, paint, UI, GPU tilemap)
  include/          Components and system headers
  assets/           Textures, fonts, shaders
```

---

## Design Philosophy

**Sandbox Roguelike** — Procedural generation and hand-crafted maps coexist through the DungeonContext abstraction. The live editor pipeline means you can design in redbull and play in rlc with iteration times measured in milliseconds, not minutes.

**Responsiveness First** — Input lag is eliminated through careful tween lock placement (split between PlayerActionSystem and PhaseTransitionSystem). Animations don't block input queuing. Hot-reload completes in a single frame.

**Data-Driven** — Tile properties, monster stats, NPC templates, faction relations, and mob group layouts live in CSV files, not hardcoded. Runtime configuration in `app.cfg`. Prefabs defined in `.flecs` scripts. The editor's WYSIWYG rendering means what you draw is exactly what you see in-game.

**Zero-Dependency Shared Libraries** — Core algorithms (dungeon generation, mob data, social simulation) are extracted into pure-C libraries with no SDL or Flecs dependencies. This keeps build times fast, enables headless testing, and lets both rlc and redbull consume them through clean CMake interfaces.

**Simulation as Gameplay** — The belief polarization engine runs inside the same ECS turn pipeline as combat and NPC schedules. Arena mode proves the dynamics work before deploying them to towns. The headless test harness validates parameter space with CSV output. Systems are built to compose — belief vectors will influence NPC dialogue, faction reputation, and world events, using infrastructure that already exists.

---

*17 pages | ~55,000 lines of C | 6 shared libraries | 9 GPU shaders | Generated from source*
