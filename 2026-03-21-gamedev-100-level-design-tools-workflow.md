# Level Design Tools & Workflows — Deep Research

**Date:** 2026-03-21
**Scope:** External tools (LDtk, Tiled), engine-native systems (Godot TileMap, CSG), custom editors, greyboxing, iteration workflow, version control, collaboration, streaming/chunking, AI navigation
**Confidence:** High (primary sources: official docs, engine documentation, community best practices)
**Cynefin:** Complicated — established patterns with multiple valid approaches depending on project constraints

---

## Table of Contents

1. [LDtk Deep Dive](#1-ldtk-deep-dive)
2. [Tiled Deep Dive](#2-tiled-deep-dive)
3. [Godot TileMap System](#3-godot-tilemap-system)
4. [In-Engine Level Editors](#4-in-engine-level-editors)
5. [Greyboxing Tools](#5-greyboxing-tools)
6. [Level Design Iteration Workflow](#6-level-design-iteration-workflow)
7. [Version Control for Level Files](#7-version-control-for-level-files)
8. [Collaborative Level Design](#8-collaborative-level-design)
9. [Level Streaming and Chunking](#9-level-streaming-and-chunking)
10. [Level Design for AI](#10-level-design-for-ai)

---

## 1. LDtk Deep Dive

**Source:** [ldtk.io](https://ldtk.io/) | [GitHub: deepnight/ldtk](https://github.com/deepnight/ldtk)

LDtk (Level Designer Toolkit) is an open-source 2D level editor created by Sebastien Benard, the director of Dead Cells. Built from 20+ years of game development experience, it prioritizes user-friendliness and a fast iteration loop over feature exhaustiveness.

### 1.1 Core Architecture

LDtk organizes data into a strict hierarchy:

```
Project (.ldtk)
  └── World(s)
       └── Level(s)
            └── Layer Instance(s)
                 ├── IntGrid layers (collision, metadata)
                 ├── Tile layers (manual tile placement)
                 ├── Auto-layers (rule-driven tile placement)
                 └── Entity layers (game objects)
```

**Definitions vs. Instances:** LDtk separates *definitions* (blueprints: layer types, entity types, enums, tilesets) from *instances* (actual placed data per level). Definitions live in the `defs` block of the JSON; instances live per-level in the `levels` array. Important data from definitions is duplicated into instance fields prefixed with double underscores (e.g., `__identifier`, `__type`) for convenience during parsing.

### 1.2 Autotiling Rules

LDtk's autotiling system is its standout feature. Auto-layers are IntGrid layers with an attached tileset and a set of rules that paint tiles automatically based on the IntGrid cell values.

**How rules work:**
- Each rule is a grid pattern (internally ranging from 1x1 up to 9x9, auto-optimized by LDtk based on actual rule layout).
- The rule pattern specifies conditions for surrounding cells (e.g., "this cell is solid, neighbor above is empty").
- When the pattern matches, the associated tile(s) are placed.
- Rules execute top-to-bottom within their group; first match wins unless stacking is enabled.

**Rules Assistant:**
The built-in Rules Assistant dramatically simplifies autotile setup. You fill layouts on the left side using your own tiles, and LDtk generates all the necessary rules automatically. If you don't draw all orientations, the assistant fills gaps using symmetry rules. Options include:
- Allow/disallow tile stacking
- Symmetry axis controls (horizontal, vertical, both)
- Out-of-bounds policy (per rule group, configurable via right-click)

**Rule Groups:**
- Rules are organized into named groups with custom icons and colors.
- Groups can be collapsed, reordered, toggled on/off.
- Out-of-bounds policy is configurable per group (what happens at level edges — treat as empty, treat as solid, extend, etc.).
- Priority conflicts between groups resolve top-to-bottom.

**Rule Modifiers:**
- **Random chance** — a rule can fire with a percentage probability.
- **Checker mode** — alternating pattern for tiling variation.
- **X/Y flip** — mirror rules to reduce the total count.
- **Tile randomization** — a single rule can output from a set of tiles randomly.

### 1.3 Entity Placement

Entities are the game object layer — fully customizable with typed fields.

**Entity definition properties:**
- Visual: custom editor icon, color, size, pivot point, tile rendering from tileset
- Resizability: can be marked as resizable (width, height, or both)
- Keep inside level bounds: optional constraint
- Tags: for filtering and organization

**Entity fields (custom properties):**
Each entity type can have any number of custom fields with strict typing:
- **Integer** — with optional min/max bounds (e.g., hitPoints: Integer [0, 10])
- **Float** — with optional bounds
- **Boolean** — simple toggle
- **String** — with optional regex validation
- **Enum** — from project-defined enum lists
- **Color** — hex color picker
- **Point** — grid coordinate for pathfinding/waypoints
- **Entity reference** — link to another entity instance (for relationships)
- **Array** — any field type can be an array
- **File path** — for linking external assets

**Entity placement workflow:**
1. Select entity type from palette
2. Click in the level to place
3. Modify fields in the inspector panel
4. Optionally resize, drag to reposition
5. Entity references create visual links between entities in the editor

### 1.4 Multi-World Support

Added in v1.3.0. Multi-worlds allow multiple distinct worlds within a single LDtk project file.

**Key characteristics:**
- Each world has its own set of levels with an independent layout (free-form, grid, linear horizontal, linear vertical).
- All worlds share the same project definitions (layer defs, entity defs, enums, tilesets).
- Useful for: parallel universe designs, separate overworld/dungeon layers, different game areas, level selection screens.
- Worlds are top-level containers in the JSON — `worlds[]` array in the root.

**Layout modes per world:**
- **Free** — levels can be placed anywhere, no grid constraint
- **GridVania** — levels snap to a world grid (Metroidvania style)
- **LinearHorizontal / LinearVertical** — levels arrange in a line

### 1.5 JSON Export Format

LDtk uses a single `.ldtk` JSON file per project (with an optional "separate level files" mode).

**Root structure:**

```json
{
  "__header__": { ... },
  "iid": "unique-instance-id",
  "jsonVersion": "1.5.3",
  "appBuildId": 12345,
  "worldLayout": "Free",
  "worldGridWidth": 256,
  "worldGridHeight": 256,
  "defs": {
    "layers": [...],
    "entities": [...],
    "tilesets": [...],
    "enums": [...],
    "externalEnums": [...]
  },
  "levels": [
    {
      "identifier": "Level_0",
      "iid": "...",
      "uid": 0,
      "worldX": 0,
      "worldY": 0,
      "pxWid": 512,
      "pxHei": 512,
      "bgColor": "#696A79",
      "layerInstances": [...]
    }
  ]
}
```

**Layer instance structure:**
- `__identifier` — layer name
- `__type` — "IntGrid", "Tiles", "AutoLayer", "Entities"
- `__gridSize` — cell size in pixels
- `intGridCsv` — flat array of IntGrid values (for IntGrid/AutoLayer types)
- `autoLayerTiles` — computed auto-tile results: `{ px: [x,y], src: [tx,ty], f: flipBits, t: tileId, d: [ruleId, coordId] }`
- `gridTiles` — manually placed tiles (same format as autoLayerTiles)
- `entityInstances` — array of entities with position, size, field values

**Tile data fields:**
- `px` — pixel position in the layer [x, y]
- `src` — pixel position in the tileset [x, y]
- `f` — flip bits (0=none, 1=horizontal, 2=vertical, 3=both)
- `t` — tileset tile ID
- `d` — data pair [ruleUID, coordID] for tracing which rule generated the tile

**Separate level files mode:**
When enabled, each level is saved as a separate `.ldtkl` JSON file alongside the main `.ldtk` project file. The main file contains only definitions and level metadata (position, size) — not layer data. This is useful for version control (smaller diffs) and team workflows.

**JSON Schema:**
A full JSON schema file is available at [github.com/deepnight/ldtk/blob/master/docs/JSON_SCHEMA.json](https://github.com/deepnight/ldtk/blob/master/docs/JSON_SCHEMA.json) describing every field in the format.

### 1.6 Godot Integration

Multiple community importers exist for Godot 4:

**godot-ldtk-importer (heygleeson)** — most actively maintained:
- Install: unpack `ldtk-importer/` into `addons/`, enable in Project Settings > Plugins
- Automatically reimports when the `.ldtk` file changes
- Converts IntGrid/AutoLayer/Tile layers to TileMapLayer nodes
- Entities become Node2D children with metadata
- Post-import scripting: attach a GDScript that receives the built scene tree and can modify it before saving

```gdscript
# Post-import script example
@tool
extends Node

func post_import(world: Node2D) -> Node2D:
    for level in world.get_children():
        for layer in level.get_children():
            if layer.name == "Entities":
                for entity in layer.get_children():
                    # Replace entity placeholder with actual scene
                    if entity.get_meta("__identifier") == "Player":
                        var player = preload("res://scenes/player.tscn").instantiate()
                        player.position = entity.position
                        level.add_child(player)
                        entity.queue_free()
    return world
```

**Alternative importers:**
- **godot-LDtk-import (levigilbert)** — lighter-weight, imports IntGrid/Tiles/AutoLayers as TileMap nodes
- **amano-ldtk-importer** — basic importer with post-import hook support
- **FuncGodot** — not LDtk-specific, but for Quake .map format (see greyboxing section)

**Manual JSON parsing:**
Since LDtk outputs clean JSON, many developers skip plugins entirely and write a custom GDScript parser:
1. Load JSON with `JSON.parse_string(FileAccess.open(...).get_as_text())`
2. Walk `levels` → `layerInstances`
3. For tile layers: read `gridTiles` or `autoLayerTiles`, set cells on a TileMapLayer
4. For entities: instantiate scenes based on `__identifier`, set properties from `fieldInstances`

### 1.7 LDtk — Strengths and Limitations

| Strength | Limitation |
|----------|------------|
| Best-in-class autotiling UX | 2D only — no 3D support |
| Clean, well-documented JSON | No built-in scripting/logic |
| Multi-world for complex projects | Single-developer tool (no real-time collaboration) |
| Entity system with typed fields | No animation preview |
| Free and open source | Tileset management can be tedious for large projects |
| Rules Assistant reduces setup time | Auto-layer rules have a learning curve for complex terrain |

---

## 2. Tiled Deep Dive

**Source:** [mapeditor.org](https://doc.mapeditor.org/) | [GitHub: mapeditor/tiled](https://github.com/mapeditor/tiled)

Tiled is the longest-running general-purpose tile map editor (since 2008). It supports orthogonal, isometric, hexagonal, and staggered maps with unlimited layers.

### 2.1 TMX Format

TMX (Tile Map XML) is Tiled's native format. An alternative JSON export is also available.

**TMX structure:**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<map version="1.10" tiledversion="1.11.0"
     orientation="orthogonal" renderorder="right-down"
     width="100" height="100" tilewidth="16" tileheight="16">

  <tileset firstgid="1" source="terrain.tsx"/>

  <layer id="1" name="Ground" width="100" height="100">
    <data encoding="csv">
      1,2,3,1,2,...
    </data>
  </layer>

  <objectgroup id="2" name="Collisions">
    <object id="1" x="32" y="48" width="16" height="16"/>
    <object id="2" x="80" y="64">
      <polygon points="0,0 16,0 16,16 0,16"/>
    </object>
  </objectgroup>

  <layer id="3" name="Decorations" width="100" height="100">
    <data encoding="base64" compression="zlib">
      eJztwTEBAAAAwqD...
    </data>
  </layer>
</map>
```

**Data encoding options:**
- **CSV** — human-readable, good for version control diffs
- **Base64** — compact, optionally compressed (zlib, gzip, zstd)
- **XML** — individual `<tile>` elements (verbose, rarely used)

**Tileset references (TSX):**
Tilesets can be embedded in the TMX or referenced externally via `.tsx` files. External tilesets enable sharing across maps and reduce file size.

**Tile properties:**
Every tile can carry custom properties (key-value pairs with types: string, int, float, bool, color, file, object, class).

### 2.2 Object Layers

Object layers store non-tile game data — spawn points, triggers, collision shapes, waypoints, areas.

**Object types:**
- **Rectangle** — axis-aligned bounding box
- **Ellipse** — circular/oval regions
- **Point** — single coordinate (spawn points, waypoints)
- **Polygon** — closed arbitrary shape (collision boundaries)
- **Polyline** — open path (patrol routes, rails)
- **Tile object** — a tile placed at arbitrary position/rotation/scale (not grid-aligned)
- **Text** — in-editor annotation

**Object properties:**
- Name, type (class), position (x, y), size (width, height)
- Rotation (degrees)
- Visibility toggle
- Custom properties (same type system as tiles)
- GID (for tile objects — references a tile in a tileset)

**Object templates:**
Reusable object definitions that can be instantiated across maps. Changes to the template propagate to all instances (unless overridden).

### 2.3 Terrain Tools

Tiled's terrain system (evolved from the older "Wang tiles" feature in Tiled 1.5+) automates tile transitions.

**Terrain types:**
- **Corner terrains** — transitions defined by the four corners of each tile
- **Edge terrains** — transitions defined by the four edges of each tile
- **Mixed** — both corner and edge constraints

**Terrain painting:**
The Terrain Brush tool lets you paint with terrain types rather than individual tiles. Tiled automatically selects the correct transition tile based on neighboring terrain types.

**Setup process:**
1. Create a terrain set in the tileset editor
2. Define terrain types (ground, water, cliff, etc.)
3. Assign terrain labels to each tile's corners/edges
4. Paint in the map using the Terrain Brush

**Compared to LDtk autotiling:** Tiled's terrain system is more manual to set up (per-tile corner/edge labeling vs. LDtk's visual rule patterns) but more flexible for complex multi-terrain transitions. LDtk is faster for standard cases; Tiled handles edge cases better.

### 2.4 Automapping (Pattern-Based Automation)

Automapping is Tiled's rule-based tile placement system — distinct from terrain painting.

**How it works:**
1. Create a rules map (separate `.tmx` file) that defines input patterns and output patterns.
2. Input layers specify what to look for in the working map.
3. Output layers specify what to place when a match is found.
4. Rules are defined as contiguous tile regions (8-way connectivity).
5. Multiple input layers of the same name/index allow OR-matching (any combination counts).

**Rules file structure:**
```
rules.tmx
  ├── input_Ground    (what tiles to match)
  ├── output_Walls    (what tiles to place on match)
  ├── inputnot_Ground (negative match — must NOT have this tile)
  └── output_Decor    (additional output layer)
```

**Special tiles (Automapping Rules Tileset):**
- **Empty** — matches any empty cell (input) or erases a cell (output)
- **Ignore** — any tile is acceptable at this position (don't care)
- **NonEmpty** — matches any non-empty cell

**Execution:**
- Rules match simultaneously by default.
- Outputs apply top-to-bottom, left-to-right.
- Can be triggered manually, on map change, or on map load.
- Since Tiled 1.9: major rewrite — significantly faster, easier to set up.

**Use cases:**
- Auto-generate walls from floor tiles
- Add edge decorations (grass, shadows, cracks)
- Place random variations
- Enforce placement rules (no floating platforms, etc.)

### 2.5 Scripting and Custom Export

**JavaScript API:**
Tiled's primary extension mechanism. Scripts can:
- Register custom map/tileset formats (`tiled.registerMapFormat()`)
- Add custom actions to menus (`tiled.registerAction()`)
- Create custom tools with mouse/key event handling (`tiled.registerTool()`)
- Modify maps programmatically (iterate layers, tiles, objects)
- React to signals (map opened, layer changed, etc.)

**TypeScript support:**
Install `@mapeditor/tiled-api` for type definitions — enables autocompletion and type checking.

**Module support:**
Using `.mjs` extension enables ES module imports/exports for multi-file scripts.

**Custom export example (Godot format):**
```javascript
// Export Tiled map to Godot .tscn format
tiled.registerMapFormat("godot_scene", {
    name: "Godot Scene",
    extension: "tscn",
    write: function(map, fileName) {
        var output = '[gd_scene format=3]\n';
        for (var i = 0; i < map.layerCount; i++) {
            var layer = map.layerAt(i);
            if (layer.isTileLayer) {
                // Convert tile data to Godot TileMapLayer format
            }
        }
        var file = new TextFile(fileName, TextFile.WriteOnly);
        file.write(output);
        file.commit();
        return undefined; // success
    }
});
```

**Python scripting:**
Also supported on some platforms, though JavaScript is the recommended path.

**Community extensions:**
[github.com/mapeditor/tiled-extensions](https://github.com/mapeditor/tiled-extensions) provides reference implementations including Godot export, GameMaker export, and various utility scripts.

### 2.6 Tiled — Strengths and Limitations

| Strength | Limitation |
|----------|------------|
| Mature, battle-tested (15+ years) | UI feels dated compared to LDtk |
| Supports iso/hex/staggered maps | Terrain setup is more manual |
| Powerful scripting API (JS/Python) | No built-in multi-world |
| Automapping for pattern-based automation | TMX XML is verbose (JSON export helps) |
| Huge ecosystem of importers for every engine | No entity field types (use custom properties) |
| Object templates for reuse | No visual rule assistant like LDtk |

---

## 3. Godot TileMap System

**Source:** [Godot Engine Documentation](https://docs.godotengine.org/en/stable/tutorials/2d/using_tilemaps.html) | [TileMap System DeepWiki](https://deepwiki.com/godotengine/godot/4.10-tilemap-system)

### 3.1 TileMapLayer (Godot 4.3+)

Godot 4.3 deprecated the monolithic `TileMap` node in favor of individual `TileMapLayer` nodes. Each layer is now a separate node in the scene tree.

**Benefits of TileMapLayer:**
- Layers can be independently transformed (position, rotation, scale, z-index)
- Layers can have independent physics/rendering properties
- Better composition — mix tilemap layers with other node types in the tree
- Each layer can reference a different TileSet (or the same one)

**Basic usage:**
```gdscript
# Access a specific layer
var ground_layer: TileMapLayer = $GroundLayer

# Set a tile
ground_layer.set_cell(Vector2i(5, 3), source_id, atlas_coords, alternative_tile)

# Get a tile
var tile_data = ground_layer.get_cell_tile_data(Vector2i(5, 3))

# Erase a tile
ground_layer.erase_cell(Vector2i(5, 3))

# Get all used cells
var cells = ground_layer.get_used_cells()
```

### 3.2 TileSet Resource

A TileSet is the shared resource that defines available tiles, their physics, terrain rules, and metadata.

**TileSet sources:**
- **TileSetAtlasSource** — standard spritesheet with grid-based tiles. Drag your tile image into the TileSet editor and Godot auto-creates tiles for every non-transparent cell.
- **TileSetScenesCollectionSource** — stores PackedScenes as tiles (see section 3.4).

**TileSet layers (per-tile data):**
- **Physics layers** — each layer has its own collision layer/mask and physics material. Each tile can define one or more collision shapes per physics layer. Multiple physics layers allow separation (e.g., ground collision vs. trigger areas).
- **Navigation layers** — per-tile navigation polygons that feed into NavigationServer2D. Multiple nav layers for different agent types.
- **Occlusion layers** — for 2D light occlusion/shadow casting per tile.
- **Custom data layers** — arbitrary typed data per tile (string, int, float, bool, vector, color). Access at runtime via `tile_data.get_custom_data("layer_name")`.
- **Rendering layers** — CanvasItem render layers for visual sorting.

### 3.3 Terrain System

Godot 4's terrain system automates tile transitions (analogous to autotiling in LDtk, terrain painting in Tiled).

**Terrain sets:** A TileSet can have multiple terrain sets. Each set contains terrain types and uses one of three modes:
- **Match Corners and Sides** — most flexible, considers all 8 neighbors
- **Match Corners** — only diagonal neighbors
- **Match Sides** — only orthogonal neighbors (4 neighbors)

**Peering bits:** Each tile in a terrain set has peering bits assigned to its corners and sides. These bits indicate which terrain type is expected in each direction. When painting with the terrain brush, Godot selects tiles whose peering bits match the surrounding terrain context.

**Setup workflow:**
1. Add a terrain set to the TileSet
2. Define terrain types (e.g., grass, dirt, water) with colors for visualization
3. Select tiles in the atlas and paint peering bits in the TileSet editor
4. In the TileMapLayer, use the Terrain tab to paint with terrain types

**Better Terrain plugin** ([github.com/Portponky/better-terrain](https://github.com/Portponky/better-terrain)):
Community plugin providing an alternative autotile-style terrain system that some developers find more intuitive than the built-in peering bit approach. Works alongside standard Godot TileSets.

### 3.4 Scenes as Tiles

TileSetScenesCollectionSource allows placing full Godot scenes as if they were tiles.

**Use cases:**
- Animated tiles (AnimatedSprite2D inside a scene)
- Interactive objects (doors, chests, levers)
- Complex tile behavior (particles, shaders, scripts)
- Tiles with unique collision shapes or areas

**Constraints:**
- A scene tile and a regular atlas tile cannot occupy the same cell simultaneously — use separate TileMapLayers for stacking.
- Scene tiles are instantiated at runtime, so they have higher overhead than atlas tiles.
- Scene tiles follow the TileMapLayer's grid but can contain any node tree.

**Setup:**
1. Add a TileSetScenesCollectionSource to your TileSet
2. Add PackedScene references (drag `.tscn` files)
3. Each scene gets a tile ID
4. Paint scene tiles in the TileMapLayer editor just like regular tiles

### 3.5 Alternative Tiles

Alternative tiles allow variations of the same base tile without duplicating atlas entries.

**What they provide:**
- Flip (horizontal, vertical)
- Transpose (90-degree rotation via axis swap)
- Modulate (tint color)
- Different collision shapes
- Different custom data values

**Usage:** In the TileSet editor, select a base tile and add alternatives. Each alternative gets its own ID. When painting, you can select which alternative to use.

---

## 4. In-Engine Level Editors

Building a custom level editor inside your game engine (as opposed to using external tools like LDtk/Tiled) provides the tightest possible iteration loop — edit and test in the same runtime.

### 4.1 Architecture Patterns

**Overlay pattern (Dear ImGui):**
The most common approach for custom engines. Dear ImGui renders UI directly on top of the game viewport.

```
Game Loop
  ├── Update game simulation
  ├── Render game world → framebuffer
  ├── ImGui::NewFrame()
  │   ├── Tool windows (entity inspector, tile palette, layer list)
  │   ├── ImGui::Image(framebuffer_texture)  ← game view in a window
  │   └── Gizmo overlays (selection handles, grid)
  ├── ImGui::Render()
  └── Present to screen
```

**Key design principle:** Render the game scene to a texture, display it inside an ImGui window. This separates editor UI from game rendering and avoids overlay conflicts. Use the ImGui Docking branch for multi-window layouts.

**Mode separation pattern:**
Two runtime modes sharing the same codebase:
- **Editor mode** — simulation paused, editor UI active, object manipulation enabled
- **Play mode** — simulation running, editor UI hidden or minimal
- Toggle between modes with a hotkey (F5 or similar)
- Unreal Engine uses conditional compilation macros to inject editor code into the runtime

**Data-first pattern:**
Start with the runtime data format. Author data using human-readable formats (JSON, YAML). Build the visual editor only after confirming the data model works. This avoids coupling editor UI to data representation too early.

### 4.2 Implementation Approaches

**For Godot (GDScript/C#):**
- Use `@tool` scripts for editor plugins that run in the Godot editor
- `EditorPlugin` class for adding inspector panels, toolbar buttons, viewport overlays
- `EditorInspectorPlugin` for custom property editors
- `Control` nodes for custom editor windows/docks
- Runtime editing: use `Input.is_action_pressed()` + raycasting to select and manipulate objects

**For custom engines (C/C++/Rust):**
- Dear ImGui for tooling UI (immediate mode — no retained UI state to manage)
- C# reflection or manual metadata for auto-generating property inspectors
- Entity-Component-System (ECS) architecture naturally supports generic editors — iterate components, display fields
- File watchers for hot-reloading level data during play

**For web-based engines:**
- dat.GUI or lil-gui for lightweight property panels
- Custom HTML/CSS overlays with the game in a `<canvas>`
- React/Vue panels communicating with the engine via message passing

### 4.3 Runtime Editing Considerations

**Undo/redo:** Essential for any editor. Command pattern — each edit is an object with `execute()` and `undo()` methods. Store a stack of commands.

**Serialization round-trip:** The level must survive save → load without data loss. Test this continuously. A common bug is editor-only state leaking into (or being lost from) the save format.

**Selection and manipulation:** Implement a gizmo system for translate, rotate, scale. Use raycasting (2D) or picking (3D) for selection. Multi-select with shift-click.

**Grid snapping:** Configurable grid size with toggle. Essential for tile-based games, useful for free-form placement.

**Performance:** Editor UI should not impact game frame rate. Profile ImGui draw calls. Batch operations for bulk edits.

### 4.4 When to Build Custom vs. Use External Tools

| Build custom when... | Use external tools when... |
|---------------------|---------------------------|
| Tight edit-test loop is critical | Standard 2D tilemap workflow suffices |
| Game mechanics deeply intertwine with level data | Team has designers who prefer standalone editors |
| Need runtime editing for modding support | You want to start producing levels immediately |
| Custom engine with no plugin ecosystem | Godot/Unity/Unreal with existing importers |
| Level format is highly specialized | Standard tile/object paradigm applies |

---

## 5. Greyboxing Tools

Greyboxing (also: blockout, whiteboxing) is the practice of building levels with simple untextured geometry to validate layout, flow, and gameplay before committing to art production.

### 5.1 CSG in Godot

**Source:** [Godot CSG Tools Documentation](https://docs.godotengine.org/en/stable/tutorials/3d/csg_tools.html)

Constructive Solid Geometry nodes combine primitive shapes using boolean operations to create complex geometry directly in the editor.

**CSG node types:**
- **CSGBox3D** — axis-aligned box
- **CSGCylinder3D** — cylinder or cone
- **CSGSphere3D** — sphere with configurable segments
- **CSGPolygon3D** — extrude a 2D polygon into 3D (depth, spin, or along a path)
- **CSGMesh3D** — use any existing Mesh resource as a CSG operand
- **CSGCombiner3D** — empty node that only combines its children

**Boolean operations (per node):**
- **Union** — add geometry (merge shapes)
- **Subtraction** — carve out (create rooms, doors, windows)
- **Intersection** — keep only overlapping volume

**CSGPolygon3D modes:**
- **Depth** — extrude polygon straight along Z axis
- **Spin** — rotate polygon around Y axis (create lathe shapes, columns)
- **Path** — extrude polygon along a Path3D (create tunnels, ramps, pipes)

**Workflow for greyboxing:**
1. Create a CSGCombiner3D as root
2. Add CSGBox3D children for walls, floors, platforms
3. Use Subtraction mode to carve doorways and windows
4. CSGPolygon3D for ramps and stairs
5. Test gameplay on the blockout
6. When validated, replace with final mesh assets

**Performance warning:** CSG nodes are intended for prototyping. Complex CSG trees with many operations become slow. Keep CSG geometry simple. For final production, convert to MeshInstance3D or replace with modular art assets. Do not ship CSG in production builds if avoidable.

**Collision:** CSG nodes can auto-generate collision shapes. Enable "Use Collision" on the root CSGCombiner3D. Collision updates when CSG geometry changes.

### 5.2 ProBuilder in Unity

**Source:** [Unity ProBuilder Documentation](https://docs.unity3d.com/Packages/com.unity.probuilder@6.0/manual/overview.html)

ProBuilder is Unity's built-in mesh editing tool — more capable than CSG, positioned between simple prototyping and full 3D modeling.

**Core capabilities:**
- **Shape creation** — preset primitives (box, cylinder, sphere, stairs, arch, door, pipe, cone, torus) with parametric controls
- **Poly Shape tool** — click to place control points in the scene, extrude to 3D. Editable after creation.
- **Element editing** — select and manipulate individual vertices, edges, or faces
- **Boolean operations** — union, subtraction, intersection (via ProBuilder menu)
- **UV editing** — Auto UV mode (offset, tiling, rotation) and Manual UV mode (full unwrap control)
- **Material assignment** — per-face material application via Material Palette
- **Vertex coloring** — paint vertex colors directly

**Greybox-to-art workflow:**
1. Block out with ProBuilder shapes (use a grey checkerboard material with scale markings)
2. Playtest and iterate on the blockout
3. When layout is final, either:
   a. **Replace** — swap ProBuilder meshes for final art assets piece by piece
   b. **Export** — export ProBuilder mesh as .obj/.fbx, refine in Blender/Maya
   c. **Detail in-place** — add detail directly to ProBuilder meshes (edge loops, extrusions)

**Alternatives in the Unity ecosystem:**
- **RealtimeCSG / SabreCSG** — more focused CSG tools, better for Quake-style brushwork
- **UModeler** — paid plugin with more advanced modeling features
- **Unity Terrain** — for outdoor environments (heightmap-based)

### 5.3 TrenchBroom + FuncGodot (Brush-Based Level Design)

**Source:** [TrenchBroom](https://trenchbroom.github.io/) | [FuncGodot](https://github.com/func-godot/func_godot_plugin)

TrenchBroom is a free, open-source 3D level editor using Quake-style brush-based construction. FuncGodot (successor to Qodot, which is no longer maintained) imports Quake `.map` files into Godot 4.

**TrenchBroom workflow:**
- Build levels using convex brushes (CSG primitives defined by plane intersections)
- Supports texturing, entity placement, grouping
- Vertex editing for fine-tuning brush shapes
- Extremely fast for architectural greyboxing (corridors, rooms, stairs)

**Map file format:**
```
{
"classname" "worldspawn"
  {
    ( 0 0 0 ) ( 1 0 0 ) ( 0 1 0 ) texture_name 0 0 0 1 1
    ( 0 0 0 ) ( 0 0 1 ) ( 1 0 0 ) texture_name 0 0 0 1 1
    // ... more half-planes defining a convex brush
  }
}
{
"classname" "info_player_start"
"origin" "64 128 32"
}
```

**FuncGodot integration:**
- Define entity types in Godot that map to TrenchBroom entity classnames
- Brushes convert to MeshInstance3D with optional collision
- Entity placement in TrenchBroom → Godot scene nodes
- Nested TrenchBroom groups → Godot node tree hierarchy
- FuncGodot generates a `.tres` file that TrenchBroom reads for entity definitions

**When to use TrenchBroom + FuncGodot:**
- 3D games with architectural levels (FPS, horror, dungeon crawlers)
- Teams familiar with Quake/Source/id Tech workflows
- When CSG nodes are too limited and Blender is too slow for iteration
- Retro-style games targeting low-poly aesthetics

### 5.4 Other Greyboxing Tools

| Tool | Engine | Notes |
|------|--------|-------|
| BSP Brushes | Unreal Engine | Built-in, but UE now prefers nanite meshes |
| Blender | Any (export to engine) | Most flexible but breaks the edit-test loop |
| MagicaVoxel | Any (export) | Voxel-based, excellent for stylized greyboxing |
| GridMap (Godot) | Godot | 3D tilemap — place MeshLibrary items on a grid |
| Kenney's Asset Packs | Any | Free prototype art kits (greybox textures, primitives) |

---

## 6. Level Design Iteration Workflow

**Source:** [The Level Design Book](https://book.leveldesignbook.com/) | [Level Design Pipeline (Niko Timo)](https://medium.com/@NikoTimoLD/level-design-pipeline-from-idea-to-final-72ffc23b51b9)

### 6.1 Standard Phase Model

```
Paper/Concept → Layout → Greybox/Blockout → Playtest → Whitebox → Art Pass → Polish → Ship
     ↑                                          |
     └──────── iterate ─────────────────────────┘
```

**Phase 1: Paper / Concept**
- Define the level's purpose in the game (tutorial, boss fight, exploration hub, etc.)
- Sketch top-down layouts on paper or whiteboard
- Identify key beats: teach, test, twist
- Document pacing goals (tension curve, rest points, climax)
- Define metrics: player character height, jump distance, weapon range, sight lines

**Phase 2: Layout**
- Translate paper sketches into a 2D plan (can be digital — drawing tool, Figma, even a spreadsheet)
- Mark critical path (the minimum route through the level)
- Mark optional paths, secrets, shortcuts
- Annotate gameplay moments: encounters, puzzle locations, setpiece triggers
- Mark flow types: desire lines (single room), critical path (whole level), circulation (multiplayer)

**Phase 3: Greybox / Blockout**
- Build the layout in 3D (or 2D tile placement) using simple geometry
- No art assets — grey/white untextured shapes only
- Include all gameplay-relevant geometry: platforms, cover, sight blockers, doors
- Implement basic mechanics: player movement, simple enemies, interaction triggers
- This is the cheapest phase to make large changes — exploit that

**Phase 4: Playtest**
- Run the blockout with fresh playtesters (not just the level designer)
- Observe: where do players get lost? Where do they die? Where do they get bored?
- Collect data: heatmaps, completion time, death locations
- Common failures to look for:
  - Players missing the critical path (wayfinding failure)
  - Pacing too fast or too slow
  - Difficulty spikes or dead zones
  - Broken sight lines (player can see unfinished areas)

**Phase 5: Iterate** (repeat Phases 3-4)
- Modify the blockout based on playtest data
- This loop runs 3-10 times depending on project scope
- Each iteration should have a specific hypothesis ("moving this wall will reduce navigation confusion")
- Stop iterating when the blockout is fun and flows correctly with no art

**Phase 6: Whitebox / Art Proxy**
- Replace greybox geometry with low-poly proxy models
- Add basic materials with color/value to convey atmosphere
- Initial lighting pass to establish mood
- Audio trigger zones for ambient sound
- This phase validates that art direction works with the proven layout

**Phase 7: Art Pass**
- Environment artists replace proxy models with final assets
- Texture, shader, and material work
- Detailed lighting (baked GI, dynamic lights, volumetrics)
- VFX (particles, weather, animated elements)
- Audio integration (footsteps, ambient loops, music triggers)

**Phase 8: Polish**
- Bug fixes, clipping issues, edge cases
- Performance optimization (LOD, occlusion culling, draw call reduction)
- Accessibility pass (colorblind modes, subtitle placement, navigation aids)
- Final playtest round
- Ship

### 6.2 Key Metrics for Blockouts

**Source:** [Metrics — The Level Design Book](https://book.leveldesignbook.com/process/blockout/metrics)

| Metric | Purpose | Example (FPS) |
|--------|---------|----------------|
| Character height | Ensure consistent scale | 1.8m |
| Eye height | Camera/viewport position | 1.6m |
| Jump height | Vertical traversal | 1.2m |
| Jump distance | Horizontal traversal | 3.0m |
| Door width | Minimum passage | 1.2m (single), 2.4m (double) |
| Corridor width | Comfortable navigation | 3.0m minimum |
| Cover height | Tactical geometry | 1.0m (crouch), 1.5m (stand) |
| Weapon range | Engagement distance | 50m (rifle), 10m (shotgun) |
| Sprint speed | Time-to-traverse | 6 m/s |

**Rule of thumb:** Prototype with real movement values from day one. Never greybox with placeholder speeds/jumps — you'll have to redo the entire level when real values arrive.

### 6.3 Pacing Principles

**Teach, Test, Twist:** The foundational 3-beat pattern:
1. **Teach** — introduce a new mechanic or concept in a safe environment
2. **Test** — require the player to use it under normal conditions
3. **Twist** — combine it with a previous mechanic or add a complication

**Tension curve:** Alternate between high-intensity sections (combat, puzzles, platforming) and low-intensity sections (exploration, narrative, vistas). The ratio depends on genre — action games skew high, adventure games skew low.

**Gating:** Control player progression through:
- **Hard gates** — locked doors, ability requirements (Metroidvania)
- **Soft gates** — difficulty spikes that encourage exploration before returning
- **Knowledge gates** — puzzles requiring information found elsewhere

### 6.4 Parallel Production

While the level designer iterates on blockout:
- **Environment artists** can begin modeling modular kit pieces based on the blockout's established metrics
- **Audio designers** can map trigger zones and prepare ambient loops
- **Technical artists** can prototype shaders and material sets
- **Game designers** can tune encounter parameters using the blockout as a testbed

The blockout serves as the *contract* between disciplines — once it's locked, art production ramps up.

---

## 7. Version Control for Level Files

### 7.1 Text vs. Binary Level Formats

| Format | Diff-ability | Merge-ability | File Size | Parse Speed |
|--------|-------------|---------------|-----------|-------------|
| JSON (LDtk, Tiled JSON) | Excellent | Good (with care) | Larger | Moderate |
| XML (TMX) | Good | Moderate | Largest | Moderate |
| CSV tile data | Excellent | Fair (row-based) | Small | Fast |
| Binary (Godot .scn, Unity .unity) | None | None | Smallest | Fastest |
| Text scene (Godot .tscn, Unity YAML) | Fair | Poor (complex structure) | Moderate | Moderate |

**BLUF:** Use text-based level formats (JSON, TMX with CSV encoding) whenever possible. They enable meaningful diffs, code review of level changes, and (limited) automated merging.

### 7.2 Git LFS for Binary Assets

Level files often reference binary assets (tilesets, textures, audio). These should be tracked with Git LFS.

**Recommended `.gitattributes`:**
```gitattributes
# Images
*.png filter=lfs diff=lfs merge=lfs -text
*.jpg filter=lfs diff=lfs merge=lfs -text
*.psd filter=lfs diff=lfs merge=lfs -text

# Audio
*.wav filter=lfs diff=lfs merge=lfs -text
*.ogg filter=lfs diff=lfs merge=lfs -text
*.mp3 filter=lfs diff=lfs merge=lfs -text

# 3D models
*.fbx filter=lfs diff=lfs merge=lfs -text
*.glb filter=lfs diff=lfs merge=lfs -text
*.blend filter=lfs diff=lfs merge=lfs -text

# Godot imports (generated, but large)
*.import filter=lfs diff=lfs merge=lfs -text

# Level files — keep as text for diffing
# *.ldtk — JSON, do NOT use LFS
# *.tmx — XML, do NOT use LFS
# *.tscn — text scene, do NOT use LFS
```

### 7.3 File Locking

For binary assets that cannot be merged, use file locking to prevent concurrent modifications:

```bash
# Git LFS file locking
git lfs lock assets/tilesets/terrain.png
git lfs unlock assets/tilesets/terrain.png

# List locked files
git lfs locks
```

**Perforce alternative:** For larger teams (10+ developers with heavy binary pipelines), Perforce/Helix Core offers native file locking, binary diffing, and better performance with large repos. Consider Perforce for projects with >50GB of assets.

### 7.4 Merge Strategies for Level Files

**Strategy 1: Modular decomposition (recommended)**
- Split levels into separate files: one file per level, one file per tileset
- LDtk: enable "Separate level files" mode (`.ldtkl` per level)
- Tiled: use external tilesets (`.tsx`) referenced from multiple `.tmx` maps
- Godot: break levels into sub-scenes (one `.tscn` per room/section)
- Result: two designers can work on different levels without conflicts

**Strategy 2: GUID-based sorting**
- Sort objects within level files by a stable GUID
- Reduces probability of merge conflicts when two designers add objects to the same level
- Research: [LevelMerge (arXiv:1603.00713)](https://arxiv.org/abs/1603.00713) — academic approach to merging labeled graph level representations

**Strategy 3: One-file-per-entity (UE5 approach)**
- Unreal Engine 5's World Partition stores each actor in a separate file
- Multiple designers can work on the same level simultaneously
- Overkill for indie projects but demonstrates the ideal architecture

**Strategy 4: Semantic merge tools**
- Custom merge drivers that understand the level format's structure
- Parse both versions, merge by entity/object identity rather than text lines
- Expensive to build but eliminates false conflicts

### 7.5 Godot-Specific Version Control

Godot `.tscn` and `.tres` files are text-based — diffable but structurally complex.

**Best practices:**
- Use Godot's text-based resource format (default in Godot 4)
- Set `*.tscn merge=union` in `.gitattributes` for simple cases
- For TileMapLayer data: the cell data is stored as packed arrays — diffs show raw numbers, not semantic changes. Consider extracting tilemap data to external JSON files and loading at runtime for better VCS experience.
- `.godot/` directory should be gitignored (editor cache)
- `*.import` files should be committed (they contain import settings)

---

## 8. Collaborative Level Design

### 8.1 Team Workflow Patterns

**Sequential handoff (small teams):**
```
Designer A: blockout → lock
Designer B: art pass → lock
Designer A: scripting → lock
QA: playtest → feedback
Designer A: iteration
```
Each person finishes their phase before the next person starts. Simple but slow.

**Parallel modular (medium teams):**
```
Designer A: Level 1          Designer B: Level 2
     ↓                            ↓
Artist A: Level 1 art        Artist B: Level 2 art
     ↓                            ↓
QA: Both levels simultaneously
```
Different people work on different levels. No merge conflicts. Requires enough levels to parallelize.

**Parallel sectional (large teams, one big level):**
```
Designer A: Section 1 (village)
Designer B: Section 2 (forest)
Designer C: Section 3 (dungeon)
     ↓
Integration pass: stitch sections, ensure flow
```
Requires clear section boundaries and a shared metrics document. Use separate scene files per section.

### 8.2 Collaborative Tools

**Real-time collaborative editing:**
- **Superpowers** — open-source 2D/3D creation platform with real-time collaboration built in
- **CraftStudio** — collaborative 3D game creation with level editing
- **PlayCanvas** — web-based engine with real-time multi-user editing

**Review and feedback tools:**
- **ShotGrid (formerly Shotgun)** — asset review platform for VFX and games
- **Evercast** — remote collaboration for real-time co-editing sessions
- **Frame.io** — video review (useful for playthroughs/walkthroughs)

**Project management:**
- **Codecks** — game-dev-specific task management with dependency tracking and asset pipelines
- **HacknPlan** — game development project management with design document integration
- **Jira + Confluence** — industry standard for larger studios

### 8.3 Communication Protocols

**Level design document (LDD):** Shared document per level describing:
- Layout overview (annotated top-down view)
- Gameplay beats and pacing notes
- Entity list with spawn conditions
- Art direction keywords and reference images
- Known issues and open questions

**Review cadence:**
- Daily standup: what section am I working on today? Any blockers?
- Weekly level review: walk through each level in-engine, collect feedback
- Milestone playtest: full game playthrough with fresh eyes

**Naming conventions for level files:**
```
levels/
  world_01/
    w01_village_layout.tscn        (blockout)
    w01_village_art.tscn           (art pass)
    w01_village_triggers.tscn      (scripting)
  world_02/
    w02_forest_layout.tscn
    ...
```
Prefix with world/area identifier. Suffix with pass type. This makes git log readable.

---

## 9. Level Streaming and Chunking

### 9.1 Core Concepts

**Level streaming:** Dynamically loading and unloading portions of the game world based on player position. Only necessary assets are in memory at any time.

**Why it matters:**
- Memory constraints (especially on consoles and mobile)
- Load time reduction (no loading screens for seamless worlds)
- Performance (fewer draw calls, less physics simulation)

### 9.2 Streaming Strategies

**Distance-based (radius loading):**
- Define a loading radius around the player (or camera)
- Load chunks/sections within the radius, unload those outside
- Simple to implement, works for most open-world scenarios
- UE5 World Partition uses this as the default with configurable cell size and radius

**Trigger volumes (zone-based):**
- Place invisible trigger areas at transitions (doorways, corridors, elevation changes)
- When the player enters a trigger, begin loading the next zone
- When they leave, unload the previous zone
- Better for linear or semi-linear games (corridor shooters, Metroidvanias)

**Frustum-based:**
- Load only what the camera can potentially see
- More complex, but reduces unnecessary loads
- Often combined with distance-based for a hybrid approach

**Predictive:**
- Analyze player velocity/direction and pre-load zones ahead of them
- Reduces pop-in and loading hitches
- Requires good heuristics or explicit player intent signals (quest markers, paths)

### 9.3 Implementation Patterns

**Chunk grid pattern:**
```
World divided into NxN grid cells
Each cell = one scene/resource file

On player move:
  current_chunk = world_to_chunk(player.position)
  desired_chunks = get_chunks_in_radius(current_chunk, load_radius)

  to_load = desired_chunks - loaded_chunks
  to_unload = loaded_chunks - desired_chunks

  for chunk in to_load:
    ResourceLoader.load_threaded_request(chunk.scene_path)

  for chunk in to_unload:
    chunk.scene.queue_free()
    loaded_chunks.erase(chunk)
```

**Async loading (critical):**
Never load synchronously on the main thread — it causes frame hitches. Use:
- Godot: `ResourceLoader.load_threaded_request()` / `load_threaded_get()`
- Unity: `Addressables.LoadSceneAsync()` or `SceneManager.LoadSceneAsync()`
- UE5: `FStreamableManager::RequestAsyncLoad()` or World Partition (automatic)

**LOD integration:**
Combine streaming with Level of Detail:
- Near chunks: full detail meshes, full physics, all entities
- Medium chunks: reduced mesh LOD, simplified physics, essential entities only
- Far chunks: impostor/billboard meshes, no physics, no entities

### 9.4 Godot-Specific Solutions

**Open World Database (OWDB):**
[github.com/DigitallyTailored/Godot-Open-World-Database](https://github.com/DigitallyTailored/Godot-Open-World-Database)
- Automatically chunks the world based on content spatial positions
- Batch processing with configurable time limits per frame
- Multiplayer support (multiple streaming sources)
- Content-type-aware chunking strategies

**Chunx plugin:**
[github.com/SlashScreen/chunx](https://github.com/SlashScreen/chunx)
- Partitions authored game worlds into streamable chunks
- Editor tool for defining chunk boundaries
- Streams smaller objects in/out based on camera position

**Zone Loading System:**
[godotengine.org/asset-library/asset/709](https://godotengine.org/asset-library/asset/709)
- Template for automatic zone load/unload based on player position
- Works for both 2D and 3D games
- Uses Area2D/Area3D triggers for zone transitions

**Manual implementation in Godot:**
```gdscript
# Chunk manager for a 2D tilemap game
class_name ChunkManager
extends Node2D

@export var chunk_size: Vector2i = Vector2i(32, 32)  # tiles
@export var load_radius: int = 2  # chunks
@export var tile_size: int = 16  # pixels

var loaded_chunks: Dictionary = {}  # Vector2i -> Node2D
var chunk_scenes: Dictionary = {}   # Vector2i -> String (scene path)

func _process(_delta: float) -> void:
    var player_chunk = world_to_chunk(player.global_position)
    _update_chunks(player_chunk)

func world_to_chunk(world_pos: Vector2) -> Vector2i:
    return Vector2i(
        floori(world_pos.x / (chunk_size.x * tile_size)),
        floori(world_pos.y / (chunk_size.y * tile_size))
    )

func _update_chunks(center: Vector2i) -> void:
    var desired: Array[Vector2i] = []
    for x in range(center.x - load_radius, center.x + load_radius + 1):
        for y in range(center.y - load_radius, center.y + load_radius + 1):
            desired.append(Vector2i(x, y))

    # Load new chunks
    for coord in desired:
        if coord not in loaded_chunks and coord in chunk_scenes:
            _load_chunk_async(coord)

    # Unload distant chunks
    for coord in loaded_chunks.keys():
        if coord not in desired:
            _unload_chunk(coord)

func _load_chunk_async(coord: Vector2i) -> void:
    var path = chunk_scenes[coord]
    ResourceLoader.load_threaded_request(path)
    # Check completion in _process or via callback

func _unload_chunk(coord: Vector2i) -> void:
    if coord in loaded_chunks:
        loaded_chunks[coord].queue_free()
        loaded_chunks.erase(coord)
```

### 9.5 UE5 World Partition (Reference Architecture)

Unreal Engine 5's World Partition is the industry reference for level streaming:

- **Single persistent level** — no manual sub-level management
- **Automatic grid-based partitioning** — configurable cell size
- **Data layers** — separate streaming grids for different content types (landscape, buildings, foliage)
- **Streaming sources** — player controller registers as a streaming source with a configurable radius
- **HLOD (Hierarchical LOD)** — automatically generates simplified proxy meshes for distant cells
- **One File Per Actor (OFPA)** — each actor saved in a separate file, enabling parallel collaboration
- **Editor minimap** — visual overview of loaded/unloaded cells

Key takeaway for indie engines: you don't need UE5's complexity, but the core pattern (grid cells + radius-based loading + async + HLOD) is universally applicable.

---

## 10. Level Design for AI

### 10.1 Navigation Mesh (NavMesh) Fundamentals

A navigation mesh is a simplified representation of traversable surfaces — a data structure that tells AI agents where they can walk.

**NavMesh vs. waypoints:**
- **Waypoints** (legacy) — discrete points connected by edges. Simple but brittle: adding new geometry requires manually updating waypoint graphs.
- **NavMesh** (modern standard) — continuous polygonal surface. Automatically generated from level geometry. Any point on the mesh is walkable.

**NavMesh generation process (baking):**
1. **Voxelization** — convert level geometry into a 3D voxel grid
2. **Region detection** — identify open walkable regions (connected voxels below a height threshold)
3. **Contour tracing** — extract polygon boundaries of walkable regions
4. **Polygon mesh generation** — convert contours into a triangle/polygon mesh
5. **Detail mesh** — add height detail for accurate terrain following
6. **Off-mesh links** — connect disconnected mesh islands (ladders, jump points, teleporters)

### 10.2 NavMesh Baking Parameters

| Parameter | Description | Impact |
|-----------|-------------|--------|
| Agent Radius | Clearance from walls | Larger = safer paths, smaller = tighter spaces |
| Agent Height | Minimum ceiling height | Must match tallest AI agent |
| Max Slope | Steepest walkable angle | 45 degrees typical for humanoids |
| Step Height | Maximum step-up height | Stairs, curbs, small obstacles |
| Cell Size | Voxelization resolution | Smaller = more accurate but slower |
| Cell Height | Vertical voxelization resolution | Must be < step height |
| Min Region Size | Ignore small isolated areas | Prevents tiny unwalkable islands |

**Tuning guidance:**
- Start with defaults, then test with actual AI agents
- Smaller cell size = more accurate NavMesh but exponentially slower baking
- Different AI agent types may need separate NavMeshes (e.g., large boss vs. small minion)
- Re-bake after any geometry changes (automate this in the build pipeline)

### 10.3 Godot Navigation System

**Source:** [Godot Navigation Documentation](https://docs.godotengine.org/en/stable/tutorials/navigation/navigation_using_navigationmeshes.html)

**Architecture:**
- `NavigationServer2D` / `NavigationServer3D` — singleton servers managing all navigation
- `NavigationRegion2D` / `NavigationRegion3D` — nodes that own a NavigationMesh and register it with the server
- `NavigationAgent2D` / `NavigationAgent3D` — attached to AI entities for pathfinding and avoidance
- `NavigationObstacle2D` / `NavigationObstacle3D` — dynamic obstacles that AI avoids

**Baking approaches:**

1. **NavigationRegion node (simple):**
   - Add a NavigationRegion3D to the scene
   - Assign a NavigationMesh resource
   - Configure source geometry (parse children, parse specific groups)
   - Click "Bake NavigationMesh" in the editor or call `bake_navigation_mesh()` in code
   - The region auto-registers with the NavigationServer

2. **NavigationServer API (advanced):**
   ```gdscript
   # Manual baking with full control
   var nav_mesh = NavigationMesh.new()
   var source_geo = NavigationMeshSourceGeometryData3D.new()

   # Parse geometry from specific nodes
   NavigationServer3D.parse_source_geometry_data(
       nav_mesh, source_geo, root_node
   )

   # Bake asynchronously (recommended)
   NavigationServer3D.bake_from_source_geometry_data_async(
       nav_mesh, source_geo
   )

   # When done, assign to a region
   var region = NavigationServer3D.region_create()
   NavigationServer3D.region_set_navigation_mesh(region, nav_mesh)
   NavigationServer3D.region_set_map(region, get_world_3d().navigation_map)
   ```

**TileMap integration (2D):**
- TileMapLayer 0 cells with navigation polygons count as traversable
- TileMapLayer 0 cells with collision polygons count as obstructions
- The navigation mesh baking system reads this automatically
- Runtime baking supported for procedural/dynamic levels

**Runtime re-baking:**
For levels that change at runtime (destructible terrain, moving platforms), re-bake the affected NavigationRegion:
```gdscript
# After modifying terrain
await get_tree().physics_frame  # Wait for physics to update
navigation_region.bake_navigation_mesh()  # Re-bake
```

### 10.4 Level Design Considerations for AI Navigation

**Geometry design rules:**

1. **Avoid thin walls and narrow gaps** — if a gap is smaller than the agent radius, the NavMesh won't generate there, creating invisible barriers.

2. **Provide cover geometry** — AI needs objects to hide behind. Cover must be:
   - Tall enough to block sight lines (per agent height)
   - Wide enough to register on the NavMesh (wider than agent radius)
   - Reachable from multiple directions for flanking

3. **Design for pathfinding, not just player navigation:**
   - Ensure corridors are wide enough for AI agents to pass each other
   - Avoid dead-end alcoves where AI can get stuck
   - Place "breadcrumb" waypoints or patrol routes explicitly

4. **Vertical traversal:**
   - Stairs should have consistent step heights matching the NavMesh step height parameter
   - Ladders and jump points need off-mesh links (they are not walkable surfaces)
   - Elevators/lifts need dynamic NavMesh connections

5. **Open areas:**
   - Large open spaces create oversized NavMesh polygons — consider adding subtle geometry to subdivide them for better pathfinding granularity
   - AI in open areas often looks robotic; add environmental features that create natural patrol paths

6. **Performance budgets:**
   - NavMesh polygon count directly impacts pathfinding performance
   - Over-detailed meshes waste memory and slow A* searches
   - Use NavMesh simplification settings to reduce polygon count in open areas
   - For large worlds: hierarchical pathfinding (high-level region graph + low-level NavMesh per region)

### 10.5 Advanced Navigation Patterns

**Off-mesh links:**
Connect NavMesh islands for non-standard traversal:
- Jump gaps (define start and end points, AI plays jump animation)
- Ladders (vertical off-mesh link with climb animation)
- Teleporters (long-distance off-mesh link)
- Drop-downs (one-way links — can jump down but not up)

**Navigation modifiers / costs:**
Assign traversal costs to different NavMesh regions:
- Roads: cost 1.0 (preferred)
- Grass: cost 1.5 (slower)
- Water: cost 3.0 (avoided unless necessary)
- Lava: cost infinity (impassable)

AI agents choose paths that minimize total cost, naturally preferring roads over rough terrain.

**Dynamic obstacles:**
NavigationObstacle nodes represent objects that AI should avoid but that aren't part of the static NavMesh:
- Moving platforms
- Doors (closed = obstacle, open = passable)
- Other AI agents (collision avoidance)
- Physics objects (barrels, crates)

**Funnel algorithm:**
Raw A* paths through NavMesh polygons follow polygon centers, creating zigzag movement. The funnel (string-pulling) algorithm smooths these paths to find the shortest path through the polygon corridor, creating natural-looking movement.

### 10.6 NavMesh in Streaming Worlds

For games using level streaming (Section 9):
- Each streamed chunk needs its own NavigationRegion
- NavigationRegions from adjacent loaded chunks must be linked (shared edges)
- Godot's NavigationServer automatically connects regions with overlapping edges on the same navigation map
- Re-baking should happen per-chunk, not for the entire world
- Pre-bake NavMesh data and save as resources — avoid runtime baking for static geometry

---

## Cross-Cutting Concerns

### Tool Selection Decision Matrix

| Factor | LDtk | Tiled | Godot TileMap | Custom Editor |
|--------|------|-------|---------------|---------------|
| **Setup speed** | Fast | Fast | Fastest (built-in) | Slow |
| **2D support** | Excellent | Excellent | Excellent | Your choice |
| **3D support** | None | Limited (isometric) | 2D only (GridMap for 3D) | Your choice |
| **Autotiling** | Best UX | Powerful but manual | Good (peering bits) | Build it |
| **Entity system** | Excellent | Good (objects + props) | Native (nodes) | Your choice |
| **Godot integration** | Good (plugins) | Good (plugins) | Native | Native |
| **Version control** | Excellent (JSON) | Good (TMX/JSON) | Fair (.tscn) | Your choice |
| **Collaboration** | File-level | File-level | Scene-level | Your choice |
| **Learning curve** | Low | Low-Medium | Low | High |

### Recommended Workflows by Project Type

**2D Platformer (solo dev):**
LDtk (level design) → Godot LDtk Importer → Godot (gameplay)

**2D RPG (small team):**
LDtk multi-world (overworld + dungeons) → Godot importer with post-import scripts → Godot (gameplay, dialogue, combat)

**2D with complex auto-tiling:**
LDtk auto-layers → JSON export → custom parser → engine of choice

**2D with scripted automation:**
Tiled (automapping rules + JavaScript extensions) → TMX/JSON → Godot/Unity importer

**3D FPS/Horror (architectural):**
TrenchBroom (level design) → FuncGodot (import) → Godot CSG (iteration) → final mesh replacement

**3D Open World:**
Godot GridMap / CSG (greybox) → final mesh replacement → chunk-based streaming with OWDB

**Mobile/Performance-constrained:**
Tiled (lightweight TMX) → custom binary converter → streaming loader with aggressive LOD

### Export/Import Pipeline Best Practices

1. **Single source of truth** — the external editor (LDtk/Tiled) file is authoritative. Never hand-edit imported scenes.
2. **Automated reimport** — use file watchers or editor plugins that reimport when the source file changes.
3. **Post-import hooks** — attach scripts that transform imported data (spawn entities, set up collision, configure materials).
4. **Separate data from presentation** — level data (tile IDs, entity positions) should be independent of engine-specific scene format.
5. **Version the pipeline** — commit import scripts and configuration alongside level files. A level file without its importer is useless.
6. **Validate on import** — check for common errors (missing tilesets, out-of-bounds entities, orphaned references).

---

## Sources

### LDtk
- [LDtk Official Site](https://ldtk.io/)
- [LDtk JSON Documentation](https://ldtk.io/json/)
- [LDtk JSON Schema (GitHub)](https://github.com/deepnight/ldtk/blob/master/docs/JSON_SCHEMA.json)
- [LDtk Auto-Layer Rules](https://ldtk.io/docs/general/auto-layers/auto-layer-rules/)
- [LDtk Multi-Worlds Preview](https://deepnight.itch.io/ldtk/devlog/522221/130-multi-worlds-preview)
- [godot-ldtk-importer (heygleeson)](https://github.com/heygleeson/godot-ldtk-importer)
- [godot-LDtk-import (levigilbert)](https://github.com/levigilbert/godot-LDtk-import)
- [LDtk Importer Tutorial — LetsMakeGames](https://letsmake.games/code/godot/ldtk/0001.plugin)

### Tiled
- [TMX Map Format Documentation](https://doc.mapeditor.org/en/stable/reference/tmx-map-format/)
- [Tiled Automapping Documentation](https://doc.mapeditor.org/en/stable/manual/automapping/)
- [Tiled Scripting API](https://www.mapeditor.org/docs/scripting/)
- [Tiled Custom Export Formats](https://doc.mapeditor.org/en/stable/manual/export-custom/)
- [Tiled Extensions Repository](https://github.com/mapeditor/tiled-extensions)
- [Automapping in Tiled 1.10 — Subpar Software](https://subparsoftware.com/2023/05/09/automapping-in-tiled-1-10/)
- [Tiled AutoMap Walls Tutorial — Steven Lambert](https://stevenklambert.com/writing/tiled-automap-auto-generate-walls/)

### Godot TileMap & Navigation
- [Using TileSets — Godot Docs](https://docs.godotengine.org/en/stable/tutorials/2d/using_tilesets.html)
- [Using TileMaps — Godot Docs](https://docs.godotengine.org/en/stable/tutorials/2d/using_tilemaps.html)
- [TileMap System — DeepWiki](https://deepwiki.com/godotengine/godot/4.10-tilemap-system)
- [Tilemaps and Custom Data Layers — Game Dev Artisan](https://gamedevartisan.com/tutorials/godot-fundamentals/tilemaps-and-custom-data-layers)
- [Better Terrain Plugin](https://github.com/Portponky/better-terrain)
- [Prototyping Levels with CSG — Godot Docs](https://docs.godotengine.org/en/stable/tutorials/3d/csg_tools.html)
- [Navigation Server for Godot 4.0](https://godotengine.org/article/navigation-server-godot-4-0/)
- [Using Navigation Meshes — Godot Docs](https://docs.godotengine.org/en/stable/tutorials/navigation/navigation_using_navigationmeshes.html)

### Greyboxing & Workflow
- [The Level Design Book](https://book.leveldesignbook.com/)
- [Blockout — Level Design Book](https://book.leveldesignbook.com/process/blockout)
- [Metrics — Level Design Book](https://book.leveldesignbook.com/process/blockout/metrics)
- [Pacing — Level Design Book](https://book.leveldesignbook.com/process/preproduction/pacing)
- [Level Design Pipeline — Niko Timo](https://medium.com/@NikoTimoLD/level-design-pipeline-from-idea-to-final-72ffc23b51b9)
- [How Greyboxing Saves Time in 2025 — TECHsWILL](https://www.techswill.com/2025/05/23/how-greyboxing-levels-saves-time-sanity-in-2025/)
- [ProBuilder Getting Started](https://docs.unity3d.com/Packages/com.unity.probuilder@6.0/manual/overview.html)
- [FuncGodot Plugin](https://github.com/func-godot/func_godot_plugin)
- [TrenchBroom — Level Design Book](https://book.leveldesignbook.com/appendix/tools/trenchbroom)

### Version Control & Collaboration
- [Version Control for Games with Git LFS — Developers Heaven](https://developers-heaven.net/blog/introduction-to-version-control-for-games-using-git-lfs/)
- [Making Files Merge Friendly — Gamedeveloper.com](https://www.gamedeveloper.com/programming/making-your-files-merge-friendly)
- [Version Control for Godot — Diversion](https://www.diversion.dev/blog/version-control-for-your-godot-game-projects)
- [LevelMerge — arXiv](https://arxiv.org/abs/1603.00713)
- [Collaborative Game Development — Codecks](https://www.codecks.io/blog/2025/how-to-build-better-collaboration-in-game-development-teams/)

### Level Streaming
- [Open World Database for Godot](https://github.com/DigitallyTailored/Godot-Open-World-Database)
- [Chunx Plugin for Godot](https://github.com/SlashScreen/chunx)
- [Zone Loading System](https://godotengine.org/asset-library/asset/709)
- [Level Streaming in Open-World Games — Medium](https://medium.com/@business.sebastian1524/level-streaming-in-open-world-games-revolutionizing-immersive-experiences-0afdd8ffed88)
- [World Partition in UE5 — Epic](https://dev.epicgames.com/documentation/en-us/unreal-engine/world-partition-in-unreal-engine)

### AI Navigation
- [Navigation Meshes and Pathfinding — GameDev.net](https://gamedev.net/tutorials/programming/artificial-intelligence/navigation-meshes-and-pathfinding-r4880/)
- [AI-Driven Navigation Meshes — Wayline](https://www.wayline.io/blog/ai-driven-navigation-meshes-open-world-games)
- [NavMesh Techniques in Unreal Engine — Moldstud](https://moldstud.com/articles/p-excelling-in-open-world-level-design-by-leveraging-navmesh-techniques-in-unreal-engine)
- [Unity AI Navigation — Wayline](https://www.wayline.io/blog/unity-ai-navigation-using-the-navmesh-system-effectively)

### Custom Editors
- [Dear ImGui — GitHub](https://github.com/ocornut/imgui)
- [Using ImGui for Game Development — That One Game Dev](https://thatonegamedev.com/cpp/using-imgui-for-game-development/)
- [Why IMGUI for GameDev Tools — Bkaradzic](https://gist.github.com/bkaradzic/853fd21a15542e0ec96f7268150f1b62)
- [Making Games Without an Engine in 2025 — Noel Berry](https://noelberry.ca/posts/making_games_in_2025/)
- [Game Dev Without an Engine: 2025/2026 Renaissance — SitePoint](https://www.sitepoint.com/game-dev-without-an-engine-the-2025-2026-renaissance/)
