# Data Formats & Configuration

The rlc project uses a variety of data-driven file formats to define game content, from tile appearances and monster stats to map layouts and runtime settings. This page documents every data format used by the game and the redbull editor. All game data is stored in human-readable formats (CSV, INI-like config, JSON) with the exception of the binary RexPaint .xp format used for map exchange.

---

## tiles.csv

### Overview

- **Location**: `assets/data/tiles.csv`
- **Purpose**: Defines visual appearance and gameplay properties for all tile types
- **Used by**: Tile entity creation during dungeon generation and map import

### Column Specification

| # | Column | Type | Description |
|---|--------|------|-------------|
| 1 | id | int | Unique numeric identifier |
| 2 | name | string | Human-readable tile name |
| 3 | walkable | bool | Whether entities can move through this tile |
| 4 | interactable | bool | Whether the tile can be interacted with |
| 5 | blocks_light | bool | Whether the tile blocks line of sight for FOV |
| 6 | codepoint | hex int | Unicode codepoint for rendering (e.g., `0x00B7`) |
| 7 | fg_r | int | Foreground color red component (0-255) |
| 8 | fg_g | int | Foreground color green component (0-255) |
| 9 | fg_b | int | Foreground color blue component (0-255) |
| 10 | bg_r | int | Background color red component (0-255) |
| 11 | bg_g | int | Background color green component (0-255) |
| 12 | bg_b | int | Background color blue component (0-255) |
| 13 | fog_brightness | float | Brightness when seen through fog of war (0.0-1.0) |
| 14 | tile_tag | string | ECS tag to apply: `Floor`, `Wall`, etc. |

### Example Rows

```csv
id,name,walkable,interactable,blocks_light,codepoint,fg_r,fg_g,fg_b,bg_r,bg_g,bg_b,fog_brightness,tile_tag
0,floor,true,false,false,0x00B7,102,102,102,54,58,83,0.6,Floor
1,wall,false,false,true,0x0023,139,116,88,40,26,13,0.3,Wall
```

### Design Notes

- The floor tile uses codepoint `0x00B7` (middle dot), which is the sentinel value for the floor scatter system. The renderer replaces this codepoint with random decorative characters (`\u00B7`, `.`, `,`, space) for visual variety. Any other codepoint is preserved as-is.
- The `tile_tag` field maps directly to ECS tags defined in [libecs](/rlc/shared-libraries) (`Floor`, `Wall`, `Walkable`, `BlocksLight`, `Interactable`).
- `fog_brightness` controls how bright the tile appears when it has been explored but is not currently visible. Floor tiles (0.6) are brighter in fog than wall tiles (0.3), making explored areas easier to read.

---

## monsters.csv

### Overview

- **Location**: `assets/data/monsters.csv`
- **Purpose**: Defines all monster types with stats, appearance, AI behavior, and editor placement glyphs
- **Used by**: `mob_database_load()` in [libmobs](/rlc/shared-libraries), monster prefab registration, editor mob placement

### Column Specification

| # | Column | Type | Description |
|---|--------|------|-------------|
| 1 | id | int | Unique numeric identifier |
| 2 | name | string | Display name (e.g., "Rat", "Goblin") |
| 3 | internal_name | string | Code-facing name (e.g., "rat", "goblin") |
| 4 | codepoint | hex int | Unicode codepoint for in-game rendering |
| 5 | fg_r | int | Foreground red (0-255) |
| 6 | fg_g | int | Foreground green (0-255) |
| 7 | fg_b | int | Foreground blue (0-255) |
| 8 | bg_r | int | Background red (0-255) |
| 9 | bg_g | int | Background green (0-255) |
| 10 | bg_b | int | Background blue (0-255) |
| 11 | max_hp | int | Maximum hit points |
| 12 | attack | int | Attack power |
| 13 | defense | int | Defense value |
| 14 | speed | int | Speed value (100 = 1 action/turn) |
| 15 | ai_type | string | AI behavior type (e.g., "melee") |
| 16 | perception_range | int | How far the monster can detect the player (in tiles) |
| 17 | flee_threshold | int | HP percentage at which the monster flees |
| 18 | description | string | Flavor text description |
| 19 | editor_glyph | hex int | CP437 code for redbull editor placement |

