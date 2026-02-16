# Turn System & Gameplay

The rlc turn system is an energy-based timeline model inspired by classic roguelikes, where every actor (player and monsters alike) accumulates energy over time and acts when they have enough. The system is implemented as a pipeline of Flecs ECS systems with carefully managed execution order, designed around a critical principle: **input responsiveness must never be sacrificed for visual polish**.

**Key files:**

- `src/turn_systems.c` -- Turn pipeline, player actions, AI behaviors, action execution
- `src/systems.c` -- Input handling, camera following, interpolation
- `include/rlc_tween.h` / `include/rlc_tween_components.h` -- Animation system
- `include/rlc_components.h` -- Energy, Actor, ActionIntent, and other component definitions
- `src/monster_spawner.c` -- Monster creation and spawning
- `src/mob_groups.c` -- Mob group prefab spawning

---

## Energy-Based Turns

### The Grand Integer System

Every actor entity has an `Energy` component that drives turn order:

```c
typedef struct {
    int accumulator;     /* Current energy reserve */
    int gain_per_tick;   /* Energy gained each tick (default: 100) */
} Energy;
```

The `TimelineSystem` advances a global clock. Each tick, every actor gains `gain_per_tick` energy. When any actor's `accumulator` reaches or exceeds `ACTION_COST` (100), they receive the `MyTurn` tag and can act. Multiple actors can become ready simultaneously.

### Action Costs

| Action | Energy Cost |
|--------|-------------|
| Move (cardinal) | 100 |
| Move (diagonal) | 100 |
| Attack | 100 |
| Wait | 100 |
| Use item | 100 |
| Pick up item | 100 |

Diagonal movement costs 100 energy, the same as cardinal movement. This is a deliberate design choice: gameplay responsiveness and predictability take priority over realism. Equal costs eliminate the unintuitive behavior where diagonal movement causes turn skips.

### Speed and Multiple Actions

Actors with high `gain_per_tick` accumulate energy faster than others and will reach `ACTION_COST` sooner. If an actor has surplus energy (e.g., 200 accumulated, 100 spent on an action), the remaining 100 carries over to the next tick cycle, potentially allowing them to act again before slower actors.

---

## Turn Pipeline

The turn system is implemented as a chain of Flecs ECS systems with explicit dependency ordering. Each system runs during `EcsOnUpdate` and is connected via `EcsDependsOn` pairs.

### System Execution Order

| Order | System | Purpose |
|-------|--------|---------|
| 1 | `TurnInitSystem` | Process delayed event queue |
| 2 | `TimelineSystem` | Advance clock, assign `MyTurn` tags |
| 3 | `PlayerPathFollowSystem` | Auto-follow mouse-click paths |
| 4 | `PlayerActionSystem` | Handle player input and execute actions |
| 5a | `AiPerceptionSystem` | Update monster memory (what they can see) |
| 5b | `AiStateTransitionSystem` | Decide state changes (idle -> hunting, etc.) |
| 5c-g | AI Action Systems | Execute behavior for each AI state |
| 6 | `ActionExecutionSystem` | Execute queued actions (attacks, items) |

### TimelineSystem Details

The timeline system is the heartbeat of the turn pipeline:

1. **Check for active tweens** -- If any animations are playing, return immediately (prevents turn advancement during visual effects)
2. **Check for existing `MyTurn` tags** -- If anyone already has a turn, return (wait for them to act)
3. **Scan all actors** -- If any actor has `accumulator >= ACTION_COST`, add `MyTurn` tag and return
4. **Advance the clock** -- If no one is ready, increment all actors' accumulators by their `gain_per_tick`
5. **Repeat** up to 1000 ticks per frame to prevent infinite loops if no actor can ever act

---

## Input Responsiveness Architecture

This is a critical design decision that eliminates input lag while keeping animations synchronized with turn processing.

### The Split Tween Lock

Tween locks (animation-blocking) are split between two distinct systems:

**PlayerActionSystem -- NO tween lock:**

- The player action system does NOT check for active tweens
- Player keypresses always register immediately, even during animations
- This allows instant input queuing: press a key while a damage number is floating, and the action is recorded for the next turn

