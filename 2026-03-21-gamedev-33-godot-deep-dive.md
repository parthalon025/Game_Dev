# Godot 4 Engine Deep Dive

**Date:** 2026-03-21
**Type:** Deep Research
**Domain:** Game Development
**Confidence:** High (primary sources: official docs, engine source analysis, community consensus)

---

## Table of Contents

1. [Architecture](#architecture)
2. [GDScript](#gdscript)
3. [Project Structure](#project-structure)
4. [2D Game Development](#2d-game-development)
5. [Physics](#physics)
6. [UI System](#ui-system)
7. [Common Patterns](#common-patterns)
8. [Networking](#networking)
9. [Shaders](#shaders)
10. [Export](#export)
11. [Common Mistakes](#common-mistakes)
12. [Performance Optimization](#performance-optimization)
13. [Essential Addons](#essential-addons)
14. [Godot 3 vs Godot 4 Migration](#godot-3-vs-godot-4-migration)
15. [Sources](#sources)

---

## Architecture

### Scene Tree: Everything is a Node

Godot's architecture is fundamentally different from most game engines. The core abstraction is the **node** -- a lightweight building block that provides a specific piece of functionality (displaying images, playing sounds, handling physics, counting time, etc.). Nodes organize into a **tree structure** called the **scene tree**, where each node can have multiple children but only one parent.

Key properties of the scene tree:

- **Transform inheritance**: When a parent moves, all children move with it
- **Render order**: Determined by tree position (later siblings draw on top)
- **Processing order**: `_process()` and `_physics_process()` traverse the tree top-down
- **Lifecycle management**: Freeing a node frees all its children

```
Root (Viewport)
  +-- World (Node2D)
  |     +-- Player (CharacterBody2D)
  |     |     +-- Sprite2D
  |     |     +-- CollisionShape2D
  |     |     +-- Camera2D
  |     +-- TileMapLayer
  |     +-- Enemies (Node2D)
  +-- UI (CanvasLayer)
        +-- HUD (Control)
        +-- PauseMenu (Control)
```

### Scenes: Reusable Node Trees

A **scene** is a saved file (`.tscn` text format or `.scn` binary) representing a tree of nodes that can be **instantiated** (created) at runtime. What appears on screen is not the scene file itself, but a tree of nodes Godot creates from the instructions in that file. Scenes can contain other scenes -- the Player scene above could be its own `.tscn` file instantiated inside the World scene.

This "scene composition" model means:

- Every game object (player, enemy, UI element) is its own scene
- Scenes are templates, not singletons -- you can instantiate many copies
- Scenes can be nested arbitrarily deep
- The root scene is set in Project Settings > Application > Run > Main Scene

### Node Type Hierarchy

All nodes inherit from the base `Node` class. The major branches:

```
Node
  +-- CanvasItem (2D rendering base)
  |     +-- Node2D (2D transforms: position, rotation, scale)
  |     |     +-- Sprite2D, AnimatedSprite2D
  |     |     +-- TileMapLayer
  |     |     +-- Camera2D
  |     |     +-- CollisionObject2D
  |     |           +-- CharacterBody2D
  |     |           +-- RigidBody2D
  |     |           +-- StaticBody2D
  |     |           +-- Area2D
  |     +-- Control (UI base -- anchors, themes, focus)
  |           +-- Label, Button, TextEdit
  |           +-- Container (HBox, VBox, Grid, etc.)
  |           +-- Panel, TextureRect
  +-- Node3D (3D transforms)
  |     +-- MeshInstance3D, Camera3D, Light3D
  |     +-- CollisionObject3D (CharacterBody3D, RigidBody3D, etc.)
  +-- AudioStreamPlayer, Timer, AnimationPlayer, etc.
```

**Key distinction**: `Node2D` nodes have `position`, `rotation`, `scale` as Vector2/float. `Control` nodes have `position`, `size`, anchors, and offsets for UI layout. Don't mix them -- a Control inside a Node2D or vice versa produces unexpected layout behavior.

### Signals: The Observer Pattern

Signals are Godot's event system -- a decoupled way for nodes to communicate. A signal is a message that a node **emits**, and other nodes can **connect** to listen for it. The emitter doesn't know or care who's listening.

```gdscript
# Defining a custom signal
signal health_changed(new_health: int)

# Emitting it
health_changed.emit(current_health)

# Connecting from another node (in _ready)
func _ready() -> void:
    player.health_changed.connect(_on_player_health_changed)

# Handler
func _on_player_health_changed(new_health: int) -> void:
    health_bar.value = new_health
```

Built-in signals exist on most nodes:

- `Timer.timeout`
- `Area2D.body_entered(body)`, `Area2D.body_exited(body)`
- `Button.pressed`
- `AnimationPlayer.animation_finished(anim_name)`
- `CharacterBody2D` -- none built-in; use `Area2D` children for detection

**Signal connection methods:**

1. **Editor**: Select node > Node tab > Signals > double-click > pick target method
2. **Code**: `source_node.signal_name.connect(target_callable)`
3. **Lambda**: `button.pressed.connect(func(): print("clicked"))`
4. **One-shot**: `timer.timeout.connect(callback, CONNECT_ONE_SHOT)`

**Disconnecting**: `source.signal_name.disconnect(callable)` -- critical for avoiding memory leaks when nodes are freed.

### Groups: Tag-Based Node Queries

Groups are a lightweight tagging system. Any node can belong to any number of groups. You can then query all nodes in a group.

```gdscript
# Adding to a group
add_to_group("enemies")

# Querying (from anywhere with access to the tree)
var all_enemies: Array[Node] = get_tree().get_nodes_in_group("enemies")

# Calling a method on all group members
get_tree().call_group("enemies", "take_damage", 10)
```

Groups are useful for:

- Broadcasting events to all entities of a type
- Finding nodes without hard-coded paths
- Implementing "affect all enemies" abilities
- Pausing/unpausing subsets of nodes

### Process Functions: The Game Loop

Every node can override these callbacks:

| Function | When Called | Use For |
|----------|-----------|---------|
| `_ready()` | Once, when node and all children enter tree | Initialization, caching references |
| `_process(delta)` | Every frame (~60fps) | Visual updates, input response, animation |
| `_physics_process(delta)` | Fixed timestep (default 60Hz) | Physics, movement, collision logic |
| `_input(event)` | Every input event (consumed by first handler) | Global input (pause, screenshot) |
| `_unhandled_input(event)` | Input not consumed by `_input` or UI | Gameplay input (movement, actions) |
| `_enter_tree()` | When added to scene tree | Early setup before children |
| `_exit_tree()` | When removed from scene tree | Cleanup |

**Critical distinction**: `_process(delta)` runs at variable framerate -- always multiply by `delta` for frame-rate independence. `_physics_process(delta)` runs at fixed timestep -- `delta` is constant but still use it for clarity and correctness.

### Inheritance vs. Composition in Godot

Godot supports both, and the community consensus is to **use both strategically**:

**Inheritance** (via scene inheritance and script `extends`):

- Good for: IS-A relationships (Enemy extends Character)
- Scene inheritance: `Scene > New Inherited Scene` creates a derived scene
- Script inheritance: `extends "res://base_enemy.gd"` or `extends BaseEnemy`
- Changing the base scene/script updates all inherited versions

**Composition** (via child nodes as components):

- Good for: HAS-A relationships (Player has HealthComponent, has HitboxComponent)
- Components are standalone scenes added as children
- More flexible -- mix and match behaviors without deep class hierarchies
- Better for avoiding the "diamond problem" in complex hierarchies

**Practical guideline**: Use inheritance for shared structure (all enemies have the same node tree), use composition for shared behavior (health, damage, AI modules).

---

## GDScript

### Syntax Overview

GDScript is Python-like in appearance but is its own language, compiled to bytecode and tightly integrated with the Godot engine. Key differences from Python:

- **Indentation-based** blocks (like Python)
- **No imports** -- scripts are identified by file path or `class_name`
- **First-class signals and exports** -- language-level features, not library
- **No list comprehensions** -- use loops or `Array.map()`/`Array.filter()`
- **Match** instead of Python's `match/case` (similar but different semantics)
- **Built-in vector math** -- `Vector2`, `Vector3`, `Color`, `Transform2D` are primitives

### Type Hints and Static Typing

GDScript supports opt-in static typing. Using types provides:

1. **Compile-time error detection** -- catches bugs before running
2. **Better autocomplete** in the editor
3. **Performance gains** -- typed code uses optimized opcodes

```gdscript
# Untyped (dynamic)
var speed = 200
var name = "Player"

# Typed (static)
var speed: float = 200.0
var player_name: String = "Player"

# Type inference
var direction := Vector2.ZERO  # inferred as Vector2

# Function signatures
func take_damage(amount: int) -> void:
    health -= amount

# Return types
func get_health() -> int:
    return health

# Typed arrays and dictionaries
var scores: Array[int] = [10, 20, 30]
var inventory: Dictionary[String, int] = {"sword": 1, "potion": 5}

# Nullable types
var target: Node2D = null  # explicit null assignment

# Casting
var sprite: Sprite2D = get_node("Sprite") as Sprite2D
if sprite:  # null check -- cast returns null if wrong type
    sprite.visible = false
```

**Recommendation**: Enable static typing project-wide via `Project > Project Settings > Debug > GDScript > Untyped Declaration` set to "Warning" or "Error". Also enable `Text Editor > Completion > Add Type Hints`.

### Exports (@export) for Inspector Editing

The `@export` annotation exposes variables to the editor's Inspector panel:

```gdscript
# Basic exports
@export var speed: float = 200.0
@export var max_health: int = 100
@export var player_name: String = "Hero"

# Range with slider
@export_range(0.0, 1.0, 0.1) var friction: float = 0.5
@export_range(1, 100) var level: int = 1

# Enums (creates dropdown)
@export_enum("Sword", "Bow", "Staff") var weapon: String
@export var direction: Direction  # uses enum type

# Resources (drag-and-drop in Inspector)
@export var item_data: ItemResource
@export var attack_scene: PackedScene

# File/directory paths
@export_file("*.png") var texture_path: String
@export_dir var save_directory: String

# Multiline text
@export_multiline var description: String

# Node path (pick from scene tree)
@export var target_path: NodePath

# Grouping in Inspector
@export_group("Movement")
@export var walk_speed: float = 100.0
@export var run_speed: float = 250.0

@export_subgroup("Jump")
@export var jump_height: float = 300.0
@export var gravity_scale: float = 1.0

# Flags (bitfield)
@export_flags("Fire", "Ice", "Lightning") var resistances: int

# Color without alpha
@export_color_no_alpha var tint: Color
```

### Enums, Signals, and Inner Classes

```gdscript
# Enums
enum State { IDLE, RUNNING, JUMPING, FALLING, ATTACKING }
enum Direction { UP, DOWN, LEFT, RIGHT }

var current_state: State = State.IDLE

# Custom signals with parameters
signal damage_taken(amount: int, source: Node)
signal died
signal item_collected(item_name: String, quantity: int)

# Inner classes
class HitData:
    var damage: int
    var knockback: Vector2
    var element: String

    func _init(dmg: int, kb: Vector2, elem: String = "physical") -> void:
        damage = dmg
        knockback = kb
        element = elem
```

### Coroutines (await)

`await` pauses function execution until a signal fires or another coroutine completes. Any function containing `await` becomes a coroutine.

```gdscript
# Wait for a timer
func flash_damage() -> void:
    modulate = Color.RED
    await get_tree().create_timer(0.2).timeout
    modulate = Color.WHITE

# Wait for an animation
func play_death_animation() -> void:
    animation_player.play("death")
    await animation_player.animation_finished
    queue_free()

# Wait for a custom signal
func wait_for_player_input() -> void:
    var chosen_action: String = await action_selected  # custom signal
    execute_action(chosen_action)

# Chaining coroutines
func level_transition() -> void:
    await fade_out()       # another coroutine
    load_next_level()
    await fade_in()        # another coroutine

# Gotcha: the calling function must also await if it needs the result
func caller() -> void:
    await flash_damage()  # if you don't await, caller continues immediately
    print("flash complete")
```

### Tool Scripts (@tool)

`@tool` makes a script run inside the editor (not just at runtime). Place it at the very top of the file.

```gdscript
@tool
extends Sprite2D

@export var radius: float = 50.0:
    set(value):
        radius = value
        queue_redraw()  # trigger _draw in editor

func _draw() -> void:
    draw_circle(Vector2.ZERO, radius, Color.RED)
```

Use cases: custom gizmos, procedural level generation preview, data validation in Inspector. **Caution**: `@tool` scripts run real code in the editor -- guard gameplay logic with `if Engine.is_editor_hint(): return`.

### Common Patterns and Idioms

```gdscript
# Null-safe node access with @onready
@onready var sprite: Sprite2D = $Sprite2D
@onready var anim: AnimationPlayer = $AnimationPlayer
@onready var collision: CollisionShape2D = $CollisionShape2D

# $ is shorthand for get_node()
# $Sprite2D == get_node("Sprite2D")
# %UniqueNode == get_node("%UniqueNode")  # scene-unique name

# Clamping values
health = clamp(health - damage, 0, max_health)
position.x = clamp(position.x, 0, screen_width)

# Ternary-style
var direction: float = -1.0 if Input.is_action_pressed("move_left") else 1.0

# Match (switch) statement
match current_state:
    State.IDLE:
        play_idle_animation()
    State.RUNNING:
        apply_movement()
    State.JUMPING, State.FALLING:
        apply_gravity()

# Iterating with index
for i in range(inventory.size()):
    print(i, ": ", inventory[i])

# Dictionary iteration
for key in stats:
    print(key, " = ", stats[key])

# Preloading vs loading resources
const BulletScene: PackedScene = preload("res://scenes/bullet.tscn")  # at parse time
var level_scene: PackedScene = load("res://scenes/level_2.tscn")      # at runtime

# Deferred calls (run after current frame's processing)
call_deferred("setup_level")
set_deferred("monitoring", true)

# String formatting
var msg: String = "Player %s took %d damage" % [player_name, amount]
```

---

## Project Structure

### Recommended Directory Layout

```
project_root/
  +-- project.godot              # Project settings (DO NOT edit manually unless you know the format)
  +-- .godot/                    # Cache -- NEVER commit to VCS
  +-- .gitignore                 # Auto-generated by Godot 4.1+
  +-- .gitattributes             # LF line endings enforcement
  +--
  +-- scenes/                    # All scene files
  |     +-- player/
  |     |     +-- player.tscn
  |     |     +-- player.gd
  |     |     +-- player_sprite.png
  |     +-- enemies/
  |     |     +-- base_enemy.tscn
  |     |     +-- base_enemy.gd
  |     |     +-- slime/
  |     |           +-- slime.tscn
  |     |           +-- slime.gd
  |     +-- ui/
  |     |     +-- hud.tscn
  |     |     +-- pause_menu.tscn
  |     +-- levels/
  |           +-- level_01.tscn
  |           +-- level_02.tscn
  +--
  +-- scripts/                   # Global/shared scripts
  |     +-- autoloads/
  |     |     +-- game_manager.gd
  |     |     +-- audio_manager.gd
  |     |     +-- events.gd       # Signal bus
  |     +-- resources/
  |     |     +-- item_data.gd    # Custom Resource class
  |     |     +-- enemy_stats.gd
  |     +-- components/
  |           +-- health_component.gd
  |           +-- hitbox_component.gd
  +--
  +-- assets/                    # Raw art/audio/fonts
  |     +-- sprites/
  |     +-- audio/
  |     |     +-- music/
  |     |     +-- sfx/
  |     +-- fonts/
  |     +-- shaders/
  +--
  +-- data/                      # Game data resources
  |     +-- items/
  |     |     +-- sword.tres
  |     |     +-- potion.tres
  |     +-- enemy_stats/
  |           +-- slime_stats.tres
  +--
  +-- addons/                    # Third-party plugins
        +-- gut/
        +-- dialogue_manager/
```

**Key conventions:**

- **snake_case** for all file and folder names (exception: C# uses PascalCase)
- **PascalCase** for node names in scenes (matches built-in convention)
- Keep assets close to the scenes that use them when possible
- For larger projects, group by feature/entity rather than by file type
- Prefer `.tres` (text) over `.res` (binary) for version control friendliness

### Autoloads (Singletons)

Autoloads are scripts/scenes loaded automatically at game start, accessible globally by name. Set them in `Project > Project Settings > Autoload`.

**When to use autoloads:**

- Game state that persists across scenes (score, inventory, settings)
- Global systems (audio manager, input remapping, save/load)
- Event bus (signal hub for cross-scene communication)
- Scene transition manager

**When to avoid autoloads:**

- Per-scene data (use the scene's own script)
- Data that could be a Resource instead
- Anything that creates tight coupling between unrelated systems

```gdscript
# scripts/autoloads/game_manager.gd
extends Node

var score: int = 0
var current_level: int = 1

func reset() -> void:
    score = 0
    current_level = 1

# Access from anywhere:
# GameManager.score += 100
```

### Resource Files (.tres, .res)

Resources are Godot's data containers -- serializable objects that can be saved/loaded from disk.

```gdscript
# scripts/resources/item_data.gd
class_name ItemData
extends Resource

@export var name: String
@export var description: String
@export var icon: Texture2D
@export var value: int
@export var stackable: bool = true
@export var max_stack: int = 99

# data/items/health_potion.tres is an instance of this class
# created via: right-click in FileSystem > New Resource > ItemData
```

- `.tres`: Text format, version-control friendly, human-readable
- `.res`: Binary format, faster load, smaller size -- use for large numerical data (meshes, etc.)
- Resources are **reference-counted** -- shared instances point to the same data
- `res://` paths are read-only at runtime; use `user://` for player-writable data

### .gitignore for Godot Projects

Standard Godot 4.1+ `.gitignore` (auto-generated, but verify):

```gitignore
# Godot 4+ specific ignores
.godot/

# Godot-specific ignores
*.translation

# Exported games
*.tmp

# Export settings (credentials separated in 4.1+)
export_credentials.cfg

# Mono/.NET specific
.mono/
data_*/
mono_crash.*.json
```

If using Git LFS for binary assets:

```gitattributes
# .gitattributes for Godot with LFS
*.png filter=lfs diff=lfs merge=lfs -text
*.jpg filter=lfs diff=lfs merge=lfs -text
*.wav filter=lfs diff=lfs merge=lfs -text
*.ogg filter=lfs diff=lfs merge=lfs -text
*.mp3 filter=lfs diff=lfs merge=lfs -text
*.glb filter=lfs diff=lfs merge=lfs -text
*.gltf filter=lfs diff=lfs merge=lfs -text
```

---

## 2D Game Development

### TileMap and TileSet (v2 in Godot 4)

Godot 4 completely overhauled the TileMap system. Key changes from v1:

- `TileMap` node is replaced by `TileMapLayer` (one node per layer)
- `TileSet` is now a resource with physics layers, terrain sets, and custom data layers
- Painting is done in the TileMap bottom panel with various tools

**Setup workflow:**

1. Create a `TileMapLayer` node
2. Create a new `TileSet` resource in its Inspector
3. Open TileSet tab at bottom > add a TileSetAtlasSource (your spritesheet)
4. Configure tile size (e.g., 16x16)
5. Set up Physics Layers (for collision), Terrain Sets (for auto-tiling), Custom Data Layers
6. Paint collision shapes on individual tiles
7. Switch to TileMap tab to paint tiles in the level

```gdscript
# Accessing tilemap data in code
@onready var tilemap: TileMapLayer = $TileMapLayer

func _ready() -> void:
    # Get tile at cell coordinates
    var tile_data: TileData = tilemap.get_cell_tile_data(Vector2i(5, 3))

    # Set a cell programmatically
    tilemap.set_cell(Vector2i(10, 5), 0, Vector2i(1, 0))  # source_id, atlas_coords

    # Convert between world and cell coordinates
    var cell: Vector2i = tilemap.local_to_map(global_position)
    var world_pos: Vector2 = tilemap.map_to_local(cell)
```

### CharacterBody2D Movement Patterns

**Platformer movement:**

```gdscript
extends CharacterBody2D

@export var speed: float = 300.0
@export var jump_velocity: float = -400.0
@export var gravity: float = 980.0

func _physics_process(delta: float) -> void:
    # Apply gravity
    if not is_on_floor():
        velocity.y += gravity * delta

    # Jump
    if Input.is_action_just_pressed("jump") and is_on_floor():
        velocity.y = jump_velocity

    # Horizontal movement
    var direction: float = Input.get_axis("move_left", "move_right")
    if direction:
        velocity.x = direction * speed
    else:
        velocity.x = move_toward(velocity.x, 0, speed)

    move_and_slide()
```

**Top-down movement:**

```gdscript
extends CharacterBody2D

@export var speed: float = 200.0

func _physics_process(_delta: float) -> void:
    var input_direction: Vector2 = Input.get_vector(
        "move_left", "move_right", "move_up", "move_down"
    )
    velocity = input_direction.normalized() * speed
    move_and_slide()
```

**Top-down with acceleration/friction:**

```gdscript
extends CharacterBody2D

@export var max_speed: float = 200.0
@export var acceleration: float = 1200.0
@export var friction: float = 1000.0

func _physics_process(delta: float) -> void:
    var input_direction: Vector2 = Input.get_vector(
        "move_left", "move_right", "move_up", "move_down"
    )

    if input_direction != Vector2.ZERO:
        velocity = velocity.move_toward(
            input_direction.normalized() * max_speed,
            acceleration * delta
        )
    else:
        velocity = velocity.move_toward(Vector2.ZERO, friction * delta)

    move_and_slide()
```

### Area2D for Triggers and Pickups

```gdscript
# Pickup item (Area2D with CollisionShape2D child)
extends Area2D

@export var item_name: String = "Coin"
@export var value: int = 1

func _ready() -> void:
    body_entered.connect(_on_body_entered)

func _on_body_entered(body: Node2D) -> void:
    if body.is_in_group("player"):
        Events.item_collected.emit(item_name, value)
        queue_free()
```

```gdscript
# Damage zone
extends Area2D

@export var damage: int = 10
@export var knockback_force: float = 200.0

func _on_body_entered(body: Node2D) -> void:
    if body.has_method("take_damage"):
        var knockback_dir: Vector2 = (body.global_position - global_position).normalized()
        body.take_damage(damage, knockback_dir * knockback_force)
```

### Camera2D Follow, Limits, Smoothing

```gdscript
# Attach as child of Player, or set up programmatically
extends Camera2D

func _ready() -> void:
    # Smoothing
    position_smoothing_enabled = true
    position_smoothing_speed = 5.0

    # Camera limits (prevent showing outside the level)
    limit_left = 0
    limit_top = 0
    limit_right = 1920   # level width in pixels
    limit_bottom = 1080  # level height in pixels
    limit_smoothed = true

    # Drag margins (how far player can move before camera follows)
    drag_horizontal_enabled = true
    drag_vertical_enabled = true
    drag_left_margin = 0.2
    drag_right_margin = 0.2

    make_current()  # activate this camera
```

### Sprite Animation

**AnimatedSprite2D** (simpler, frame-based):

1. Add AnimatedSprite2D node
2. Create SpriteFrames resource
3. Add animations ("idle", "run", "jump")
4. Add frames to each animation, set FPS

```gdscript
@onready var animated_sprite: AnimatedSprite2D = $AnimatedSprite2D

func update_animation() -> void:
    if velocity.x != 0:
        animated_sprite.play("run")
        animated_sprite.flip_h = velocity.x < 0
    else:
        animated_sprite.play("idle")
```

**AnimationPlayer** (more powerful, keyframe-based):

- Can animate any property on any node (position, scale, modulate, shader params)
- Supports animation blending, transitions, call tracks (call functions at specific frames)
- Use for complex sequences: attack combos, cutscenes, UI transitions

### Parallax Backgrounds

Godot 4 provides `Parallax2D` (newer, simpler) and legacy `ParallaxBackground`/`ParallaxLayer`:

```
# Scene structure for parallax
ParallaxBackground
  +-- ParallaxLayer (sky -- motion_scale: 0.1, 0.1)
  |     +-- Sprite2D
  +-- ParallaxLayer (mountains -- motion_scale: 0.3, 0.3)
  |     +-- Sprite2D
  +-- ParallaxLayer (trees -- motion_scale: 0.6, 0.6)
        +-- Sprite2D
```

Lower `motion_scale` = further away (moves less). Set `motion_mirroring` for infinite scrolling.

### Collision Layers and Masks

**Layer**: What this object IS (its identity).
**Mask**: What this object DETECTS (what it collides with).

Collision happens when A's mask includes B's layer OR B's mask includes A's layer.

**Recommended layer assignment strategy:**

| Layer | Name | Used By |
|-------|------|---------|
| 1 | World | Walls, floors, platforms |
| 2 | Player | Player character |
| 3 | Enemies | Enemy characters |
| 4 | PlayerProjectiles | Bullets fired by player |
| 5 | EnemyProjectiles | Bullets fired by enemies |
| 6 | Pickups | Coins, health, items |
| 7 | Triggers | Door triggers, checkpoints |
| 8 | Hazards | Spikes, lava |

Name layers in `Project > Project Settings > 2D Physics` (or 3D Physics).

```gdscript
# Setting layers/masks in code
collision_layer = 1 << 1  # Layer 2 (Player)
collision_mask = (1 << 0) | (1 << 2) | (1 << 7)  # Layers 1, 3, 8

# Or use the helper methods
set_collision_layer_value(2, true)   # Enable layer 2
set_collision_mask_value(1, true)    # Detect layer 1
set_collision_mask_value(3, true)    # Detect layer 3
```

---

## Physics

### Body Types: When to Use Each

| Type | Use Case | Behavior |
|------|----------|----------|
| `StaticBody2D` | Walls, floors, platforms | Never moves. Other bodies collide with it. |
| `CharacterBody2D` | Player, enemies (manual control) | You control movement via code. `move_and_slide()`. |
| `RigidBody2D` | Crates, balls, ragdolls | Physics engine controls movement (gravity, forces, impulses). |
| `AnimatableBody2D` | Moving platforms, elevators | Like StaticBody2D but can be moved via code/animation. |
| `Area2D` | Triggers, pickups, damage zones | Detects overlaps but doesn't collide physically. |

### move_and_slide() vs move_and_collide()

**`move_and_slide()`:**

- Takes no arguments -- reads `velocity` property directly
- Automatically applies delta time
- Slides along surfaces on collision
- Updates `is_on_floor()`, `is_on_wall()`, `is_on_ceiling()` state
- Handles slopes with `floor_max_angle`
- Best for: character controllers (players, NPCs)

**`move_and_collide(motion: Vector2)`:**

- Takes a motion vector (must multiply by delta yourself)
- Returns a `KinematicCollision2D` on collision (or null)
- Does NOT slide -- stops at collision point
- Best for: projectiles, custom physics, when you need collision info

```gdscript
# move_and_collide example (bullet)
func _physics_process(delta: float) -> void:
    var collision: KinematicCollision2D = move_and_collide(velocity * delta)
    if collision:
        var collider: Object = collision.get_collider()
        if collider.has_method("take_damage"):
            collider.take_damage(damage)
        queue_free()
```

### Collision Shapes and Performance

- **CircleShape2D**: Fastest. Use for anything roughly circular.
- **RectangleShape2D**: Very fast. Use for boxes, platforms.
- **CapsuleShape2D**: Fast. Great for characters (handles slopes well).
- **ConvexPolygonShape2D**: Moderate. For irregular convex shapes.
- **ConcavePolygonShape2D**: Slowest. Only use for static bodies (level geometry). Cannot be used with RigidBody2D.

**Performance tips:**

- Use the simplest shape that works
- Avoid ConcavePolygon on moving bodies
- Multiple simple shapes > one complex shape
- Disable collision shapes on inactive objects (`$CollisionShape2D.set_deferred("disabled", true)`)

### Raycasting

**Node-based (RayCast2D):**

```gdscript
@onready var ray: RayCast2D = $RayCast2D

func _physics_process(_delta: float) -> void:
    if ray.is_colliding():
        var collider: Object = ray.get_collider()
        var collision_point: Vector2 = ray.get_collision_point()
        var collision_normal: Vector2 = ray.get_collision_normal()
```

**Code-based (PhysicsDirectSpaceState2D):**

```gdscript
func cast_ray(from: Vector2, to: Vector2) -> Dictionary:
    var space_state: PhysicsDirectSpaceState2D = get_world_2d().direct_space_state
    var query := PhysicsRayQueryParameters2D.create(from, to)
    query.collision_mask = 0b0001  # only check layer 1
    query.exclude = [self]         # don't hit ourselves

    var result: Dictionary = space_state.intersect_ray(query)
    # result is empty dict if no hit
    # Otherwise: {position, normal, collider, collider_id, rid, shape, face_index}
    return result
```

**Important**: Code-based raycasts must run in `_physics_process()` -- the physics space may be locked during `_process()` or `_input()`.

### Physics Layers Strategy

Separate collision layers for different interaction types:

```
Player (layer 2) masks: World(1), Enemies(3), Hazards(8), Pickups(6)
Enemy  (layer 3) masks: World(1), Player(2)
PlayerBullet (layer 4) masks: World(1), Enemies(3)
EnemyBullet  (layer 5) masks: World(1), Player(2)
Pickup (layer 6) masks: Player(2)
```

This means enemies don't collide with each other, player bullets don't hit the player, and pickups only interact with the player.

---

## UI System

### Control Node Hierarchy

All UI elements inherit from `Control`:

```
Control (base)
  +-- Label, RichTextLabel (text display)
  +-- Button, LinkButton, CheckButton, OptionButton (clickable)
  +-- TextEdit, LineEdit, SpinBox (input)
  +-- TextureRect, ColorRect, Panel (visual containers)
  +-- ProgressBar, HSlider, VSlider (value display/input)
  +-- Container (layout managers)
        +-- HBoxContainer (horizontal)
        +-- VBoxContainer (vertical)
        +-- GridContainer
        +-- MarginContainer
        +-- CenterContainer
        +-- PanelContainer (visual + layout)
        +-- ScrollContainer
        +-- TabContainer
        +-- HSplitContainer, VSplitContainer
```

### Anchors, Margins, and Containers

**Anchors** define how a Control positions itself relative to its parent:

- Each edge (left, top, right, bottom) has an anchor value 0.0 to 1.0
- 0.0 = parent's left/top edge, 1.0 = parent's right/bottom edge
- **Presets** (top toolbar): Full Rect, Center, Top-Left, etc.

**Offsets** (formerly "margins" in Godot 3): Pixel adjustments from the anchor position.

**Containers** override children's positioning:

```gdscript
# VBoxContainer example -- children stack vertically
# HBoxContainer -- children stack horizontally
# GridContainer -- children fill grid (set Columns property)

# Container sizing:
#   size_flags_horizontal = SIZE_EXPAND_FILL  # expand to fill space
#   size_flags_vertical = SIZE_SHRINK_CENTER  # shrink and center
#   size_flags_stretch_ratio = 2.0            # take 2x space
```

**Layout recipe** for a typical game HUD:

```
CanvasLayer (renders on top of game)
  +-- MarginContainer (edge padding)
        +-- VBoxContainer
              +-- HBoxContainer (top bar)
              |     +-- TextureRect (heart icon)
              |     +-- ProgressBar (health bar)
              |     +-- Label (score)
              +-- Control (spacer, expand fill)
              +-- HBoxContainer (bottom bar)
                    +-- TextureRect (item icon)
                    +-- Label (item count)
```

### Theme System

Themes provide centralized styling for all UI elements:

1. Create a Theme resource (`New Resource > Theme`)
2. Add type variations (Button, Label, Panel, etc.)
3. Set colors, fonts, font sizes, styleboxes, icons
4. Assign to any Control node -- applies to all children

```gdscript
# Applying theme in code
var theme := Theme.new()

# StyleBox for panels
var style := StyleBoxFlat.new()
style.bg_color = Color(0.1, 0.1, 0.15, 0.9)
style.corner_radius_top_left = 8
style.corner_radius_top_right = 8
style.content_margin_left = 16
style.content_margin_top = 16
theme.set_stylebox("panel", "Panel", style)

# Font size
theme.set_font_size("font_size", "Label", 24)

# Apply to a root control -- cascades to children
$UI.theme = theme
```

**Theme overrides**: Individual nodes can override specific theme properties without creating a whole new theme. Useful for one-off styling.

### Focus and Keyboard Navigation

```gdscript
# Set focus neighbors for keyboard/gamepad navigation
button_a.focus_neighbor_right = button_b.get_path()
button_b.focus_neighbor_left = button_a.get_path()

# Grab focus programmatically
button_a.grab_focus()

# Focus mode
button.focus_mode = Control.FOCUS_ALL  # mouse + keyboard
button.focus_mode = Control.FOCUS_CLICK  # mouse only
button.focus_mode = Control.FOCUS_NONE   # not focusable
```

### Responsive Layouts

```gdscript
# React to window resize
func _ready() -> void:
    get_tree().root.size_changed.connect(_on_viewport_resized)

func _on_viewport_resized() -> void:
    var viewport_size: Vector2 = get_viewport_rect().size
    # Adjust layout based on viewport_size
```

**Project Settings for scaling:**

- `Display > Window > Stretch > Mode = canvas_items` (scale with window)
- `Display > Window > Stretch > Aspect = keep` (maintain ratio, add bars)

---

## Common Patterns

### State Machine (Enum-Based)

Simplest approach -- good for entities with few states:

```gdscript
extends CharacterBody2D

enum State { IDLE, RUN, JUMP, FALL, ATTACK, HURT }

var current_state: State = State.IDLE

func _physics_process(delta: float) -> void:
    match current_state:
        State.IDLE:
            _state_idle(delta)
        State.RUN:
            _state_run(delta)
        State.JUMP:
            _state_jump(delta)
        State.FALL:
            _state_fall(delta)
        State.ATTACK:
            _state_attack(delta)
        State.HURT:
            _state_hurt(delta)

func change_state(new_state: State) -> void:
    if new_state == current_state:
        return
    # Exit current state
    match current_state:
        State.ATTACK:
            hitbox.set_deferred("monitoring", false)
    # Enter new state
    current_state = new_state
    match new_state:
        State.IDLE:
            animated_sprite.play("idle")
        State.RUN:
            animated_sprite.play("run")
        State.ATTACK:
            animated_sprite.play("attack")
            hitbox.set_deferred("monitoring", true)
```

### State Machine (Class-Based)

More scalable -- each state is its own Node script:

```gdscript
# state_machine.gd
class_name StateMachine
extends Node

@export var initial_state: State
var current_state: State

func _ready() -> void:
    for child in get_children():
        if child is State:
            child.state_machine = self
    current_state = initial_state
    current_state.enter()

func _process(delta: float) -> void:
    current_state.update(delta)

func _physics_process(delta: float) -> void:
    current_state.physics_update(delta)

func _unhandled_input(event: InputEvent) -> void:
    current_state.handle_input(event)

func transition_to(target_state_name: String) -> void:
    var target_state: State = get_node(target_state_name)
    if target_state == null:
        push_warning("State '%s' not found" % target_state_name)
        return
    current_state.exit()
    current_state = target_state
    current_state.enter()
```

```gdscript
# state.gd (base class)
class_name State
extends Node

var state_machine: StateMachine

func enter() -> void:
    pass

func exit() -> void:
    pass

func update(_delta: float) -> void:
    pass

func physics_update(_delta: float) -> void:
    pass

func handle_input(_event: InputEvent) -> void:
    pass
```

```gdscript
# idle_state.gd
extends State

func enter() -> void:
    owner.animated_sprite.play("idle")

func physics_update(_delta: float) -> void:
    if owner.velocity.x != 0:
        state_machine.transition_to("Run")
    if Input.is_action_just_pressed("jump") and owner.is_on_floor():
        state_machine.transition_to("Jump")
```

**Scene structure:**

```
Player (CharacterBody2D)
  +-- StateMachine (state_machine.gd)
  |     +-- Idle (idle_state.gd)
  |     +-- Run (run_state.gd)
  |     +-- Jump (jump_state.gd)
  |     +-- Fall (fall_state.gd)
  +-- Sprite2D
  +-- CollisionShape2D
```

### Object Pooling

Avoid repeated instantiate/queue_free for frequently created objects (bullets, particles):

```gdscript
# pool_manager.gd (Autoload)
extends Node

var pools: Dictionary[String, Array] = {}

func get_object(scene_path: String, parent: Node) -> Node:
    if scene_path not in pools:
        pools[scene_path] = []

    for obj: Node in pools[scene_path]:
        if not obj.visible:
            obj.visible = true
            obj.set_process(true)
            obj.set_physics_process(true)
            return obj

    # No available object -- create new one
    var scene: PackedScene = load(scene_path)
    var obj: Node = scene.instantiate()
    parent.add_child(obj)
    pools[scene_path].append(obj)
    return obj

func release_object(obj: Node) -> void:
    obj.visible = false
    obj.set_process(false)
    obj.set_physics_process(false)
```

### Event Bus (Autoload with Signals)

Centralized signal hub for cross-system communication:

```gdscript
# events.gd (Autoload named "Events")
extends Node

# Player events
signal player_damaged(amount: int)
signal player_healed(amount: int)
signal player_died

# Game flow
signal level_completed(level_index: int)
signal game_over
signal game_paused(is_paused: bool)

# Economy
signal item_collected(item_name: String, quantity: int)
signal currency_changed(new_amount: int)

# UI
signal show_dialogue(text: String, speaker: String)
signal notification(message: String)
```

```gdscript
# Emitting from player.gd
Events.player_damaged.emit(damage_amount)

# Connecting from hud.gd
func _ready() -> void:
    Events.player_damaged.connect(_on_player_damaged)
    Events.currency_changed.connect(_on_currency_changed)

func _on_player_damaged(amount: int) -> void:
    _flash_damage_indicator()
    _update_health_bar()
```

### Component Pattern (Using Child Nodes)

```gdscript
# health_component.gd
class_name HealthComponent
extends Node

signal health_changed(current: int, maximum: int)
signal died

@export var max_health: int = 100
var current_health: int

func _ready() -> void:
    current_health = max_health

func take_damage(amount: int) -> void:
    current_health = max(current_health - amount, 0)
    health_changed.emit(current_health, max_health)
    if current_health <= 0:
        died.emit()

func heal(amount: int) -> void:
    current_health = min(current_health + amount, max_health)
    health_changed.emit(current_health, max_health)
```

```gdscript
# hitbox_component.gd
class_name HitboxComponent
extends Area2D

@export var damage: int = 10

# Attach to an enemy. When player's hurtbox overlaps, deal damage.
```

**Usage**: Drag HealthComponent scene as child of Player, Enemy, Destructible, etc. Each entity gets health behavior without inheritance.

### Factory Pattern for Spawning

```gdscript
# enemy_spawner.gd
extends Node2D

@export var enemy_scenes: Array[PackedScene] = []
@export var spawn_interval: float = 3.0
@export var max_enemies: int = 10

var active_enemies: int = 0

func _ready() -> void:
    var timer := Timer.new()
    timer.wait_time = spawn_interval
    timer.timeout.connect(_spawn_enemy)
    add_child(timer)
    timer.start()

func _spawn_enemy() -> void:
    if active_enemies >= max_enemies:
        return
    var scene: PackedScene = enemy_scenes.pick_random()
    var enemy: Node2D = scene.instantiate()
    enemy.global_position = _get_random_spawn_point()
    enemy.tree_exited.connect(func(): active_enemies -= 1)
    get_parent().add_child(enemy)
    active_enemies += 1

func _get_random_spawn_point() -> Vector2:
    # Random position within a radius, or from predefined points
    return global_position + Vector2(randf_range(-200, 200), randf_range(-200, 200))
```

### Scene Transition Manager

```gdscript
# scene_manager.gd (Autoload)
extends CanvasLayer

@onready var animation_player: AnimationPlayer = $AnimationPlayer
# AnimationPlayer has "fade_in" and "fade_out" animations
# targeting a ColorRect that covers the screen

var is_transitioning: bool = false

func change_scene(target_scene: String) -> void:
    if is_transitioning:
        return
    is_transitioning = true

    animation_player.play("fade_out")
    await animation_player.animation_finished

    get_tree().change_scene_to_file(target_scene)

    animation_player.play("fade_in")
    await animation_player.animation_finished

    is_transitioning = false

# Usage: SceneManager.change_scene("res://scenes/levels/level_02.tscn")
```

### Save/Load System

```gdscript
# save_manager.gd (Autoload)
extends Node

const SAVE_PATH: String = "user://savegame.tres"

func save_game(game_data: GameSaveData) -> void:
    var result: Error = ResourceSaver.save(game_data, SAVE_PATH)
    if result != OK:
        push_error("Failed to save game: %s" % error_string(result))

func load_game() -> GameSaveData:
    if not ResourceLoader.exists(SAVE_PATH):
        return null
    return load(SAVE_PATH) as GameSaveData

func has_save() -> bool:
    return ResourceLoader.exists(SAVE_PATH)

func delete_save() -> void:
    if FileAccess.file_exists(SAVE_PATH):
        DirAccess.remove_absolute(SAVE_PATH)
```

```gdscript
# game_save_data.gd
class_name GameSaveData
extends Resource

@export var player_health: int
@export var player_position: Vector2
@export var current_level: String
@export var inventory: Array[String]
@export var playtime_seconds: float
@export var save_timestamp: String
```

**Security note**: `ResourceLoader.load()` can execute arbitrary code from `.tres` files. For untrusted data (user mods, network saves), use `FileAccess` with `store_var()`/`get_var()` and pass `false` for `allow_objects`.

---

## Networking

### MultiplayerPeer and ENet

Godot 4 provides a high-level multiplayer API built on top of ENet (reliable UDP):

```gdscript
# server.gd
extends Node

func host_game(port: int = 9999, max_clients: int = 4) -> void:
    var peer := ENetMultiplayerPeer.new()
    var error: Error = peer.create_server(port, max_clients)
    if error != OK:
        push_error("Failed to create server: %s" % error_string(error))
        return
    multiplayer.multiplayer_peer = peer
    multiplayer.peer_connected.connect(_on_peer_connected)
    multiplayer.peer_disconnected.connect(_on_peer_disconnected)

func _on_peer_connected(id: int) -> void:
    print("Player connected: %d" % id)

func _on_peer_disconnected(id: int) -> void:
    print("Player disconnected: %d" % id)
```

```gdscript
# client.gd
func join_game(address: String = "127.0.0.1", port: int = 9999) -> void:
    var peer := ENetMultiplayerPeer.new()
    var error: Error = peer.create_client(address, port)
    if error != OK:
        push_error("Failed to connect: %s" % error_string(error))
        return
    multiplayer.multiplayer_peer = peer
```

### RPCs (Remote Procedure Calls)

```gdscript
# Godot 4 RPC syntax uses annotations
@rpc("any_peer", "call_local", "reliable")
func take_damage(amount: int) -> void:
    health -= amount
    update_health_bar()

# RPC modes:
# "authority"  -- only the multiplayer authority can call (default)
# "any_peer"   -- any connected peer can call
#
# "call_local"  -- also executes on the caller
# "call_remote" -- only executes on remote peers (default)
#
# "reliable"     -- guaranteed delivery, ordered (TCP-like)
# "unreliable"   -- no guarantee (UDP-like, for position updates)
# "unreliable_ordered" -- unreliable but ordered

# Calling an RPC
take_damage.rpc(25)           # call on all peers
take_damage.rpc_id(1, 25)     # call on specific peer (1 = server)
```

### Authority and Synchronizers

**MultiplayerSpawner**: Automatically spawns scenes on all peers when added on the authority.

**MultiplayerSynchronizer**: Automatically replicates properties across peers.

```
Player (CharacterBody2D)
  +-- MultiplayerSynchronizer
  |     # Configured to sync: position, velocity, animation
  +-- Sprite2D
  +-- CollisionShape2D
```

```gdscript
# Set authority (who controls this player)
func _ready() -> void:
    # Each player controls their own character
    set_multiplayer_authority(multiplayer.get_unique_id())

func _physics_process(delta: float) -> void:
    if not is_multiplayer_authority():
        return  # only the authority processes input

    # Normal movement code...
    var direction: float = Input.get_axis("move_left", "move_right")
    velocity.x = direction * speed
    move_and_slide()
```

### Dedicated Server Mode

```gdscript
# Launch with --server flag or detect headless mode
func _ready() -> void:
    if OS.has_feature("dedicated_server") or DisplayServer.get_name() == "headless":
        host_game()
        # Don't create visual nodes, only game logic
```

---

## Shaders

### Shader Types in Godot 4

Godot uses a GLSL-like shading language with three shader types:

1. **Spatial** (3D materials)
2. **CanvasItem** (2D sprites, UI)
3. **Particles** (GPU particle behavior)

### Code Shaders

```glsl
// Simple flash white shader (for damage feedback)
shader_type canvas_item;

uniform float flash_amount: hint_range(0.0, 1.0) = 0.0;
uniform vec4 flash_color: source_color = vec4(1.0, 1.0, 1.0, 1.0);

void fragment() {
    vec4 tex_color = texture(TEXTURE, UV);
    COLOR = mix(tex_color, flash_color, flash_amount);
    COLOR.a = tex_color.a;  // preserve original alpha
}
```

```glsl
// Outline shader for 2D sprites
shader_type canvas_item;

uniform float outline_width: hint_range(0.0, 10.0) = 1.0;
uniform vec4 outline_color: source_color = vec4(0.0, 0.0, 0.0, 1.0);

void fragment() {
    vec4 col = texture(TEXTURE, UV);

    if (col.a < 0.1) {
        // Check neighboring pixels
        float a = texture(TEXTURE, UV + vec2(outline_width * TEXTURE_PIXEL_SIZE.x, 0)).a;
        a += texture(TEXTURE, UV + vec2(-outline_width * TEXTURE_PIXEL_SIZE.x, 0)).a;
        a += texture(TEXTURE, UV + vec2(0, outline_width * TEXTURE_PIXEL_SIZE.y)).a;
        a += texture(TEXTURE, UV + vec2(0, -outline_width * TEXTURE_PIXEL_SIZE.y)).a;
        if (a > 0.0) {
            col = outline_color;
        }
    }
    COLOR = col;
}
```

### Visual Shaders

Visual shaders provide a node-graph interface for creating shaders without writing code:

- Create a `VisualShader` resource and assign it as a material
- Add nodes: math operations, textures, color manipulation, UV distortion
- Connect nodes by dragging between ports
- Preview results in real-time
- Can be converted to code shaders for further editing

**Best for**: Artists and designers who want shader control without learning GLSL. Prototyping effects quickly.

### Applying Shaders

```gdscript
# Apply shader to a Sprite2D
var material := ShaderMaterial.new()
material.shader = preload("res://assets/shaders/flash.gdshader")
sprite.material = material

# Set shader uniform from GDScript
sprite.material.set_shader_parameter("flash_amount", 1.0)

# Animate shader parameter
func flash() -> void:
    var tween: Tween = create_tween()
    tween.tween_property(sprite.material, "shader_parameter/flash_amount", 0.0, 0.2)\
        .from(1.0)
```

---

## Export

### Supported Platforms

| Platform | Renderer | Notes |
|----------|----------|-------|
| **Windows** | Forward+, Mobile, Compatibility | Desktop default. Exports to .exe + .pck |
| **Linux** | Forward+, Mobile, Compatibility | x86_64 and ARM builds |
| **macOS** | Forward+, Mobile, Compatibility | Universal binary (Intel + Apple Silicon) |
| **Web (HTML5)** | Compatibility only (WebGL 2.0) | No C#. WASM-based. Needs HTTPS for SharedArrayBuffer |
| **Android** | Mobile, Compatibility | Requires Android SDK, JDK. AAB for Play Store |
| **iOS** | Mobile, Compatibility | Requires Mac + Xcode. Export generates Xcode project |
| **Consoles** | Via W4 Games middleware | Switch, PS5, Xbox Series. Requires devkit + license |

### Web Export Specifics

- Exports to HTML + WASM + JS + .pck
- **Compatibility renderer only** (no Forward+ or Mobile on web)
- C# projects **cannot** export to web in Godot 4
- Must be served over HTTPS for threading (SharedArrayBuffer)
- Audio requires user interaction to start (browser policy)
- File system uses IndexedDB for `user://` persistence
- Some features unavailable: OS.execute, some networking, clipboard

### Android Export Setup

1. Install Android SDK (API level 33+) and OpenJDK 17
2. In Editor Settings, set Android SDK path and JDK path
3. Create debug keystore (`keytool -genkey ...`)
4. Add Android export preset in Project > Export
5. Configure permissions, screen orientation, minimum API level
6. Export as APK (sideload) or AAB (Play Store)

### Console Export (W4 Games)

W4 Games provides official porting middleware:

- **Supported**: Nintendo Switch (1 & 2), PlayStation 5, Xbox Series X|S
- **Requires**: Platform devkit, developer license from platform holder
- **Supported Godot versions**: 4.3+ (varies by platform)
- **Includes**: Full engine features, platform achievements, cloud saves
- **Alternative**: RAWRLAB offers a free community Switch port for authorized developers

### Export Process

1. Download export templates for your Godot version (Editor > Manage Export Templates)
2. Create export preset (Project > Export > Add > select platform)
3. Configure platform-specific settings (icons, splash, permissions)
4. For release builds: set up code signing (Android, iOS, macOS)
5. Export (Project > Export > Export Project or Export PCK/ZIP)

---

## Common Mistakes

### Top Pitfalls for Beginners

1. **Heavy work in `_ready()`**: Don't do complex signal connections, scene instantiation, or child modification here. Use `call_deferred()` for operations that need the full tree to be ready.

2. **Not using `@onready`**: Calling `get_node()` before the node is in the tree crashes. Always use `@onready var sprite := $Sprite2D` instead of initializing at class level.

3. **Calling `get_node()` repeatedly**: Cache node references with `@onready` instead of calling `$Sprite2D` every frame in `_process()`.

4. **Polling instead of signals**: Don't check `if player.is_near_enemy` every frame. Use `Area2D.body_entered` signal instead.

5. **Mixing Node2D and Control**: Node2D children inside Control nodes (or vice versa) produce broken layout. Keep 2D game nodes and UI nodes in separate branches.

6. **Not using collision layers/masks**: Using `is_in_group()` checks inside collision callbacks is fragile. Use physics layers to filter what collides with what.

7. **Exporting everything**: `@export` makes variables editable in Inspector but adds noise. Only export values that designers actually need to tweak.

8. **Ignoring `delta`**: Multiplying by `delta` in `_process()` ensures frame-rate independence. Forgetting it makes movement speed tied to FPS.

9. **Not using constants**: Magic numbers scattered through code. Define `const GRAVITY: float = 980.0` at the top.

10. **One giant state machine**: Mixing movement states and combat states creates exponential combinations. Split into separate state machines (MovementSM + CombatSM).

### Signal Lifecycle Issues

- **Connecting to freed nodes**: If a node is `queue_free()`'d, connected signals become invalid. Either disconnect before freeing, or use `CONNECT_ONE_SHOT`, or check `is_instance_valid()`.
- **Connecting multiple times**: Calling `signal.connect(callback)` again without disconnecting first adds duplicate connections. The callback fires multiple times per emit.
- **Deferred connections**: Some signal handlers need `call_deferred()` to avoid modifying the scene tree during physics processing.

### Physics Quirks

- `move_and_slide()` must be called in `_physics_process()`, not `_process()`
- `is_on_floor()` is only valid AFTER calling `move_and_slide()`
- `RigidBody2D` should not be moved with `position =` directly -- use forces/impulses
- Collision shapes cannot be removed from a physics body during a physics callback -- use `set_deferred("disabled", true)`
- One-way collision platforms: Set `one_way_collision = true` on the CollisionShape2D

### Resource Loading Gotchas

- `preload()` runs at parse time -- file must exist. Use for always-needed resources.
- `load()` runs at runtime -- can cause frame hitches for large resources.
- `ResourceLoader.load_threaded_request()` for async loading (level transitions).
- Resources loaded with `load()` are cached -- second `load()` of same path returns same instance.
- Circular `preload()` dependencies cause errors. Use `load()` or dependency injection instead.

---

## Performance Optimization

### Profiling First

**Always profile before optimizing.** Use Godot's built-in tools:

- **Debugger > Profiler**: CPU time per function, per frame
- **Debugger > Monitors**: FPS, physics time, draw calls, node count, object count
- **Debugger > Video RAM**: Texture and mesh memory usage
- **Debugger > Network Profiler**: Bandwidth per RPC/sync

### GDScript Optimization

1. **Use typed GDScript**: Static types enable compiler optimizations. Fully-typed code runs measurably faster.

2. **Cache node references**: `@onready var sprite := $Sprite2D` instead of `$Sprite2D` every frame.

3. **Avoid `get_node()` in loops**: Store references, iterate over arrays.

4. **Use engine functions over GDScript**: `velocity.move_toward()` is native C++. Writing your own lerp in GDScript is slower.

5. **Reduce `_process` calls**: Set `set_process(false)` on nodes that don't need per-frame updates. Enable only when needed.

6. **Use `StringName` for comparisons**: `&"action_name"` is faster than string comparison.

### Rendering Optimization

1. **Reduce draw calls**: Use `CanvasGroup` to batch multiple sprites into one draw call.

2. **Viewport usage**: Each `SubViewport` is an additional render pass. Minimize them.

3. **Shader complexity**: Keep fragment shaders simple. Avoid texture lookups in loops.

4. **Culling**: Nodes outside the viewport are automatically culled in 2D, but their `_process()` still runs. Use `VisibleOnScreenNotifier2D` to disable processing when off-screen.

5. **Texture atlases**: Pack sprites into atlases to reduce texture swaps.

### Physics Optimization

1. **Simplify collision shapes**: Circle > Rectangle > Capsule > Polygon. Fewer vertices = faster.

2. **Disable unused physics**: Set `collision_layer = 0` and `collision_mask = 0` on non-colliding nodes.

3. **Reduce physics bodies**: Combine static collision shapes where possible.

4. **Physics tick rate**: Default is 60 Hz. For less precise games, reduce to 30 Hz in Project Settings.

5. **Area2D monitoring**: Set `monitoring = false` and `monitorable = false` when not needed.

### Scene and Memory

1. **Object pooling**: Reuse instances instead of instantiate/queue_free for bullets, particles, etc.

2. **Async loading**: Use `ResourceLoader.load_threaded_request()` for level transitions.

3. **Free unused resources**: `queue_free()` nodes you no longer need. Resources are ref-counted.

4. **Scene tree size**: 10,000+ nodes can become slow. Consider chunk-based loading for large worlds.

5. **Autoload count**: Each autoload is always in memory. Keep them minimal.

---

## Essential Addons

### Physics and Performance

| Addon | Purpose | URL |
|-------|---------|-----|
| **Godot Jolt** | Jolt physics engine drop-in replacement for 3D. Better performance and stability. | [github.com/godot-jolt/godot-jolt](https://github.com/godot-jolt/godot-jolt) |

### Dialogue and Narrative

| Addon | Purpose | URL |
|-------|---------|-----|
| **Dialogue Manager** | Branching dialogue editor with script-like syntax. Runtime integration. | [github.com/nathanhoad/godot_dialogue_manager](https://github.com/nathanhoad/godot_dialogue_manager) |

### Camera

| Addon | Purpose | URL |
|-------|---------|-----|
| **Phantom Camera** | Advanced camera behaviors (follow, track, zones). Inspired by Unity's Cinemachine. | [github.com/ramokz/phantom-camera](https://github.com/ramokz/phantom-camera) |

### Testing

| Addon | Purpose | URL |
|-------|---------|-----|
| **GUT** | GDScript unit testing framework. Write tests in GDScript for GDScript. v9.x for Godot 4. | [github.com/bitwes/Gut](https://github.com/bitwes/Gut) |

### Networking

| Addon | Purpose | URL |
|-------|---------|-----|
| **Netfox** | Client-side prediction, rollback, and multiplayer utilities. Actively maintained. | [github.com/foxssake/netfox](https://github.com/foxssake/netfox) |

### Terrain and Environment

| Addon | Purpose | URL |
|-------|---------|-----|
| **Terrain3D** | High-performance editable terrain (C++ GDExtension). Sculpt, paint, smooth. | [github.com/TokisanGames/Terrain3D](https://github.com/TokisanGames/Terrain3D) |
| **ProtonScatter** | Procedural prop scattering across terrain. Natural variation. | [github.com/HungryProton/scatter](https://github.com/HungryProton/scatter) |

### Code Quality

| Addon | Purpose | URL |
|-------|---------|-----|
| **GDScript Formatter (GDQuest)** | Fast Rust-based code formatter. Fixes spacing, indentation per style guide. | [github.com/GDQuest/GDScript-formatter](https://github.com/GDQuest/GDScript-formatter) |
| **GDScript Toolkit** | Parser + linter + formatter + cyclomatic complexity calculator. Python-based. | [github.com/Scony/godot-gdscript-toolkit](https://github.com/Scony/godot-gdscript-toolkit) |
| **gdLinter** | In-editor linting on save. | [godotengine.org/asset-library/asset/2520](https://godotengine.org/asset-library/asset/2520) |

### Utility

| Addon | Purpose | URL |
|-------|---------|-----|
| **Scene Manager** | Scene transitions with fade effects, loading screens. | [github.com/maktoobgar/scene_manager](https://github.com/maktoobgar/scene_manager) |

### Discovery

- **Godot Asset Library**: [godotengine.org/asset-library](https://godotengine.org/asset-library/asset) -- built into the editor
- **awesome-godot**: [github.com/godotengine/awesome-godot](https://github.com/godotengine/awesome-godot) -- curated list of plugins, tools, demos
- **itch.io collections**: Community-curated plugin lists

---

## Godot 3 vs Godot 4 Migration

### Major Architectural Changes

| Area | Godot 3 | Godot 4 |
|------|---------|---------|
| 3D node base | `Spatial` | `Node3D` |
| Kinematic body | `KinematicBody2D` | `CharacterBody2D` |
| TileMap | Single node, multiple layers | `TileMapLayer` per layer |
| Rendering | GLES2/GLES3 | Vulkan (Forward+), OpenGL (Compatibility) |
| GDScript | `yield` | `await` |
| GDScript | `export var` | `@export var` |
| GDScript | `onready var` | `@onready var` |
| GDScript | `tool` | `@tool` |
| Instancing | `instance()` | `instantiate()` |
| RPC | `master`, `puppet`, `remote` keywords | `@rpc()` annotation |

### GDScript Syntax Changes

```gdscript
# Godot 3                          # Godot 4
export var speed = 200              @export var speed: float = 200.0
onready var sprite = $Sprite        @onready var sprite: Sprite2D = $Sprite2D
tool                                @tool
yield(timer, "timeout")             await timer.timeout
connect("signal", obj, "method")    signal_name.connect(callable)
emit_signal("name", arg)            signal_name.emit(arg)
rand_range(0, 10)                   randf_range(0.0, 10.0)
deg2rad(90)                         deg_to_rad(90)
```

### Physics API Changes

```gdscript
# Godot 3
# move_and_slide(velocity, up_direction, stop_on_slope, max_slides, floor_max_angle)
velocity = move_and_slide(velocity, Vector2.UP)

# Godot 4
# All parameters are now properties on CharacterBody2D
velocity = Vector2(100, 0)  # set the built-in property
up_direction = Vector2.UP   # set as property
floor_max_angle = deg_to_rad(45)
move_and_slide()             # no arguments, reads properties
```

### Key Renames

| Godot 3 | Godot 4 |
|---------|---------|
| `RectangleShape2D.extents` | `RectangleShape2D.size` (full width/height, not half) |
| `BUTTON_LEFT` | `MOUSE_BUTTON_LEFT` |
| `Physics2DDirectSpaceState` | `PhysicsDirectSpaceState2D` |
| `VisualServer` | `RenderingServer` |
| `RigidBody2D.apply_impulse(offset, impulse)` | `RigidBody2D.apply_impulse(impulse, offset)` (args swapped) |
| `AnimatedSprite.playing` property | Removed. Use `play()`/`stop()` methods |

### Migration Path

1. **Back up your project** before attempting migration
2. Open Godot 3 project in Godot 4 -- automatic conversion runs
3. Check Output panel for conversion warnings
4. Fix remaining issues manually (the converter catches ~80% of changes)
5. `RectangleShape2D` size may be halved after conversion -- check all collision shapes
6. Test every scene -- some changes are behavioral, not just syntactic

### Rendering Backend Differences

| Backend | API | Best For |
|---------|-----|----------|
| **Forward+** | Vulkan | Desktop/console. Best visuals, most features |
| **Mobile** | Vulkan | Mobile devices, lower-end hardware |
| **Compatibility** | OpenGL 3.3 / WebGL 2.0 | Web, very old hardware, widest compatibility |

Choose rendering backend at project creation (can be changed later in Project Settings, but some features are renderer-specific).

---

## Sources

### Official Documentation
- [Godot Engine Official Docs (Stable)](https://docs.godotengine.org/en/stable/)
- [Scene Organization Best Practices](https://docs.godotengine.org/en/stable/tutorials/best_practices/scene_organization.html)
- [Project Organization](https://docs.godotengine.org/en/stable/tutorials/best_practices/project_organization.html)
- [Static Typing in GDScript (4.4)](https://docs.godotengine.org/en/4.4/tutorials/scripting/gdscript/static_typing.html)
- [GDScript Reference](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_basics.html)
- [GDScript Exported Properties](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_exports.html)
- [Singletons (Autoload)](https://docs.godotengine.org/en/stable/tutorials/scripting/singletons_autoload.html)
- [Autoloads vs Regular Nodes](https://docs.godotengine.org/en/stable/tutorials/best_practices/autoloads_versus_internal_nodes.html)
- [Using TileSets](https://docs.godotengine.org/en/stable/tutorials/2d/using_tilesets.html)
- [Using TileMaps](https://docs.godotengine.org/en/stable/tutorials/2d/using_tilemaps.html)
- [2D Movement Overview](https://docs.godotengine.org/en/stable/tutorials/2d/2d_movement.html)
- [Using CharacterBody2D](https://docs.godotengine.org/en/stable/tutorials/physics/using_character_body_2d.html)
- [CharacterBody2D Class Reference](https://docs.godotengine.org/en/stable/classes/class_characterbody2d.html)
- [Physics Introduction](https://docs.godotengine.org/en/stable/tutorials/physics/physics_introduction.html)
- [Ray-casting](https://docs.godotengine.org/en/stable/tutorials/physics/ray-casting.html)
- [2D Sprite Animation](https://docs.godotengine.org/en/stable/tutorials/2d/2d_sprite_animation.html)
- [2D Parallax](https://docs.godotengine.org/en/stable/tutorials/2d/2d_parallax.html)
- [Camera2D Class Reference](https://docs.godotengine.org/en/stable/classes/class_camera2d.html)
- [Resources](https://docs.godotengine.org/en/stable/tutorials/scripting/resources.html)
- [Introduction to Shaders](https://docs.godotengine.org/en/stable/tutorials/shaders/introduction_to_shaders.html)
- [Your First Shader](https://docs.godotengine.org/en/stable/tutorials/shaders/your_first_shader/index.html)
- [Using VisualShaders](https://docs.godotengine.org/en/stable/tutorials/shaders/visual_shaders.html)
- [High-Level Multiplayer](https://docs.godotengine.org/en/stable/tutorials/networking/high_level_multiplayer.html)
- [ENetMultiplayerPeer](https://docs.godotengine.org/en/stable/classes/class_enetmultiplayerpeer.html)
- [Exporting for the Web](https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_web.html)
- [Exporting for Android](https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_android.html)
- [Console Support](https://docs.godotengine.org/en/stable/tutorials/platform/consoles.html)
- [Performance Optimization](https://docs.godotengine.org/en/stable/tutorials/performance/index.html)
- [General Optimization Tips](https://docs.godotengine.org/en/stable/tutorials/performance/general_optimization.html)
- [The Profiler](https://docs.godotengine.org/en/stable/tutorials/scripting/debug/the_profiler.html)
- [Version Control Systems](https://docs.godotengine.org/en/stable/tutorials/best_practices/version_control_systems.html)
- [Saving Games](https://docs.godotengine.org/en/stable/tutorials/io/saving_games.html)
- [Upgrading from Godot 3 to Godot 4](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.html)
- [Installing Plugins](https://docs.godotengine.org/en/stable/tutorials/plugins/editor/installing_plugins.html)
- [Godot Console Support](https://godotengine.org/consoles/)

### Tutorials and Guides
- [GDQuest: Scenes, Nodes, Scripts, and Signals](https://school.gdquest.com/courses/learn_2d_gamedev_godot_4/to_space_and_beyond/scenes_nodes_scripts_and_signals)
- [GDQuest: Nodes and Scenes Cheatsheet](https://school.gdquest.com/cheatsheets/nodes_and_scenes)
- [GDQuest: Collision Layers and Masks Glossary](https://school.gdquest.com/glossary/collision_layers_and_masks)
- [GDQuest: Singleton (Autoload) Glossary](https://school.gdquest.com/glossary/singleton)
- [GDQuest: Using Type Hints with GDScript](https://www.gdquest.com/tutorial/godot/gdscript/typed-gdscript/)
- [GDQuest: Setting Up Tilesets Cheat Sheet](https://www.gdquest.com/library/cheatsheet_tileset_setup/)
- [GDQuest: Finite State Machine](https://www.gdquest.com/tutorial/godot/design-patterns/finite-state-machine/)
- [GDQuest: Entity-Component Pattern](https://www.gdquest.com/tutorial/godot/design-patterns/entity-component-pattern/)
- [GDQuest: Event Bus Singleton](https://www.gdquest.com/tutorial/godot/design-patterns/event-bus-singleton/)
- [GDQuest: Events/Signals Pattern](https://www.gdquest.com/tutorial/godot/gdscript/events-signals-pattern/)
- [GDQuest: Save and Load Cheat Sheet](https://www.gdquest.com/library/cheatsheet_save_systems/)
- [GDQuest: Saving/Loading Games with Resources](https://www.gdquest.com/library/save_game_godot4/)
- [GDQuest: Making the Most of Godot's Speed](https://www.gdquest.com/tutorial/godot/gdscript/optimization-engine/)
- [GDQuest: Measuring Code Performance](https://www.gdquest.com/tutorial/godot/gdscript/optimization-measure/)
- [GDQuest: Understanding Raycasts](https://www.gdquest.com/library/raycast_introduction/)
- [GDQuest: GDScript Formatter Addon](https://www.gdquest.com/library/gdscript_formatter_godot_addon/)
- [Coding Quests: Godot 4 Signals Complete Guide](https://codingquests.io/blog/godot-4-signals-tutorial)
- [KidsCanCode: Node Communication](https://kidscancode.org/godot_recipes/4.x/basics/node_communication/index.html)
- [KidsCanCode: Top-Down Movement](https://kidscancode.org/godot_recipes/4.x/2d/topdown_movement/index.html)
- [KidsCanCode: CharacterBody2D](https://kidscancode.org/godot_recipes/4.x/kyn/characterbody2d/index.html)
- [KidsCanCode: Saving/Loading Data](https://kidscancode.org/godot_recipes/4.x/basics/file_io/index.html)
- [KidsCanCode: Migrating from 3.x](https://kidscancode.org/godot_recipes/4.x/basics/migrating/index.html)
- [Shaggy Dev: Starter State Machines in Godot 4](https://shaggydev.com/2023/10/08/godot-4-state-machines/)
- [GoTut: Collision Layers and Masks](https://www.gotut.net/collision-layers-and-masks-in-godot-4/)
- [GoTut: 2D Tilemaps in Godot 4](https://www.gotut.net/2d-tilemaps-in-godot-4/)
- [GoTut: Inheritance in Godot 4](https://www.gotut.net/inheritance-in-godot-4/)
- [GoTut: Composition in Godot 4](https://www.gotut.net/composition-in-godot-4/)
- [GoTut: Resource System in Godot 4](https://www.gotut.net/resource-system-in-godot-4/)
- [Febucci: How to Create UI in Godot 4](https://blog.febucci.com/2024/11/godots-ui-tutorial-part-one/)
- [NightQuestGames: Godot 4 Autoload Singletons](https://www.nightquestgames.com/godot-4-autoload-singletons-in-gdscript/)
- [DEV.to: Godot 4 Platformer Series (ChristineC)](https://dev.to/christinec_dev/learn-godot-4-by-making-a-2d-platformer-part-2-player-setup-movement-input-4k9n)
- [DEV.to: Godot 4 RPG Series (ChristineC)](https://dev.to/christinec_dev/lets-learn-godot-4-by-making-an-rpg-part-4-game-tilemap-camera-setup-1mle)
- [Simon Dalvai: Godot Static Types](https://simondalvai.org/blog/godot-static-typing/)
- [Simon Dalvai: Godot Code Style and Best Practices](https://simondalvai.org/blog/godot-best-practices/)
- [Simon Dalvai: Custom Resources](https://simondalvai.org/blog/godot-custom-resources/)
- [GDScript.com: Coroutines and Yield](https://gdscript.com/solutions/coroutines-and-yield/)
- [GDScript.com: Signals](https://gdscript.com/solutions/signals-godot/)
- [Kodeco: Introduction to Shaders in Godot 4](https://www.kodeco.com/43354079-introduction-to-shaders-in-godot-4)
- [Indie Game Academy: Smooth Movement System](https://indiegameacademy.com/how-to-make-a-smooth-movement-system-for-a-2d-platformer-in-godot/)
- [UhiyamaLab: Object Pooling](https://uhiyama-lab.com/en/notes/godot/godot-object-pooling-basics/)
- [UhiyamaLab: Await and Coroutines](https://uhiyama-lab.com/en/notes/godot/await-coroutine-basics/)
- [UhiyamaLab: Collision Layers and Masks](https://uhiyama-lab.com/en/notes/godot/collision-layers-masks-organization/)
- [UhiyamaLab: Control Node Fundamentals](https://uhiyama-lab.com/en/notes/godot/control-layout-containers/)
- [ManuelSanchezDev: Top Game Development Patterns](https://manuelsanchezdev.com/blog/game-development-patterns/)
- [Medium: 5 Subtle Mistakes in Godot 4.3](https://medium.com/@maxslashwang/5-subtle-mistakes-to-avoid-when-programming-games-in-godot-4-3-45fb821f0210)
- [Medium: 2D Tilemaps (Mina Pecheux)](https://medium.com/codex/the-power-of-godots-2d-tilemaps-997dd2293e82)
- [Medium: Godot 4 Multiplayer Quick Intro](https://medium.com/@bitr13x/quick-introduction-in-godot-4-multiplayer-ed7e35cbfec5)
- [Ezcha: Custom Resources are OP](https://ezcha.net/news/3-1-23-custom-resources-are-op-in-godot-4)
- [Godot Engine Blog: Multiplayer RPC Changes](https://godotengine.org/article/multiplayer-changes-godot-4-0-report-2/)

### Community and Repositories
- [GitHub: awesome-godot](https://github.com/godotengine/awesome-godot)
- [GitHub: godot-powerful](https://github.com/nonunknown/godot-powerful)
- [GitHub: Godot .gitignore template](https://github.com/github/gitignore/blob/main/Godot.gitignore)
- [GitHub: Godot 4 Multiplayer Overview (Gist)](https://gist.github.com/Meshiest/1274c6e2e68960a409698cf75326d4f6)
- [GitHub: Godot 4.0 Migration Guide (Gist)](https://gist.github.com/WolfgangSenff/168cb0cbd486c8c9cd507f232165b976)
- [GitHub: GDScript Toolkit](https://github.com/Scony/godot-gdscript-toolkit)
- [GitHub: GDScript Formatter (GDQuest)](https://github.com/GDQuest/GDScript-formatter)
- [GitHub: GUT (Godot Unit Test)](https://github.com/bitwes/Gut)
- [GitHub: Godot Architecture Organization Advice](https://github.com/abmarnie/godot-architecture-organization-advice)
- [GitHub: Scene Manager](https://github.com/maktoobgar/scene_manager)
- [GitHub: Godot 4 Basic Dynamic Pool](https://github.com/q8geek/Godot-4-Basic-Dynamic-Pool)
- [Godot Asset Library](https://godotengine.org/asset-library/asset)
- [GodotAwesome: Best Plugins 2025](https://godotawesome.com/best-godot-plugins-2025/)
- [GodotAwesome: Multiplayer Networking Guide](https://godotawesome.com/godot-4-multiplayer-networking-guide-2025/)
- [Vagon: Best Plugins for Godot 2026](https://vagon.io/blog/best-plugins-for-godot)
- [Medevel: Top 16 Godot Add-ons](https://medevel.com/top-16-godot-add-ons/)
- [W4 Games: W4Consoles](https://www.w4games.com/w4consoles)
- [RAWRLAB: Free Godot Nintendo Switch Port](https://www.rawrlab.com/godot_nintendo_switch_free_port.html)
- [DeepWiki: Nodes and Scene Tree](https://deepwiki.com/godotengine/godot-docs/6.1-nodes-and-scene-tree)
- [DeepWiki: Control & UI System](https://deepwiki.com/godotengine/godot/4.4-control-and-ui-system)
