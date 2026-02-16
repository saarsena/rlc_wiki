# NPC System

The NPC system adds living inhabitants to [town dungeons](/rlc/dungeon-generation#town-generator), providing schedule-based AI behavior, faction allegiances, personality-driven actions, and family relationships. NPCs go about daily routines -- working, socializing, and returning home -- while responding to threats with alert and flee behaviors.

The system spans three layers:

1. **libsocial** (pure data): Factions, NPC templates, personality model, family generation -- zero dependencies
2. **libecs/rlc_social** (ECS components): Flecs component definitions and tags for the social simulation
3. **rlc** (game logic): NPC spawning, AI systems, schedule state machine

---

## Architecture

### Library Layer: libsocial

`lib/libsocial/` is a pure C11 static library with zero SDL/Flecs dependencies. It provides:

- **Faction system**: `FactionDatabase` with inter-faction disposition lookups (Hostile to Allied scale)
- **NPC templates**: `NpcTemplateDatabase` with CSV-parsed template data (appearance, role, faction)
- **Personality model**: Five-axis `Personality` struct with PCG32-seeded deterministic generation
- **Family generation**: Procedural `FamilyDef` creation from NPC templates

See [Shared Libraries](/rlc/shared-libraries#libsocial----social-data-layer) for the full API reference.

### ECS Layer: rlc_social

`lib/libecs/include/rlc_social.h` defines the Flecs ECS components and tags used at runtime:

#### Components

| Component | Fields | Description |
|-----------|--------|-------------|
| `NpcFaction` | `faction_id`, `standing` | Which faction the NPC belongs to, personal standing (-100 to 100) |
| `NpcPersonality` | `courage`, `sociability`, `diligence`, `aggression`, `curiosity` | Five-axis personality (each -100 to +100) |
| `NpcRoleComp` | `role`, `home_x/y`, `work_x/y` | Role enum + assigned building coordinates |
| `NpcSchedule` | `state`, `ticks_in_state`, `state_duration` | Current schedule state machine state |
| `NpcFamilyId` | `family_id` | Links NPC to a family unit |

#### Tags

| Tag | Purpose |
|-----|---------|
| `Npc` | Marks all NPC entities |
| `Friendly` | NPC is friendly to the player |
| `Civilian` | NPC is a non-combatant civilian |
| `ParentOf` | Relationship pair tag (used with `ecs_add_pair`) |
| `SpouseOf` | Relationship pair tag |
| `SiblingOf` | Relationship pair tag |

#### AI State Tags (Mutually Exclusive)

| Tag | Description |
|-----|-------------|
| `NpcStateIdle` | Doing nothing, waiting for next schedule transition |
| `NpcStateGoingWork` | Walking toward assigned work location |
| `NpcStateWorking` | At work location, performing role duties |
| `NpcStateSocializing` | Socializing at plaza or nearby NPCs |
| `NpcStateGoingHome` | Walking toward home location |
| `NpcStateAlerted` | Detected a threat, deciding response |
| `NpcStateFleeing` | Running away from a threat |

These tags are mutually exclusive -- only one can be active at a time per entity. The schedule system manages transitions between states.

#### Module Registration

```c
void RlcSocialImport(ecs_world_t *world);
```

Must be called **after** `RlcSharedImport()` in `rlc_ecs_register_components_only()`. Registers all social components, tags, and Flecs reflection metadata for JSON serialization.

**Important**: When calling `RlcSocialImport()` directly (not via `ecs_import()`), the world scope must be saved and restored to prevent nested module scope issues:

```c
ecs_entity_t saved = ecs_get_scope(world);
RlcSocialImport(world);
ecs_set_scope(world, saved);
```

---

## NPC Spawning

### Files

- `src/npc_spawner.c` / `include/rlc_npc_spawner.h` -- NPC entity creation
- Data: `assets/data/npc_templates.csv`, `assets/data/factions.csv`, `assets/data/faction_relations.csv`

### Spawning API

| Function | Description |
|----------|-------------|
| `rlc_prefabs_register_npcs(world, db)` | Create prefab entities from NPC template database. Returns count. |
| `rlc_spawn_npc(world, template_db, template_id, x, y, faction_id, family_id, seed)` | Spawn a single NPC entity at grid position. Returns entity. |
| `rlc_spawn_town_npcs(world, template_db, faction_db, family_db, town, seed)` | Spawn all town NPCs using building spawn points. Returns count. |

### How Town NPC Spawning Works

When a town dungeon is generated, `rlc_spawn_town_npcs()` performs these steps:

1. **Read spawn points** from the `TownBuilder` via `town_builder_get_spawn_points()`
2. **Generate families** via `social_families_generate()` with the town's seed
3. **Map zone types to NPC roles**:
   - `ZONE_RESIDENTIAL` -> Farmer
   - `ZONE_MARKET` -> Merchant
   - `ZONE_INN` -> Innkeeper
   - `ZONE_SMITHY` -> Blacksmith
   - `ZONE_TEMPLE` -> Priest
   - `ZONE_BARRACKS` -> Guard
   - `ZONE_PLAZA` -> Elder (or random role)
4. **Create NPC entities** with prefab inheritance (Appearance, Name, Health from prefabs)
5. **Set instance components**: GridPosition, NpcFaction, NpcPersonality, NpcRoleComp (with home/work coordinates), NpcSchedule, Energy, Actor
6. **Establish family relationships** using Flecs pair tags (ParentOf, SpouseOf, SiblingOf)
7. **Assign home/work buildings**: Each NPC gets coordinates from their assigned building

### Entity Component Layout

A spawned NPC entity has these components:

| Component | Source | Description |
|-----------|--------|-------------|
| Appearance | Prefab | Codepoint, colors from npc_templates.csv |
| Name | Prefab | Display name |
| Health | Prefab | Max HP |
| GridPosition | Instance | Current tile position |
| RenderPosition | Instance | Pixel position for smooth animation |
| Energy | Instance | Turn system energy (gain = speed from template) |
| Actor | Instance | Turn participation |
| NpcFaction | Instance | Faction ID + standing |
| NpcPersonality | Instance | Five-axis personality (PCG32-seeded) |
| NpcRoleComp | Instance | Role enum + home/work coordinates |
| NpcSchedule | Instance | Schedule state machine |
| NpcFamilyId | Instance | Family unit membership |
| Tags | Instance | `Npc`, `Friendly`, `Civilian`, `NpcStateIdle` |

---

## AI Systems

### Files

- `src/npc_ai_systems.c` / `include/rlc_npc_ai.h` -- Four ECS systems

### Registration

```c
void rlc_npc_ai_systems_register(ecs_world_t *world);
```

Must be called **after** `RlcSocialImport()` has registered social components.

### System Overview

The NPC AI runs as four Flecs systems registered in the `EcsOnUpdate` phase:

#### 1. NpcScheduleSystem

**Query**: `NpcSchedule + NpcPersonality + Npc`

The core state machine that drives NPC daily routines. Each tick:

1. Increment `ticks_in_state`
2. When `ticks_in_state >= state_duration`, transition to next state
3. State durations are personality-influenced:
   - **Idle**: Base 20 ticks, modified by curiosity
   - **Going to Work**: No duration limit (pathfinding-driven)
   - **Working**: Base 100 ticks, +50% for high diligence
   - **Socializing**: Base 40 ticks, +50% for high sociability
   - **Going Home**: No duration limit (pathfinding-driven)

**State Machine Flow**:
```
Idle -> Going to Work -> Working -> Socializing -> Going Home -> Idle
```

The `Alerted` and `Fleeing` states interrupt this cycle and are triggered by the NpcAlertSystem.

#### 2. NpcMovementSystem

**Query**: `NpcSchedule + GridPosition + NpcRoleComp + Npc`

Handles pathfinding-based movement for NPCs in transition states (`GoingWork`, `GoingHome`):

- Uses the same A* pathfinding as monster AI via `DungeonContext`
- Moves one tile per tick toward the destination (work_x/y or home_x/y)
- When the NPC reaches the destination, transitions to the next schedule state
- Respects tile walkability -- NPCs cannot walk through walls

#### 3. NpcAlertSystem

**Query**: `NpcSchedule + GridPosition + NpcPersonality + Npc + NOT NpcStateFleeing`

Threat detection and response:

- Checks for nearby hostile entities (monsters, hostile players)
- Alert range based on the NPC's courage trait
- High courage NPCs may stand their ground; low courage NPCs flee
- Guards (NPC_ROLE_GUARD) have extended alert range and higher courage threshold
- When alerted, sets `NpcStateAlerted` tag and schedules transition to flee or return to normal

#### 4. NpcFleeSystem

**Query**: `NpcSchedule + GridPosition + Npc + NpcStateFleeing`

Flee movement:

- Moves NPC away from the threat source (opposite direction)
- Continues for a set number of ticks based on courage (low courage = longer flee)
- After fleeing, transitions back to `NpcStateIdle` and resumes normal schedule
- Civilian NPCs prioritize fleeing toward home if possible

---

## Faction Disposition System

### Disposition Scale

| Value | Enum | Meaning |
|-------|------|---------|
| -2 | `FACTION_HOSTILE` | Attack on sight |
| -1 | `FACTION_UNFRIENDLY` | Distrustful, may refuse interaction |
| 0 | `FACTION_NEUTRAL` | No strong feelings |
| +1 | `FACTION_FRIENDLY` | Willing to trade and help |
| +2 | `FACTION_ALLIED` | Will fight alongside |

### Inter-Faction Relations

The disposition between any two factions is looked up symmetrically via `social_faction_get_disposition()`:

| | Townfolk | Merchants | Guard | Thieves | Wilderness |
|---|---|---|---|---|---|
| **Townfolk** | -- | Friendly | Friendly | Unfriendly | Unfriendly |
| **Merchants** | Friendly | -- | Friendly | Hostile | -- |
| **Guard** | Friendly | Friendly | -- | Hostile | Unfriendly |
| **Thieves** | Unfriendly | Hostile | Hostile | -- | Neutral |
| **Wilderness** | Unfriendly | -- | Unfriendly | Neutral | -- |

### Player Disposition

Each faction has a `default_player_disposition` that determines how NPCs initially react to the player:

| Faction | Default | Meaning |
|---------|---------|---------|
| Townfolk | Friendly (+1) | Welcoming |
| Merchants Guild | Friendly (+1) | Open to trade |
| Town Guard | Neutral (0) | Watchful |
| Thieves Guild | Unfriendly (-1) | Distrustful |
| Wilderness | Hostile (-2) | Attack on sight |

---

## Personality-Driven Behavior

The five personality axes influence NPC behavior through the schedule system:

| Trait | Low (-100) | High (+100) | AI Effect |
|-------|-----------|-------------|-----------|
| **Courage** | Cowardly | Fearless | Flee threshold, alert response time |
| **Sociability** | Reclusive | Gregarious | Socializing duration, interaction range |
| **Diligence** | Lazy | Industrious | Work duration, time spent at task |
| **Aggression** | Pacifist | Belligerent | Combat willingness, threat response |
| **Curiosity** | Incurious | Inquisitive | Idle duration, exploration tendency |

Personality is generated deterministically from a PCG32 seed, so the same seed always produces the same personality. Each NPC's seed is derived from the town generation seed + their spawn index.

---

## Data Files

| File | Purpose |
|------|---------|
| `assets/data/npc_templates.csv` | NPC type definitions (appearance, role, faction, stats) |
| `assets/data/factions.csv` | Faction definitions (name, default player disposition) |
| `assets/data/faction_relations.csv` | Inter-faction disposition pairs |

See [Data Formats](/rlc/data-formats) for detailed column specifications.

---

## Integration with Town Generator

The NPC system is designed to work with the [town generator](/rlc/dungeon-generation#town-generator):

1. Town generation creates buildings with zone types and spawn points
2. `rlc_spawn_town_npcs()` reads spawn points and creates NPC entities
3. Each NPC's role is determined by the zone type of their assigned building
4. NPCs pathfind between their home and work buildings using the town's road network
5. [Daylight mode](/rlc/fov-visibility#daylight-mode) auto-enables for towns, so all NPCs are visible

### Spawn Order

NPCs must be spawned **after** the town is fully generated and tile entities are created:

```
town_builder generates -> tile entities created -> loaded_grid built ->
pathfinding initialized -> player placed -> NPCs spawned
```

This ensures NPCs have valid floor tiles, pathfinding data, and a fully initialized world.

---

## Related Pages

- [Dungeon Generation](/rlc/dungeon-generation#town-generator) -- Town generator that produces NPC spawn points
- [Shared Libraries](/rlc/shared-libraries#libsocial----social-data-layer) -- libsocial API reference
- [Data Formats](/rlc/data-formats) -- CSV file specifications for NPC data
- [FOV & Visibility](/rlc/fov-visibility#daylight-mode) -- Daylight mode for outdoor town visibility
- [Architecture](/rlc/architecture) -- ECS patterns and system registration