### Example Rows

```csv
id,name,internal_name,codepoint,fg_r,fg_g,fg_b,bg_r,bg_g,bg_b,max_hp,attack,defense,speed,ai_type,perception_range,flee_threshold,description,editor_glyph
1,Rat,rat,0x0072,139,90,43,0,0,0,8,2,0,120,melee,6,25,A small scurrying rodent,0x52
2,Goblin,goblin,0x0067,34,139,34,0,0,0,15,4,1,100,melee,8,30,A sneaky green-skinned humanoid,0x47
3,Orc,orc,0x006F,0,100,0,0,0,0,25,6,2,90,melee,10,20,A large brutish warrior,0x4F
4,Bat,bat,0x0062,128,0,128,0,0,0,5,1,0,140,melee,4,50,A fluttering creature of the dark,0x42
5,Skeleton,skeleton,0x0073,200,200,200,0,0,0,20,5,3,80,melee,8,0,An undead warrior that never flees,0x53
```

### Speed System

The `speed` field determines how many actions a monster gets per turn cycle:

| Speed | Actions/Turn | Example |
|-------|-------------|---------|
| 80 | 0.8 | Skeleton (slow, misses some turns) |
| 90 | 0.9 | Orc (slightly slow) |
| 100 | 1.0 | Goblin, Player (standard) |
| 120 | 1.2 | Rat (fast, sometimes gets extra actions) |
| 140 | 1.4 | Bat (very fast) |

Speed maps directly to energy regeneration: a monster with speed 120 regenerates 120 energy per turn, and actions cost 100 energy. This means the rat occasionally accumulates enough energy for two actions in one turn.

### Editor Glyph Convention

The `editor_glyph` field specifies which uppercase letter represents this monster on layer 1 of .xp files in the redbull editor:

| Monster | editor_glyph | Letter |
|---------|-------------|--------|
| Rat | 0x52 | R |
| Goblin | 0x47 | G |
| Orc | 0x4F | O |
| Bat | 0x42 | B |
| Skeleton | 0x53 | S |

During .xp import, each non-transparent cell on layer 1 is matched against `editor_glyph` values via `mob_database_find_by_editor_glyph()`. See [Live Editing](/rlc/live-editing) for the full import workflow.

---

## mob_groups.csv

### Overview

- **Location**: `assets/data/mob_groups.csv`
- **Purpose**: Defines spatial prefab arrangements of multiple monsters that can be placed as a unit
- **Used by**: `mob_groups_load()` in [libmobs](/rlc/shared-libraries), BSP room integration during dungeon generation

### Column Specification

| # | Column | Type | Description |
|---|--------|------|-------------|
| 1 | group_id | int | Groups rows into a single prefab (all rows with same ID = one group) |
| 2 | group_name | string | Human-readable group name |
| 3 | monster_name | string | Matches `internal_name` from `monsters.csv` |
| 4 | dx | int | X offset from anchor point |
| 5 | dy | int | Y offset from anchor point |

### Format Rules

- All rows with the same `group_id` form a single mob group prefab
- `dx, dy` are offsets from an anchor point at (0, 0). The anchor position is determined at placement time.
- The bounding box (`width`, `height`) is auto-computed by scanning all member offsets
- Maximum 16 members per group (`MAX_GROUP_MEMBERS`)
- Maximum 64 groups in the database (`MAX_MOB_GROUPS`)

### Example

```csv
group_id,group_name,monster_name,dx,dy
1,goblin_camp,goblin,0,0
1,goblin_camp,goblin,1,0
1,goblin_camp,goblin,0,1
1,goblin_camp,goblin,1,1
1,goblin_camp,rat,2,1
2,orc_patrol,orc,0,0
2,orc_patrol,orc,2,0
2,orc_patrol,goblin,1,1
```