**TimelineSystem -- YES tween lock:**

- The timeline system checks `has_active_tweens()` before advancing the clock
- This blocks turn advancement until all animations complete
- Ensures visual feedback finishes before the next turn processes

### Why This Works

The separation means:

1. Player presses a key -> `ActionIntent.pending = true` immediately
2. Current animation finishes -> tweens auto-remove
3. TimelineSystem sees no tweens, no `MyTurn` tags -> advances clock
4. Player gets `MyTurn` -> PlayerActionSystem sees the pending intent -> executes it
5. Next actor gets their turn

Without this split, the player would have to wait for every animation to finish before their keypress would even register, creating noticeable input lag.

### has_active_tweens()

The tween check function counts entities with any tween component type:

```c
static bool has_active_tweens(ecs_world_t *world) {
    int total = ecs_count(world, TweenPosition)
              + ecs_count(world, TweenAlpha)
              + ecs_count(world, TweenScale)
              + ecs_count(world, TweenOffset);
    return total > 0;
}
```

Tweens auto-remove on completion (`auto_remove_component` flag), so a zero count means all animations have finished.

---

## Player Action Processing

The `PlayerActionSystem` processes player input each frame when the player has the `MyTurn` tag:

1. **Check for pending intent** -- If `ActionIntent.pending` is false, skip (waiting for input)
2. **Bump attack detection** -- If the action is `ACTION_MOVE`, check if the target tile contains an entity with `Health` and `Actor` components. If so, convert the move into `ACTION_ATTACK`
3. **Execute the action:**
   - `ACTION_MOVE`: Call `execute_move_immediate()` to update grid position, trigger FOV update, update camera target
   - `ACTION_ATTACK`: Queue attack via `queue_attack()` with delay based on actor speed
   - `ACTION_WAIT`: No operation, counts as taking a turn
   - Other actions: Queue into the action queue for deferred execution
4. **Pay energy cost**: `accumulator -= ACTION_COST`
5. **Remove `MyTurn` tag**: Turn ends
6. **Clear intent**: Reset `pending = false`

### Movement Implementation

`execute_move_immediate()` performs immediate grid-based movement:

1. Validate target tile is `TILE_FLOOR` via `dungeon_context_get_tile()`
2. Check for entity collisions via `is_tile_occupied()`
3. Update `GridPosition` component
4. Set `RlcFOV.needs_update = true` to trigger FOV recomputation
5. Update camera target if the actor is the player

### Path Following

The `PlayerPathFollowSystem` runs before `PlayerActionSystem` and handles mouse-click pathfinding:

- If the player has a valid `AStarPath` with `PATH_VALID` status and no keyboard input is pending, the system reads the next step from the path and sets it as the `ActionIntent`
- Keyboard input always takes priority over path following
- Paths auto-clear when complete

---

## Monster AI

Monster AI is implemented as a state machine with five behavioral states, processed through three system layers: perception, state transitions, and state-specific actions.

### AI States

| State | Tag Component | Behavior |
|-------|---------------|----------|
| Idle | `AiStateIdle` | Pass turn, do nothing (initial state) |
| Wandering | `AiStateWandering` | Random movement to adjacent walkable tiles |
| Hunting | `AiStateHunting` | Pathfind toward player, attack if adjacent |
| Investigating | `AiStateInvestigating` | Move toward last known player position |
| Fleeing | `AiStateFleeing` | Move away from player |

### Perception System

The `AiPerceptionSystem` updates `AiMemory` for monsters with the `MyTurn` tag:

- **Range check**: Monsters have an 8-tile perception range
- **Line of sight**: Bresenham's line algorithm checks for wall obstruction via `DungeonContext`
- If the player is visible: update `last_seen_player_x/y`, reset `turns_since_player_seen`
- If not visible: increment `turns_since_player_seen`

### State Transitions

The `AiStateTransitionSystem` manages transitions between AI states:

