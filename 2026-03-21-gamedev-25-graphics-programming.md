# Graphics Programming Fundamentals for Game Development

**Date:** 2026-03-21
**Type:** Deep Research — Game Development Series
**Confidence:** High (well-established domain, multiple authoritative sources)
**Cynefin:** Complicated (expert knowledge required, but knowable)

---

## Table of Contents

1. [Graphics APIs](#graphics-apis)
2. [The Rendering Pipeline](#the-rendering-pipeline)
3. [Key Concepts for Game Devs](#key-concepts-for-game-devs)
4. [2D Rendering Techniques](#2d-rendering-techniques)
5. [3D Rendering Techniques](#3d-rendering-techniques)
6. [Mobile / Browser Considerations](#mobile--browser-considerations)
7. [Performance](#performance)
8. [Ray Tracing in Games (2025-2026)](#ray-tracing-in-games-2025-2026)
9. [Sources](#sources)

---

## Graphics APIs

### Overview

Graphics APIs are the bridge between your game code and the GPU hardware. They define
how you submit geometry, textures, and shader programs to the GPU for rendering. The
landscape in 2025-2026 has settled into two tiers: **legacy high-level APIs** (OpenGL,
DirectX 11) that hide complexity behind a driver-managed state machine, and **modern
explicit APIs** (Vulkan, DirectX 12, Metal, WebGPU) that expose the GPU as an
asynchronous compute unit and hand memory/synchronization responsibility to the
developer.

### API-by-API Breakdown

#### OpenGL (1992-present)

- **Architecture:** Global state machine — set state, then draw. The driver handles
  memory, synchronization, and command scheduling behind the scenes.
- **Platform:** Windows, Linux, macOS (deprecated since Catalina, frozen at 4.1).
- **Shader Language:** GLSL (compiled at runtime by the driver).
- **Learning Curve:** Low — the easiest path from zero to triangle on screen.
- **Performance:** Good for simple scenes. Driver overhead becomes a bottleneck with
  thousands of draw calls because every `glDraw*` call validates the entire state
  machine.
- **Status:** Legacy. No new features since OpenGL 4.6 (2017). Still used by Godot's
  compatibility renderer and many indie engines. Excellent learning tool.

#### Vulkan (2016-present)

- **Architecture:** Explicit, low-level. You manage command buffers, memory allocation,
  synchronization primitives (fences, semaphores, barriers), and pipeline state objects.
- **Platform:** Windows, Linux, macOS (via MoltenVK), Android, iOS (via MoltenVK).
- **Shader Language:** SPIR-V bytecode (compiled offline from GLSL/HLSL via glslang or
  DXC).
- **Learning Curve:** Very high — ~1,000 lines of code to draw a triangle vs ~100 in
  OpenGL.
- **Performance:** Best-in-class for CPU-limited scenarios. Explicit command recording
  and multi-threaded submission eliminate driver guessing. Vulkan is the king for raw
  performance and control if you are building an engine core or AAA renderer.
- **Status:** Active development. Godot 4's primary renderer. The Forge abstraction
  layer uses Vulkan underneath.

#### DirectX 11 (2009-present)

- **Architecture:** High-level but more structured than OpenGL. Uses device contexts,
  state objects, and input layouts. The driver still manages many details.
- **Platform:** Windows, Xbox 360/One.
- **Shader Language:** HLSL.
- **Learning Curve:** Moderate. More verbose than OpenGL but still manageable.
- **Performance:** Good. Less driver overhead than OpenGL due to state objects, but still
  a single-threaded submission model by default (deferred contexts exist but are
  limited).
- **Status:** Maintenance mode. Still widely supported in engines. Many shipped games
  use DX11 as a fallback path.

#### DirectX 12 (2015-present)

- **Architecture:** Explicit, low-level — similar philosophy to Vulkan. Command lists,
  command queues, root signatures, pipeline state objects, explicit memory heaps.
- **Platform:** Windows 10+, Xbox One/Series.
- **Shader Language:** HLSL (compiled to DXIL via DXC).
- **Learning Curve:** Very high, comparable to Vulkan.
- **Performance:** Excellent. Ray tracing support via DXR. Mesh shaders, variable rate
  shading, sampler feedback — leading-edge feature set.
- **Status:** Active. Unreal Engine 5 and most AAA PC/Xbox titles target DX12.

#### Metal (2014-present)

- **Architecture:** Explicit but more ergonomic than Vulkan/DX12. Uniforms bind
  directly to command encoders via `setVertexBuffer`, and the API combines physical and
  logical device concepts into a single `MTLDevice`.
- **Platform:** macOS, iOS, iPadOS, visionOS — Apple ecosystem only.
- **Shader Language:** MSL (Metal Shading Language), or SPIR-V cross-compiled.
- **Learning Curve:** Moderate-high. Simpler than Vulkan/DX12 due to unified device
  model and direct buffer binding.
- **Performance:** Excellent on Apple Silicon. Tight hardware-software integration.
- **Status:** Active. Required for Apple platforms. Unity and Unreal use Metal on
  macOS/iOS.

#### WebGL 2.0 (2017-present)

- **Architecture:** Based on OpenGL ES 3.0. Runs in browser sandboxes. State-machine
  model, similar limitations to OpenGL.
- **Platform:** All major browsers, all desktop/mobile OS.
- **Shader Language:** GLSL ES 3.00.
- **Learning Curve:** Low-moderate (same as OpenGL ES, plus browser quirks).
- **Performance:** Limited. No compute shaders, restricted extensions, single-threaded
  JS main thread bottleneck.
- **Status:** Mature, stable, near-universal support. Three.js, Babylon.js, PixiJS,
  Phaser all built on WebGL. Being superseded by WebGPU for new projects.

#### WebGPU (2023-present, broadly available late 2025)

- **Architecture:** Modern explicit API designed for browsers, conceptually similar to
  Vulkan/DX12/Metal but at a higher abstraction level. Implicit memory management
  (like Metal), explicit command encoding and pipeline state. Drives Vulkan, Metal, or
  DX12 under the hood depending on OS.
- **Platform:** Chrome (2023), Firefox (2024), Safari 26 (September 2025). ~70% global
  browser support as of early 2026. Remaining gaps: some Linux distros and Android
  variants.
- **Shader Language:** WGSL (WebGPU Shading Language).
- **Learning Curve:** Moderate-high. More verbose than WebGL but cleaner API design.
- **Performance:** 2-3x faster than WebGL for GPU-heavy workloads. Babylon.js Snapshot
  Rendering with Render Bundles: ~10x faster than WebGL equivalent. First-class compute
  shaders enable physics, AI inference, and particle systems previously impossible in
  browsers.
- **Status:** Rapidly maturing. Three.js gained WebGPU renderer in 2025. Browser games
  can now approach console-quality rendering: dynamic lighting, complex particle
  systems, realistic physics.

### Comparison Table

| API | Abstraction | Learning Curve | Performance | Platform | Shader Lang | Compute |
|-----|-------------|---------------|-------------|----------|-------------|---------|
| OpenGL | High (state machine) | Low | Good | Win/Linux/macOS* | GLSL | Limited (4.3+) |
| Vulkan | Low (explicit) | Very High | Excellent | Win/Linux/macOS†/Android/iOS† | SPIR-V | Yes |
| DirectX 11 | High | Moderate | Good | Windows/Xbox | HLSL | Yes (CS 5.0) |
| DirectX 12 | Low (explicit) | Very High | Excellent | Windows 10+/Xbox | HLSL→DXIL | Yes |
| Metal | Medium-Low | Moderate-High | Excellent | Apple only | MSL | Yes |
| WebGL 2.0 | High | Low-Moderate | Limited | All browsers | GLSL ES | No |
| WebGPU | Medium | Moderate-High | Very Good | Major browsers‡ | WGSL | Yes |

\* macOS frozen at 4.1, deprecated
† Via MoltenVK translation layer
‡ ~70% global support as of early 2026

### What Game Engines Use Underneath

| Engine | Primary Backend | Fallback |
|--------|----------------|----------|
| **Godot 4** | Vulkan (Forward+ or Mobile) | OpenGL (Compatibility) |
| **Unity** | Vulkan, DX11/12, Metal, WebGL/WebGPU | Configurable per platform via SRP |
| **Unreal Engine 5** | DX12 (PC), Vulkan (Android/Linux), Metal (Apple) | DX11 fallback |
| **Bevy** | wgpu (Vulkan/DX12/Metal/WebGPU) | — |
| **Three.js** | WebGL 2.0 | WebGPU renderer (2025+) |
| **Babylon.js** | WebGL 2.0, WebGPU | — |

---

## The Rendering Pipeline

The rendering pipeline is the sequence of stages through which geometry, textures, and
shader programs pass to produce the final pixels on screen. Understanding this pipeline
is the foundation of all graphics programming.

### 2D Pipeline (Sprite-Based Games)

```
1. SPRITE LOADING ──────────────────────────────────────────────
   ┌──────────┐     ┌──────────────┐     ┌──────────────────┐
   │ Image    │────→│ Upload to    │────→│ Texture object   │
   │ file     │     │ GPU memory   │     │ (VRAM)           │
   │ (PNG/etc)│     │ (glTexImage) │     │                  │
   └──────────┘     └──────────────┘     └──────────────────┘

2. QUAD GENERATION ─────────────────────────────────────────────
   Each sprite = 1 quad = 2 triangles = 6 vertices (or 4 + index buffer)

   Vertex data per corner: [position.x, position.y, texcoord.u, texcoord.v]

   ┌───────────┐       A single VAO/VBO stores the unit quad.
   │ ┌───────┐ │       The model matrix transforms it to the
   │ │  ╲    │ │       sprite's position, rotation, and scale.
   │ │    ╲  │ │
   │ │      ╲│ │       Projection: orthographic (pixel coords)
   │ └───────┘ │       glm::ortho(0, width, height, 0, -1, 1)
   └───────────┘

3. TEXTURE ATLAS / SPRITESHEET BATCHING ────────────────────────
   ┌─────────────────────────────────┐
   │ ┌────┐ ┌────┐ ┌────┐ ┌────┐   │   Many sprites packed into
   │ │ A  │ │ B  │ │ C  │ │ D  │   │   one large texture (atlas).
   │ └────┘ └────┘ └────┘ └────┘   │
   │ ┌────┐ ┌────┐ ┌────┐ ┌────┐   │   UV coordinates select which
   │ │ E  │ │ F  │ │ G  │ │ H  │   │   sub-rectangle to sample.
   │ └────┘ └────┘ └────┘ └────┘   │
   └─────────────────────────────────┘   One texture bind = one draw call
                                         for ALL sprites in the atlas.

   Why it matters: Switching textures (state change) is expensive. An atlas
   keeps everything on one texture so the GPU can batch hundreds of sprites
   into a single draw call. Tools like TexturePacker generate atlases + UV
   metadata automatically.

4. Z-ORDERING / DRAW ORDER ────────────────────────────────────
   2D games rarely use a depth buffer. Instead, sprites are sorted by
   draw order (painter's algorithm): backgrounds first, then ground,
   then characters, then UI overlay.

   Layer 0: Sky background           (drawn first — furthest back)
   Layer 1: Parallax mountains
   Layer 2: Tilemap ground
   Layer 3: Player/enemies
   Layer 4: Foreground foliage
   Layer 5: UI/HUD                   (drawn last — on top of everything)

5. FRAGMENT SHADER (PER-PIXEL) ─────────────────────────────────
   The fragment shader runs for every pixel covered by the quad.
   Typical operations:
   - Sample texture at interpolated UV coordinate
   - Multiply by tint color (uniform vec4 spriteColor)
   - Apply alpha test / discard transparent fragments
   - Optional: per-pixel lighting via normal maps

   FragColor = texture(spriteTexture, TexCoords) * spriteColor;

6. BLENDING (ALPHA COMPOSITING) ────────────────────────────────
   glEnable(GL_BLEND);
   glBlendFunc(GL_SRC_ALPHA, GL_ONE_MINUS_SRC_ALPHA);

   The GPU composites the fragment's output with what is already in the
   framebuffer. Standard alpha blending:

   final = src.rgb * src.a + dst.rgb * (1 - src.a)

7. POST-PROCESSING PASS ───────────────────────────────────────
   Render the entire scene to an off-screen framebuffer (render target),
   then draw a full-screen quad textured with that result. A post-process
   shader can then apply:
   - Bloom / glow
   - Color grading / LUT
   - Vignette
   - Screen shake (offset UV)
   - CRT / scanline effects
   - Chromatic aberration
```

### 3D Pipeline (Full Detail)

```
1. VERTEX PROCESSING ──────────────────────────────────────────

   Model Space → World Space → View Space → Clip Space → NDC

   ┌────────┐   Model    ┌────────┐   View    ┌────────┐   Projection  ┌────────┐
   │ Model  │──Matrix──→│ World  │──Matrix──→│ Camera │──Matrix────→│ Clip   │
   │ Space  │           │ Space  │           │ Space  │             │ Space  │
   └────────┘           └────────┘           └────────┘             └────────┘

   - Model matrix: object's position, rotation, scale in the world
   - View matrix: camera position and orientation (inverse of camera transform)
   - Projection matrix: perspective (3D) or orthographic (2D/UI)
   - Clip space → NDC: perspective divide (divide by w component)

   The vertex shader also outputs:
   - Texture coordinates (UV)
   - Normals (for lighting)
   - Tangents (for normal mapping)
   - Any custom "varying" data passed to the fragment shader

2. PRIMITIVE ASSEMBLY ─────────────────────────────────────────
   Transformed vertices are grouped into primitives (usually triangles).
   Clipping removes triangles outside the view frustum. Back-face culling
   discards triangles facing away from the camera (~50% of a closed mesh).

3. RASTERIZATION ──────────────────────────────────────────────
   Triangles are converted into fragments (candidate pixels). Each fragment
   gets interpolated values from the triangle's vertices:

   Triangle → Grid of fragments, each with interpolated:
   - Position (screen space)
   - UV coordinates
   - Normal vector
   - Color / any varying

   ┌──────────────────────┐
   │ · · · · · · · · · ·  │    The rasterizer determines which
   │ · · · ■ ■ · · · · ·  │    pixels the triangle covers and
   │ · · ■ ■ ■ ■ · · · ·  │    generates a fragment for each one.
   │ · ■ ■ ■ ■ ■ ■ · · ·  │
   │ · · · · · · · · · ·  │    ■ = fragment generated
   └──────────────────────┘    · = no fragment

4. FRAGMENT PROCESSING ────────────────────────────────────────
   The fragment shader runs per-fragment. This is where the heavy
   computation happens:

   a) Texture sampling (albedo, normal, roughness, metallic, emission)
   b) Lighting calculation (see Forward vs Deferred section below)
      - Diffuse: how much light scatters across the surface
      - Specular: concentrated highlight reflection
      - Ambient: baseline illumination preventing pure-black shadows
   c) Shadow testing (sample shadow map depth texture)
   d) Output: final RGBA color for this fragment

5. DEPTH TESTING (Z-BUFFER) ───────────────────────────────────
   Before writing a fragment's color, compare its depth to the z-buffer.
   If the fragment is behind something already drawn → discard it.
   If it is in front → write its color AND update the z-buffer.

   This solves the visibility problem: only the closest surface at each
   pixel survives. No need to sort opaque geometry.

   ┌──────────────┐    ┌──────────────┐
   │  Color Buffer │    │  Depth Buffer│    Each pixel stores both
   │  (RGBA)       │    │  (float)     │    its color and its depth.
   └──────────────┘    └──────────────┘

6. BLENDING ───────────────────────────────────────────────────
   For transparent objects, the fragment's color is blended with the
   existing framebuffer content (same as 2D). Transparent objects must
   be drawn back-to-front after all opaque geometry.

7. POST-PROCESSING ────────────────────────────────────────────
   Same render-to-texture approach as 2D, but 3D games typically chain
   multiple passes:

   Scene → HDR buffer → Tone mapping → Bloom → SSAO → TAA → Final

   Each pass reads the previous pass's output as a texture and writes
   to the next render target. This is called "ping-pong" rendering when
   alternating between two buffers.
```

---

## Key Concepts for Game Devs

### Draw Calls: Why They're Expensive

A **draw call** is a CPU command telling the GPU: "draw this mesh, with this material,
at this position." The GPU itself is fast — the bottleneck is the CPU overhead of
*issuing* the command.

**What happens per draw call:**
1. CPU validates render state (shader, textures, blend mode, depth state)
2. CPU packs uniform data and uploads to GPU constant buffers
3. Driver translates API calls into GPU-native command tokens
4. Command is queued for GPU execution

**The expensive part** is not the GPU drawing — it is steps 1-3 on the CPU. Each state
change (different material, different texture) triggers a **SetPass** call, which is
even more costly than the draw call itself. At high draw call counts (thousands), the
CPU becomes the bottleneck while the GPU sits idle waiting for commands.

**Rule of thumb (2025):**
- Mobile: stay under ~100-200 draw calls
- Desktop: comfortable up to ~2,000-5,000 draw calls
- With SRP Batcher / instancing: draw call overhead reduced 70-90%

### Batching Techniques

| Technique | How It Works | Best For | Limitations |
|-----------|-------------|----------|-------------|
| **Static Batching** | At build time, combine all non-moving objects sharing a material into one mega-mesh. Single draw call at runtime. | Environments, props, terrain decorations | Increased memory (mesh is duplicated). 64K vertex limit per batch. Objects cannot move. |
| **Dynamic Batching** | At runtime, CPU transforms small meshes into world space and combines them. | Small, moving objects with shared materials | < 300 vertices per mesh. Single-pass shaders only. CPU cost of batching can exceed draw call savings. |
| **GPU Instancing** | Single draw call renders many copies of the same mesh at different transforms. GPU reads a transform buffer. | Grass, trees, bullets, particles — anything repeated | All instances share the same mesh. Per-instance data limited to transforms + small property buffers. |
| **SRP Batcher** (Unity) | Caches shader variant state on GPU. Reduces CPU cost of state changes between draw calls rather than reducing draw call count. | Any scene with consistent shader variants | Incompatible with MaterialPropertyBlock. Unity-specific. |
| **Texture Atlasing** | Pack many textures into one large texture. All sprites/objects using the atlas share one texture bind → can batch into fewer draw calls. | 2D games, UI, tile-based games | Atlas size limited (typically 2048x2048 or 4096x4096). Padding needed to prevent mipmap bleeding. |

### Texture Atlases and Sprite Sheets

A texture atlas is a single large image containing multiple smaller textures packed
together. Each sub-image is referenced by UV coordinates within the atlas.

```
┌────────────────────────────────────┐
│ ┌──────┐ ┌──────┐ ┌──────┐        │
│ │walk_1│ │walk_2│ │walk_3│        │    Atlas: 2048x2048
│ └──────┘ └──────┘ └──────┘        │
│ ┌──────┐ ┌──────┐ ┌──────┐        │    Each frame's UV rectangle
│ │idle_1│ │idle_2│ │jump_1│        │    is stored in metadata
│ └──────┘ └──────┘ └──────┘        │    (JSON or binary).
│ ┌──────┐ ┌──────┐ ┌──────┐        │
│ │atk_1 │ │atk_2 │ │atk_3 │        │    Animation = cycling through
│ └──────┘ └──────┘ └──────┘        │    UV offsets on the same quad.
└────────────────────────────────────┘
```

**Benefits:**
- Fewer texture state changes → more batching → fewer draw calls
- GPU caches one large texture more efficiently than many small ones
- Reduces memory fragmentation and loading time
- Power-of-two dimensions (2048x2048, 4096x4096) align with GPU memory and mipmapping

**Tools:** TexturePacker, Godot's AtlasTexture, Unity Sprite Atlas, libGDX TexturePacker

### Render Targets / Framebuffers (Off-Screen Rendering)

A **framebuffer object (FBO)** is a collection of buffers (color, depth, stencil) that
you can render into instead of the screen. The rendered result becomes a texture you can
use in subsequent passes.

**Attachments:**
- **Color attachment:** Stores RGBA pixel data (can have multiple for MRT / G-buffer)
- **Depth attachment:** Stores per-pixel depth (float or 24-bit)
- **Stencil attachment:** 8-bit mask for selective rendering
- **Depth-Stencil combined:** GL_DEPTH24_STENCIL8 — most common for efficiency

**Workflow:**
```
1. Create FBO + attach textures
2. Bind FBO → all rendering goes to its attachments (not the screen)
3. Render your scene normally
4. Bind default framebuffer (0) → now rendering to screen
5. Draw a full-screen quad, sampling the FBO's color texture
6. Fragment shader applies post-processing effects to every pixel
```

**Use cases:** Post-processing, shadow maps, reflection probes, minimap rendering,
portals, deferred rendering G-buffer, multi-pass effects.

### Double/Triple Buffering and VSync

- **Double buffering:** Two framebuffers. GPU renders to the back buffer while the
  front buffer is displayed. Swap on vsync. Prevents tearing but can introduce one
  frame of input lag.
- **Triple buffering:** Three buffers. GPU can start a new frame while one is being
  displayed and one is waiting to swap. Reduces stutter at the cost of ~1 extra frame
  of latency.
- **VSync:** Synchronizes buffer swaps with the monitor's refresh rate (60Hz = swap
  every 16.67ms). Prevents tearing. If you miss the deadline, you wait a full refresh
  cycle → frame time jumps to 33ms (30fps).
- **Adaptive sync** (G-Sync, FreeSync): Monitor matches its refresh rate to the GPU's
  output. Eliminates both tearing and the fixed-deadline penalty of vsync.

### Blend Modes

| Mode | Formula | Visual Effect |
|------|---------|---------------|
| **Alpha** | `src * a + dst * (1-a)` | Standard transparency |
| **Additive** | `src + dst` | Glow, fire, light beams — bright on bright |
| **Multiply** | `src * dst` | Shadows, darkening overlays |
| **Screen** | `1 - (1-src) * (1-dst)` | Lighten, opposite of multiply |
| **Pre-multiplied Alpha** | `src + dst * (1 - src.a)` | Better edge quality, avoids dark fringing |

### Render Order and Transparency Sorting

**Opaque objects:** Render in any order — the depth buffer handles visibility. For
performance, render front-to-back so the depth test can early-reject occluded
fragments (called "early-Z" or "Hi-Z").

**Transparent objects:** Must be sorted back-to-front and drawn after all opaque
geometry. The depth buffer is read but not written (or written with caution) during
transparent rendering. Incorrect sort order creates visible artifacts.

**Order-independent transparency (OIT):** Advanced techniques (weighted blended OIT,
depth peeling, per-pixel linked lists) avoid sorting entirely but at higher GPU cost.

### Camera and Viewport

- **Viewport:** The rectangle on screen where rendering appears. `glViewport(x, y, w, h)`.
- **Camera** = View matrix (position/orientation) + Projection matrix (perspective or
  orthographic).
- **Perspective projection:** Near objects appear larger. Defined by FOV, aspect ratio,
  near/far clip planes. Used for 3D games.
- **Orthographic projection:** No perspective distortion. Defined by left/right/top/bottom
  bounds. Used for 2D games, UI, isometric views.

---

## 2D Rendering Techniques

### Tile-Based Rendering (Tilemaps)

Tile-based games (platformers, RPGs, strategy) render worlds from a grid of small,
repeated tiles rather than unique sprites for every location.

```
Tileset (texture atlas of tiles):
┌────┬────┬────┬────┐
│gras│watr│sand│rock│     Each tile is typically 16x16 or 32x32 pixels.
├────┼────┼────┼────┤     The tilemap is a 2D array of tile IDs.
│tree│path│brdg│wall│
└────┴────┴────┴────┘

Tilemap data: [[0,0,1,1], [0,2,2,1], [3,3,2,0], ...]

Rendering:
- Only draw tiles visible within the camera viewport (frustum culling)
- For large worlds, divide into chunks (e.g., 16x16 tiles per chunk)
- Each chunk can be pre-baked into a single mesh → one draw call per chunk
- Layer system: ground layer, decoration layer, collision layer
```

**Chunking optimization:** Instead of drawing each tile as a separate quad, combine all
tiles in a visible chunk into a single vertex buffer. Rebuilding a chunk's mesh only when
tiles change (editing, destruction) avoids per-frame overhead.

### Sprite Animation

Sprite animation is achieved by cycling through frames in a texture atlas:

```
Frame 0          Frame 1          Frame 2          Frame 3
┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│   ╭─╮    │     │   ╭─╮    │     │   ╭─╮    │     │   ╭─╮    │
│   │ │    │     │  /│ │    │     │   │ │\   │     │   │ │    │
│  ─┤ ├─   │     │ / ┤ ├    │     │   ┤ ├ \  │     │  ─┤ ├─   │
│   │ │    │     │   │  \   │     │  /  │ │  │     │   │ │    │
│  ┘   └   │     │  ┘   └   │     │ └   └    │     │  ┘   └   │
└──────────┘     └──────────┘     └──────────┘     └──────────┘
UV: (0,0)→(¼,1)  UV: (¼,0)→(½,1)  UV: (½,0)→(¾,1)  UV: (¾,0)→(1,1)

Timer accumulates delta time. When threshold hit → advance UV offset.
```

**Implementation:** The sprite's UV coordinates are offset each frame to select the next
sub-rectangle in the atlas. The shader itself does not change — only the uniform
controlling UV offset is updated.

### Parallax Scrolling

Multiple background layers scroll at different speeds to create an illusion of depth:

```
Layer 3 (foreground trees): scroll at 1.0x camera speed
Layer 2 (midground hills):  scroll at 0.5x camera speed
Layer 1 (far mountains):    scroll at 0.2x camera speed
Layer 0 (sky):              scroll at 0.0x (static) or 0.05x

                    ╱╲
    ▲▲▲▲          ╱    ╲
   ▲▲▲▲▲▲      ╱        ╲         ☀
  ▲▲▲▲▲▲▲▲   ╱            ╲
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━   ← ground moves fastest
```

Each layer is a wide image rendered as a quad. The UV offset is driven by
`camera.x * parallax_factor` for that layer.

### Pixel-Perfect Rendering

For pixel art games, preventing sub-pixel rendering artifacts is critical:

- **Snap to pixel:** Round sprite positions to integer pixel coordinates before rendering
- **Integer scaling:** Scale the viewport by whole multiples (2x, 3x, 4x) — never
  fractional scaling
- **Nearest-neighbor filtering:** `GL_NEAREST` texture filtering, never `GL_LINEAR`
  (which blurs pixel art)
- **Render at native resolution** to a low-res render target, then upscale the final
  image to the display resolution with nearest-neighbor

### 2D Shadows and Lighting

#### Ray-Cast Shadows

Cast rays from a light source outward. For each ray, find the nearest collision with
shadow-casting geometry. The resulting polygon defines the lit area. Everything outside
is in shadow.

**Algorithm:**
1. For each shadow-casting edge in the scene, cast rays to its endpoints (+ small offsets)
2. Sort rays by angle
3. Connect intersection points to form a visibility polygon
4. Render the visibility polygon as the lit area (additive blend or multiply shadow)

#### Normal-Mapped 2D Lighting

Normal maps bring the illusion of 3D volume to 2D sprites:

```
Sprite (diffuse)        Normal Map               Lit Result
┌──────────────┐       ┌──────────────┐         ┌──────────────┐
│              │       │  ←↑→↑←↑→↑   │         │    ·  ·      │
│   [brick]    │  +    │  ←←→→←←→→   │  ×🔆 =  │   [brick]    │
│   [brick]    │       │  ←↑→↑←↑→↑   │         │   [brick]    │
│              │       │  ←←→→←←→→   │         │        ·  ·  │
└──────────────┘       └──────────────┘         └──────────────┘

Normal map RGB channels encode surface direction:
  R = X direction (left/right)
  G = Y direction (up/down)
  B = Z direction (toward camera)

Fragment shader calculates: dot(normal, lightDirection) × lightColor
```

**Tools for generating normal maps:** Laigter (free, open source), SpriteIlluminator,
NormalMap Online. Engines with built-in support: Godot, Unity 2D, GameMaker.

### 2D Particle Rendering

Particle systems in 2D are collections of small sprites (points, quads, or textured
billboards) with per-particle properties: position, velocity, lifetime, color, size.

**Optimization:** Since particles share the same texture, they batch naturally. GPU
instancing or a single dynamic vertex buffer updated per frame handles thousands of
particles efficiently. Additive blending is common (fire, sparks, magic) since particles
layer without needing depth sorting.

---

## 3D Rendering Techniques

### Forward Rendering

The simplest 3D pipeline. Each object is drawn once, and the fragment shader evaluates
ALL lights affecting that fragment in a single pass.

```
For each object:
    For each light affecting this object:
        Calculate lighting contribution
    Output final color
```

**Advantages:**
- Simple to implement and debug
- Native MSAA support (anti-aliasing at the geometry edge level)
- Handles transparency naturally (blend during the same pass)
- Lower memory usage (no G-buffer)
- Good for VR (stable stereo rendering)

**Disadvantages:**
- Cost scales with `objects × lights`. ~100 dynamic lights before frame rate degrades.
- Each object must loop over all nearby lights in its shader
- Wasted computation on occluded fragments (depth test happens after shading)

### Deferred Rendering

Separates geometry/material storage from lighting calculation using a **G-buffer**
(Geometry Buffer) — multiple render targets that store surface properties.

```
Pass 1 — Geometry Pass (fills G-buffer):
┌──────────────────────────────────────────────────┐
│  For each object:                                │
│    Write to G-buffer:                            │
│      RT0: Albedo (RGB) + specular intensity (A)  │
│      RT1: Normal (RGB, view-space or world-space)│
│      RT2: Position or Depth                      │
│      RT3: Roughness + Metallic + AO              │
└──────────────────────────────────────────────────┘

Pass 2 — Lighting Pass (screen-space):
┌──────────────────────────────────────────────────┐
│  For each light:                                 │
│    Render a screen-aligned quad (or light volume)│
│    Sample G-buffer at each pixel                 │
│    Calculate lighting for that pixel             │
│    Accumulate into the lighting buffer           │
└──────────────────────────────────────────────────┘

Pass 3 — Combine + Post-Processing
```

**Advantages:**
- Light cost decoupled from geometry count. Cost scales with `lights × affected pixels`.
- Handles ~2,000 dynamic lights before degradation (vs ~100 for forward).
- Each pixel is shaded exactly once (no overdraw waste).
- Natural fit for SSAO, SSR, and other screen-space effects.

**Disadvantages:**
- High memory bandwidth (G-buffer = 4+ full-screen textures at 32-bit per channel).
- Transparency is difficult — transparent objects must use a separate forward pass.
- MSAA is expensive (must store multi-sample G-buffers).
- Limited material variety (G-buffer format constrains what data can be stored).

### Forward+ (Tiled Forward / Clustered Forward)

A hybrid approach that combines forward rendering's flexibility with deferred's
efficient light handling.

```
1. Depth pre-pass (render all objects → depth buffer only)
2. Divide screen into tiles (e.g., 16x16 pixel tiles)
3. For each tile, build a list of lights that intersect it (light culling)
4. Forward render each object, but the shader only evaluates lights
   in its tile's light list (not ALL scene lights)
```

**Advantages:** Handles many lights efficiently. Supports MSAA and transparency
natively. No G-buffer memory cost. Increasingly popular in modern engines (Unity URP
uses Forward+ by default in 2025).

### Physically Based Rendering (PBR)

PBR is a lighting model that simulates real-world material behavior using physically
grounded math. It has become the industry standard for 3D games.

**Core Principles:**
1. **Energy conservation:** Outgoing light never exceeds incoming light. Reflected energy
   splits into specular (k_s) and diffuse (k_d) where k_s + k_d = 1.0.
2. **Microfacet theory:** Surfaces are modeled as millions of tiny mirrors with varying
   orientations. Roughness = how scattered the mirror angles are.
3. **Fresnel effect:** All surfaces reflect more light at grazing angles. Dielectrics
   reflect ~4% at normal incidence; metals reflect 50-100% with color tinting.

**The Cook-Torrance BRDF:**
```
f_r = k_d × (albedo / π) + k_s × (D × F × G) / (4 × (n·ω_o) × (n·ω_i))

Where:
  D = Normal Distribution Function (GGX/Trowbridge-Reitz)
      → How many microfacets align with the halfway vector
      → Rougher surface = wider, dimmer highlight

  F = Fresnel (Schlick approximation)
      → F₀ + (1 - F₀)(1 - h·v)⁵
      → Increases reflectivity at grazing angles

  G = Geometry/Shadowing (Smith-Schlick-GGX)
      → Self-shadowing where microfacets block each other
      → Rougher surface = more occlusion
```

**Texture maps used in metallic/roughness workflow:**
| Map | Channel | Purpose |
|-----|---------|---------|
| Albedo / Base Color | RGB | Surface color (no lighting info baked in) |
| Normal | RGB → XYZ | Per-pixel surface direction for detail |
| Metallic | Grayscale | 0.0 = dielectric, 1.0 = metal |
| Roughness | Grayscale | 0.0 = mirror smooth, 1.0 = fully rough |
| Ambient Occlusion | Grayscale | Pre-baked crevice darkening |
| Emissive | RGB | Self-illuminating surfaces |

### Shadow Mapping

Shadow mapping is a two-pass technique for rendering real-time shadows.

**Pass 1 — Shadow Map Generation:**
```
Render the scene from the LIGHT's perspective.
Store only depth values → shadow map texture (e.g., 2048x2048).
Everything the light "sees" is lit; everything behind an object is in shadow.
```

**Pass 2 — Shadow Testing:**
```
For each fragment in the camera view:
  1. Transform fragment position into light's clip space
  2. Sample the shadow map at the projected UV coordinates
  3. Compare fragment's light-space depth with shadow map depth
  4. If fragment depth > shadow map depth → fragment is in shadow
```

**Cascaded Shadow Maps (CSM):**

For directional lights (sun), a single shadow map lacks resolution for both nearby and
distant objects. CSM splits the camera's view frustum into 2-4 depth slices, each with
its own shadow map fitted to that slice. Near objects get high-resolution shadows; far
objects get lower resolution — matching human perception.

```
Near cascade   Mid cascade    Far cascade
┌─────────┐   ┌──────────┐   ┌───────────────┐
│ 1024x    │   │ 1024x    │   │ 1024x         │
│ covers   │   │ covers   │   │ covers        │
│ 0-10m    │   │ 10-50m   │   │ 50-500m       │
│ (crisp)  │   │ (good)   │   │ (acceptable)  │
└─────────┘   └──────────┘   └───────────────┘
```

**Percentage Closer Filtering (PCF):**

Raw shadow maps produce hard, aliased edges. PCF samples multiple points around the
shadow lookup coordinate and averages the comparison results, producing soft shadow
edges. A 3x3 PCF kernel gives acceptable quality; 5x5 or Poisson disk sampling gives
smoother penumbrae. NVIDIA hardware supports 2x2 bilinear PCF natively.

### Screen-Space Techniques

#### SSAO (Screen-Space Ambient Occlusion)

SSAO darkens areas where surfaces are close together — creases, corners, contact
shadows — by sampling the depth buffer around each pixel.

**Algorithm:**
1. For each pixel, generate a normal-oriented hemisphere of 16-64 sample points
2. Project each sample into screen space and compare its depth with the depth buffer
3. If a sample is closer to the camera than the depth buffer value at that point, it
   contributes occlusion
4. Accumulate occlusion factor across all samples
5. Apply a blur pass to remove noise from the 4x4 tiled random rotation texture
6. Multiply the AO factor with the ambient lighting term

**Variants:** HBAO+ (horizon-based, higher quality), GTAO (ground truth, used in UE5),
VXAO (voxel-based, most accurate but expensive).

#### SSR (Screen-Space Reflections)

SSR calculates reflections using only information already rendered to the screen (the
depth buffer and color buffer). No additional geometry passes needed.

**Algorithm:**
1. For each reflective pixel, compute the reflection vector from the surface normal
2. Ray-march along the reflection vector in screen space, stepping through the depth
   buffer
3. At each step, check if the ray has intersected geometry (ray depth > depth buffer)
4. If intersection found → refine with binary search for precise hit point
5. Sample the color buffer at the hit point → that is the reflection color

**Limitations:**
- Cannot reflect objects that are off-screen or occluded from the camera
- Reflections fade when the ray direction approaches the camera (visibility falloff)
- Performance controlled by max distance, step count, and resolution parameters
- Not suitable for mobile due to high cost

#### SSS (Subsurface Scattering)

Simulates light penetrating translucent materials (skin, wax, leaves, marble). Light
enters the surface, scatters internally, and exits at a different point. Screen-space
approximations blur the lighting in a diffusion profile that matches the material.

### Anti-Aliasing Techniques

| Method | Type | Quality | Performance Cost | Notes |
|--------|------|---------|-----------------|-------|
| **SSAA** | Super-sampling | Best | Very High (2-4x resolution) | Brute force: render at higher resolution, downsample. Rarely used in games. |
| **MSAA** | Multi-sampling | Very Good | High (2x-8x samples at edges) | Only anti-aliases geometry edges, not shader aliasing (texture shimmer). Works well with forward rendering. Expensive with deferred (multi-sample G-buffer). |
| **FXAA** | Post-process | Moderate | Very Low | Detects high-contrast edges in the final image and blurs them. Fast but can blur text and fine detail. |
| **SMAA** | Post-process | Good | Low | Improved edge detection over FXAA. Better at preserving sharp details. Good balance of quality/cost. |
| **TAA** | Temporal | Very Good | Low-Moderate | Jitters the camera sub-pixel each frame and blends with previous frames. Industry standard (2025). Eliminates shader aliasing. Downsides: ghosting on fast motion, slight softening. |
| **DLAA** | AI-based | Excellent | Low (needs RT cores) | NVIDIA's full-resolution AI anti-aliasing. No upscaling — just AA. Best quality but limited to RTX hardware. |

---

## Mobile / Browser Considerations

### Tile-Based Rendering (Mobile GPUs)

Mobile GPUs (ARM Mali, Qualcomm Adreno, Apple, Imagination PowerVR) use a fundamentally
different architecture from desktop GPUs. They employ **tile-based rendering (TBR)** or
**tile-based deferred rendering (TBDR)**.

```
Desktop GPU (Immediate Mode):          Mobile GPU (Tile-Based):
┌──────────────────────┐              ┌──────────────────────┐
│ Process entire       │              │ 1. Geometry pass:    │
│ triangle across the  │              │    Bin all triangles  │
│ full framebuffer     │              │    into 16×16 tiles   │
│                      │              │                      │
│ Framebuffer lives    │              │ 2. Fragment pass:    │
│ in VRAM (fast but    │              │    For each tile:    │
│ power-hungry)        │              │    - Load tile to    │
│                      │              │      on-chip memory  │
└──────────────────────┘              │    - Shade all frags │
                                      │    - Write tile back │
                                      │      to DRAM         │
                                      └──────────────────────┘
```

**Why tile-based saves power:**
- External DRAM access: ~120mW per GB/s of bandwidth
- On-chip tile memory: ~10x more power-efficient
- A 1080p framebuffer = 16MB of working data. Keeping this in tile memory for each
  16x16 tile dramatically reduces DRAM traffic.

**Side benefits:**
- MSAA is nearly free (samples stay in tile memory, never written to DRAM)
- Blending is fast (existing color data already in tile memory)
- Transaction elimination: CRC-check tiles; if unchanged, skip the write entirely

**Developer best practices:**
- Call `glInvalidateFramebuffer` (ES 3.0) or `glDiscardFramebufferEXT` (ES 2.0) for
  depth/stencil at frame end — tells the GPU it does not need to write these back to
  DRAM
- Minimize per-vertex varying data (it must roundtrip through main memory between
  geometry and fragment passes)
- Avoid reading from the framebuffer mid-frame (forces a tile flush)

**Adreno-specific:** Qualcomm Adreno 300+ supports FlexRender — can dynamically switch
between tile-based and immediate-mode rendering depending on the workload.

### Fill Rate vs Vertex Processing

- **Mobile GPUs are fill-rate limited.** The fragment shader runs for every pixel covered
  by geometry. Overdraw (drawing the same pixel multiple times) is the primary enemy.
- **Desktop GPUs are often draw-call or bandwidth limited.**
- Reduce overdraw: smaller particles, tighter meshes around alpha-tested sprites,
  culling off-screen geometry aggressively.

### Texture Compression Formats

GPU-compressed textures stay compressed in VRAM and are decoded on-the-fly by the
texture sampling hardware. They are 4-8x smaller than uncompressed RGBA.

| Format | Platform | Bits/Pixel | Alpha | Notes |
|--------|----------|-----------|-------|-------|
| **ASTC** | All modern mobile (OpenGL ES 3.2+), some desktop | 0.89-8.0 (variable block size) | Yes | Best quality/flexibility. Variable block sizes (4x4 to 12x12). Recommended for new mobile projects. |
| **ETC2** | All GLES 3.0+ devices (Android, iOS) | 4-8 | Yes (EAC variant) | Universal Android/iOS baseline. Mandatory support in GLES 3.0. |
| **ETC1** | All GLES 2.0+ (Android) | 4 | No | Legacy. No alpha support. Use ETC2 if possible. |
| **BC1-BC7** (DXT/S3TC) | Desktop (Windows, Linux, macOS), consoles | 4-8 | Varies by format | Desktop/console standard. BC7 = highest quality. BC1 = smallest (no alpha). |
| **PVRTC** | PowerVR (older iOS devices) | 2-4 | Yes | Legacy Apple. Superseded by ASTC on A8+ chips. |

**Browser support:** WebGL requires the `WEBGL_compressed_texture_astc` extension.
WebGPU supports ASTC, ETC2, and BC formats natively depending on the underlying GPU.

### WebGL Limitations

- No compute shaders (cannot run general-purpose GPU programs)
- Single-threaded JavaScript main thread bottleneck
- Limited extensions (vendor-specific, optional)
- State-machine API inherited from OpenGL ES 3.0
- No explicit memory or synchronization control
- Texture size limits vary by device

### WebGPU Advantages

- **Compute shaders:** General-purpose GPU computation for physics, particles, AI
- **Explicit pipeline state:** Pre-compiled pipeline objects reduce per-frame overhead
- **Better API design:** Command encoders, bind groups, render bundles
- **Performance:** 2-3x faster than WebGL for GPU-heavy workloads
- **Browser support:** ~70% global coverage (early 2026). Chrome, Firefox, Safari 26+
- **Native API underneath:** Drives Vulkan (Linux/Android), Metal (Apple), DX12 (Windows)

---

## Performance

### GPU Profiling Tools

| Tool | Platform | APIs | Key Features |
|------|----------|------|-------------|
| **RenderDoc** | Windows, Linux, Android | OpenGL, Vulkan, DX11/12 | Open source frame debugger. Captures frames, inspects draw calls, views textures, analyzes shaders. No performance metrics — debugging only. |
| **NVIDIA Nsight Graphics** | Windows, Linux | Vulkan, DX11/12, OpenGL, OpenVR | Frame debugger + GPU profiler. Per-event timing, shader profiler, ray tracing debugging. Pixel-level inspection. |
| **Microsoft PIX** | Windows | DirectX 12 | GPU timing per render pass, memory analysis, shader debugging. Auto-disables TDR during capture. Xbox development integration. |
| **AMD Radeon GPU Profiler** | Windows, Linux | Vulkan, DX12 | Wavefront occupancy, cache hit rates, barrier analysis. AMD-specific hardware counters. |
| **Intel GPA** | Windows | DX11/12, Vulkan, OpenGL | Graphics performance analysis for Intel integrated and discrete GPUs. |
| **Xcode GPU Debugger** | macOS, iOS | Metal | Apple's integrated GPU profiler. Shader profiling, dependency viewer, memory analysis. |
| **Godot Debugger** | Cross-platform | Godot's renderer | Built-in: draw call count, VRAM usage, frame time breakdown. |
| **Unity Frame Debugger** | Cross-platform | Unity's SRP | Shows each draw call's effect on the frame. Identifies batching breaks. |

### Common Bottlenecks

```
Symptom → Likely Bottleneck → Fix

GPU idle, CPU at 100%              Too many draw calls
                                   → Batch, atlas, instancing

GPU at 100%, low triangle count    Fragment-shader bound (fill rate)
                                   → Reduce overdraw, simplify shaders

GPU at 100%, high triangle count   Vertex-processing bound
                                   → Reduce polygon count, LODs, culling

High VRAM usage, hitching          Texture memory pressure
                                   → Compress textures, reduce resolution, stream

Frame time spikes every few sec    GC pauses or resource loading
                                   → Object pooling, async loading
```

### Frame Budget at 60fps

```
Total frame time: 16.67ms

┌────────────────────────────────────────────────────────────┐
│                    16.67ms total budget                     │
├──────────────┬─────────────┬──────────────┬────────────────┤
│ Game logic   │ Physics     │ GPU render   │ Buffer swap    │
│ 2-4ms        │ 1-3ms       │ 8-12ms       │ ~0.5ms         │
├──────────────┴─────────────┴──────────────┴────────────────┤
│ At 30fps: 33.33ms budget (more common for complex 3D)      │
│ At 120fps: 8.33ms budget (VR requirement)                  │
└────────────────────────────────────────────────────────────┘

GPU render time breakdown (typical 3D game at 60fps):
  Shadow maps:     1-3ms
  G-buffer / base: 2-4ms
  Lighting:        1-3ms
  Post-processing: 1-3ms
  UI:              0.5-1ms
```

### Optimization Hierarchy (Priority Order)

This is the order to optimize rendering performance. Tackle the highest-impact items
first:

```
1. REDUCE DRAW CALLS (highest impact)
   └─ Merge meshes, share materials, use atlases
   └─ SRP Batcher / GPU Resident Drawer (Unity)
   └─ Indirect rendering (Vulkan/DX12)

2. BATCH REMAINING DRAW CALLS
   └─ Static batching (non-moving objects)
   └─ GPU instancing (repeated meshes)
   └─ Dynamic batching (small moving objects, measure first)

3. REDUCE OVERDRAW
   └─ Render opaque front-to-back (early-Z rejection)
   └─ Frustum culling (don't draw off-screen objects)
   └─ Occlusion culling (don't draw objects behind walls)
   └─ Tight meshes around alpha-tested sprites (no large transparent quads)

4. OPTIMIZE SHADERS
   └─ Reduce texture samples per fragment
   └─ Use half-precision (mediump) where acceptable on mobile
   └─ Precompute values in vertex shader, pass as varyings
   └─ Avoid branching in fragment shaders (coherence matters)

5. REDUCE MEMORY BANDWIDTH
   └─ Compress textures (ASTC, ETC2, BC)
   └─ Use mipmaps (smaller textures for distant objects)
   └─ Lower render target resolution for expensive passes (SSAO, SSR)
   └─ Invalidate depth/stencil on mobile after use
```

---

## Ray Tracing in Games (2025-2026)

### How Ray Tracing Works

Traditional rasterization projects 3D triangles onto a 2D screen. Ray tracing does the
opposite: for each pixel, shoot a ray from the camera into the scene and find what it
hits.

```
Rasterization:                    Ray Tracing:
For each triangle →               For each pixel →
  Which pixels does it cover?       Shoot a ray into the scene
  Write color to those pixels       What does it hit?
                                    How does light reach that point?

              Camera
                │
         ┌─────┼─────┐
         │ · · │ · · │  ← Screen pixels
         │ · · │ · · │
         └───╱─┼─╲───┘
           ╱   │   ╲      ← Rays shot through each pixel
         ╱     │     ╲
       ╱       │       ╲
     ●─────────●─────────●  ← Scene objects
```

**Ray types in games:**
- **Primary rays:** Camera → scene (visibility, same as rasterization but per-pixel)
- **Shadow rays:** Hit point → light source (is this point in shadow?)
- **Reflection rays:** Hit point → reflected direction (mirror, metal, water)
- **Indirect/GI rays:** Hit point → random directions (global illumination, color bleeding)

### Hardware Acceleration

Modern GPUs have dedicated hardware for ray tracing:

- **NVIDIA RT Cores:** Hardware BVH traversal and ray-triangle intersection (RTX 2000+)
- **AMD RDNA 2+ Ray Accelerators:** Similar hardware intersection units (RX 6000+)
- **Intel Arc Xe HPG:** Ray tracing units in Intel discrete GPUs
- **Apple M3+ GPU:** Hardware-accelerated ray tracing on Apple Silicon

**BVH (Bounding Volume Hierarchy):**

The scene's geometry is organized into a tree of nested bounding boxes. Rays test
against large boxes first; if they miss, entire branches of geometry are skipped. This
reduces the ray-triangle test count from millions to dozens per ray.

```
         ┌──────────────────────────────┐
         │  Root AABB (whole scene)     │
         └──────────┬───────────────────┘
              ┌─────┴─────┐
         ┌────┴────┐ ┌────┴────┐
         │ Left    │ │ Right   │     ← Test ray against both boxes
         │ subtree │ │ subtree │        Skip whichever it misses
         └────┬────┘ └────┬────┘
           ...              ...
         ┌─────┐         ┌─────┐
         │ △△△ │         │ △△△ │     ← Only test triangles in hit leaves
         └─────┘         └─────┘
```

### Ray Tracing vs Path Tracing

| Aspect | Ray Tracing (Selective) | Path Tracing (Full) |
|--------|----------------------|---------------------|
| **Rays per pixel** | 1-4 specific rays (shadow, reflection) | Hundreds-thousands (simulate all light bounces) |
| **Lighting model** | Hybrid: rasterize base + RT for select effects | Fully unified: all lighting from ray simulation |
| **Performance** | 20-50% FPS reduction | 60-80% FPS reduction without DLSS |
| **Visual quality** | Selective improvement (better reflections, shadows) | Physically accurate global illumination |
| **Games using it** | Most RT titles (Cyberpunk, Alan Wake 2, DOOM) | Portal RTX, Cyberpunk RT Overdrive, Quake II RTX |

### The Hybrid Approach (Standard Practice 2025)

Most games combine rasterization with selective ray tracing:

```
1. Rasterize the scene normally (fast, established, proven)
2. Use RT selectively for:
   - Reflections (mirrors, wet surfaces, metal — replaces SSR)
   - Shadows (soft, physically accurate — replaces shadow maps)
   - Global illumination (indirect light bouncing — replaces baked lightmaps)
   - Ambient occlusion (replaces SSAO with more accurate RT AO)
3. Denoise the noisy RT output (few rays = noisy image)
4. AI upscaling (DLSS 4 / FSR 4 / XeSS) recovers lost resolution
```

### Denoising

Ray tracing with few rays per pixel produces a noisy image (like film grain). Real-time
denoisers use temporal accumulation (blending with previous frames) and spatial filters
to clean up the noise. NVIDIA's NRD (NVIDIA Real-time Denoisers) and Intel's Open Image
Denoise are widely used.

### AI Upscaling (Performance Recovery)

Ray tracing's performance cost is offset by AI upscaling technologies:

| Technology | Vendor | How It Works |
|-----------|--------|-------------|
| **DLSS 4** | NVIDIA | AI model renders at lower resolution, upscales with temporal data. Multi Frame Generation can boost FPS up to 8x (typical: 20-80% gain). Requires RTX hardware. |
| **FSR 3** | AMD | Spatial + temporal upscaling. Open source, works on any GPU. Frame Generation adds interpolated frames. |
| **XeSS** | Intel | AI-based upscaling using XMX/DP4a hardware. Works on Intel Arc and other GPUs with DP4a support. |

### Hardware Requirements (2025)

| Tier | GPU | Target | Capability |
|------|-----|--------|------------|
| Entry | RTX 3060 / RX 6600 XT | 1080p, medium RT | Basic RT reflections and shadows |
| Sweet Spot | RTX 4070 Super | 1440p, high RT | Full RT with DLSS, smooth gameplay |
| High End | RTX 5090 | 4K path tracing | Full path tracing with DLSS 4 |

### Current State (2025-2026)

- **870+ games** support RTX features (NVIDIA ecosystem)
- **250+ games** use path tracing (full ray tracing)
- **80% of RTX users** enable ray tracing (up from 37% in 2018)
- **Key innovations (2026):**
  - RTX Mega Geometry: hardware-accelerated LOD for RT (5-20% FPS boost, 300MB VRAM
    reduction in Alan Wake 2)
  - Neural Shading: AI-based material evaluation replacing traditional shaders
  - Shader Execution Reordering: GPU reorders ray shader work for better coherence
- **GDC 2026:** NVIDIA presented "Real-Time Path Tracing in 2026 and Beyond" — fully
  path-traced forests in The Witcher 4 using RTX Mega Geometry for foliage
- **Upcoming titles with path tracing:** Directive 8020, Resident Evil Requiem,
  PRAGMATA, CINDER CITY, The Witcher 4
- **Industry trend:** Path tracing is shifting from "optional visual upgrade" to
  "standard feature" in AAA titles, particularly as DLSS 4 offsets the performance cost

---

## Sources

### Graphics APIs
- [A Comparison of Modern Graphics APIs](https://alain.xyz/blog/comparison-of-modern-graphics-apis)
- [OpenGL vs Vulkan – That One Game Dev](https://thatonegamedev.com/cpp/opengl-vs-vulkan/)
- [Choosing the Right Graphics API - Dylan Falconer](https://www.bytesbeneath.com/p/choosing-the-right-graphics-api)
- [directx vs vulkan vs opengl vs metal - Ritza](https://ritza.co/articles/gen-articles/directx-vs-vulkan-vs-opengl-vs-directd-vs-metal/)
- [The Story of WebGPU — Successor to WebGL](https://eytanmanor.medium.com/the-story-of-webgpu-the-successor-to-webgl-bf5f74bc036a)
- [Understanding Graphics APIs - Jose A K](https://medium.com/@joseak.tech/understanding-graphics-apis-0ae8a5a7cbdf)

### Rendering Pipeline
- [LearnOpenGL - Rendering Sprites](https://learnopengl.com/In-Practice/2D-Game/Rendering-Sprites)
- [LearnOpenGL - Framebuffers](https://learnopengl.com/Advanced-OpenGL/Framebuffers)
- [LearnOpenGL - Postprocessing](https://learnopengl.com/In-Practice/2D-Game/Postprocessing)
- [GPU Rendering & Game Graphics Pipeline - GamersNexus](https://gamersnexus.net/guides/2429-gpu-rendering-and-game-graphics-explained)
- [Evolution of PC Graphics Rendering Pipeline - WCCFTech](https://wccftech.com/evolution-of-pc-graphics-rendering-pipeline-from-fixed-function-era-to-real-time-path-tracing/)

### Draw Calls and Batching
- [Unity Draw Call Batching: Ultimate Guide (2026) - TheGamedev.Guru](https://thegamedev.guru/unity-performance/draw-call-optimization/)
- [Unity Manual: Introduction to Batching Draw Calls](https://docs.unity3d.com/Manual/DrawCallBatching.html)
- [Unity Manual: GPU Instancing](https://docs.unity3d.com/Manual/GPUInstancing.html)
- [Game Performance Optimization Guide 2025](https://generalistprogrammer.com/tutorials/game-performance-optimization-complete-technical-guide-2025)
- [Batch Rendering and Instancing Techniques - Oreate AI](https://www.oreateai.com/blog/indepth-analysis-of-batch-rendering-and-instancing-rendering-techniques/c2dd4dfd4cbd69969edb39a340595c79)

### Texture Atlases and Sprites
- [Unity Sprite Atlas Tutorial - CodeAndWeb](https://www.codeandweb.com/texturepacker/tutorials/using-spritesheets-with-unity)
- [Unity Optimization: Draw Calls and Sprite Atlases](https://medium.com/@shanlogauthier/unity-optimization-draw-calls-and-sprite-atlases-ae8af5c35e00)
- [Sprite Batching - mattdesl/lwjgl-basics](https://github.com/mattdesl/lwjgl-basics/wiki/Sprite-Batching)
- [Texture Atlas Optimization in 3D - GarageFarm](https://garagefarm.net/blog/texture-atlas-optimizing-textures-in-3d-rendering)

### Forward vs Deferred Rendering
- [Forward vs Deferred vs Forward+ with DX11 - 3DGEP](https://www.3dgep.com/forward-plus/)
- [Forward vs Deferred Shading - Unreal Art Optimization](https://unrealartoptimization.github.io/book/pipelines/forward-vs-deferred/)
- [Deferred vs Forward Rendering - PulseGeek](https://pulsegeek.com/articles/deferred-vs-forward-rendering-choosing-your-path/)
- [Deferred Shading - Wikipedia](https://en.wikipedia.org/wiki/Deferred_shading)

### PBR
- [LearnOpenGL - PBR Theory](https://learnopengl.com/PBR/Theory)
- [PBR Metallic vs Specular Workflow - LotPixel](https://www.lotpixel.com/blog/pbr-textures-metallic-vs-specular-workflow)
- [All about PBR in Game Art - Pixune](https://pixune.com/blog/physically-based-rendering-in-game-art/)
- [PBR Intro - Beyond Extent Academy](https://www.beyondextent.com/course/pbr-theory)

### Shadow Mapping
- [LearnOpenGL - Shadow Mapping](https://learnopengl.com/Advanced-Lighting/Shadows/Shadow-Mapping)
- [Cascaded Shadow Maps - Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/dxtecharts/cascaded-shadow-maps)
- [Cascaded Shadow Maps with Soft Shadows - Alex Tardif](https://alextardif.com/shadowmapping.html)
- [A Sampling of Shadow Techniques - MJP](https://therealmjp.github.io/posts/shadow-maps/)

### SSAO and SSR
- [LearnOpenGL - SSAO](https://learnopengl.com/Advanced-Lighting/SSAO)
- [Screen Space Reflection - 3D Game Shaders for Beginners](https://lettier.github.io/3d-game-shaders-for-beginners/screen-space-reflection.html)
- [SSAO - All You Need to Know - GarageFarm](https://garagefarm.net/blog/screen-space-ambient-occlusion---all-you-need-to-know-ssao)
- [SSAO - Wikipedia](https://en.wikipedia.org/wiki/Screen_space_ambient_occlusion)

### Anti-Aliasing
- [What is Anti-Aliasing? TAA, FXAA, DLAA Explained - Digital Trends](https://www.digitaltrends.com/computing/what-is-anti-aliasing/)
- [TAA vs SMAA vs FXAA vs MSAA - Hardware Times](https://hardwaretimes.com/taa-vs-smaa-vs-fxaa-vs-msaa-which-one-is-better/)
- [Anti-Aliasing Algorithms Explained - ARVI VR](https://vr.arvilab.com/blog/anti-aliasing)

### 2D Lighting and Normal Maps
- [How To Light Your 2D Game Using Normal Maps - GameMaker](https://gamemaker.io/en/blog/using-normal-maps-to-light-your-2d-game)
- [Lighting with 2D Normal Maps - GDQuest/Godot](https://www.gdquest.com/tutorial/godot/2d/lighting-with-normal-maps/)
- [Dynamic Lighting and Shadows in 2D - Matt Greer](https://www.mattgreer.dev/blog/dynamic-lighting-and-shadows/)
- [Normal Maps in 2D Games - Teemu Salminen (thesis)](https://www.theseus.fi/bitstream/10024/896236/2/Salminen_Teemu.pdf)

### Mobile GPU Architecture
- [Mali GPU: Tile-Based Rendering - ARM Community](https://community.arm.com/arm-community-blogs/b/mobile-graphics-and-gaming-blog/posts/the-mali-gpu-an-abstract-machine-part-2---tile-based-rendering)
- [Awesome Mobile Graphics Resources](https://github.com/shihchinw/awesome-mobile-graphics)
- [Tiled Rendering - Wikipedia](https://en.wikipedia.org/wiki/Tiled_rendering)
- [Textures - Android Developers](https://developer.android.com/games/optimize/textures)

### Texture Compression
- [Using ASTC for Game Assets - NVIDIA Developer](https://developer.nvidia.com/astc-texture-compression-for-game-assets)
- [Texture Compression in 2020 - Aras Pranckevičius](https://aras-p.info/blog/2020/12/08/Texture-Compression-in-2020/)
- [Texture Compression Formats for Games - PulseGeek](https://pulsegeek.com/articles/texture-compression-formats-for-games-a-quick-catalog/)

### WebGL and WebGPU
- [WebGL to WebGPU: 70% Browser Support & 3x Faster - WishTree](https://wishtreetech.com/blogs/digital-product-engineering/unlocking-the-power-of-webgl-and-webgpu-the-zero-install-enterprise/)
- [WebGL vs WebGPU Explained - Three.js Roadmap](https://threejsroadmap.com/blog/webgl-vs-webgpu-explained)
- [WebGPU vs WebGL: 2026 Browsers Render Console-Quality Games - CybermaXia](https://cybermaxia.com/en/blog/webgpu-vs-webgl-browser-2026-render-game-konsol)
- [WebGPU Supported in Major Browsers - web.dev](https://web.dev/blog/webgpu-supported-major-browsers)
- [WebGL vs WebGPU Performance Gap - Gonzalo Galante](https://gjgalante.medium.com/webgl-vs-webgpu-the-performance-gap-fbd121fb221a)

### Ray Tracing
- [What Is Ray Tracing in 2025 Gaming - GarageFarm](https://garagefarm.net/blog/what-is-ray-tracing-in-gaming-the-complete-guide-to-realistic-graphics-in-2025)
- [PC Games with Path Tracing - Complete List 2026 - gg.deals](https://gg.deals/games/games-with-full-ray-tracing-support/)
- [NVIDIA RTX Innovations - NVIDIA Developer Blog](https://developer.nvidia.com/blog/nvidia-rtx-innovations-are-powering-the-next-era-of-game-development/)
- [Real-Time Path Tracing in 2026 and Beyond - GDC](https://schedule.gdconf.com/session/real-time-path-tracing-in-2026-and-beyond-presented-by-nvidia/917510)
- [From Ray Tracing to Path Tracing in Games - Games Market](https://www.gamesmarket.global/graphics-and-technology-from-ray-tracing-to-path-tracing-in-games-4b4837bb0974889e46187f9a42d1eca9/)
- [Path Tracing and DLSS - XDA Developers](https://www.xda-developers.com/path-tracing-is-now-fantastic-and-it-would-not-be-possible-without-dlss/)

### Game Engines
- [Game Engine Comparison 2025 - Generalist Programmer](https://generalistprogrammer.com/tutorials/game-engine-comparison-complete-developer-guide-2025)
- [Unity Render Pipelines Strategy for 2026](https://unity.com/topics/render-pipelines-strategy-for-2026)
- [Godot: Competing with Unity and Unreal](https://www.421.news/en/godot-open-source-game-engine/)
- [2025 Game Engine Selection Guide](https://design-drifter.com/en/posts/2025/11/02/godot-unity-unreal-engine-comparison-2025-game-development-guide/)

### GPU Profiling
- [NVIDIA Nsight Graphics](https://developer.nvidia.com/nsight-graphics)
- [Graphics Debugging - Alain Galvan](https://alain.xyz/blog/graphics-debugging)
- [GPU Profiling Basics - Procedural Pixels](https://www.proceduralpixels.com/blog/how-to-profile-the-rendering-gpu-profiling-basics)
- [GPU Profiling - PlayCanvas Developer](https://developer.playcanvas.com/user-manual/optimization/gpu-profiling/)

### Conferences and Advanced Topics
- [Graphics Programming Conference 2025](https://graphicsprogrammingconference.com/2025/)
- [Advances in Real-Time Rendering - SIGGRAPH 2025](https://www.advances.realtimerendering.com/s2025/index.html)
- [Graphics Roadmap - PClub](https://pclub.in/roadmap/2025/07/29/graphics-roadmap/)
- [Computer Graphics Resources - legends2k](https://legends2k.github.io/note/cg_resources/)
