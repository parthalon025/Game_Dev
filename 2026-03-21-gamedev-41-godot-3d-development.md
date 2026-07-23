# Godot 4 3D Game Development — Deep Research

**Date:** 2026-03-21
**Series:** gamedev-41
**Scope:** Comprehensive reference for Godot 4.x 3D game development covering CharacterBody3D movement, camera rigs, Jolt physics, spatial shaders, CSG prototyping, navigation meshes, 3D lighting/environment, Blender-to-Godot pipeline, 3D optimization, and 3D audio.

---

## Table of Contents

1. [CharacterBody3D Movement Patterns](#1-characterbody3d-movement-patterns)
2. [3D Camera Rigs](#2-3d-camera-rigs)
3. [Jolt Physics Engine](#3-jolt-physics-engine)
4. [Spatial Shaders](#4-spatial-shaders)
5. [CSG Prototyping and Grayboxing](#5-csg-prototyping-and-grayboxing)
6. [Navigation Mesh and Pathfinding](#6-navigation-mesh-and-pathfinding)
7. [3D Lighting and Environment](#7-3d-lighting-and-environment)
8. [Blender-to-Godot 3D Pipeline](#8-blender-to-godot-3d-pipeline)
9. [3D Performance Optimization](#9-3d-performance-optimization)
10. [3D Audio](#10-3d-audio)
11. [Terrain Systems](#11-terrain-systems)
12. [RigidBody3D and Collision](#12-rigidbody3d-and-collision)
13. [Learning Resources](#13-learning-resources)
14. [Key Takeaways and Recommendations](#14-key-takeaways-and-recommendations)

---

## 1. CharacterBody3D Movement Patterns

### Overview

CharacterBody3D is Godot 4's primary node for player-controlled 3D characters. Unlike RigidBody3D, it gives the developer **direct control over velocity** rather than applying forces through the physics engine. Movement and collision detection are handled by the `move_and_slide()` method.

### Node Setup

The standard CharacterBody3D scene tree:

```
CharacterBody3D (root)
  +-- CollisionShape3D (CapsuleShape3D)
  +-- MeshInstance3D (character model)
  +-- AnimationPlayer or AnimationTree
  +-- Camera pivot (Node3D)
       +-- SpringArm3D
            +-- Camera3D
```

- **CollisionShape3D:** Use CapsuleShape3D for humanoid characters (height + radius). The capsule slides naturally against walls and stairs.
- **MeshInstance3D:** The visual representation. Can be a simple mesh for prototyping or an imported glTF model.

### Basic Movement Pattern (GDScript)

```gdscript
extends CharacterBody3D

var gravity = ProjectSettings.get_setting("physics/3d/default_gravity")
var speed = 4.0
var jump_speed = 6.0

func get_input():
    var input = Input.get_vector("strafe_left", "strafe_right", "move_forward", "move_back")
    velocity.x = input.x * speed
    velocity.z = input.y * speed

func _physics_process(delta):
    velocity.y += -gravity * delta
    get_input()
    move_and_slide()
```

### Key API Details

- **`move_and_slide()`** takes no parameters in Godot 4. You set the built-in `velocity` property directly, and the method applies delta, performs collision detection, and handles sliding along surfaces automatically.
- **`is_on_floor()`** returns true when the character is standing on a surface. Critical for jump logic: `if is_on_floor() and Input.is_action_just_pressed("jump"): velocity.y = jump_speed`.
- **`is_on_wall()`** and **`is_on_ceiling()`** detect other contact types.
- **`get_slide_collision()`** returns KinematicCollision3D objects for each collision that occurred during `move_and_slide()`.

### Advanced Movement Features

| Feature | Implementation |
|---------|---------------|
| **Acceleration/deceleration** | Lerp velocity toward target direction: `velocity.x = lerp(velocity.x, target_x, accel * delta)` |
| **Air control** | Use different speed/accel values when `!is_on_floor()` |
| **Slope handling** | `floor_max_angle` property (default 45 degrees). `floor_snap_length` prevents bouncing on slopes. |
| **Step climbing** | Not built-in; requires raycasting or shapecast for stair detection |
| **Coyote time** | Timer that allows jumping briefly after leaving an edge |
| **Input buffering** | Queue jump presses for a few frames before landing |

### CharacterBody3D vs RigidBody3D Decision Matrix

| Criteria | CharacterBody3D | RigidBody3D |
|----------|-----------------|-------------|
| Control model | Direct velocity | Forces/impulses |
| Feel | Arcade, responsive | Realistic, weighty |
| Use case | Players, NPCs | Crates, projectiles, ragdolls |
| Gravity | Manual application | Automatic via physics engine |
| Collision response | `move_and_slide()` | Automatic from physics solver |
| Stacking | Not supported | Supported |

### Community Assets

- **Ultimate Character Controller (UCharacterBody3D):** Asset Library plugin providing a pre-built, configurable character controller.
- **GDQuest Third-Person Controller:** Open-source reference implementation with smooth movement, jump, and camera integration ([gdquest-demos/godot-4-3d-third-person-controller](https://github.com/gdquest-demos/godot-4-3d-third-person-controller)).

---

## 2. 3D Camera Rigs

### Camera Types in Godot 4

Godot provides **Camera3D** as the base node. All camera behavior is built from this node plus helper nodes and scripts.

### Third-Person Camera with SpringArm3D

**SpringArm3D** is Godot's built-in collision-avoiding camera mount. It casts a ray from its origin along its local -Z axis. If the ray hits geometry, all child nodes (typically a Camera3D) are repositioned to the collision point. This prevents the camera from clipping through walls.

**Setup:**
```
Node3D (camera pivot, child of CharacterBody3D or separate)
  +-- SpringArm3D
       +-- Camera3D
```

**Configuration:**
- `spring_length`: Distance from pivot to camera (default 5.0)
- `margin`: Extra buffer distance from collision surfaces (default 0.01, recommended 0.1)
- `collision_mask`: Which layers the spring arm checks. Set the player's CollisionShape to a different layer (e.g., layer 2) to prevent camera-player collision.
- `shape`: Optional Shape3D resource. If set, uses a shape cast instead of a ray for broader collision detection.

**Rotation script pattern:**
```gdscript
# On the camera pivot node
func _unhandled_input(event):
    if event is InputEventMouseMotion:
        rotate_y(-event.relative.x * mouse_sensitivity)
        $SpringArm3D.rotate_x(-event.relative.y * mouse_sensitivity)
        $SpringArm3D.rotation.x = clamp($SpringArm3D.rotation.x, -PI/3, PI/3)
```

**Known Limitations:**
- At extreme angles, SpringArm3D can clip through thin geometry.
- Rapid spring_length changes may ignore collisions briefly.
- No built-in camera shake, smooth follow, or look-ahead. Use scripts or addons.

### First-Person Camera

Simpler than third-person. The Camera3D is a direct child of the CharacterBody3D:

```
CharacterBody3D
  +-- Camera3D (positioned at head height, e.g., y=1.5)
```

Mouse look rotates the CharacterBody3D on Y (horizontal) and the Camera3D on X (vertical, clamped to prevent over-rotation).

### Phantom Camera Addon

**Phantom Camera** ([ramokz/phantom-camera](https://github.com/ramokz/phantom-camera)) is a Godot 4 addon inspired by Unity's Cinemachine. It provides advanced camera behaviors without writing camera code.

**Key features:**
- **Priority system:** Multiple PhantomCamera nodes in a scene. The one with highest priority becomes active; Camera3D transitions to it with configurable tweening.
- **Follow modes:**
  - **Glued:** Camera sticks rigidly to target
  - **Simple:** Follows with optional offset and damping
  - **Group:** Centers on the midpoint of multiple targets, auto-adjusting distance to keep all in view
  - **Path:** Confines camera position to a Path3D while following target
  - **Framed:** Dead-zone-based dynamic framing (camera stays still until target moves past threshold)
- **Look-at:** Independent look-at target, separate from follow target
- **Tweening:** Configurable easing and duration for transitions between cameras

**Use cases:** Cutscenes, cinematic sequences, dynamic gameplay cameras (e.g., switching between exploration and combat cameras), following groups of characters.

### Camera Comparison

| Solution | Complexity | Features | Best For |
|----------|-----------|----------|----------|
| Raw Camera3D + script | Low | Full control | Simple FPS |
| SpringArm3D | Medium | Collision avoidance | Third-person |
| Phantom Camera | High | Pro-grade behaviors | Complex games, cutscenes |
| Custom interpolated | Medium | Smooth follow, predict | Racing, flight |

---

## 3. Jolt Physics Engine

### What is Jolt?

Jolt Physics is an open-source (MIT licensed), modern, multi-core rigid body physics and collision detection library developed by Jorrit Rouwe. It was designed for games and VR applications and is known for high performance and stability.

### Integration Timeline

| Version | Status |
|---------|--------|
| Pre-4.4 | Available as GDExtension plugin ([godot-jolt/godot-jolt](https://github.com/godot-jolt/godot-jolt)) |
| **4.4** (Mar 2025) | **Built into Godot** as an engine module. Experimental status. |
| 4.6 (planned) | Default for new projects (project.godot will specify Jolt) |
| 4.7 (planned) | Default 3D physics engine (DEFAULT maps to Jolt instead of GodotPhysics3D) |

### Enabling Jolt

In **Project Settings > Physics > 3D > Physics Engine**, select "Jolt Physics" instead of "GodotPhysics3D". No code changes needed — Jolt is a drop-in replacement implementing the same node types (RigidBody3D, CharacterBody3D, StaticBody3D, Area3D, joints, etc.).

### Jolt vs Godot Physics

| Aspect | Godot Physics 3D | Jolt Physics |
|--------|-----------------|--------------|
| **Performance** | Single-threaded | **Multi-threaded**, generally faster |
| **Stability** | Occasional tunneling, stacking issues | More stable stacking, fewer tunneling artifacts |
| **SoftBody3D** | Supported | **Not supported** |
| **Breakable joints** | Not supported | **Supported** |
| **Per-joint solver iterations** | Not supported | **Supported** |
| **Soft joint limits** | Not supported | **Supported** |
| **Determinism** | Non-deterministic | Not guaranteed in Godot integration (Jolt core is deterministic, but Godot wrapping is not) |
| **2D physics** | Supported | **3D only** — 2D still uses Godot Physics |
| **Status** | Stable, default | Experimental, becoming default in 4.6-4.7 |

### Recommendation

**Use Jolt for most 3D projects** as of Godot 4.4+. The only reason to stick with Godot Physics is if you rely on SoftBody3D nodes. Jolt is faster, more stable for complex simulations, and is the future default.

### Jolt-Specific Features

- **Breakable joints:** Joints can be configured to break when forces exceed a threshold
- **Soft limits:** Joint limits that apply spring-like resistance rather than hard stops
- **Per-joint solver iterations:** Fine-tune accuracy vs performance per joint
- **Better character controller:** More stable on slopes and edges

---

## 4. Spatial Shaders

### Overview

Spatial shaders are Godot's 3D shader type, used for rendering MeshInstance3D and other 3D geometry. They are the most complex shader type in Godot, supporting vertex, fragment, and light processor functions.

### Shader Structure

```glsl
shader_type spatial;

// Render modes (optional, semicolon-separated)
render_mode unshaded, cull_disabled;

// Uniforms
uniform vec4 albedo_color : source_color = vec4(1.0);
uniform sampler2D albedo_texture : source_color;

void vertex() {
    // Modify vertex positions, normals, UVs
    // Inputs: VERTEX, NORMAL, TANGENT, UV, UV2, COLOR
    // Runs in model space
}

void fragment() {
    // Set material properties
    // Key outputs: ALBEDO, METALLIC, ROUGHNESS, EMISSION, NORMAL_MAP, AO, ALPHA
    ALBEDO = texture(albedo_texture, UV).rgb * albedo_color.rgb;
    ROUGHNESS = 0.5;
    METALLIC = 0.0;
}

void light() {
    // Custom lighting calculation (optional)
    // Called per-light, per-pixel
    // Inputs: LIGHT, LIGHT_COLOR, ATTENUATION, DIFFUSE_LIGHT, SPECULAR_LIGHT
}
```

### Render Modes

Render modes control how the shader interacts with the rendering pipeline:

| Mode | Effect |
|------|--------|
| `unshaded` | Bypass all lighting. No `light()` function needed. Used for UI elements in 3D, debug visuals. |
| `blend_mix` / `blend_add` / `blend_sub` / `blend_mul` | Blending modes for transparency |
| `depth_draw_opaque` / `depth_draw_always` / `depth_draw_never` | Depth buffer writing control |
| `cull_back` / `cull_front` / `cull_disabled` | Face culling |
| `diffuse_burley` / `diffuse_lambert` / `diffuse_toon` | Diffuse shading models |
| `specular_schlick_ggx` / `specular_toon` | Specular shading models |
| `vertex_lighting` | Per-vertex instead of per-pixel lighting (performance) |
| `world_vertex_coords` | `vertex()` operates in world space instead of model space |
| `shadows_disabled` | Object doesn't cast or receive shadows |
| `ambient_light_disabled` | Ignore ambient light |
| `fog_disabled` | Ignore fog |

### Key Fragment Outputs

| Variable | Type | Purpose | Default |
|----------|------|---------|---------|
| `ALBEDO` | vec3 | Base color | white |
| `ALPHA` | float | Transparency | 1.0 |
| `METALLIC` | float | Metallic PBR | 0.0 |
| `ROUGHNESS` | float | Surface roughness | 1.0 |
| `SPECULAR` | float | Specular intensity | 0.5 |
| `EMISSION` | vec3 | Self-illumination | black |
| `NORMAL_MAP` | vec3 | Normal mapping | flat |
| `NORMAL_MAP_DEPTH` | float | Normal map intensity | 1.0 |
| `RIM` | float | Rim/Fresnel lighting | 0.0 |
| `RIM_TINT` | float | Rim light tint | 0.5 |
| `AO` | float | Ambient occlusion | 1.0 |
| `AO_LIGHT_AFFECT` | float | AO on direct light | 0.0 |
| `SSS_STRENGTH` | float | Subsurface scattering | 0.0 |
| `SSS_TRANSMITTANCE_COLOR` | vec4 | SSS color | — |

### Common Shader Recipes

**Dissolve effect:**
```glsl
uniform float dissolve_amount : hint_range(0.0, 1.0) = 0.0;
uniform sampler2D noise_tex;

void fragment() {
    float noise = texture(noise_tex, UV).r;
    if (noise < dissolve_amount) discard;
    ALBEDO = vec3(1.0);
    EMISSION = vec3(1.0, 0.3, 0.0) * step(noise, dissolve_amount + 0.05);
}
```

**Toon/cel shading:**
```glsl
render_mode diffuse_toon, specular_toon;
void fragment() {
    ALBEDO = vec3(0.8, 0.2, 0.3);
    ROUGHNESS = 1.0;
    METALLIC = 0.0;
}
```

**Vertex displacement (waves):**
```glsl
uniform float wave_speed = 2.0;
uniform float wave_height = 0.5;
void vertex() {
    VERTEX.y += sin(VERTEX.x * 2.0 + TIME * wave_speed) * wave_height;
}
```

### Godot Shaders Community Resource

[godotshaders.com](https://godotshaders.com/shader-type/spatial/) — community-curated library of ready-to-use spatial shaders covering water, fire, outlines, hologram effects, terrain blending, dissolve, force fields, and more.

### Visual Shader Alternative

For artists who prefer node-based editing, Godot's **VisualShader** editor provides the same spatial shader capabilities through a graph-based interface. Nodes map 1:1 to GLSL operations.

---

## 5. CSG Prototyping and Grayboxing

### What is CSG?

**Constructive Solid Geometry (CSG)** combines primitive shapes using boolean operations to create complex geometry directly in the Godot editor. CSG nodes are designed for **level prototyping and grayboxing** — blocking out game levels before committing to final art.

### CSG Node Types

| Node | Shape |
|------|-------|
| `CSGBox3D` | Rectangular box |
| `CSGSphere3D` | Sphere |
| `CSGCylinder3D` | Cylinder or cone |
| `CSGTorus3D` | Torus (donut) |
| `CSGPolygon3D` | Extruded 2D polygon (custom cross-section) |
| `CSGMesh3D` | Wraps any Mesh resource for CSG operations |
| `CSGCombiner3D` | Empty container for organizing CSG children |

### Boolean Operations

Every CSG node has an `operation` property with three modes:

1. **Union** — Merges geometry of parent and child. Intersecting volume is merged seamlessly.
2. **Intersection** — Only the overlapping volume remains. Everything else is removed.
3. **Subtraction** — Child shape carves into parent shape, creating holes, doorways, windows.

### Grayboxing Workflow

1. **Block out rooms** with CSGBox3D nodes set to Union
2. **Carve doorways** with CSGBox3D children set to Subtraction
3. **Add architectural features** (pillars = CSGCylinder3D Union, alcoves = CSGBox3D Subtraction)
4. **Apply prototype materials** — Use solid colors or dev textures (grid patterns) via the Material property
5. **Test gameplay** on the CSG layout before any art production
6. **Replace with final meshes** — Export CSG to mesh (MeshInstance3D) or replace entirely with imported models

### Prototyping Asset

The **Prototype CSGs** asset from the Godot Asset Library provides pre-configured CSG blocks with configurable dev textures (colors, grid patterns, measurement markers) for professional grayboxing.

### Performance Guidelines

- CSG is **not for production geometry**. It recalculates boolean operations every frame in the editor and on load.
- Keep CSG trees shallow. Deep nesting compounds computation.
- Use **CSGCombiner3D** to separate independent CSG groups into separate trees.
- For runtime-generated geometry, use SurfaceTool or ArrayMesh instead of CSG.
- CSG nodes generate collision shapes via the `use_collision` property — useful for quick prototyping but not optimized for production.

### CSG-to-Mesh Conversion

To freeze CSG geometry into a static mesh for production:
1. Select the CSG root node
2. In the editor toolbar: **Mesh > Create Trimesh Static Body** (for collision) or export via script using `get_meshes()`
3. Replace the CSG tree with MeshInstance3D + CollisionShape3D

**Note:** CSGBox3D and RigidBody3D collision has known inconsistencies (GitHub issue #76475). For physics interactions, convert to proper mesh collision shapes.

---

## 6. Navigation Mesh and Pathfinding

### Architecture Overview

Godot 4's navigation system consists of three layers:

1. **NavigationServer3D** — Singleton that manages all navigation data, computes paths, handles avoidance
2. **NavigationRegion3D** — Defines a region containing a NavigationMesh resource
3. **NavigationAgent3D** — Attached to characters, requests paths and handles movement

### Setup Steps

**Step 1: Define the walkable area**
```
Node3D (scene root)
  +-- NavigationRegion3D
       +-- (your level geometry as children or nearby)
  +-- (static bodies, walls, floors)
```

- Add a NavigationRegion3D node to your scene
- Assign a NavigationMesh resource to it
- The NavigationMesh is baked from your scene geometry, defining where agents can walk

**Step 2: Bake the NavigationMesh**
- Select the NavigationRegion3D
- Click **Bake NavMesh** in the toolbar
- The baker analyzes all geometry within the region and generates a walkable polygon mesh
- Key bake parameters:
  - `agent_radius`: Clearance from walls (character half-width)
  - `agent_height`: Minimum ceiling height
  - `agent_max_climb`: Maximum step height
  - `agent_max_slope`: Maximum walkable slope angle

**Step 3: Add a NavigationAgent3D to your character**
```
CharacterBody3D
  +-- NavigationAgent3D
  +-- CollisionShape3D
  +-- MeshInstance3D
```

**Step 4: Script the movement**
```gdscript
extends CharacterBody3D

@onready var nav_agent = $NavigationAgent3D
var speed = 5.0

func set_target(target_pos: Vector3):
    nav_agent.target_position = target_pos

func _physics_process(delta):
    if nav_agent.is_navigation_finished():
        return
    var next_pos = nav_agent.get_next_path_position()
    var direction = (next_pos - global_position).normalized()
    velocity = direction * speed
    move_and_slide()
```

### Dynamic Obstacles

**NavigationObstacle3D** can block or alter agent paths:

- **Dynamic obstacles** (radius-based): Agents steer around them in real-time using RVO (Reciprocal Velocity Obstacle) avoidance. These affect avoidance, not pathfinding.
- **Static obstacles** (vertices-based): Carved into the navigation mesh, affecting pathfinding. Require navmesh rebake.

**Important limitation:** Dynamic obstacles affect avoidance behavior only. If a dynamic obstacle completely blocks the only path, the agent will NOT reroute — it will keep pushing against the obstacle. For full path blocking, rebake the navmesh or use navigation mesh source geometry.

### Agent Avoidance

NavigationAgent3D has built-in RVO avoidance:

- Enable `avoidance_enabled` on the agent
- Set `radius` for the agent's avoidance footprint
- Set `max_speed` to limit avoidance velocity
- Multiple agents will steer around each other automatically
- Use `velocity_computed` signal to get the adjusted velocity

### Navigation Links

**NavigationLink3D** connects two disconnected navmesh areas. Use cases:
- Jump pads
- Teleporters
- Ladder endpoints
- One-way drops

Each link has a start and end position, is bidirectional by default, and can be made one-way.

### Rebaking at Runtime

If the level changes (doors opening, bridges building), call `NavigationRegion3D.bake_navigation_mesh()` at runtime. This is async and may take a frame or two.

---

## 7. 3D Lighting and Environment

### WorldEnvironment Node

The **WorldEnvironment** node defines global environmental settings for a 3D scene. Only one can be active per viewport. It holds an Environment resource with settings for:

- Background (solid color, sky, custom)
- Ambient lighting
- Fog
- Tonemapping
- Post-processing effects

### Light Types

| Light Type | Node | Use Case |
|-----------|------|----------|
| **Directional** | DirectionalLight3D | Sun, moon. Infinite range, parallel rays. |
| **Omni** | OmniLight3D | Point lights, candles, lamps. Radiates in all directions. |
| **Spot** | SpotLight3D | Flashlights, stage lighting. Cone-shaped. |

### Global Illumination Systems

Godot 4 provides three GI solutions with different tradeoffs:

#### LightmapGI

- **How:** Pre-bakes indirect lighting into texture atlases
- **Quality:** Highest accuracy, but resolution-dependent
- **Performance:** Cheapest at runtime (textures, no computation)
- **Flexibility:** Fully static — cannot change after baking
- **Scene types:** Interior environments, static scenes
- **Renderer:** All backends (Forward+, Mobile, Compatibility)
- **Bake time:** Minutes to hours depending on scene complexity

#### VoxelGI

- **How:** Bakes indirect lighting into a 3D voxel grid
- **Quality:** Good approximation, smooth but less precise than lightmaps
- **Performance:** Moderate GPU cost at runtime
- **Flexibility:** Semi-dynamic — baked lighting but supports dynamic objects receiving GI
- **Scene types:** Small-to-medium rooms, contained areas
- **Renderer:** Forward+ only
- **Bake time:** Seconds to minutes

#### SDFGI (Signed Distance Field Global Illumination)

- **How:** Real-time GI using signed distance fields. No baking required.
- **Quality:** Good for large scenes, some artifacts on small details
- **Performance:** Most expensive. Significant GPU cost.
- **Flexibility:** Fully dynamic — works with moving geometry
- **Scene types:** Large open worlds, dynamic environments
- **Renderer:** Forward+ only
- **Bake time:** None (real-time)

#### GI Comparison Matrix

| Aspect | LightmapGI | VoxelGI | SDFGI |
|--------|-----------|---------|-------|
| Runtime cost | Very low | Medium | High |
| Quality | Highest | Good | Good |
| Dynamic lights | No | Partial | Yes |
| Dynamic objects | No | Receive only | Yes |
| Open worlds | No (must bake) | No (limited volume) | **Yes** |
| Mobile support | **Yes** | No | No |
| Bake required | Yes (long) | Yes (short) | **No** |

### Post-Processing Effects (via Environment resource)

| Effect | Description |
|--------|-------------|
| **SSAO** (Screen-Space Ambient Occlusion) | Darkens creases and corners. Adds depth perception. |
| **SSIL** (Screen-Space Indirect Lighting) | Approximates color bleeding from bright surfaces. |
| **SSR** (Screen-Space Reflections) | Dynamic reflections on glossy surfaces. |
| **Glow/Bloom** | Bright areas bleed light into surroundings. |
| **Tonemapping** | Maps HDR to screen range. Options: Linear, Reinhard, Filmic, ACES. |
| **DOF** (Depth of Field) | Blurs foreground/background based on focal distance. |
| **Fog** | Exponential or height-based fog for atmosphere. |
| **Volumetric Fog** | 3D fog with light scattering (Forward+ only). |
| **Adjustments** | Brightness, contrast, saturation color grading. |

### Sky System

The **Sky** resource in the Environment can use:
- **ProceduralSky:** Built-in sky with configurable sun, ground color, sky gradient
- **PanoramicSky:** HDRI equirectangular image for realistic skyboxes
- **PhysicalSky:** Physically-based sky model with Rayleigh/Mie scattering
- **ShaderSky:** Custom sky shader for procedural effects

### Practical Setup (Minimal 3D Scene)

Every 3D scene needs at minimum:
1. **WorldEnvironment** with an Environment resource (set background to Sky, enable ambient light)
2. **DirectionalLight3D** (sun) — enable shadows, set energy ~1.0, shadow bias ~0.01
3. Optionally: ReflectionProbe for enclosed spaces, VoxelGI/SDFGI for indirect lighting

---

## 8. Blender-to-Godot 3D Pipeline

### Format Options

| Format | Recommendation |
|--------|---------------|
| **glTF 2.0 (.glb/.gltf)** | **Recommended.** Smaller files, faster import, full PBR material support, animation support. Industry standard. |
| **.blend (direct import)** | Godot can import .blend files directly if Blender is installed. Convenient but requires Blender on the build machine. |
| **FBX** | Legacy support via ufbx. Use for Mixamo downloads. glTF preferred otherwise. |
| **Collada (.dae)** | Legacy. Avoid for new work. |
| **OBJ** | Static meshes only. No animations, no scene hierarchy. |

### Standard glTF Workflow

1. **Model in Blender** — Create meshes, set up materials using Principled BSDF
2. **Export from Blender:** File > Export > glTF 2.0 (.glb/.gltf)
   - Check "Selected Objects" if exporting specific items
   - Check "Embed Images" for self-contained .glb files
   - Under "Include," export mesh, armature, and animation as needed
3. **Import in Godot:** Drop the .glb file into the project's `res://` filesystem
4. **Configure import:** Double-click the file, adjust settings in the Import dock
5. **Instance in scene:** Drag from FileSystem to Scene tree or use "Instance Scene"

### Blender-to-Godot Pipeline Addon

The **Blender to Godot 4 Pipeline Addon** (v2.5.5, Jan 2026) provides enhanced import features:
- Collision shape setup directly in Blender (naming conventions or custom properties)
- MultiMesh configuration
- Script attachment during import
- Custom material overrides
- NavMesh generation from Blender geometry
- Support for Blender 3.6 through 5.0

**Setup:** Install the addon in Blender, configure the GLTFImporter.gd in Godot's Project Settings > Import Defaults > Scene > Import Script.

### Material Handling

- Blender's **Principled BSDF** maps directly to Godot's StandardMaterial3D
- Materials are de-duplicated and exported as `.tres` resource files
- Settings supported by Blender shaders auto-update on reimport
- Godot-specific material properties (rim, subsurface) are configured in Godot after import

### Mixamo Animation Pipeline

**Step 1: Character setup**
- Download character from Mixamo with "FBX for Unity" or "FBX Binary" format
- Or use your own Blender character uploaded to Mixamo for auto-rigging

**Step 2: Animation downloads**
- Download animations from Mixamo as FBX, selecting "Without Skin" for animations (smaller files)
- Use "With Skin" only for the initial character export

**Step 3: Import to Blender**
- Import the FBX character and animations into Blender
- Use the **Godot Mixamo Converter** addon ([CodeDoes/godot_mixamo_converter](https://github.com/CodeDoes/godot_mixamo_converter)) to batch-convert and rename bones

**Step 4: Import to Godot**
- Export from Blender as glTF
- In Godot's Advanced Import Settings, open Skeleton > BoneMap
- Map bones to Godot's standard skeleton naming for retargeting
- Use AnimationLibrary to manage multiple animation sets

**Key tools:**
- **Mixamo Animations to Godot Plugin:** Extracts animations from Mixamo FBX files into AnimationLibrary resources
- **Godot4-OpenAnimationLibraries:** Pre-made animation libraries ready for bone retargeting

### Naming Conventions for Auto-Import

Blender objects with specific suffixes are auto-converted on import:
- `-col` or `-convcol`: Convex collision shape
- `-colonly`: Collision shape only (no visible mesh)
- `-rigid`: RigidBody3D with collision
- `-navmesh`: Navigation mesh region

---

## 9. 3D Performance Optimization

### LOD (Level of Detail)

#### Automatic Mesh LOD

Godot 4 automatically generates lower-detail versions of imported meshes using the **meshoptimizer** library.

- **Supported formats:** glTF, .blend, Collada, FBX (not OBJ)
- **Automatic:** No manual configuration needed. LODs are generated on import and selected at runtime based on screen-space coverage.
- **Screen-space metric:** LOD selection considers camera FOV and viewport resolution. Higher FOV / lower resolution = more aggressive LOD switching.
- **Disable per-mesh:** In the Import dock, disable LOD generation for meshes where simplification causes artifacts.

#### Manual LOD via Visibility Ranges (HLOD)

For artist-controlled LOD, use **visibility_range** properties on GeometryInstance3D nodes:
- `visibility_range_begin` / `visibility_range_end`: Distance range where the mesh is visible
- `visibility_range_begin_margin` / `visibility_range_end_margin`: Hysteresis to prevent popping
- `visibility_range_fade_mode`: Fade transitions between LOD levels

**HLOD pattern:** Multiple MeshInstance3D nodes at different detail levels, each with non-overlapping visibility ranges. A MultiMeshInstance3D can replace a group of distant objects.

### Occlusion Culling

Prevents rendering objects hidden behind other objects.

**Setup:**
1. Add **OccluderInstance3D** nodes with appropriate occluder shapes (box, sphere, polygon)
2. Or use **automatic occluder baking** from mesh data
3. Enable in Project Settings > Rendering > Occlusion Culling

**Limitations:**
- MultiMeshInstance3D, GPUParticles3D, CPUParticles3D, and CSG nodes cannot be occluders (only occludees)
- Works best with large, opaque occluders (walls, floors, terrain)

### MultiMesh

For rendering thousands of identical objects (grass, trees, debris, crowds):

- **MultiMeshInstance3D** draws many instances of the same mesh in a single draw call
- Supports per-instance transforms, colors, and custom data
- **Massive performance gain:** Thousands of objects at minimal GPU cost vs individual MeshInstance3D nodes
- Use MultiMesh for foliage, particles, decorative objects, anything with identical geometry

### Draw Call Optimization

| Strategy | Impact |
|----------|--------|
| Merge static geometry into fewer meshes | Reduces draw calls |
| Use MultiMesh for repeated objects | Massive draw call reduction |
| Reduce material count (atlas textures) | Fewer material switches |
| Disable shadows on small/distant objects | Reduces shadow pass cost |
| Use `vertex_lighting` render mode in shaders | Cheaper than per-pixel |
| Limit real-time lights (especially shadow-casting) | Each shadow = extra render pass |

### GPU Optimization

| Strategy | Impact |
|----------|--------|
| Lower shadow resolution | Reduces shadow map memory/compute |
| Use SSAO instead of full GI | Cheaper approximation |
| Reduce post-processing effects | Direct GPU savings |
| Use Mobile renderer for lower-end targets | Simpler render pipeline |
| Limit transparency/alpha (overdraw) | Reduces fragment shader work |
| Use Compatibility renderer for low-end/web | Most performant, fewest features |

### CPU Optimization

| Strategy | Impact |
|----------|--------|
| Use Jolt physics (multi-threaded) | Better CPU utilization |
| Reduce physics body count | Fewer collision checks |
| Use StaticBody3D for immovable objects | Cheaper than RigidBody3D |
| Limit NavigationAgent3D count | Avoidance is CPU-intensive |
| Use `_physics_process()` for physics, `_process()` for visuals | Correct tick separation |

### Profiling Tools

- **Debugger > Monitors:** Real-time FPS, draw calls, objects, vertices, physics time
- **Debugger > Profiler:** Per-function CPU profiling
- **RenderingServer stats:** `RenderingServer.get_rendering_info()` for GPU metrics

---

## 10. 3D Audio

### AudioStreamPlayer3D

Godot's spatial audio node. Plays sound positioned in 3D space with automatic:
- **Distance attenuation** (volume decreases with distance)
- **Stereo panning** (sound shifts left/right based on listener position)
- **Doppler effect** (pitch shift from relative motion)
- **Low-pass filtering** (distant sounds become muffled)

### Key Properties

| Property | Purpose | Default |
|----------|---------|---------|
| `max_distance` | Sound inaudible beyond this distance | 0 (infinite) |
| `unit_size` | Reference distance for attenuation | 10.0 |
| `attenuation_model` | How volume decreases: Inverse Distance, Inverse Square, Logarithmic, Disabled | Inverse Distance |
| `max_db` | Maximum volume at closest range | 3.0 |
| `attenuation_filter_cutoff_hz` | Low-pass filter cutoff for distant sounds. Set to 20500 to disable. | 5000 |
| `attenuation_filter_db` | How much the filter attenuates at max distance | -24.0 |
| `doppler_tracking` | None, Idle, Physics — when to update Doppler | Disabled |
| `emission_angle_enabled` | Directional audio (e.g., speaker facing forward) | false |
| `emission_angle_degrees` | Cone angle for directional audio | 45.0 |

### Audio Listener

By default, the active Camera3D acts as the audio listener. To override:
- Add an **AudioListener3D** node to the scene
- Call `make_current()` to activate it
- Useful for split-screen or detached camera scenarios

### Area3D Audio Zones

Area3D nodes can override audio behavior for sounds within their volume:

**Reverb Bus:**
- Enable `reverb_bus_enabled` on the Area3D
- Set `reverb_bus_name` to a bus with AudioEffectReverb
- `reverb_bus_uniformity`: 0.0 = directional reverb, 1.0 = uniform (warehouse-like)
- `reverb_bus_amount`: Mix level of the reverb (0.0–1.0)

**Audio Bus Override:**
- Override the audio bus for all AudioStreamPlayer3D nodes within the area
- Useful for underwater effects, indoor/outdoor transitions

**Known issue:** Area3D reverb can sometimes prevent AudioStreamPlayer3D from outputting to its own bus (Godot issue #96480). Workaround: Use separate buses explicitly.

### Audio Bus System

Godot's audio routing uses a bus system (similar to a mixing console):
- **Master bus** receives all audio by default
- Create additional buses for categories: Music, SFX, Ambient, Voice
- Add **AudioEffects** to buses: Reverb, Delay, Chorus, Compressor, EQ, Limiter, Distortion
- AudioStreamPlayer3D routes to a specific bus via the `bus` property

### 3D Audio Best Practices

1. **Set `max_distance`** on all AudioStreamPlayer3D nodes to prevent unnecessary mixing of inaudible sounds
2. **Use audio buses** for volume categories (allow players to adjust SFX vs music independently)
3. **Enable Doppler** only where needed (vehicles, projectiles) — has CPU cost
4. **Use Area3D zones** for environmental audio changes (cave reverb, underwater filter)
5. **Limit simultaneous sounds** — polyphony has CPU and perceptual limits. Use `max_polyphony` property.
6. **Import formats:** Use `.ogg` (Vorbis) for music (streaming), `.wav` for SFX (low latency)

---

## 11. Terrain Systems

### Terrain3D (Recommended)

**[TokisanGames/Terrain3D](https://github.com/TokisanGames/Terrain3D)** — The leading terrain solution for Godot 4.

**Architecture:**
- Written in C++ as a GDExtension plugin
- GPU-driven **Geometric Clipmap Mesh** (same technique as The Witcher 3)
- Up to 10 LOD levels for terrain mesh
- Supports terrains from 64x64m to 65.5x65.5km

**Editor Features:**
- Sculpting brushes (raise, lower, smooth, flatten)
- Hole punching (for caves, tunnels)
- Texture painting with up to 32 textures
- Texture rotation and scale painting
- Color and wetness painting
- Texture detiling (reduces visible repetition)

**Additional Features:**
- Foliage instancing with 10 LOD levels
- Heightmap import from external tools
- Accessible via GDScript, C#, and other Godot-supported languages
- Latest version supports Godot 4.4

### Other Terrain Options

| Plugin | Key Feature | Best For |
|--------|-------------|----------|
| **TerrainCrafter** | Procedural infinite terrain | Open-world, exploration |
| **M Terrain** | Sculpt, splatmap, holes, water | Artistic terrain editing |
| **Procedural-Terrain-Generator** | MeshInstance3D + heightmap | Learning, simple procedural |
| **TerraBrush** | Painting-focused terrain | Quick terrain prototyping |

### Procedural Terrain Generation

For procedural approaches without plugins:
- Use **SurfaceTool** or **ArrayMesh** to generate terrain mesh from noise
- FastNoiseLite built into Godot for noise generation
- Apply heightmap to a PlaneMesh via vertex shader
- Use MultiMesh for vegetation distribution based on terrain data

---

## 12. RigidBody3D and Collision

### RigidBody3D Overview

RigidBody3D implements full physics simulation. Unlike CharacterBody3D, you **cannot directly set its position or velocity** during gameplay. Instead, apply forces and impulses:

```gdscript
# Apply continuous force (e.g., thrust)
apply_force(Vector3(0, 0, -100))

# Apply instantaneous impulse (e.g., explosion)
apply_impulse(Vector3(0, 500, 0))

# Apply torque (rotation force)
apply_torque(Vector3(0, 10, 0))
```

### Key Properties

| Property | Purpose |
|----------|---------|
| `mass` | Weight affects force response (heavier = harder to move) |
| `gravity_scale` | Multiplier on gravity (0 = zero-g, 2 = double gravity) |
| `linear_damp` / `angular_damp` | Drag to slow movement/rotation |
| `freeze` | Stop all physics simulation on this body |
| `freeze_mode` | Static (no collision response) or Kinematic (can be moved manually) |
| `continuous_cd` | Enable continuous collision detection to prevent tunneling |
| `contact_monitor` | Enable collision signal reporting |
| `max_contacts_reported` | How many simultaneous collisions to track |

### Collision Detection Signals

Enable `contact_monitor = true` and set `max_contacts_reported > 0` to receive:
- `body_entered(body)` / `body_exited(body)` — PhysicsBody3D collisions
- `body_shape_entered` / `body_shape_exited` — Shape-level collision data

### Collision Layers and Masks

Godot uses a layer/mask system for collision filtering:
- **Layer:** Which layer(s) this object belongs to
- **Mask:** Which layer(s) this object scans for collisions

Example: Player on layer 1, enemies on layer 2, projectiles on layer 3. Player mask includes layers 2 and 3 (collides with enemies and projectiles). Enemies mask includes layer 1 and 3. Projectiles mask includes layers 1 and 2.

### Collision Shape Types

| Shape | Performance | Use Case |
|-------|-------------|----------|
| SphereShape3D | Fastest | Balls, simple objects |
| BoxShape3D | Fast | Crates, walls, floors |
| CapsuleShape3D | Fast | Characters, humanoids |
| CylinderShape3D | Medium | Pillars, barrels |
| ConvexPolygonShape3D | Medium | Simple irregular shapes (max ~256 verts) |
| ConcavePolygonShape3D | Slowest | Complex static geometry (trimesh) — StaticBody3D only |
| HeightMapShape3D | Variable | Terrain collision |

### Physics Material

Apply PhysicsMaterial to shapes to control:
- `friction`: Surface grip (0 = ice, 1 = rubber)
- `bounce`: Restitution (0 = no bounce, 1 = perfect bounce)
- `rough` / `absorbent`: Override combination modes

---

## 13. Learning Resources

### Official

- [Godot Docs: Your First 3D Game](https://docs.godotengine.org/en/stable/getting_started/first_3d_game/index.html) — Step-by-step beginner tutorial
- [Godot Docs: 3D tutorials section](https://docs.godotengine.org/en/stable/tutorials/3d/index.html) — Comprehensive reference
- [Godot Docs: Spatial Shaders](https://docs.godotengine.org/en/stable/tutorials/shaders/shader_reference/spatial_shader.html)
- [Godot Docs: Using Jolt Physics](https://docs.godotengine.org/en/latest/tutorials/physics/using_jolt_physics.html)

### Community & Courses

- [GDQuest Library](https://www.gdquest.com/library/first_3d_game_godot4_arena_fps/) — Free 3D arena FPS course (updated Feb 2026)
- [KidsCanCode Godot 4 Recipes](https://kidscancode.org/godot_recipes/4.x/) — CharacterBody3D examples, camera rigs, 3D fundamentals
- [GameDev.tv Godot 3D Course](https://gamedev.tv/courses/godot-complete-3d) — Paid, project-based (rocket, tower defense, FPS)
- [Udemy: Complete Godot 3D](https://www.udemy.com/course/complete-godot-3d/) — 5 game projects
- [Godot Shaders](https://godotshaders.com/shader-type/spatial/) — Community shader library

### Books

- *Game Development with Godot 4: A Complete Introduction* by Alan Thorn (2026) — Covers 2D and 3D, GDScript, interactive scenes

### Key GitHub Repos

- [gdquest-demos/godot-4-3d-third-person-controller](https://github.com/gdquest-demos/godot-4-3d-third-person-controller)
- [ramokz/phantom-camera](https://github.com/ramokz/phantom-camera)
- [TokisanGames/Terrain3D](https://github.com/TokisanGames/Terrain3D)
- [godot-jolt/godot-jolt](https://github.com/godot-jolt/godot-jolt)
- [catprisbrey/Godot4-OpenAnimationLibraries](https://github.com/catprisbrey/Godot4-OpenAnimationLibraries)

---

## 14. Key Takeaways and Recommendations

### Architecture Decisions

1. **Physics engine:** Use **Jolt** (Godot 4.4+) unless you need SoftBody3D. It is faster, more stable, and becoming the default.
2. **GI system:** Start with **VoxelGI** for contained scenes, **SDFGI** for open worlds. Use **LightmapGI** for maximum quality on mobile or static scenes.
3. **Camera system:** Start with SpringArm3D for third-person. Graduate to Phantom Camera if you need cinematic features or complex camera behaviors.
4. **Terrain:** Use **Terrain3D** for any serious terrain work. It is the de facto standard with active development.
5. **Import format:** Use **glTF (.glb)** for all Blender-to-Godot transfers. Consider the Pipeline Addon for complex projects.

### Development Workflow

1. **Graybox first** with CSG — block out levels, test gameplay, iterate fast
2. **Replace with production meshes** once gameplay is validated
3. **Enable automatic LOD** on import (default) — only disable for meshes with artifacts
4. **Use MultiMesh** for any repeated geometry (vegetation, debris, crowds)
5. **Set up audio buses early** — Master, Music, SFX, Ambient. Add effects per-zone with Area3D.
6. **Profile early and often** — Use the built-in profiler before optimizing blindly

### Common Pitfalls

| Pitfall | Solution |
|---------|----------|
| Scene is completely dark | Add WorldEnvironment + DirectionalLight3D |
| Camera clips through walls | Use SpringArm3D with margin > 0 |
| Character slides on slopes | Set `floor_snap_length` on CharacterBody3D |
| Physics objects tunnel through walls | Enable `continuous_cd` on RigidBody3D, or use Jolt |
| Mixamo bones don't retarget | Check BoneMap in Advanced Import Settings |
| CSG performance drops | Split into separate CSGCombiner3D trees |
| NavMesh agents push through obstacles | Obstacles only affect avoidance, not pathfinding; rebake for path blocking |
| Jolt missing SoftBody3D | Stick with Godot Physics for soft body simulation |

---

## Sources

### Official Documentation
- [Godot Docs: CharacterBody3D](https://docs.godotengine.org/en/stable/classes/class_characterbody3d.html)
- [Godot Docs: SpringArm3D](https://docs.godotengine.org/en/stable/classes/class_springarm3d.html)
- [Godot Docs: Third-Person Camera with Spring Arm](https://docs.godotengine.org/en/latest/tutorials/3d/spring_arm.html)
- [Godot Docs: Environment and Post-Processing](https://docs.godotengine.org/en/stable/tutorials/3d/environment_and_post_processing.html)
- [Godot Docs: Global Illumination](https://docs.godotengine.org/en/stable/tutorials/3d/global_illumination/index.html)
- [Godot Docs: Spatial Shaders](https://docs.godotengine.org/en/stable/tutorials/shaders/shader_reference/spatial_shader.html)
- [Godot Docs: Your First 3D Shader](https://docs.godotengine.org/en/stable/tutorials/shaders/your_first_shader/your_first_3d_shader.html)
- [Godot Docs: Prototyping Levels with CSG](https://docs.godotengine.org/en/stable/tutorials/3d/csg_tools.html)
- [Godot Docs: 3D Navigation Overview](https://docs.godotengine.org/en/stable/tutorials/navigation/navigation_introduction_3d.html)
- [Godot Docs: Using Navigation Meshes](https://docs.godotengine.org/en/stable/tutorials/navigation/navigation_using_navigationmeshes.html)
- [Godot Docs: Optimizing 3D Performance](https://docs.godotengine.org/en/stable/tutorials/performance/optimizing_3d_performance.html)
- [Godot Docs: Mesh LOD](https://docs.godotengine.org/en/stable/tutorials/3d/mesh_lod.html)
- [Godot Docs: Visibility Ranges (HLOD)](https://docs.godotengine.org/en/stable/tutorials/3d/visibility_ranges.html)
- [Godot Docs: Occlusion Culling](https://docs.godotengine.org/en/stable/tutorials/3d/occlusion_culling.html)
- [Godot Docs: AudioStreamPlayer3D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer3d.html)
- [Godot Docs: Using Jolt Physics](https://docs.godotengine.org/en/latest/tutorials/physics/using_jolt_physics.html)
- [Godot Docs: RigidBody3D](https://docs.godotengine.org/en/stable/classes/class_rigidbody3d.html)
- [Godot Docs: Physics Introduction](https://docs.godotengine.org/en/stable/tutorials/physics/physics_introduction.html)

### Tutorials & Guides
- [GDQuest: Your First 3D Game with Godot 4](https://www.gdquest.com/library/first_3d_game_godot4_arena_fps/)
- [GDQuest: Character Movement in 3D](https://www.gdquest.com/library/character_movement_3d_platformer/)
- [GDQuest: 3D Third-Person Controller](https://www.gdquest.com/tutorial/godot/3d/third-person-character-controller/)
- [KidsCanCode: Character Controller](https://kidscancode.org/godot_recipes/4.x/3d/assets/character_controller/index.html)
- [KidsCanCode: CharacterBody3D Movement](https://kidscancode.org/godot_recipes/4.x/3d/characterbody3d_examples/index.html)
- [TestDevLab: How to Create Your First 3D Game in Godot 4.3](https://www.testdevlab.com/blog/how-to-create-3d-game-in-godot-4-3)
- [Generalist Programmer: Godot 3D Complete Tutorial 2025](https://generalistprogrammer.com/tutorials/godot-3d-game-development-complete-tutorial)
- [GameFromScratch: Godot 4 Lighting, Shadows and GI](https://gamefromscratch.com/godot-4-x-3d-tutorial-lighting-shadows-and-global-illumination/)
- [GameFromScratch: Godot 4.4 Jolt Physics](https://gamefromscratch.com/godot-4-4-gets-native-jolt-physics-support/)
- [Hexaquo: Environment and Light in Godot](https://hexaquo.at/pages/environment-and-light-in-godot-setting-up-for-photorealistic-3d-graphics/)
- [DanielTPerry: 3D Navigation in Godot](https://www.danieltperry.me/post/godot-navigation/)
- [Toolify: Master Pathfinding with Navigation3D](https://www.toolify.ai/ai-news/master-pathfinding-in-godot-4-with-navigation3d-2280083)
- [Uhiyama Lab: 3D Audio and Spatial Sound](https://uhiyama-lab.com/en/notes/godot/3d-audio-spatial-sound/)
- [Blender Studio: Our Workflow with Blender and Godot](https://studio.blender.org/blog/our-workflow-with-blender-and-godot/)
- [Toxigon: Mastering the Blender to Godot 4 Pipeline](https://toxigon.com/blender-to-godot-4-pipeline)
- [Medium: Setting up an Animated 3D Character Controller](https://medium.com/codex/setting-up-an-animated-3d-character-controller-godot-4-c-ef1c9cd3ddcc)
- [Medium: Creating a Simple 3rd Person Camera](https://medium.com/codex/creating-a-simple-3rd-person-camera-godot-4-28d80f08551c)

### GitHub & Assets
- [Terrain3D](https://github.com/TokisanGames/Terrain3D)
- [Godot Jolt](https://github.com/godot-jolt/godot-jolt)
- [Phantom Camera](https://github.com/ramokz/phantom-camera)
- [Godot Mixamo Converter](https://github.com/CodeDoes/godot_mixamo_converter)
- [Godot4-OpenAnimationLibraries](https://github.com/catprisbrey/Godot4-OpenAnimationLibraries)
- [Blender to Godot 4 Pipeline Addon](https://michaeljared.itch.io/blender-to-godot-4-pipeline-addon)
- [Godot Shaders Community](https://godotshaders.com/shader-type/spatial/)
- [Godot 3D Navigation Jump Links](https://github.com/smix8/Godot_3D_Navigation_Jump_Links)
- [Adaptive Audio Player](https://github.com/abrasivetroop/adaptive-audio-player)

### Articles & News
- [Godot 4.4 Released: Jolt Physics, .NET 8](https://devclass.com/2025/03/05/godot-4-4-released-open-source-game-engine-adds-jolt-physics-net-8-and-more/)
- [Godot 4.0 Optimization Progress Report](https://godotengine.org/article/godot-40-optimization-progress-report/)
- [Terrain3D: Paint Texture, Rotation & Scale](https://80.lv/articles/you-can-now-paint-texture-rotation-scale-with-godot-s-terrain3d)
- [Terrain3D Blog](https://blog.blips.fm/articles/terrain3d-a-new-terrain-system-for-godot-4)