| From | To | Condition |
|------|----|-----------|
| Idle | Hunting | Sees player |
| Wandering | Hunting | Sees player |
| Hunting | Fleeing | Health below 30% |
| Hunting | Investigating | Lost sight of player for 2+ turns |
| Hunting | Investigating | Stuck for 3+ turns |
| Investigating | Hunting | Sees player again |
| Investigating | Wandering | Turns remaining expired |
| Fleeing | Wandering | Player unseen for 5+ turns |
| (none) | Wandering | Default fallback |

### Hunting Behavior

The most complex AI state:

1. **Attack if adjacent**: Queue attack if the target is visible and within 1 tile
2. **Follow A* path**: If a valid path exists, follow the next step
3. **Request new path**: If stuck or no path, request A* pathfinding to the player (only if within 20 tiles)
4. **Stuck counter**: Increments when unable to move, triggers transition to Investigating after 3 stuck turns

### Fleeing Behavior

Simple directional escape:

1. Compute vector away from player
2. Normalize to cardinal/diagonal direction
3. If blocked, try 4 alternative directions
4. Move or pass turn

---

## Action Queue and Execution

Actions that require deferred processing (attacks, item use, equipment) are queued into the `TurnState` singleton's action queue and executed by `ActionExecutionSystem` after all actors have had their turn.

### Attack Resolution

```c
int damage = 1 + (rand() % 3);       /* 1-3 base damage */
bool critical = (rand() % 100) < 10; /* 10% critical chance */
if (critical) damage *= 2;           /* Double damage on crit */
```

Attack animations use `TweenOffset` for a lunge effect:

- Duration: 0.15 seconds
- Easing: `EASE_OUT_QUAD`
- Mode: `TWEEN_MODE_YOYO` (forward then backward)
- Offset: 4 pixels in the attack direction

If the target's health reaches zero, non-player entities are deleted via `ecs_delete()`.

### Item Actions

| Action | Effect |
|--------|--------|
| `ACTION_USE_ITEM` | Apply consumable effect (heal, teleport), delete item |
| `ACTION_DROP_ITEM` | Remove from inventory, place as `WorldItem` at actor's position |
| `ACTION_EQUIP_ITEM` | Toggle equipment tag (weapon/armor/accessory), unequip previous |
| `ACTION_PICKUP_ITEM` | Remove from world, add to inventory with next free slot |

---

## Animation System (Tweens)

The tween system provides property-based animation for ECS entities. Tweens are short-lived ECS components that interpolate values over time with configurable easing functions.

### Tween Component Types

| Component | Properties | Use Case |
|-----------|------------|----------|
| `TweenPosition` | `start_x/y`, `end_x/y` | Pixel-space movement (damage numbers, particles) |
| `TweenAlpha` | `start_alpha`, `end_alpha` | Fade in/out effects |
| `TweenScale` | `start_scale_x/y`, `end_scale_x/y` | Grow/shrink sprites |
| `TweenOffset` | `start_x/y`, `end_x/y` | Visual displacement on grid entities (attack lunge, camera shake) |
| `TweenBrightness` | `start_brightness`, `end_brightness` | Fog brightness blinking effects |

### Tween Metadata

Every tween component contains a `TweenMetadata` struct:

```c
typedef struct TweenMetadata {
    float elapsed;                  /* Current time */
    float duration;                 /* Total duration */
    EasingType easing;              /* Easing function */
    TweenState state;               /* IDLE, RUNNING, COMPLETED */
    TweenRepeatMode repeat_mode;    /* ONESHOT, YOYO, LOOP */
    bool auto_remove_component;     /* Remove component when done */
    bool _is_reversed;              /* Internal: yoyo direction tracking */
} TweenMetadata;
```

### Easing Functions

| Type | Description |
|------|-------------|
| `EASE_LINEAR` | Constant speed |
| `EASE_IN_QUAD` | Accelerate |
| `EASE_OUT_QUAD` | Decelerate |
| `EASE_IN_OUT_QUAD` | Smooth start/end |
| `EASE_OUT_CUBIC` | Smooth deceleration |
| `EASE_OUT_BOUNCE` | Bouncy landing |
| `EASE_OUT_ELASTIC` | Spring overshoot |
| `EASE_OUT_BACK` | Slight overshoot |
| `EASE_IN_OUT_BACK` | Anticipation + overshoot |
| `EASE_OUT_QUART` | Strong deceleration |
| `EASE_IN_OUT_SINE` | Smooth sine wave (for bobbing) |

