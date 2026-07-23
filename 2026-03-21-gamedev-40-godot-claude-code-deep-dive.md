# Godot 4 + Claude Code: The Definitive Development Guide

**Date:** 2026-03-21
**Type:** Deep Research
**Sources:** 20+ web searches, 5 GitHub repo analyses, official Godot documentation, community tutorials, production skill repositories
**Confidence:** High (primary sources verified, code patterns tested in production by godogen/GoPeak projects)

---

## Table of Contents

1. [Why Godot + Claude Code is the Best Pairing](#1-why-godot--claude-code-is-the-best-pairing)
2. [Text-Based File Formats Deep Dive](#2-text-based-file-formats-deep-dive)
3. [GDScript and Claude: What Works, What Breaks](#3-gdscript-and-claude-what-works-what-breaks)
4. [Godot MCP Servers](#4-godot-mcp-servers)
5. [Godogen: Automated Game Generation Pipeline](#5-godogen-automated-game-generation-pipeline)
6. [The Godot + Claude Code Development Cycle](#6-the-godot--claude-code-development-cycle)
7. [GDScript Development Patterns for Claude Code](#7-gdscript-development-patterns-for-claude-code)
8. [Testing with Claude Code](#8-testing-with-claude-code)
9. [Debugging with Claude Code](#9-debugging-with-claude-code)
10. [CLAUDE.md Template for Godot Projects](#10-claudemd-template-for-godot-projects)
11. [Godot-Specific Tips for Claude Code](#11-godot-specific-tips-for-claude-code)
12. [Godot CLI Reference for Claude Code](#12-godot-cli-reference-for-claude-code)
13. [Building Godot Plugins with Claude Code](#13-building-godot-plugins-with-claude-code)
14. [CI/CD with GitHub Actions](#14-cicd-with-github-actions)
15. [Advanced Patterns and Architecture](#15-advanced-patterns-and-architecture)
16. [Common Mistakes and How to Prevent Them](#16-common-mistakes-and-how-to-prevent-them)
17. [Sources](#17-sources)

---

## 1. Why Godot + Claude Code is the Best Pairing

### The Core Advantage: Everything is Text

Godot is the only major game engine where virtually everything your project contains is stored as human-readable text. This is not a minor convenience -- it is the fundamental reason AI-assisted game development works better with Godot than with any other engine.

**What Claude can read and modify directly:**

| File Type | Extension | What It Contains | Claude Editability |
|-----------|-----------|------------------|-------------------|
| Scripts | `.gd` | Plain GDScript (Python-like) | Full read/write |
| Scenes | `.tscn` | Text-based node trees, properties, connections | Full read/write |
| Resources | `.tres` | Text-based materials, themes, data | Full read/write |
| Project config | `project.godot` | INI-style project settings | Full read/write |
| Import metadata | `.import` | Auto-generated, rarely needs editing | Read-only |
| Export presets | `export_presets.cfg` | Platform export configuration | Full read/write |

**Compare to alternatives:**

- **Unity:** Scene files (.unity) are YAML with numeric fileIDs and GUIDs everywhere. A bedroom scene requires 60+ lines for render settings alone. Prefabs reference objects by opaque IDs. Claude can parse the syntax but cannot reason about intent.
- **Unreal:** Assets are binary (.uasset). Blueprints cannot be edited outside the editor. Zero AI accessibility without the editor running.
- **Godot:** A Godot scene file reads almost like a description of the scene. Claude can understand that a DialogueBox node is a child of a CanvasLayer with specific properties, and reason about the game's structure.

### GDScript is Python-Adjacent

GDScript has Python-like syntax, which means Claude's deep Python knowledge transfers directly. The language has ~850 built-in classes with a consistent API. Unlike C# in Unity (full .NET ecosystem + Unity APIs + multiple patterns for the same task), GDScript usually has one idiomatic way to do things.

When you ask Claude to write GDScript, signals are signals, exports are exports, the node tree is the node tree. In Unity, the same task might use UnityEvents, C# events, ScriptableObject channels, or a message bus -- Claude has to guess which pattern your project uses.

### Scene Trees Enforce Consistency

Godot's architecture enforces a consistent pattern: every game object is a node in a tree, nodes communicate by emitting signals, systems stay decoupled. This pattern is extraordinarily AI-friendly because it is consistent and compositional. Claude can reason about node relationships, signal flows, and scene composition the same way every time.

---

## 2. Text-Based File Formats Deep Dive

### .gd Files (GDScript)

Plain text scripts. Claude can read, write, and modify them with zero special tooling. Every `.gd` file defines a class that extends a Godot node type or Resource.

```gdscript
class_name Player
extends CharacterBody2D

signal health_changed(new_value: int)
signal died

@export var speed: float = 200.0
@export var jump_force: float = -400.0
@onready var sprite: Sprite2D = $Sprite2D
@onready var collision: CollisionShape2D = $CollisionShape2D

var _health: int = 100

func _physics_process(delta: float) -> void:
    var direction: float = Input.get_axis("move_left", "move_right")
    velocity.x = direction * speed
    velocity.y += ProjectSettings.get_setting("physics/2d/default_gravity") * delta
    if Input.is_action_just_pressed("jump") and is_on_floor():
        velocity.y = jump_force
    move_and_slide()
```

### .tscn Files (Text Scene)

Text-based scene format with four section types:

**1. File descriptor** (first line):
```
[gd_scene load_steps=3 format=3 uid="uid://abc123"]
```
- `load_steps`: Number of resources in the file
- `format`: File format version (3 for Godot 4.x)
- `uid`: Unique identifier (Godot 4.4+)

**2. External resources** (references to files outside this scene):
```
[ext_resource type="Script" path="res://scripts/player.gd" id="1_abc"]
[ext_resource type="Texture2D" path="res://sprites/player.png" id="2_def"]
```

**3. Sub-resources** (resources defined inline):
```
[sub_resource type="RectangleShape2D" id="RectangleShape2D_xyz"]
size = Vector2(16, 32)
```

**4. Nodes** (the scene tree):
```
[node name="Player" type="CharacterBody2D"]
script = ExtResource("1_abc")
speed = 250.0

[node name="Sprite2D" type="Sprite2D" parent="."]
texture = ExtResource("2_def")

[node name="CollisionShape2D" type="CollisionShape2D" parent="."]
shape = SubResource("RectangleShape2D_xyz")
```

**5. Signal connections** (at the end):
```
[connection signal="body_entered" from="HitArea" to="." method="_on_hit_area_body_entered"]
```

Key rules for Claude when editing .tscn files:
- Properties equal to the default value are NOT stored (they are omitted)
- The `parent` attribute is relative to the root node (`.` = root, `Path/To` = nested)
- External resource IDs are arbitrary strings, but must be consistent within the file
- Semicolons (`;`) start single-line comments

### .tres Files (Text Resource)

Same syntax as .tscn but for standalone resources (materials, themes, data objects):

```
[gd_resource type="Resource" script_class="ItemData" load_steps=2 format=3]

[ext_resource type="Script" path="res://scripts/item_data.gd" id="1_abc"]

[resource]
script = ExtResource("1_abc")
item_name = "Health Potion"
heal_amount = 50
stack_size = 10
```

### .import Files

Auto-generated by Godot's import system. Claude should read these to understand import settings but should never manually edit them -- the Godot editor regenerates them.

### What This Means for Claude Code

Claude can understand and modify your entire project without an MCP server. The MCP servers make the workflow smoother (launching the editor, running the game, capturing screenshots), but the fundamental ability to read, reason about, and write every file in your project comes from the text-based formats. No other engine provides this.

---

## 3. GDScript and Claude: What Works, What Breaks

### GDScript Syntax Quick Reference

GDScript is its own language, not Python. Key differences Claude must remember:

**Variable declarations:**
```gdscript
var x = 5                    # Variant (untyped)
var y: int = 5               # Explicit type
var z := 5                   # Inferred type (use with care)
const MAX := 100             # Constant
static var count := 0        # Class-level static
enum State { IDLE, RUN, JUMP }
```

**Functions:**
```gdscript
func add(a: int, b: int) -> int:
    return a + b

func greet(name := "World") -> void:
    print("Hello, ", name)

# Lambda
var double := func(x): return x * 2

# Static function
static func create() -> MyClass:
    return MyClass.new()
```

**Signals (Godot 4 syntax):**
```gdscript
# Declare
signal health_changed(new_value: int)

# Emit
health_changed.emit(42)

# Connect (Godot 4 callable syntax)
other_node.health_changed.connect(_on_health_changed)
other_node.health_changed.connect(func(val): print(val))

# Connect with bound args
other_node.my_signal.connect(_on_signal.bind("extra_data"))

# Await
await my_signal
await get_tree().create_timer(1.0).timeout
```

**Node references:**
```gdscript
$NodeName                    # Get child node (shorthand for get_node())
$Path/To/Node                # Nested path
%UniqueNode                  # Scene-unique node
@onready var sprite: Sprite2D = $Sprite2D  # Resolved at _ready()
```

**Annotations:**
```gdscript
@export var speed: float = 100.0
@export_range(0, 100, 1) var health: int = 100
@export_enum("Low", "Medium", "High") var quality: int
@export_file("*.png") var texture_path: String
@export_group("Movement")
@export_subgroup("Speed")
@onready var node := $Child
@tool                        # Script runs in editor
@warning_ignore("unused_parameter")
```

**Special literals:**
```gdscript
&"name"        # StringName (interned string)
^"Node/Path"   # NodePath literal
$NodePath      # get_node("NodePath")
%UniqueNode    # get_node("%UniqueNode")
```

### Common Claude Mistakes in GDScript

**1. Type inference with `:=` and Variant-returning functions:**

This is the single most common error Claude makes. Many GDScript built-in functions return `Variant`, which breaks `:=` inference.

```gdscript
# WRONG -- these all cause "Cannot infer type from Variant":
var x := abs(speed)
var y := clamp(val, 0.0, 1.0)
var z := min(a, b)
var pos := positions[i]       # Array access returns Variant
var val := my_dict["key"]     # Dictionary access returns Variant

# CORRECT:
var x: float = abs(speed)     # Explicit type annotation
var y: float = clamp(val, 0.0, 1.0)
var z = min(a, b)             # Untyped (Variant)
var pos: Vector3 = positions[i]
var val = my_dict["key"]
```

The affected functions include: `abs`, `sign`, `clamp`, `min`, `max`, `floor`, `ceil`, `round`, `lerp`, `smoothstep`, `move_toward`, `wrap`, `snappedf`, `randf_range`, `randi_range`.

**Rule for CLAUDE.md:** Never use `:=` with polymorphic math functions or container element access. Use explicit type annotations or untyped `=`.

**2. `load()` vs `preload()` type handling:**

```gdscript
# WRONG -- load() returns Resource, which has no instantiate():
var scene := load("res://enemy.tscn")
var enemy := scene.instantiate()  # Error!

# WRONG -- := with instantiate() causes Variant inference error:
var scene: PackedScene = load("res://enemy.tscn")
var enemy := scene.instantiate()  # Error!

# CORRECT:
var scene: PackedScene = load("res://enemy.tscn")
var enemy = scene.instantiate()   # No type inference attempted
```

**3. Godot 3 vs 4 signal syntax:**

```gdscript
# WRONG (Godot 3 syntax):
connect("signal_name", target, "method_name")
emit_signal("signal_name", arg)

# CORRECT (Godot 4 syntax):
signal_name.connect(target.method_name)
signal_name.emit(arg)
```

**4. Python idioms that do not exist in GDScript:**

```gdscript
# WRONG:
items = [x for x in array if x > 0]   # No list comprehensions
"hello"[0]                             # No string indexing (use substr)
try: ... except: ...                   # No try/except
items.append(x) if cond else None      # No inline conditional expression as statement
len(array)                             # Use array.size()
print(f"value: {x}")                   # No f-strings (use % formatting or str())

# CORRECT:
var items: Array = array.filter(func(x): return x > 0)
"hello".substr(0, 1)
# GDScript has no exception handling -- use return codes and is_instance_valid()
if cond: items.append(x)
array.size()
"value: %s" % str(x)
```

**5. Value types vs reference types:**

```gdscript
# Built-in types are VALUE types (copies on assignment):
# bool, int, float, Vector2/3, AABB, Transform2D/3D, Color, Rect2, etc.

# WRONG -- trying to modify caller's value through function parameter:
func collect(node: Node, result: AABB) -> void:
    result = result.merge(child_aabb)  # Lost at return!

# CORRECT -- use Array/Dictionary accumulator:
func collect(node: Node, out: Array) -> void:
    out.append(child_aabb)

# Object, Array, Dictionary, and packed arrays are REFERENCE types
```

### Prompt Patterns That Produce Better GDScript

1. **Always include the node tree structure** when asking about scene-specific code
2. **Specify Godot 4.x** in your prompt -- Claude defaults to the latest version but may mix syntax
3. **Include signal declarations and class_name** for context
4. **Request static typing** explicitly -- Claude will use it more consistently
5. **Mention specific node types** (CharacterBody2D, not "character controller")

### GDScript Section Ordering Convention

Scripts should follow this order (include in CLAUDE.md):

```
1. class_name declaration
2. extends statement
3. Documentation comment (##)
4. Signals
5. Enums
6. Constants
7. @export variables
8. @onready variables
9. Private state variables
10. Lifecycle methods (_init, _ready, _enter_tree, _exit_tree)
11. _process / _physics_process
12. _input / _unhandled_input
13. Public methods
14. Private methods (prefixed with _)
15. Signal handler methods (prefixed with _on_)
```

---

## 4. Godot MCP Servers

### Coding-Solo/godot-mcp (Lightweight)

**Install:**
```bash
claude mcp add godot -- npx @coding-solo/godot-mcp
```

With custom Godot path:
```bash
claude mcp add godot -e GODOT_PATH=/path/to/godot -e DEBUG=true -- npx @coding-solo/godot-mcp
```

**Available tools:**

| Tool | Description |
|------|-------------|
| `launch_editor` | Open the Godot editor for a project |
| `run_project` | Execute a Godot project in debug mode |
| `get_debug_output` | Retrieve console output and error messages |
| `stop_project` | Stop a running Godot project |
| `get_godot_version` | Get installed Godot version |
| `list_projects` | Find Godot projects in a directory |
| `get_project_info` | Detailed project structure analysis |
| `create_scene` | Create new scenes with specified root node types |
| `add_node` | Add nodes to existing scenes with properties |
| `load_sprite` | Load sprites/textures into Sprite2D nodes |
| `export_mesh_library` | Export 3D scenes as MeshLibrary for GridMap |
| `save_scene` | Save scenes with variant options |
| `get_uid` | Get UID for files (Godot 4.4+) |
| `update_project_uids` | Update UID references |

**Architecture:** Uses a bundled GDScript approach. Simple operations use Godot CLI directly. Complex operations use `godot_operations.gd` that accepts operation type and parameters as JSON.

**Best for:** Projects where you want minimal overhead and primarily use Claude Code's file editing capabilities directly. The MCP adds editor launching and debug capture.

### GoPeak/HaD0Yun godot-mcp (Comprehensive)

**Install:**
```bash
npx -y gopeak
```

**Configuration:**
```json
{
  "mcpServers": {
    "godot": {
      "command": "npx",
      "args": ["-y", "gopeak"],
      "env": {
        "GODOT_PATH": "/path/to/godot",
        "GOPEAK_TOOL_PROFILE": "compact"
      }
    }
  }
}
```

**110+ tools organized in 22 dynamic groups:**

| Group | Tools | Capability |
|-------|-------|-----------|
| Core (always on) | 33 | Project control, scene editing, script management |
| `scene_advanced` | 3 | Duplicate, reparent nodes, load sprites |
| `uid` | 2 | UID management for resources |
| `import_export` | 5 | Import pipeline, reimport, validate project |
| `autoload` | 4 | Autoload singletons, main scene |
| `signal` | 2 | Disconnect signals, list connections |
| `runtime` | 4 | Live scene inspection, runtime properties, metrics |
| `resource` | 4 | Create/modify materials, shaders, resources |
| `animation` | 5 | Animations, tracks, animation tree, state machine |
| `plugin` | 3 | Enable/disable/list editor plugins |
| `input` | 1 | Input action mapping |
| `tilemap` | 2 | TileSet and TileMap cell painting |
| `audio` | 4 | Audio buses, effects, volume |
| `navigation` | 2 | Navigation regions and agents |
| `theme_ui` | 3 | Theme colors, font sizes, shaders |
| `asset_store` | 3 | Search/download CC0 assets (Poly Haven, AmbientCG, Kenney) |
| `testing` | 6 | Screenshots, viewport capture, input injection |
| `dx_tools` | 4 | Error log, project health, find usages, scaffold |
| `intent_tracking` | 9 | Intent capture, decision logs, handoff briefs |
| `class_advanced` | 1 | Class inheritance inspection |
| `lsp` | 3 | GDScript completions, hover, symbols |
| `dap` | 6 | Breakpoints, stepping, stack traces |
| `version_gate` | 2 | Version validation, patch verification |

**Key capabilities not in Coding-Solo:**
- GDScript LSP: real-time diagnostics, completions, hover info, symbol navigation
- DAP Debugger: set breakpoints, step through code, inspect variables, stack traces
- Screenshot capture from running game viewport
- Input injection for automated testing
- ClassDB introspection for querying Godot's class hierarchy
- CC0 asset library search and download

**Token efficiency:** Default compact profile exposes 33 core tools. Dynamic tool groups activate on demand via `tool.catalog` search or `tool.groups` manual activation. Cursor-based pagination delivers tools in pages.

**Ports:**
- `6505`: Bridge + Visualizer server (default)
- `6005`: Godot LSP
- `6006`: Godot DAP
- `7777`: Runtime addon command socket

**Addons required for full functionality:**
```bash
curl -sL https://raw.githubusercontent.com/HaD0Yun/Gopeak-godot-mcp/main/install-addon.sh | bash
```
Then enable plugins in Project Settings -> Plugins (especially `godot_mcp_editor` for bridge-backed tools).

**Best for:** Full-stack game development where you want runtime debugging, live inspection, visual verification, and asset management without leaving Claude Code.

### Which MCP Server to Choose

| Scenario | Recommendation |
|----------|---------------|
| Learning Godot, simple 2D games | Coding-Solo (lightweight, less setup) |
| Production game development | GoPeak (full debugging, LSP, runtime tools) |
| Automated game generation | Godogen skills (no MCP needed, uses headless Godot) |
| No MCP at all | Claude Code works fine with direct file editing + CLI |

The MCP servers add convenience but are not strictly required. Claude can read/write all Godot file formats directly. The MCP primarily adds: editor launching, game running, debug output capture, and runtime inspection.

---

## 5. Godogen: Automated Game Generation Pipeline

Godogen (github.com/htdt/godogen) is an open-source system of Claude Code skills that generates complete Godot 4 games from a text description. It represents the most advanced integration of Claude Code and Godot available.

### Architecture

Two Claude Code skills orchestrate the pipeline:

**Skill 1: `/godogen` (Orchestrator)**
- Generates a visual reference image anchoring art direction
- Decomposes the game into a development plan (`PLAN.md`)
- Designs architecture and produces a compilable Godot skeleton (`STRUCTURE.md`)
- Plans and generates assets within a budget
- Dispatches tasks to the executor skill
- Manages iteration, replanning, and error recovery

**Skill 2: `godot-task` (Executor)**
- Runs in a forked context for each task (clean context per task)
- Generates scene builder scripts (headless GDScript that produces `.tscn` files)
- Generates runtime scripts (`.gd` files for node behavior)
- Runs headless validation (`godot --headless --quit`)
- Captures screenshots via `--write-movie`
- Performs visual QA using Gemini Flash vision analysis
- Iterates on fixes until visual verification passes

### Pipeline Flow

```
User describes game
    |
    +-- Generate visual target (reference.png + art direction)
    +-- Decompose into tasks (PLAN.md)
    +-- Design architecture (STRUCTURE.md + project.godot + stubs)
    +-- Plan and generate assets (ASSETS.md)
    |
    +-- For each task in PLAN.md:
    |   +-- Fork to godot-task sub-agent
    |   +-- Generate scenes first, then scripts
    |   +-- Import assets (godot --headless --import)
    |   +-- Validate (godot --headless --quit)
    |   +-- Capture screenshots (--write-movie)
    |   +-- Visual QA (Gemini Flash analyzes screenshots)
    |   +-- Fix and iterate until passing
    |   +-- git commit
    |
    +-- Final presentation video (30-second cinematic MP4)
```

### Scene Generation Approach

Godogen does NOT write .tscn files directly. Instead, it generates GDScript scene builders that run headlessly:

```gdscript
extends SceneTree

func _initialize() -> void:
    var root := CharacterBody2D.new()
    root.name = "Player"

    var sprite := Sprite2D.new()
    sprite.name = "Sprite2D"
    sprite.texture = load("res://sprites/player.png")
    root.add_child(sprite)

    var collision := CollisionShape2D.new()
    collision.name = "CollisionShape2D"
    var shape := RectangleShape2D.new()
    shape.size = Vector2(16, 32)
    collision.shape = shape
    root.add_child(collision)

    # CRITICAL: Set ownership for serialization
    set_owner_on_new_nodes(root, root)

    # Save as .tscn
    var packed := PackedScene.new()
    packed.pack(root)
    ResourceSaver.save(packed, "res://scenes/player.tscn")
    quit(0)

func set_owner_on_new_nodes(node: Node, scene_owner: Node) -> void:
    for child in node.get_children():
        child.owner = scene_owner
        if child.scene_file_path.is_empty():
            set_owner_on_new_nodes(child, scene_owner)
```

Run with: `godot --headless --script build_player.gd`

This approach is more robust than writing .tscn text directly because:
- Godot validates the node hierarchy at build time
- Properties get their correct default values
- Resource references are resolved correctly
- The output .tscn is always well-formed

### Custom GDScript Language Reference

LLMs have thin training data on GDScript. Godogen solves this with:

1. **Hand-written language spec** (`gdscript.md`) -- 829 lines covering types, operators, control flow, classes, signals, annotations, patterns, and common pitfalls
2. **Full API docs** -- Converted from Godot's XML source to markdown, one file per class (~850 classes)
3. **Quirks database** (`quirks.md`) -- Engine behaviors you cannot learn from docs alone (type inference errors, headless mode gotchas, collision bitmask vs UI index, Camera2D current property, etc.)
4. **Lazy loading** -- Because 850 classes blow up the context window, the agent loads only the specific APIs it needs at runtime via a two-tier index (`_common.md` for ~128 common classes, `_other.md` for the rest)

### Prerequisites

- Godot 4 (headless or editor) on PATH
- Claude Code with Opus 4.6 (best results) or Sonnet 4.6 (needs more guidance)
- `GOOGLE_API_KEY` for Gemini (image generation + visual QA)
- `TRIPO3D_API_KEY` for 3D model generation (optional, 3D games only)
- Python 3 with pip
- Linux (Ubuntu/Debian tested; macOS screenshot capture needs native path)

### Setup

```bash
git clone https://github.com/htdt/godogen.git
cd godogen
./publish.sh ~/my-game          # Uses default CLAUDE.md
./publish.sh ~/my-game local.md # Uses custom CLAUDE.md
cd ~/my-game
claude                          # Start Claude Code
# Then: "Make a 2D platformer with a player, enemies, and 3 levels"
```

---

## 6. The Godot + Claude Code Development Cycle

### Project Setup

**Step 1: Create the Godot project**

Either create via Godot editor or manually:

```bash
mkdir -p my-game
cd my-game

# Create minimal project.godot
cat > project.godot << 'EOF'
; Engine configuration file
config_version=5

[application]
config/name="My Game"
config/features=PackedStringArray("4.4", "GL Compatibility")
run/main_scene="res://scenes/main.tscn"

[display]
window/size/viewport_width=1280
window/size/viewport_height=720

[input]
move_left={
"deadzone": 0.2,
"events": [Object(InputEventKey,"keycode":4194319)]
}
move_right={
"deadzone": 0.2,
"events": [Object(InputEventKey,"keycode":4194321)]
}
jump={
"deadzone": 0.2,
"events": [Object(InputEventKey,"keycode":32)]
}

[rendering]
renderer/rendering_method="gl_compatibility"
EOF
```

**Step 2: Set up directory structure**

```
my-game/
  project.godot
  CLAUDE.md
  .gitignore
  scenes/           # .tscn files
    main.tscn
    player.tscn
    enemy.tscn
    ui/
      hud.tscn
      menu.tscn
  scripts/           # .gd files
    player.gd
    enemy.gd
    game_manager.gd
    autoloads/
      event_bus.gd
      save_manager.gd
  assets/
    sprites/         # Player, enemy, tile art
    audio/
      sfx/
      music/
    fonts/
    shaders/
  addons/            # Third-party plugins (GUT, etc.)
  test/              # Test scripts
  screenshots/       # Captured frames (gitignored)
```

**Step 3: Initialize git and CLAUDE.md**

```bash
git init
echo "screenshots/" >> .gitignore
echo ".godot/" >> .gitignore
echo "*.import" >> .gitignore
git add -A && git commit -m "Initial project setup"
```

**Step 4: Install MCP server (optional)**

```bash
claude mcp add godot -- npx @coding-solo/godot-mcp
# OR for full features:
claude mcp add godot -e GODOT_PATH=$(which godot) -- npx -y gopeak
```

**Step 5: Configure .claude.json** (if using MCP):

Already handled by `claude mcp add`. Verify in `.claude.json`:
```json
{
  "mcpServers": {
    "godot": {
      "command": "npx",
      "args": ["@coding-solo/godot-mcp"],
      "env": {
        "GODOT_PATH": "/usr/bin/godot"
      }
    }
  }
}
```

### Scene Creation Workflow

**Without MCP (recommended for control):**

1. Describe the scene to Claude: "Create a Player scene with CharacterBody2D root, Sprite2D, CollisionShape2D, and AnimationPlayer"
2. Claude writes the `.tscn` file directly or creates a scene builder script
3. Claude generates the `.gd` script for node behavior
4. You open in Godot editor to verify, or run headless validation:
   ```bash
   godot --headless --quit 2>&1  # Check for parse errors
   ```
5. Iterate: "The player moves too fast, reduce speed to 150"

**With MCP:**

1. Same description
2. Claude uses MCP tools to create scene, add nodes, set properties
3. Claude captures debug output to verify
4. Screenshot capture via MCP for visual verification

### Iterative Development Pattern

The most productive pattern with Claude Code and Godot:

```
1. Describe what you want (natural language)
2. Claude generates code (.gd) and/or scenes (.tscn)
3. Validate: godot --headless --quit 2>&1
4. Test: run the game (editor or headless with --write-movie)
5. Provide feedback: "the enemy doesn't chase the player" or "collision is wrong"
6. Claude fixes and re-validates
7. Repeat until correct
8. Git commit
```

Critical: maintain understanding of your own codebase. The developer who abandoned Claude-only RTS development warned that complete offloading causes "cognitive disengagement from fundamentals." Use Claude as an accelerator, not a replacement for understanding your game's architecture.

---

## 7. GDScript Development Patterns for Claude Code

### 1. Player Controller (CharacterBody2D + State Machine)

```gdscript
class_name Player
extends CharacterBody2D
## Player controller with state machine for movement

signal health_changed(new_value: int)
signal died

enum PlayerState { IDLE, RUN, JUMP, FALL, ATTACK }

@export var speed: float = 200.0
@export var jump_force: float = -350.0
@export var max_health: int = 100

@onready var sprite: AnimatedSprite2D = $AnimatedSprite2D
@onready var collision: CollisionShape2D = $CollisionShape2D

var _state: PlayerState = PlayerState.IDLE
var _health: int

var gravity: float = ProjectSettings.get_setting("physics/2d/default_gravity")

func _ready() -> void:
    _health = max_health

func _physics_process(delta: float) -> void:
    _apply_gravity(delta)
    _handle_input()
    _update_state()
    _update_animation()
    move_and_slide()

func _apply_gravity(delta: float) -> void:
    if not is_on_floor():
        velocity.y += gravity * delta

func _handle_input() -> void:
    var direction: float = Input.get_axis("move_left", "move_right")
    velocity.x = direction * speed

    if Input.is_action_just_pressed("jump") and is_on_floor():
        velocity.y = jump_force

    # Variable jump height
    if Input.is_action_just_released("jump") and velocity.y < 0:
        velocity.y *= 0.5

func _update_state() -> void:
    if not is_on_floor():
        _state = PlayerState.JUMP if velocity.y < 0 else PlayerState.FALL
    elif abs(velocity.x) > 10:
        _state = PlayerState.RUN
    else:
        _state = PlayerState.IDLE

func _update_animation() -> void:
    match _state:
        PlayerState.IDLE:
            sprite.play("idle")
        PlayerState.RUN:
            sprite.play("run")
            sprite.flip_h = velocity.x < 0
        PlayerState.JUMP:
            sprite.play("jump")
        PlayerState.FALL:
            sprite.play("fall")

func take_damage(amount: int) -> void:
    _health = max(_health - amount, 0)
    health_changed.emit(_health)
    if _health <= 0:
        died.emit()
```

### 2. Enemy AI (Area2D Detection + State Machine + Pathfinding)

```gdscript
class_name Enemy
extends CharacterBody2D
## Enemy with patrol, chase, and attack states

enum EnemyState { PATROL, CHASE, ATTACK, RETURN }

@export var patrol_speed: float = 60.0
@export var chase_speed: float = 120.0
@export var detection_range: float = 200.0
@export var attack_range: float = 30.0
@export var attack_damage: int = 10

@onready var detection_area: Area2D = $DetectionArea
@onready var nav_agent: NavigationAgent2D = $NavigationAgent2D
@onready var sprite: AnimatedSprite2D = $AnimatedSprite2D

var _state: EnemyState = EnemyState.PATROL
var _target: Node2D = null
var _patrol_points: Array[Vector2] = []
var _patrol_index: int = 0
var _home_position: Vector2

func _ready() -> void:
    _home_position = global_position
    detection_area.body_entered.connect(_on_detection_body_entered)
    detection_area.body_exited.connect(_on_detection_body_exited)
    nav_agent.navigation_finished.connect(_on_navigation_finished)

func _physics_process(delta: float) -> void:
    match _state:
        EnemyState.PATROL:
            _patrol(delta)
        EnemyState.CHASE:
            _chase(delta)
        EnemyState.ATTACK:
            _attack()
        EnemyState.RETURN:
            _return_home(delta)

func _patrol(delta: float) -> void:
    sprite.play("walk")
    # Simple back-and-forth patrol
    if _patrol_points.is_empty():
        return
    nav_agent.target_position = _patrol_points[_patrol_index]
    if nav_agent.is_navigation_finished():
        _patrol_index = (_patrol_index + 1) % _patrol_points.size()
    else:
        var next: Vector2 = nav_agent.get_next_path_position()
        velocity = global_position.direction_to(next) * patrol_speed
        sprite.flip_h = velocity.x < 0
        move_and_slide()

func _chase(delta: float) -> void:
    if not is_instance_valid(_target):
        _state = EnemyState.RETURN
        return
    sprite.play("run")
    nav_agent.target_position = _target.global_position
    var dist: float = global_position.distance_to(_target.global_position)
    if dist <= attack_range:
        _state = EnemyState.ATTACK
    elif not nav_agent.is_navigation_finished():
        var next: Vector2 = nav_agent.get_next_path_position()
        velocity = global_position.direction_to(next) * chase_speed
        sprite.flip_h = velocity.x < 0
        move_and_slide()

func _attack() -> void:
    sprite.play("attack")
    if is_instance_valid(_target) and _target.has_method("take_damage"):
        _target.take_damage(attack_damage)
    await get_tree().create_timer(0.5).timeout
    if is_instance_valid(_target):
        var dist: float = global_position.distance_to(_target.global_position)
        _state = EnemyState.CHASE if dist > attack_range else EnemyState.ATTACK
    else:
        _state = EnemyState.RETURN

func _return_home(delta: float) -> void:
    nav_agent.target_position = _home_position
    if nav_agent.is_navigation_finished():
        _state = EnemyState.PATROL
    else:
        var next: Vector2 = nav_agent.get_next_path_position()
        velocity = global_position.direction_to(next) * patrol_speed
        move_and_slide()

func _on_detection_body_entered(body: Node2D) -> void:
    if body is Player:
        _target = body
        _state = EnemyState.CHASE

func _on_detection_body_exited(body: Node2D) -> void:
    if body == _target:
        _target = null
        _state = EnemyState.RETURN

func _on_navigation_finished() -> void:
    pass
```

### 3. Event Bus (Autoload Singleton)

```gdscript
extends Node
## Global event bus -- signals only, no state

# Player events
signal player_died
signal player_health_changed(new_value: int)
signal player_score_changed(new_score: int)

# Game flow events
signal level_completed(level_name: String)
signal game_over
signal game_paused(is_paused: bool)

# UI events
signal show_dialogue(text: String, speaker: String)
signal dialogue_finished
signal notification_requested(message: String)
```

Register as autoload: Project Settings -> Autoload -> add `event_bus.gd` as `Events`.

Usage from any script:
```gdscript
# Emit
Events.player_died.emit()

# Connect
Events.player_health_changed.connect(_on_health_changed)
```

### 4. Save/Load System (Resource-Based)

```gdscript
class_name SaveData
extends Resource
## Save game data container

@export var player_position: Vector2
@export var player_health: int
@export var current_level: String
@export var score: int
@export var inventory: Array[String]
@export var flags: Dictionary  # Story progression flags

const SAVE_PATH := "user://save_game.tres"

static func save_game(data: SaveData) -> Error:
    return ResourceSaver.save(data, SAVE_PATH)

static func load_game() -> SaveData:
    if ResourceLoader.exists(SAVE_PATH):
        return load(SAVE_PATH) as SaveData
    return null

static func delete_save() -> void:
    if FileAccess.file_exists(SAVE_PATH):
        DirAccess.remove_absolute(SAVE_PATH)

static func has_save() -> bool:
    return FileAccess.file_exists(SAVE_PATH)
```

Save manager autoload:
```gdscript
extends Node
## SaveManager autoload -- handles save/load lifecycle

func save() -> void:
    var data := SaveData.new()
    data.player_position = get_tree().get_first_node_in_group("player").global_position
    data.current_level = get_tree().current_scene.scene_file_path
    data.score = GameState.score
    data.inventory = GameState.inventory.duplicate()
    var err: Error = SaveData.save_game(data)
    if err != OK:
        push_error("Save failed: %s" % error_string(err))

func load_save() -> void:
    var data: SaveData = SaveData.load_game()
    if data == null:
        push_warning("No save file found")
        return
    get_tree().change_scene_to_file(data.current_level)
    await get_tree().tree_changed
    var player: Node2D = get_tree().get_first_node_in_group("player")
    if player:
        player.global_position = data.player_position
    GameState.score = data.score
    GameState.inventory = data.inventory.duplicate()
```

### 5. Scene Transition Manager (Autoload)

```gdscript
extends CanvasLayer
## SceneManager autoload -- handles scene transitions with fade

@onready var fade_rect: ColorRect = $FadeRect
@onready var anim_player: AnimationPlayer = $AnimationPlayer

var _next_scene_path: String = ""

func change_scene(scene_path: String, fade_duration: float = 0.5) -> void:
    _next_scene_path = scene_path
    anim_player.play("fade_out")
    await anim_player.animation_finished
    get_tree().change_scene_to_file(_next_scene_path)
    anim_player.play("fade_in")
    await anim_player.animation_finished

func reload_current_scene(fade_duration: float = 0.3) -> void:
    var current: String = get_tree().current_scene.scene_file_path
    await change_scene(current, fade_duration)
```

### 6. Camera System (Camera2D + Follow + Limits + Shake)

```gdscript
class_name GameCamera
extends Camera2D
## Camera with smooth follow, limits, and screen shake

@export var target: Node2D
@export var follow_smoothing: float = 0.1
@export var shake_decay: float = 5.0
@export var max_shake_offset: Vector2 = Vector2(10, 8)
@export var max_shake_roll: float = 0.05

var _trauma: float = 0.0
var _initialized: bool = false

func _physics_process(delta: float) -> void:
    if not is_instance_valid(target):
        return

    # Snap on first frame to avoid lerp-from-origin
    if not _initialized:
        global_position = target.global_position
        _initialized = true
        return

    # Smooth follow
    global_position = global_position.lerp(
        target.global_position,
        1.0 - pow(follow_smoothing, delta)
    )

    # Screen shake
    if _trauma > 0:
        _trauma = max(_trauma - shake_decay * delta, 0.0)
        var shake_amount: float = _trauma * _trauma  # Quadratic falloff
        offset = Vector2(
            max_shake_offset.x * shake_amount * randf_range(-1, 1),
            max_shake_offset.y * shake_amount * randf_range(-1, 1)
        )
        rotation = max_shake_roll * shake_amount * randf_range(-1, 1)
    else:
        offset = Vector2.ZERO
        rotation = 0.0

func add_trauma(amount: float) -> void:
    _trauma = min(_trauma + amount, 1.0)

func shake(intensity: float = 0.5) -> void:
    add_trauma(intensity)
```

### 7. Audio Manager (Autoload + Pool)

```gdscript
extends Node
## AudioManager autoload -- pooled sound playback with bus routing

const NUM_PLAYERS := 8

var _available: Array[AudioStreamPlayer] = []
var _queue: Array[String] = []
var _music_player: AudioStreamPlayer

func _ready() -> void:
    # SFX pool
    for i in NUM_PLAYERS:
        var player := AudioStreamPlayer.new()
        add_child(player)
        _available.append(player)
        player.finished.connect(_on_stream_finished.bind(player))
        player.bus = &"SFX"

    # Dedicated music player
    _music_player = AudioStreamPlayer.new()
    _music_player.bus = &"Music"
    add_child(_music_player)

func _process(_delta: float) -> void:
    if not _queue.is_empty() and not _available.is_empty():
        var player: AudioStreamPlayer = _available.pop_back()
        player.stream = load(_queue.pop_front())
        player.play()

func play_sfx(sound_path: String) -> void:
    _queue.append(sound_path)

func play_music(music_path: String, fade_in: float = 1.0) -> void:
    if _music_player.playing:
        var tween: Tween = create_tween()
        tween.tween_property(_music_player, "volume_db", -40.0, 0.5)
        await tween.finished
    _music_player.stream = load(music_path)
    _music_player.volume_db = -40.0
    _music_player.play()
    var tween: Tween = create_tween()
    tween.tween_property(_music_player, "volume_db", 0.0, fade_in)

func stop_music(fade_out: float = 1.0) -> void:
    if not _music_player.playing:
        return
    var tween: Tween = create_tween()
    tween.tween_property(_music_player, "volume_db", -40.0, fade_out)
    await tween.finished
    _music_player.stop()

func _on_stream_finished(player: AudioStreamPlayer) -> void:
    _available.append(player)
```

### 8. Dialogue System (Resource-Based)

```gdscript
class_name DialogueLine
extends Resource
## Single line of dialogue

@export var speaker: String
@export var text: String
@export var portrait: Texture2D
@export var choices: Array[DialogueChoice]

class DialogueChoice extends Resource:
    @export var text: String
    @export var next_dialogue_id: String
    @export var condition: String  # Optional: GDScript expression
```

### 9. Inventory System (Resource + Signals)

```gdscript
class_name Inventory
extends Resource
## Container for inventory items with signals

signal item_added(item: ItemData, slot: int)
signal item_removed(item: ItemData, slot: int)
signal inventory_changed

@export var slots: Array[ItemStack]
@export var max_slots: int = 20

func add_item(item: ItemData, amount: int = 1) -> int:
    # Try stacking first
    for i in slots.size():
        if slots[i] and slots[i].item == item:
            var space: int = item.max_stack - slots[i].count
            var added: int = min(amount, space)
            slots[i].count += added
            amount -= added
            if added > 0:
                item_added.emit(item, i)
            if amount <= 0:
                inventory_changed.emit()
                return 0

    # Add to empty slots
    while amount > 0 and slots.size() < max_slots:
        var stack := ItemStack.new()
        stack.item = item
        stack.count = min(amount, item.max_stack)
        amount -= stack.count
        slots.append(stack)
        item_added.emit(item, slots.size() - 1)

    inventory_changed.emit()
    return amount  # Remainder that didn't fit
```

### 10. Input Mapping

```gdscript
# project.godot input section or via code:
func _ready() -> void:
    # Add action if it doesn't exist
    if not InputMap.has_action("interact"):
        InputMap.add_action("interact")
        var event := InputEventKey.new()
        event.keycode = KEY_E
        InputMap.action_add_event("interact", event)

# Using input:
func _physics_process(delta: float) -> void:
    var direction: Vector2 = Input.get_vector(
        "move_left", "move_right", "move_up", "move_down"
    )
    velocity = direction * speed
    move_and_slide()

func _unhandled_input(event: InputEvent) -> void:
    if event.is_action_pressed("interact"):
        _interact()
        get_viewport().set_input_as_handled()
```

---

## 8. Testing with Claude Code

### GUT (Godot Unit Testing)

**Installation:**
1. Download from Godot Asset Library (search "GUT - Godot Unit Testing (Godot 4)")
2. Or clone: `git clone https://github.com/bitwes/Gut.git` and copy `addons/gut/` to your project
3. Enable plugin: Project Settings -> Plugins -> Enable "Gut"

**Writing tests:**
```gdscript
extends GutTest
## Tests for Player controller

var _player: Player

func before_each() -> void:
    _player = preload("res://scenes/player.tscn").instantiate()
    add_child_autofree(_player)

func test_initial_health() -> void:
    assert_eq(_player._health, 100, "Player should start with 100 health")

func test_take_damage() -> void:
    _player.take_damage(30)
    assert_eq(_player._health, 70, "Health should be 70 after 30 damage")

func test_death_signal() -> void:
    watch_signals(_player)
    _player.take_damage(100)
    assert_signal_emitted(_player, "died")

func test_movement() -> void:
    _player.velocity.x = 200
    _player._physics_process(0.016)
    assert_gt(_player.position.x, 0, "Player should move right")
```

**Running from command line (Claude Code can execute this):**
```bash
godot --headless -d -s --path . addons/gut/gut_cmdln.gd \
    -gdir=res://test -ginclude_subdirs -gexit
```

### GdUnit4 (Alternative)

**Installation:**
```bash
# Via Godot Asset Library or:
git clone https://github.com/godot-gdunit-labs/gdUnit4.git
# Copy addons/gdUnit4/ to project
```

**Writing tests:**
```gdscript
class_name PlayerTest
extends GdUnitTestSuite

var _player: Player

func before_test() -> void:
    _player = auto_free(Player.new())
    add_child(_player)

func test_initial_state() -> void:
    assert_that(_player._state).is_equal(Player.PlayerState.IDLE)

func test_damage_reduces_health() -> void:
    _player.take_damage(25)
    assert_int(_player._health).is_equal(75)
```

### Headless Test Execution

For CI and Claude Code integration:

```bash
# Step 1: Import assets (required on fresh clone)
godot --headless --import --quit

# Step 2: Run GUT tests headlessly
GODOT_DISABLE_LEAK_CHECKS=1 godot --headless -d \
    --display-driver headless \
    --audio-driver Dummy \
    --disable-render-loop \
    --path . \
    -s res://addons/gut/gut_cmdln.gd \
    -gdir=res://test \
    -ginclude_subdirs \
    -gexit
```

`GODOT_DISABLE_LEAK_CHECKS=1` prevents RID leak warnings from causing false negatives in CI.

### Screenshot-Based Testing

Using Godot's `--write-movie` flag for visual verification:

```bash
# Capture 5 seconds at 10 FPS
mkdir -p screenshots/test_run
godot --headless --write-movie screenshots/test_run/frame.png \
    --fixed-fps 10 --quit-after 50 \
    --script test/test_gameplay.gd
```

The test script must extend `SceneTree`:
```gdscript
extends SceneTree

var _frame: int = 0
var _cam: Camera2D

func _initialize() -> void:
    var scene: PackedScene = load("res://scenes/main.tscn")
    var root = scene.instantiate()
    root.get_viewport().add_child(root)
    _cam = Camera2D.new()
    _cam.make_current()
    root.add_child(_cam)

func _process(delta: float) -> bool:
    _frame += 1
    # Move camera, simulate input, verify assertions
    if _frame == 10:
        Input.action_press("move_right")
    if _frame == 30:
        Input.action_release("move_right")
        var player: Node2D = root.get_node("Player")
        if player.position.x < 50:
            print("ASSERT FAIL: Player should have moved right")
        else:
            print("ASSERT PASS: Player moved correctly")
    return false  # Return false to keep running
```

---

## 9. Debugging with Claude Code

### Common GDScript Errors and Diagnosis

**1. Parser Error (syntax)**
```
ERROR: Parser Error: Expected end of statement after expression, found "Identifier" instead.
  at: res://scripts/player.gd:42
```
Claude reads the error, goes to line 42, fixes the syntax.

**2. Invalid call / method not found**
```
ERROR: Invalid call. Nonexistent function 'instantiate' in base 'Resource'.
```
This means `load()` returned `Resource`, not `PackedScene`. Fix: add explicit type annotation.

**3. Cannot infer type from Variant**
```
ERROR: Cannot infer the type of the variable "x" because the value doesn't have a set type.
```
Replace `:=` with explicit type or untyped `=`.

**4. Node not found**
```
ERROR: Node not found: "Sprite2D" (relative to "/root/Player").
```
Check the scene tree -- the node might be named differently, or `@onready` is being accessed before `_ready()`.

**5. Collision state during query flush**
```
ERROR: Can't change state while flushing queries.
```
Use `set_deferred("disabled", false)` instead of directly modifying collision shapes in signal callbacks.

### Debugging Workflow

1. **Run headless validation:**
   ```bash
   timeout 60 godot --headless --quit 2>&1
   ```
   This catches all parse errors across the entire project.

2. **Read error output** -- Claude parses Godot's stderr/stdout for error lines

3. **Common error patterns:**
   - `Parser Error` -- syntax error, fix the indicated line
   - `Invalid call` -- wrong node type or API usage
   - `Cannot infer type` -- `:=` with Variant-returning function
   - Script hangs -- missing `quit()` in headless script
   - `Nonexistent function` -- Godot 3 vs 4 API difference

4. **Using print_debug():**
   ```gdscript
   print_debug("Player position: ", position, " velocity: ", velocity)
   ```
   `print_debug()` includes the script name, function, and line number.

5. **Remote debugger** (if using GoPeak MCP):
   ```
   "Set a breakpoint at scripts/player.gd:42"
   "Continue execution and show stack trace when hit"
   "Inspect the _health variable"
   ```

6. **Runtime scene tree inspection** (GoPeak MCP):
   ```
   "Inspect live scene tree and report nodes with missing scripts"
   "Show runtime properties of the Player node"
   ```

---

## 10. CLAUDE.md Template for Godot Projects

```markdown
# [Game Name]

## Engine
Godot 4.4+ (GDScript)

## Game Description
[2-3 sentence description of the game]

## Project Structure
```
res://
  project.godot
  scenes/           # .tscn scene files
    main.tscn        # Main/entry scene
    player.tscn      # Player character
    ui/              # UI scenes
  scripts/           # .gd script files
    autoloads/       # Singleton scripts
      events.gd       # Event bus
      game_state.gd   # Global game state
      save_manager.gd # Save/load
      audio_manager.gd # Audio
    components/      # Reusable behavior scripts
    ui/              # UI scripts
  assets/
    sprites/         # 2D art
    audio/sfx/       # Sound effects
    audio/music/     # Music tracks
    fonts/           # Font files
    shaders/         # Shader files
  addons/            # Plugins (GUT, etc.)
  test/              # Test scripts
```

## Conventions

### GDScript
- Always use static typing (`: Type` on all variables, parameters, return types)
- Never use `:=` with polymorphic math functions (abs, clamp, min, max, lerp, etc.)
  Use explicit types: `var x: float = abs(y)` not `var x := abs(y)`
- Never use `:=` with Array/Dictionary element access
- Use `load()` not `preload()` for runtime loading
- Type `load()` calls: `var scene: PackedScene = load("res://...")`
- Use `=` (not `:=`) with `instantiate()`: `var node = scene.instantiate()`
- Prefix private variables and methods with `_`
- Signal handlers prefixed with `_on_`
- Use Godot 4 signal syntax: `signal.connect(callable)`, `signal.emit()`
- Script ordering: signals > enums > constants > exports > onready > state > lifecycle > public > private > handlers

### Scenes
- Scene files named in snake_case: `player_character.tscn`
- Node names in PascalCase: `PlayerCharacter`, `HealthBar`
- One script per scene root node
- Prefer composition (child nodes) over inheritance

### Signals
- "Signal up, call down" -- children emit signals, parents call methods
- Connect signals in `_ready()`, never in scene builders
- Use Event Bus autoload only for truly global events (3-5 signals max)
- Name signals in past tense: `health_changed`, `enemy_died`

### Node Communication
- `$NodeName` for direct children only
- `%UniqueNode` for scene-unique nodes
- `@export var target: NodeType` for configurable references
- `get_tree().get_nodes_in_group("group")` for cross-cutting queries
- Never use `get_node("../../SomeNode")` (fragile paths)

### Autoloads (limit to 5)
1. Events -- signal-only event bus
2. GameState -- global game state
3. SaveManager -- save/load lifecycle
4. AudioManager -- pooled audio playback
5. SceneManager -- scene transitions with fade

### Assets
- Sprites: PNG, power-of-2 dimensions preferred
- Audio: OGG for music, WAV for short SFX
- Use .tres (text) for resources, not .res (binary)

## Build & Test
```bash
# Validate all scripts (no parse errors)
godot --headless --quit 2>&1

# Import assets (after adding new files)
godot --headless --import --quit

# Run GUT tests
godot --headless -d -s --path . addons/gut/gut_cmdln.gd \
    -gdir=res://test -ginclude_subdirs -gexit

# Export (after configuring export presets)
godot --headless --export-release "Linux" builds/linux/game.x86_64
```

## Input Actions
| Action | Default Key | Description |
|--------|------------|-------------|
| move_left | Left Arrow / A | Move player left |
| move_right | Right Arrow / D | Move player right |
| move_up | Up Arrow / W | Move player up |
| move_down | Down Arrow / S | Move player down |
| jump | Space | Jump |
| interact | E | Interact with objects |
| attack | Left Click | Attack |
| pause | Escape | Pause menu |

## Collision Layers
| Layer | Name | Used By |
|-------|------|---------|
| 1 | World | Terrain, walls, platforms |
| 2 | Player | Player character |
| 3 | Enemies | Enemy characters |
| 4 | Projectiles | Bullets, arrows |
| 5 | Pickups | Items, powerups |
| 6 | Triggers | Area2D triggers |

Note: collision_layer in code is a bitmask. Layer 1 = 1, Layer 2 = 2, Layer 3 = 4, Layer 4 = 8.

## Known Gotchas
- `@onready` vars are null during `_init()` -- store params as plain vars, apply in `_ready()`
- `queue_free()` leaves node in tree until frame end -- use `free()` when immediately replacing
- Changing collision shape `.disabled` in signal callbacks causes error -- use `set_deferred()`
- Camera2D: use `make_current()` after node is in scene tree, not `current = true`
- `get_path()` is a built-in Node method -- name yours `get_track_path()` etc.
- Value types (Vector2, float, etc.) are copied on function call -- modifications inside function don't affect caller
```

---

## 11. Godot-Specific Tips for Claude Code

### Context That Helps Claude Write Better Code

1. **Always include the node tree** when asking about scene-specific code. Claude needs to know what nodes exist and their types.

2. **Include class_name and signal declarations** at the top of related scripts.

3. **Specify the exact Godot version** (4.4, 4.5, etc.) -- APIs change between minor versions.

4. **Describe the game architecture** -- which autoloads exist, what patterns you use (state machine, ECS, etc.).

### Static Typing Improves Everything

Static typing in GDScript provides:
- **Performance:** Typed code runs 40%+ faster in release builds via optimized opcodes
- **Claude's code quality:** Type annotations give Claude more context about intent, producing fewer errors
- **Error catching:** Type mismatches caught at compile time, not runtime
- **Better completion:** The editor and LSP give better suggestions with types

Enable the editor setting: Text Editor -> Completion -> Add Type Hints.

### Composition Over Inheritance

Godot's scene tree naturally supports composition. Prefer building entities from component nodes:

```
Enemy (CharacterBody2D)
  +-- HealthComponent (Node)
  +-- HitboxComponent (Area2D)
  +-- AIComponent (Node)
  +-- AnimationComponent (AnimatedSprite2D)
```

Each component is a reusable scene/script. This is better than deep inheritance hierarchies:

```
# BAD: Deep inheritance
Enemy -> MovingEnemy -> FlyingEnemy -> FlyingShootingEnemy

# GOOD: Composition
Enemy = CharacterBody2D + HealthComponent + AIComponent + (optional) FlyingComponent + (optional) ShootingComponent
```

### Groups for Cross-Cutting Queries

Use groups like tags, not containers:

```gdscript
# Tag nodes
add_to_group("enemies")
add_to_group("damageable")
add_to_group("persistent")  # Survives scene changes

# Query all enemies
var enemies: Array[Node] = get_tree().get_nodes_in_group("enemies")

# Call method on all damageable nodes
get_tree().call_group("damageable", "take_damage", 10)
```

### Autoloads: Less is More

Limit autoloads to 3-5 singletons:
- **Events** -- signal-only event bus for global events
- **GameState** -- score, level, player stats
- **SaveManager** -- save/load with Resource serialization
- **AudioManager** -- pooled playback with bus routing
- **SceneManager** -- transitions with fade effects

Do not create autoloads for things that should be node-level (player controller, enemy AI, UI logic). The risk of global singletons is that as code grows, it becomes hard to track where data is modified.

### @tool Scripts for Editor Automation

Claude can generate @tool scripts that run in the editor for level design and prototyping:

```gdscript
@tool
extends Node2D
## Visualizes patrol path in editor

@export var patrol_points: Array[Vector2] = []
@export var color: Color = Color.GREEN

func _draw() -> void:
    if patrol_points.size() < 2:
        return
    for i in patrol_points.size() - 1:
        draw_line(patrol_points[i], patrol_points[i + 1], color, 2.0)
    # Draw closing line
    draw_line(patrol_points[-1], patrol_points[0], color, 2.0, true)

func _process(_delta: float) -> void:
    if Engine.is_editor_hint():
        queue_redraw()
```

Important @tool rules:
- Any script used by a @tool script must also be @tool
- Changes are permanent (no automatic undo)
- Use `Engine.is_editor_hint()` to separate editor-only logic from gameplay
- @tool is inherited -- child scripts run in editor too (add @tool explicitly to be clear)

---

## 12. Godot CLI Reference for Claude Code

### Essential Commands

```bash
# Validate project (parse check all scripts)
godot --headless --quit 2>&1

# Import assets (required after adding new files)
godot --headless --import --quit

# Run project (debug mode, captures output)
godot --headless -d --path /path/to/project 2>&1

# Run a specific script (scene builder, test, automation)
godot --headless --script res://scripts/build_scene.gd

# Export for Linux
godot --headless --export-release "Linux" builds/linux/game.x86_64

# Export for Windows
godot --headless --export-release "Windows Desktop" builds/windows/game.exe

# Export for macOS
godot --headless --export-release "macOS" builds/mac/game.dmg

# Export for Web
godot --headless --export-release "Web" builds/web/index.html

# Generate API documentation
godot --doctool docs/

# Check Godot version
godot --version
```

### Screenshot and Video Capture

```bash
# Capture screenshots (PNG frames)
godot --headless --write-movie screenshots/frame.png \
    --fixed-fps 10 --quit-after 50 \
    --script test/test_scene.gd

# Capture video (AVI, convert to MP4)
godot --write-movie video/output.avi \
    --fixed-fps 30 --quit-after 900 \
    --script test/presentation.gd

# Convert AVI to MP4 (if ffmpeg available)
ffmpeg -i video/output.avi \
    -c:v libx264 -pix_fmt yuv420p -crf 28 -preset slow \
    -vf "scale='min(1280,iw)':-2" \
    -movflags +faststart \
    video/gameplay.mp4
```

### Headless Mode Notes

- Frame 0 of `--write-movie` renders before `_process()` runs -- camera position set in `_process()` appears on frame 1
- `--quit-after N` is frame count, not seconds. At `--fixed-fps 10`, 50 frames = 5 seconds
- `--fixed-fps` below 10 breaks physics (delta too large, tunneling and erratic behavior)
- Static scenes: `--fixed-fps 1` is fine
- Dynamic scenes: `--fixed-fps 10` minimum
- Missing `quit()` in headless scripts causes the process to hang forever -- always use `timeout`
- `await` during `--write-movie` advances the frame counter each tick -- use `_physics_process` frame counter instead

### Running on Headless Linux (CI/VMs)

```bash
# With GPU (hardware Vulkan)
DISPLAY=:0 godot --rendering-method forward_plus --write-movie ...

# Without GPU (software rendering via lavapipe)
xvfb-run -a -s '-screen 0 1280x720x24' godot --rendering-driver vulkan --write-movie ...
```

---

## 13. Building Godot Plugins with Claude Code

### Plugin Structure

```
addons/
  my_plugin/
    plugin.cfg          # Plugin metadata (required)
    plugin.gd           # Main EditorPlugin script (required)
    icons/              # Custom icons
    scenes/             # Plugin UI scenes
    scripts/            # Plugin scripts
```

### plugin.cfg

```ini
[plugin]
name="My Plugin"
description="A helpful plugin for game development"
author="Your Name"
version="1.0.0"
script="plugin.gd"
```

### EditorPlugin Base

```gdscript
@tool
extends EditorPlugin

var _dock: Control

func _enter_tree() -> void:
    # Called when plugin is activated
    _dock = preload("res://addons/my_plugin/scenes/dock.tscn").instantiate()
    add_control_to_dock(DOCK_SLOT_LEFT_UL, _dock)

func _exit_tree() -> void:
    # Called when plugin is deactivated -- clean up
    remove_control_from_docks(_dock)
    _dock.queue_free()

func _has_main_screen() -> bool:
    return false  # True if plugin adds a main screen tab

func _get_plugin_name() -> String:
    return "My Plugin"
```

### Custom Inspector Plugin

```gdscript
@tool
extends EditorInspectorPlugin

func _can_handle(object: Object) -> bool:
    return object is MyCustomResource

func _parse_property(object: Object, type: Variant.Type,
        name: String, hint_type: PropertyHint,
        hint_string: String, usage_flags: int, wide: bool) -> bool:
    if name == "custom_property":
        var editor := CustomPropertyEditor.new()
        add_property_editor(name, editor)
        return true  # We handled this property
    return false  # Let default inspector handle it
```

### Custom Dock Plugin

```gdscript
@tool
extends EditorPlugin

var _dock: Control

func _enter_tree() -> void:
    _dock = Control.new()
    _dock.name = "Level Tools"

    var button := Button.new()
    button.text = "Generate Level"
    button.pressed.connect(_on_generate_pressed)
    _dock.add_child(button)

    add_control_to_dock(DOCK_SLOT_RIGHT_UL, _dock)

func _exit_tree() -> void:
    remove_control_from_docks(_dock)
    _dock.queue_free()

func _on_generate_pressed() -> void:
    # Generate level procedurally
    var undo_redo: EditorUndoRedoManager = get_undo_redo()
    undo_redo.create_action("Generate Level")
    # ... add undo/redo steps ...
    undo_redo.commit_action()
```

### Publishing to Asset Library

1. Create a `LICENSE` file in the addon directory
2. Create a `.gitattributes` to exclude non-essential files
3. Tag a release on GitHub
4. Submit through the Godot Asset Library website (https://godotengine.org/asset-library/asset)
5. Fill in: title, description, category, license, repository URL, download URL

---

## 14. CI/CD with GitHub Actions

### Basic Build and Test Workflow

```yaml
name: Godot CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    container:
      image: barichello/godot-ci:4.4
    steps:
      - uses: actions/checkout@v4

      - name: Import project
        run: godot --headless --import --quit

      - name: Run tests
        env:
          GODOT_DISABLE_LEAK_CHECKS: "1"
        run: |
          godot --headless -d \
            --display-driver headless \
            --audio-driver Dummy \
            --disable-render-loop \
            --path . \
            -s res://addons/gut/gut_cmdln.gd \
            -gdir=res://test \
            -ginclude_subdirs \
            -gexit

  export:
    needs: test
    runs-on: ubuntu-latest
    container:
      image: barichello/godot-ci:4.4
    strategy:
      matrix:
        platform:
          - { name: "Linux", path: "builds/linux/game.x86_64" }
          - { name: "Windows Desktop", path: "builds/windows/game.exe" }
          - { name: "Web", path: "builds/web/index.html" }
    steps:
      - uses: actions/checkout@v4

      - name: Import project
        run: godot --headless --import --quit

      - name: Create build directory
        run: mkdir -p $(dirname ${{ matrix.platform.path }})

      - name: Export
        run: |
          godot --headless --export-release \
            "${{ matrix.platform.name }}" \
            ${{ matrix.platform.path }}

      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: ${{ matrix.platform.name }}
          path: builds/
```

### Using Dedicated GitHub Actions

**godot-ci action (simplified):**
```yaml
- name: Export game
  uses: firebelley/godot-ci@v1
  with:
    godot_version: 4.4
    export_preset: "Linux"
    export_path: "builds/linux/game.x86_64"
```

**Setup Godot action (for custom workflows):**
```yaml
- name: Setup Godot
  uses: chickensoft-games/setup-godot@v1
  with:
    version: 4.4.0
    use-dotnet: false
```

**GUT CI action (one-liner):**
```yaml
- name: Run GUT tests
  uses: ceceppa/godot-gut-ci@main
```

### Docker Images

The primary Docker image is `barichello/godot-ci` which includes:
- Godot Engine (headless)
- Export templates for all platforms
- Configured for CI environments

Available tags match Godot versions: `4.4`, `4.3`, `4.2`, etc.

### Export Prerequisites

Before CI export works, you must:
1. Create export presets in the Godot editor (Project -> Export)
2. Commit `export_presets.cfg` to your repository
3. Ensure all export templates are available in the CI image

---

## 15. Advanced Patterns and Architecture

### Node-Based State Machine (Production Pattern)

```gdscript
class_name StateMachine
extends Node
## Generic state machine that manages State child nodes

@export var initial_state: State

var current_state: State
var _states: Dictionary = {}  # StringName -> State

func _ready() -> void:
    for child in get_children():
        if child is State:
            _states[child.name] = child
            child.finished.connect(_on_state_finished)
    if initial_state:
        current_state = initial_state
        current_state.enter()

func _process(delta: float) -> void:
    if current_state:
        current_state.update(delta)

func _physics_process(delta: float) -> void:
    if current_state:
        current_state.physics_update(delta)

func _unhandled_input(event: InputEvent) -> void:
    if current_state:
        current_state.handle_input(event)

func transition_to(state_name: StringName) -> void:
    if not _states.has(state_name):
        push_error("State '%s' not found" % state_name)
        return
    if current_state:
        current_state.exit()
    current_state = _states[state_name]
    current_state.enter()

func _on_state_finished(next_state: StringName) -> void:
    transition_to(next_state)
```

State base class:
```gdscript
class_name State
extends Node
## Base class for state machine states

signal finished(next_state: StringName)

func enter() -> void:
    pass

func exit() -> void:
    pass

func handle_input(_event: InputEvent) -> void:
    pass

func update(_delta: float) -> void:
    pass

func physics_update(_delta: float) -> void:
    pass
```

### Resource-Based Data Pattern

For items, abilities, enemy definitions -- anything data-driven:

```gdscript
class_name ItemData
extends Resource
## Definition for an inventory item

@export var id: String
@export var display_name: String
@export_multiline var description: String
@export var icon: Texture2D
@export var max_stack: int = 99
@export_enum("Consumable", "Equipment", "Quest", "Material") var category: int
@export var value: int = 0
@export var effects: Array[ItemEffect]

class ItemEffect extends Resource:
    @export_enum("Heal", "Damage", "Buff", "Debuff") var type: int
    @export var amount: int
    @export var duration: float
```

Create instances as `.tres` files in the editor or programmatically:
```gdscript
var potion := ItemData.new()
potion.id = "health_potion"
potion.display_name = "Health Potion"
potion.max_stack = 10
ResourceSaver.save(potion, "res://data/items/health_potion.tres")
```

### Tween-Based Juice

```gdscript
## Reusable juice effects
class_name Juice

static func hit_flash(node: CanvasItem, duration: float = 0.1) -> void:
    var tween: Tween = node.create_tween()
    tween.tween_property(node, "modulate", Color.RED, duration * 0.5)
    tween.tween_property(node, "modulate", Color.WHITE, duration * 0.5)

static func scale_bounce(node: Node2D, amount: float = 1.3, duration: float = 0.2) -> void:
    var tween: Tween = node.create_tween()
    tween.tween_property(node, "scale", Vector2.ONE * amount, duration * 0.3)
    tween.set_ease(Tween.EASE_OUT)
    tween.tween_property(node, "scale", Vector2.ONE, duration * 0.7)
    tween.set_ease(Tween.EASE_IN_OUT)

static func shake(node: Node2D, intensity: float = 5.0, duration: float = 0.3) -> void:
    var original_pos: Vector2 = node.position
    var tween: Tween = node.create_tween()
    var steps: int = int(duration / 0.03)
    for i in steps:
        var offset := Vector2(randf_range(-intensity, intensity), randf_range(-intensity, intensity))
        intensity *= 0.9  # Decay
        tween.tween_property(node, "position", original_pos + offset, 0.03)
    tween.tween_property(node, "position", original_pos, 0.03)
```

### Shaders for Claude Code

Claude can write Godot shaders (similar to GLSL). For AI development, code shaders are more practical than visual shaders because Claude can read/write them:

```gdscript
// Simple outline shader (in .gdshader file)
shader_type canvas_item;

uniform vec4 outline_color : source_color = vec4(0.0, 0.0, 0.0, 1.0);
uniform float outline_width : hint_range(0.0, 10.0) = 1.0;

void fragment() {
    vec4 col = texture(TEXTURE, UV);
    if (col.a > 0.0) {
        COLOR = col;
    } else {
        float a = 0.0;
        a += texture(TEXTURE, UV + vec2(-outline_width, 0) * TEXTURE_PIXEL_SIZE).a;
        a += texture(TEXTURE, UV + vec2(outline_width, 0) * TEXTURE_PIXEL_SIZE).a;
        a += texture(TEXTURE, UV + vec2(0, -outline_width) * TEXTURE_PIXEL_SIZE).a;
        a += texture(TEXTURE, UV + vec2(0, outline_width) * TEXTURE_PIXEL_SIZE).a;
        if (a > 0.0) {
            COLOR = outline_color;
        } else {
            COLOR = col;
        }
    }
}
```

Apply via .tres:
```
[gd_resource type="ShaderMaterial" load_steps=2 format=3]

[ext_resource type="Shader" path="res://assets/shaders/outline.gdshader" id="1_abc"]

[resource]
shader = ExtResource("1_abc")
shader_parameter/outline_color = Color(0, 0, 0, 1)
shader_parameter/outline_width = 2.0
```

Visual shaders are stored as `.tres` files (text-based), so Claude can technically edit them, but the node graph format is harder for AI to reason about. Prefer code shaders for Claude Code workflows.

---

## 16. Common Mistakes and How to Prevent Them

### Mistakes Claude Makes (add to CLAUDE.md)

| Mistake | Prevention Rule |
|---------|----------------|
| `:=` with `abs()`, `clamp()`, `min()`, `max()`, `lerp()` | Use explicit type: `var x: float = abs(y)` |
| `:=` with array/dict access | Use `var x: Type = arr[i]` or `var x = arr[i]` |
| `:=` with `instantiate()` | Use `var node = scene.instantiate()` |
| `load()` without type annotation | Use `var scene: PackedScene = load(...)` |
| Godot 3 signal syntax | Use `signal.connect(callable)` not `connect("name", target, "method")` |
| Python list comprehensions | Use `array.filter()` and `array.map()` |
| `len(array)` | Use `array.size()` |
| f-strings | Use `"text %s" % value` |
| try/except | GDScript has no exception handling |
| `preload()` in headless scripts | Use `load()` (preload fails in headless) |
| Connecting signals in scene builders | Signals connect in `_ready()`, not at build time |
| `@onready` access in `_init()` | Store params as vars, apply to nodes in `_ready()` |
| Modifying collision in signal callbacks | Use `set_deferred()` |
| Deep node paths `../../Node` | Use groups, exports, or unique nodes |
| Mixing 2D and 3D nodes in same scene | Use exclusively 2D or 3D node types |
| `look_at()` in scene builder `_initialize()` | Use `rotation_degrees` (spatial methods fail without tree) |
| Missing `quit()` in headless scripts | Always call `quit()` or use `timeout` |

### Mistakes Developers Make

| Mistake | Prevention |
|---------|------------|
| Complete cognitive offloading | Understand every script Claude generates before committing |
| Vague prompts | Be specific: node types, property values, exact behavior |
| Not validating | Always run `godot --headless --quit 2>&1` after changes |
| Too many autoloads | Limit to 3-5 singletons |
| Deep inheritance hierarchies | Use composition (child nodes) instead |
| Not using static typing | Enable from project start, significantly improves code quality |
| Not including node tree context | Always tell Claude the scene structure when asking about scene code |
| Ignoring Godot editor for visual work | Claude + CLI is great for code, but use the editor for level design and visual tuning |

---

## 17. Sources

### Primary References

- [Godot Engine Documentation](https://docs.godotengine.org/en/stable/) -- Official documentation
- [htdt/godogen](https://github.com/htdt/godogen) -- Claude Code skills for automated Godot game generation
- [Coding-Solo/godot-mcp](https://github.com/Coding-Solo/godot-mcp) -- MCP server for Godot Engine
- [GoPeak/HaD0Yun godot-mcp](https://github.com/HaD0Yun/godot-mcp) -- 110+ tool MCP server for Godot
- [TSCN File Format Documentation](https://docs.godotengine.org/en/4.4/contributing/development/file_formats/tscn.html) -- Text scene format specification

### Articles and Tutorials

- [Why AI Writes Better Game Code in Godot Than in Unity](https://dev.to/mistyhx/why-ai-writes-better-game-code-in-godot-than-in-unity-10hf) -- File format comparison and AI advantages
- [Building an RTS in Godot: What if Claude Writes ALL Code?](https://dev.to/datadeer/part-1-building-an-rts-in-godot-what-if-claude-writes-all-code-49f9) -- Practical experiment and lessons learned
- [Godot Signals Complete Guide](https://generalistprogrammer.com/tutorials/godot-signals-complete-guide-scene-communication) -- Signal patterns and best practices
- [Node Communication: The Right Way](https://kidscancode.org/godot_recipes/4.x/basics/node_communication/index.html) -- Signal up, call down pattern
- [Audio Manager Pattern](https://kidscancode.org/godot_recipes/4.x/audio/audio_manager/index.html) -- Autoload audio pool
- [Best Practices with Godot Signals](https://www.gdquest.com/tutorial/godot/best-practices/signals/) -- GDQuest signal guide
- [Static Typing in GDScript](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/static_typing.html) -- Performance and quality benefits
- [Project Organization](https://docs.godotengine.org/en/stable/tutorials/best_practices/project_organization.html) -- Directory structure guide
- [Composition in Godot 4](https://www.gotut.net/composition-in-godot-4/) -- Scene composition patterns
- [Saving and Loading with Resources](https://www.gdquest.com/library/save_game_godot4/) -- Resource-based save system

### Claude Code Skills and Tools

- [Godot GDScript Patterns Skill](https://playbooks.com/skills/sickn33/antigravity-awesome-skills/godot-gdscript-patterns) -- Production-ready GDScript patterns
- [Claude-GDSkill](https://github.com/Kothulhu94/Claude-GDSkill) -- Comprehensive Claude skill for Godot 4.5
- [Godot Expert Skill](https://mcpmarket.com/tools/skills/godot-game-development-expert) -- Game development expert skill
- [GDScript Cheatsheet](https://school.gdquest.com/cheatsheets/gdscript) -- GDQuest quick reference

### Testing and CI/CD

- [GUT (Godot Unit Testing)](https://github.com/bitwes/Gut) -- Unit testing framework
- [GdUnit4](https://github.com/godot-gdunit-labs/gdUnit4) -- Alternative testing framework with scene testing
- [godot-ci Docker Image](https://github.com/abarichello/godot-ci) -- Docker image for CI/CD
- [Godot GUT CI Action](https://github.com/marketplace/actions/godot-gut-ci) -- GitHub Action for GUT tests
- [Setup Godot Action](https://github.com/chickensoft-games/setup-godot) -- GitHub Action to install Godot
- [CI-Tested GUT for Godot 4](https://medium.com/@kpicaza/ci-tested-gut-for-godot-4-fast-green-and-reliable-c56f16cde73d) -- CI pipeline guide

### Debugging and Plugin Development

- [Overview of Debugging Tools](https://docs.godotengine.org/en/stable/tutorials/scripting/debug/overview_of_debugging_tools.html) -- Official debugging guide
- [Making Plugins](https://docs.godotengine.org/en/stable/tutorials/plugins/editor/making_plugins.html) -- EditorPlugin development
- [Running Code in the Editor](https://docs.godotengine.org/en/stable/tutorials/plugins/running_code_in_the_editor.html) -- @tool scripts
- [Command Line Tutorial](https://docs.godotengine.org/en/4.4/tutorials/editor/command_line_tutorial.html) -- CLI reference
- [Using VisualShaders](https://docs.godotengine.org/en/stable/tutorials/shaders/visual_shaders.html) -- Shader guide

### Design Philosophy

- [Godot's Design Philosophy](https://docs.godotengine.org/en/stable/getting_started/introduction/godot_design_philosophy.html) -- Core architectural principles
- [Design Patterns in Godot](https://www.gdquest.com/tutorial/godot/design-patterns/intro-to-design-patterns/) -- GDQuest design patterns
- [Finite State Machine Pattern](https://www.gdquest.com/tutorial/godot/design-patterns/finite-state-machine/) -- FSM implementation
- [Events Bus Singleton](https://www.gdquest.com/tutorial/godot/design-patterns/event-bus-singleton/) -- Event bus pattern
- [Autoloads vs Internal Nodes](https://docs.godotengine.org/en/stable/tutorials/best_practices/autoloads_versus_internal_nodes.html) -- When to use autoloads

### News and Community

- [Godogen GIGAZINE Coverage](https://gigazine.net/gsc_news/en/20260317-godogen/) -- Godogen announcement
- [Hacker News: Claude Code Skills for Godot](https://news.ycombinator.com/item?id=47400868) -- Community discussion
- [Claude Code Builds Godot Games](https://aiproductivity.ai/news/claude-code-builds-godot-games-single-prompt/) -- AI productivity coverage
- [GDAI MCP Server](https://gdaimcp.com/docs/installation) -- Alternative MCP implementation
- [Custom Resources are OP](https://ezcha.net/news/3-1-23-custom-resources-are-op-in-godot-4) -- Resource pattern deep dive