### Built-in Groups

| ID | Name | Members | Description |
|----|------|---------|-------------|
| 1 | goblin_camp | 4 goblins + 1 rat | Small camp encounter |
| 2 | orc_patrol | 2 orcs + 1 goblin | Patrol formation |
| 3 | rat_nest | 5 rats | Clustered infestation |
| 4 | skeleton_guard | 2 skeletons | Guarding a passage |
| 5 | mixed_ambush | 1 orc + 2 goblins + 1 rat | Diverse ambush party |

### BSP Room Placement

During BSP dungeon generation, `spawn_mob_groups()` in `src/app/world.c` places groups in eligible rooms:

- Eligible rooms must be at least 5x5 tiles and more than 10 tiles from the player
- Each eligible room has a 40% chance to receive a random mob group
- The group's bounding box is checked against the room dimensions to ensure fit
- Maximum 3 groups placed per dungeon

---

## npc_templates.csv

### Overview

- **Location**: `assets/data/npc_templates.csv`
- **Purpose**: Defines all NPC types with appearance, role, faction, stats, and editor placement glyphs
- **Used by**: `social_npc_templates_load()` in [libsocial](/rlc/shared-libraries#libsocial----social-data-layer), NPC prefab registration, town NPC spawning

### Column Specification

| # | Column | Type | Description |
|---|--------|------|-------------|
| 1 | id | int | Unique numeric identifier |
| 2 | name | string | Display name (e.g., "Farmer", "Guard") |
| 3 | internal_name | string | Code-facing name (e.g., "farmer", "guard") |
| 4 | codepoint | int | Unicode codepoint for in-game rendering |
| 5 | fg_r | int | Foreground red (0-255) |
| 6 | fg_g | int | Foreground green (0-255) |
| 7 | fg_b | int | Foreground blue (0-255) |
| 8 | bg_r | int | Background red (0-255) |
| 9 | bg_g | int | Background green (0-255) |
| 10 | bg_b | int | Background blue (0-255) |
| 11 | max_hp | int | Maximum hit points |
| 12 | speed | int | Movement speed (energy gain per tick) |
| 13 | role | int | NpcRole enum value (1=Farmer, 2=Blacksmith, etc.) |
| 14 | faction_id | int | Which faction this NPC belongs to (maps to factions.csv) |
| 15 | description | string | Flavor text description |
| 16 | editor_glyph | int | CP437 code for redbull editor placement |

### Example Rows

```csv
id,name,internal_name,codepoint,fg_r,fg_g,fg_b,bg_r,bg_g,bg_b,max_hp,speed,role,faction_id,description,editor_glyph
1,Farmer,farmer,102,139,119,101,0,0,0,30,80,1,1,A hardworking farmer,70
2,Blacksmith,blacksmith,66,200,140,60,0,0,0,50,90,2,1,A strong blacksmith,75
3,Merchant,merchant,36,218,165,32,0,0,0,25,85,3,2,A shrewd merchant,77
4,Guard,guard,71,192,192,192,0,0,0,60,100,4,3,A vigilant guard,71
```

### NPC Roles

| Role Enum | Value | Description |
|-----------|-------|-------------|
| NPC_ROLE_FARMER | 1 | Farm worker |
| NPC_ROLE_BLACKSMITH | 2 | Smith/craftsman |
| NPC_ROLE_MERCHANT | 3 | Trader |
| NPC_ROLE_GUARD | 4 | Town defender |
| NPC_ROLE_INNKEEPER | 5 | Inn operator |
| NPC_ROLE_PRIEST | 6 | Temple worker |
| NPC_ROLE_ELDER | 7 | Town leader |
| NPC_ROLE_CHILD | 8 | Minor |

### Codepoint Note

NPC codepoints must be present in the MSDF font atlas (ASCII 0-127 or one of the 128 extended CP437 codepoints). Using codepoints outside the atlas will render as `?`. See [Rendering Pipeline](/rlc/rendering) for atlas details.

---

## factions.csv

### Overview

- **Location**: `assets/data/factions.csv`
- **Purpose**: Defines faction groups that NPCs belong to, with default player disposition
- **Used by**: `social_factions_load()` in [libsocial](/rlc/shared-libraries#libsocial----social-data-layer)

### Column Specification

| # | Column | Type | Description |
|---|--------|------|-------------|
| 1 | id | int | Unique faction identifier |
| 2 | name | string | Display name (e.g., "Townfolk", "Town Guard") |
| 3 | internal_name | string | Code-facing name (e.g., "townfolk", "town_guard") |
| 4 | default_player_disposition | int | Starting disposition toward the player (-2 to +2) |

### Disposition Values

| Value | Meaning |
|-------|---------|
| -2 | Hostile (attack on sight) |
| -1 | Unfriendly (distrustful) |
| 0 | Neutral |
| +1 | Friendly (willing to help) |
| +2 | Allied (will fight alongside) |

### Built-in Factions

```csv
id,name,internal_name,default_player_disposition
1,Townfolk,townfolk,1
2,Merchants Guild,merchants_guild,1
3,Town Guard,town_guard,0
4,Thieves Guild,thieves_guild,-1
5,Wilderness,wilderness,-2
```

---

## faction_relations.csv

### Overview

- **Location**: `assets/data/faction_relations.csv`
- **Purpose**: Defines pairwise disposition between factions
- **Used by**: `social_faction_relations_load()` in [libsocial](/rlc/shared-libraries#libsocial----social-data-layer) (must be called after `social_factions_load()`)

### Column Specification

| # | Column | Type | Description |
|---|--------|------|-------------|
| 1 | faction_a | int | First faction ID |
| 2 | faction_b | int | Second faction ID |
| 3 | disposition | int | Disposition between factions (-2 to +2) |

Relations are **symmetric**: looking up (A, B) and (B, A) returns the same disposition. Only one direction needs to be defined in the CSV.

### Example

```csv
faction_a,faction_b,disposition
1,2,1
1,3,1
1,4,-1
1,5,-1
2,3,1
2,4,-2
3,4,-2
3,5,-1
4,5,0
```

This defines: Townfolk-Merchants are Friendly, Guard-Thieves are Hostile, Thieves-Wilderness are Neutral, etc.

---

## app.cfg

### Overview

- **Location**: `assets/config/app.cfg`
- **Purpose**: Runtime configuration for window, camera, rendering, gameplay, and dungeon settings
- **Format**: INI-like key=value pairs with `#` comments

### Configuration Reference

#### Window Settings

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `window.title` | string | "Roguelike C" | Window title bar text |
| `window.width` | int | 1920 | Window width in pixels |
| `window.height` | int | 1080 | Window height in pixels |
| `window.vsync` | bool | false | Enable vertical sync |

#### Timing

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `runtime.target_fps` | int | 60 | Target frames per second |

#### Camera

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `camera.follow_speed` | float | 1.0 | Camera follow interpolation speed |
| `camera.zoom_speed` | float | 1.0 | Zoom in/out speed multiplier |
| `camera.zoom_min` | float | 0.01 | Minimum zoom level |
| `camera.zoom_max` | float | 30.0 | Maximum zoom level |
| `camera.default_zoom` | float | 1.0 | Starting zoom level |
| `camera.pan_speed` | float | 8.0 | Manual camera pan speed |

#### Gameplay

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `gameplay.player_speed` | float | 8.0 | Player movement animation speed |

#### Rendering

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `render.tile_size` | int | 16 | **LEGACY -- do not use.** Always use glyph cache `cell_width`/`cell_height` instead. |
| `render.font_path` | string | Terminess TTF | Primary font file path |
| `render.font_path_secondary` | string | 0xProto TTF | Secondary font file path |
| `render.msdf_atlas_path` | string | (atlas path) | MSDF font atlas texture path |
| `render.font_toggle_key` | string | "F2" | Key to toggle between fonts |

#### Player

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `player.tile_id` | int | (varies) | Tile ID for player appearance |
| `player.fov_range` | int | 30 | Player field of view radius in tiles |
| `player.fg_r` | int | 255 | Player foreground red |
| `player.fg_g` | int | 255 | Player foreground green |
| `player.fg_b` | int | 0 | Player foreground blue (default: yellow) |
| `player.bg_r` | int | 0 | Player background red |
| `player.bg_g` | int | 0 | Player background green |
| `player.bg_b` | int | 0 | Player background blue |
| `player.bg_a` | int | 255 | Player background alpha |

#### Spawn

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `spawn.monster_count` | int | 10 | Number of random monsters to spawn during dungeon generation |

#### Dungeon

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `dungeon.type` | string | "bsp" | Dungeon generator to use: `"bsp"`, `"physics"`, or `"town"` |

#### Walls

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `wall.style` | string | "hash" | Wall rendering style: `"hash"`, `"light"`, `"heavy"`, `"double"`, or `"rounded"` |

### Example File

```ini
# Window configuration
window.title = Roguelike C
window.width = 1920
window.height = 1080
window.vsync = false

# Camera
camera.follow_speed = 1.0
camera.default_zoom = 1.0

# Dungeon generation
dungeon.type = bsp

# Player appearance
player.fov_range = 30
player.fg_r = 255
player.fg_g = 255
player.fg_b = 0

# Spawning
spawn.monster_count = 10

# Wall rendering
wall.style = hash
```

---

## input.cfg

### Overview

- **Location**: `assets/config/input.cfg`
- **Purpose**: Key binding configuration for all game actions
- **Format**: INI-like `action.name = KeyName` with `#` comments

### Format Rules

- Each line maps an action name to a key binding: `action.name = KeyName`
- Multiple keys can be bound to the same action using separate lines
- Key modifiers: `Ctrl+`, `Shift+`, `Alt+`
- Mouse buttons: `MouseLeft`, `MouseRight`
- Lines starting with `#` are comments

### Key Bindings Reference

#### Movement

| Action | Default Key | Description |
|--------|------------|-------------|
| `player.move_up` | Up, K | Move north |
| `player.move_down` | Down, J | Move south |
| `player.move_left` | Left, H | Move west |
| `player.move_right` | Right, L | Move east |
| `player.move_up_left` | Y | Move northwest (vi-key) |
| `player.move_up_right` | U | Move northeast (vi-key) |
| `player.move_down_left` | B | Move southwest (vi-key) |
| `player.move_down_right` | N | Move southeast (vi-key) |

#### Camera

| Action | Default Key | Description |
|--------|------------|-------------|
| `camera.pan_up/down/left/right` | W/S/A/D | Pan camera in free-cam mode |
| `camera.zoom_in` | Equals (=) | Zoom in |
| `camera.zoom_out` | Minus (-) | Zoom out |

#### Visual Effects

| Action | Default Key | Description |
|--------|------------|-------------|
| `game.toggle_radial_lighting` | F7 | Toggle distance-based radial lighting |
| `game.toggle_scanlines` | F8 | Toggle CRT scanline effect |
| `game.toggle_fov_shader` | F9 | Toggle GPU FOV shader |
| `game.toggle_bloom` | F10 | Toggle bloom post-processing |
| `game.toggle_floor_tint` | F11 | Toggle floor color tint |
| `game.toggle_daylight` | Ctrl+D | Toggle daylight mode (full map visibility) |
| `game.fov_ripple` | F3 | Trigger sonar pulse effect |
| `game.fov_scanner` | F4 | Toggle sparkle/scanner effect |
| `game.toggle_tile_blink` | F5 | Toggle tile blink animation |
| `game.magnetic_distortion` | F6 | Toggle magnetic distortion effect |
| `game.zoom_overview` | F1 | Toggle zoom overview |

#### Game Actions

| Action | Default Key | Description |
|--------|------------|-------------|
| `game.regenerate` | R | Regenerate dungeon |
| `game.toggle_free_cam` | F | Toggle free camera mode |
| `game.toggle_ui_panel` | Tab | Show/hide right UI panel |
| `game.quit` | Del | Quit game |
| `game.toggle_font` | F2 | Toggle between fonts |
| `game.reveal_all` | Backslash | Reveal all tiles (debug) |
| `game.debug_dump` | F12 | Dump debug visibility info |
| `game.map_save` | Ctrl+S | Save map to JSON |
| `game.map_load` | Ctrl+L | Load map from JSON |
| `game.path_move` | MouseLeft | Click-to-move pathfinding |
| `game.path_cancel` | MouseRight | Cancel pathfinding |
| `game.spawn_gas` | Z | Spawn gas cloud (debug) |

#### Inventory

| Action | Default Key | Description |
|--------|------------|-------------|
| `inventory.open` | I | Open inventory |
| `inventory.pickup` | G | Pick up item |
| `inventory.use` | U | Use selected item |
| `inventory.drop` | X | Drop selected item |
| `inventory.equip` | E | Equip selected item |
| `inventory.cancel` | Escape | Close inventory |
| `inventory.select_a` through `inventory.select_l` | A-L | Quick-select inventory slots |

---

## RexPaint .xp Binary Format

### Overview

- **File extension**: `.xp`
- **Purpose**: Map exchange format between the redbull editor and rlc game
- **Compression**: Entire file is gzip-compressed
- **Used by**: [Live editing pipeline](/rlc/live-editing), .xp import (`src/xp_import.c`)

### Binary Structure

The decompressed data has the following layout:

| Offset | Size | Field | Description |
|--------|------|-------|-------------|
| 0 | 4 bytes | version | File format version (int32, little-endian) |
| 4 | 4 bytes | layer_count | Number of layers (int32) |
| 8+ | variable | layers | Layer data (see below) |

### Layer Structure

Each layer begins with a header followed by cell data:

| Offset | Size | Field | Description |
|--------|------|-------|-------------|
| 0 | 4 bytes | width | Layer width in cells (int32) |
| 4 | 4 bytes | height | Layer height in cells (int32) |
| 8+ | width * height * 10 | cells | Cell data in column-major order |

**Column-major order** means the data iterates with x as the outer loop and y as the inner loop: `(0,0), (0,1), (0,2), ..., (0,h-1), (1,0), (1,1), ...`

### Cell Structure

Each cell is exactly 10 bytes:

| Offset | Size | Type | Field | Description |
|--------|------|------|-------|-------------|
| 0 | 4 bytes | int32 | glyph | CP437 character code |
| 4 | 1 byte | uint8 | fg_r | Foreground red |
| 5 | 1 byte | uint8 | fg_g | Foreground green |
| 6 | 1 byte | uint8 | fg_b | Foreground blue |
| 7 | 1 byte | uint8 | bg_r | Background red |
| 8 | 1 byte | uint8 | bg_g | Background green |
| 9 | 1 byte | uint8 | bg_b | Background blue |

### Transparency Convention

A cell is considered transparent when:
- `glyph == 32` (space character) **AND**
- `bg == (0, 0, 0)` (pure black background)

This transparency convention applies **only to layers 1 and above**. Layer 0 is the base layer and is always fully opaque -- every cell on layer 0 creates a real tile entity regardless of glyph or color values.

### CP437 Character Encoding

The glyph field uses the CP437 (Code Page 437) character set, the original IBM PC character encoding. The importer converts CP437 codes to Unicode using a 256-entry lookup table:

- **ASCII range** (0x20-0x7E): Identity-mapped (same value in CP437 and Unicode)
- **Extended range** (0x80-0xFF): Mapped to Unicode equivalents for box-drawing characters, accented letters, mathematical symbols, and other CP437-specific glyphs
- **Control range** (0x00-0x1F): Mapped to CP437-specific symbols (smiley faces, card suits, arrows, etc.)

---

## Flecs Script Format (.flecs)

### Overview

- **Location**: `assets/prefabs/monsters.flecs`
- **Purpose**: Declarative monster prefab definitions using Flecs' native script DSL
- **Used by**: `rlc_load_script()` in [libecs](/rlc/shared-libraries), loaded at startup in `src/app/core.c`

### Syntax

Flecs scripts use a declarative syntax for defining entities and their components:

```flecs
Prefab rat {
    Appearance: {
        codepoint: 0x0072,
        fg_color: {r: 139, g: 90, b: 43, a: 255},
        bg_color: {r: 0, g: 0, b: 0, a: 255},
        fog_brightness: 0.6
    }
    Name: {str: "Rat"}
    Health: {current: 8, max: 8}
}

Prefab goblin {
    Appearance: {
        codepoint: 0x0067,
        fg_color: {r: 34, g: 139, b: 34, a: 255},
        bg_color: {r: 0, g: 0, b: 0, a: 255},
        fog_brightness: 0.6
    }
    Name: {str: "Goblin"}
    Health: {current: 15, max: 15}
}
```

### Defined Prefabs

The `monsters.flecs` file defines 5 monster prefabs matching the CSV data:

| Prefab Name | Display Name | Codepoint | HP | Foreground Color |
|------------|-------------|-----------|-----|-----------------|
| rat | Rat | 0x0072 (r) | 8 | (139, 90, 43) brown |
| goblin | Goblin | 0x0067 (g) | 15 | (34, 139, 34) green |
| orc | Orc | 0x006F (o) | 25 | (0, 100, 0) dark green |
| bat | Bat | 0x0062 (b) | 5 | (128, 0, 128) purple |
| skeleton | Skeleton | 0x0073 (s) | 20 | (200, 200, 200) light gray |

### Relationship to monsters.csv

Both `monsters.flecs` and `monsters.csv` define the same monster types. The CSV data is parsed by libmobs and used by `rlc_prefabs_register_monsters()` to create prefabs programmatically. The `.flecs` script provides an alternative declarative approach. In practice, the CSV path is the primary data source since it also contains gameplay fields (speed, attack, defense, AI type) that the `.flecs` format does not include.

---

## JSON Scene IO

### Overview

- **Format**: JSON array of entity objects
- **Purpose**: Map save/load using Flecs' built-in JSON serialization
- **Used by**: `Ctrl+S` (save) and `Ctrl+L` (load) hotkeys in rlc
- **Implementation**: `rlc_scene_export_json()` / `rlc_scene_import_json()` in [libecs](/rlc/shared-libraries)

### Structure

The JSON format is a flat array of entity objects, each containing `GridPosition` and `Appearance` components:

```json
[
  {
    "GridPosition": {"x": 5, "y": 10},
    "Appearance": {
      "codepoint": 183,
      "fg_color": {"r": 102, "g": 102, "b": 102, "a": 255},
      "bg_color": {"r": 54, "g": 58, "b": 83, "a": 255},
      "fog_brightness": 0.6
    }
  },
  {
    "GridPosition": {"x": 5, "y": 11},
    "Appearance": {
      "codepoint": 35,
      "fg_color": {"r": 139, "g": 116, "b": 88, "a": 255},
      "bg_color": {"r": 40, "g": 26, "b": 13, "a": 255},
      "fog_brightness": 0.3
    }
  }
]
```

### Save/Load Workflow

**Saving** (`Ctrl+S`):
1. `rlc_scene_export_json()` queries all entities with `GridPosition` + `Appearance` (excluding dynamic entities via `RenderPosition` NOT filter)
2. Each entity is serialized to a JSON object
3. The JSON array is written to a file

**Loading** (`Ctrl+L`):
1. JSON file is read into memory
2. `rlc_scene_import_json()` creates new entities from the JSON array
3. App-specific post-load logic runs:
   - Dungeon grid (`loaded_grid`) is rebuilt from entity positions
   - `DungeonContext` is set to type 2
   - Pathfinding is reinitialized
   - FOV is flagged for recomputation
   - Camera is repositioned

### Comparison with .xp Format

| Aspect | .xp Format | JSON Scene IO |
|--------|-----------|---------------|
| Use case | Editor-to-game live reload | In-game save/load |
| Encoding | Binary (gzip-compressed) | Text (JSON) |
| Layers | Multi-layer with transparency | Flat entity list |
| Mob data | Layer 1 mob markers | Not included |
| Colors | CP437 + RGB per cell | Full Appearance component |
| Human-readable | No | Yes |
| File size | Compact | Larger |
| Round-trip fidelity | CP437 conversion required | Exact (native types) |

---

## Terrain Appearance Data (Overland)

The overland generator defines terrain appearances programmatically rather than via CSV. Each terrain type has a hardcoded `TerrainAppearance` struct:

| Terrain | Codepoint | Character | Foreground RGB | Background RGB |
|---------|-----------|-----------|---------------|---------------|
| Deep Water | 0x2248 | approx-equal | Blue tones | Dark blue |
| Shallow Water | 0x007E | ~ | Light blue | Medium blue |
| Sand | 0x2591 | light shade | Tan/yellow | Dark tan |
| Plains | 0x00B7 | middle dot | Green tones | Dark green |
| Forest | 0x2663 | club suit | Dark green | Very dark green |
| Hills | 0x005E | ^ | Brown/olive | Dark brown |
| Mountains | 0x25B2 | triangle up | Gray | Dark gray |
| Snow Peak | 0x25B2 | triangle up | White | Light gray |

These values are defined in `lib/libdungeon/src/overland_gen.c` and accessed via `overland_get_appearance(TerrainType)`. See [Overland Generation](/rlc/overland-generation) for the full terrain generation algorithm.

---

## File Location Summary

| File | Path | Format | Description |
|------|------|--------|-------------|
| tiles.csv | `assets/data/tiles.csv` | CSV | Tile type definitions |
| monsters.csv | `assets/data/monsters.csv` | CSV | Monster type definitions |
| mob_groups.csv | `assets/data/mob_groups.csv` | CSV | Mob group prefab layouts |
| npc_templates.csv | `assets/data/npc_templates.csv` | CSV | NPC type definitions |
| factions.csv | `assets/data/factions.csv` | CSV | Faction definitions |
| faction_relations.csv | `assets/data/faction_relations.csv` | CSV | Inter-faction dispositions |
| app.cfg | `assets/config/app.cfg` | INI-like | Runtime configuration |
| input.cfg | `assets/config/input.cfg` | INI-like | Key binding configuration |
| monsters.flecs | `assets/prefabs/monsters.flecs` | Flecs script | Declarative monster prefabs |
| live_edit.xp | `assets/maps/live_edit.xp` | RexPaint binary | Editor hot-reload map |
| (map saves) | `assets/maps/*.json` | JSON | Scene save files |

---

## Related Pages

- [Shared Libraries](/rlc/shared-libraries) -- Libraries that parse and consume these data formats
- [NPC System](/rlc/npc-system) -- How NPC template, faction, and family data is used
- [Live Editing](/rlc/live-editing) -- How .xp files are used in the hot-reload pipeline
- [Turn System](/rlc/turn-system) -- How monster speed values affect gameplay
- [Dungeon Generation](/rlc/dungeon-generation) -- How tile data drives dungeon creation
- [Overland Generation](/rlc/overland-generation) -- Terrain type definitions and classification thresholds