### Repeat Modes

| Mode | Behavior |
|------|----------|
| `TWEEN_MODE_ONESHOT` | Play once and complete |
| `TWEEN_MODE_YOYO` | Play forward, then backward, then complete |
| `TWEEN_MODE_LOOP` | Play forward and restart from beginning |

### Builder API

Tweens are created using a builder pattern:

```c
TweenBuilder lunge = TWEEN(world, entity);
rlc_tween_duration(&lunge, 0.15f);
rlc_tween_easing(&lunge, EASE_OUT_QUAD);
rlc_tween_repeat(&lunge, TWEEN_MODE_YOYO);
rlc_tween_offset(lunge, 4.0f, 0.0f);  /* Terminal operation */
```

The `TWEEN()` macro initializes a builder. Chainable modifiers configure duration, easing, and repeat mode. Terminal operations (`rlc_tween_position`, `rlc_tween_alpha`, `rlc_tween_scale`, `rlc_tween_offset`) set the target values and immediately create the tween component.

### Tween Lifecycle

1. **Creation**: Builder API sets component on entity with `TWEEN_STATE_RUNNING`
2. **Update**: Tween systems advance `elapsed` each frame, compute eased progress, interpolate values
3. **Completion**: When `elapsed >= duration` (or yoyo finishes return trip):
   - If `auto_remove_component`: the tween component is removed from the entity
   - The entity itself is NOT deleted (only the animation component is removed)
4. **Detection**: `has_active_tweens()` checks all four tween component counts; zero means all animations are done

Typical tween durations are 0.15 to 0.3 seconds.

---

## Mob Spawning

Monsters are placed in the world through three mechanisms:

### Random Spawning

During dungeon generation (`spawn_monsters()` in `src/app/world.c`):

- Scatter random monsters on eligible floor tiles
- Monster types drawn from `MonsterDatabase` (loaded from `assets/data/monsters.csv`)
- Spawning uses prefab instantiation when available: `ecs_new_w_pair(world, EcsIsA, prefab)`

### Editor Placement

When importing `.xp` files from the redbull editor:

- Layer 1 is reserved for mob markers (uppercase letters)
- Each letter maps to a monster type via `editor_glyph` field in `monsters.csv`

| Letter | Monster |
|--------|---------|
| R | Rat |
| G | Goblin |
| O | Orc |
| B | Bat |
| S | Skeleton |

Floor tiles are auto-created under mob markers if layer 0 is empty at that position. See [FOV & Visibility](/rlc/fov-and-visibility) for how mob placement interacts with the visibility system.

### Mob Group Prefabs

CSV-defined spatial arrangements of multiple monsters placed in BSP rooms:

- **File**: `assets/data/mob_groups.csv`
- **Format**: `group_id, group_name, monster_name, dx, dy` (offsets from anchor point)
- **Placement**: `spawn_mob_groups()` runs after monster spawning during dungeon generation
- **Eligibility**: BSP rooms at least 5x5, more than 10 tiles from player
- **Probability**: 40% chance per eligible room
- **Cap**: Maximum 3 groups per dungeon

| Group | Members | Description |
|-------|---------|-------------|
| goblin_camp | 4 goblins + 1 rat | Small camp encounter |
| orc_patrol | 2 orcs + 1 goblin | Patrol formation |
| rat_nest | 5 rats | Clustered infestation |
| skeleton_guard | 2 skeletons | Guarding a passage |
| mixed_ambush | 1 orc + 2 goblins + 1 rat | Diverse ambush |

Spawn order matters: mobs must be spawned AFTER tile entities are created, `loaded_grid` is built, pathfinding is initialized, and the player is placed.

---

## Related Pages

- [Architecture](/rlc/architecture) -- System overview, ECS patterns, coordinate system
- [FOV & Visibility](/rlc/fov-and-visibility) -- How visibility interacts with the turn system
- [Overland Generation](/rlc/overland-generation) -- World map generator in the same shared library
