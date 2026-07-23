# Game Dev Research: Technical Architecture

**Agent:** game-tech-research
**Date:** 2026-03-21
**Series:** Game Development Research #06
**Scope:** Rendering, physics, audio, networking, asset pipeline, procedural generation, testing, performance
**Confidence:** High (well-documented domain, extensive open-source ecosystem)
**Cynefin:** Complicated (multiple proven approaches, expertise-dependent selection)

---

## Table of Contents

1. [Rendering](#rendering)
2. [Physics](#physics)
3. [Audio](#audio)
4. [Networking / Multiplayer](#networking--multiplayer)
5. [Asset Pipeline](#asset-pipeline)
6. [Procedural Generation](#procedural-generation)
7. [Testing & CI/CD](#testing--cicd)
8. [Performance](#performance)
9. [Architecture Decision Points](#architecture-decision-points)
10. [Key Takeaways](#key-takeaways)
11. [References](#references)

---

## Rendering

### 2D Rendering Pipeline

The 2D pipeline is deceptively simple at first glance but has significant depth once you account for batching, layering, and shader effects.

#### Sprites

- **Sprite sheets** (texture atlases): Pack multiple sprites into a single texture to minimize GPU draw calls. Tools: TexturePacker, free-tex-packer, Aseprite's built-in export.
- **Draw order**: Z-sorting or layer-based ordering. Most engines use a combination: discrete layers (background, entities, foreground, UI) with z-sort within each layer.
- **Sprite batching**: Group sprites sharing the same texture/shader into a single draw call. Critical for performance. A naive renderer doing 1 draw call per sprite hits GPU driver overhead around 2,000-5,000 sprites. Batched: 50,000+ sprites trivially.
- **Nine-slice / nine-patch**: Scalable UI sprites that preserve corner detail. Supported natively in Unity, Godot, libGDX.
- **Pixel-perfect rendering**: Requires careful camera setup -- integer scaling, snapping positions to pixel grid, nearest-neighbor filtering. Common source of visual artifacts in retro-style games.

#### Tilemaps

- **Grid types**: Orthogonal (square), isometric (diamond), hexagonal (pointy-top vs flat-top), staggered.
- **Chunk-based rendering**: Divide large maps into chunks (typically 16x16 or 32x32 tiles). Only render visible chunks. Eliminates per-tile draw calls.
- **Autotiling**: Bitmask-based tile selection (Wang tiles, 47-tile blob sets, 16-tile simplified). Marching squares for terrain transitions. LDtk and Tiled both support rule-based autotiling.
- **Multi-layer tilemaps**: Ground, decoration, collision, metadata layers. Collision layer often uses simplified geometry (rectangles, polygons) rather than tile-by-tile collision.
- **Animated tiles**: Frame-based animation on specific tile IDs. Low overhead if batched correctly.

#### Particle Systems

- **CPU particles**: Simulated on CPU, rendered as point sprites or quads. Easier to integrate with game logic (collision, attraction). Practical limit: ~10,000-50,000 particles.
- **GPU particles**: Compute shader simulation, transform feedback, or indirect draw. Can handle millions of particles. Requires more complex setup.
- **Key parameters**: Emission rate, lifetime, velocity (initial + over lifetime), size curve, color gradient, gravity, drag, noise/turbulence, texture animation (flipbook).
- **Emitter shapes**: Point, circle, sphere, cone, rectangle, mesh surface, edge.
- **Sub-emitters**: Particles spawning particles on death/collision. Essential for explosions, fireworks, magic effects.
- **Tools**: Unity Particle System / VFX Graph, Godot GPUParticles2D/3D, Effekseer (cross-engine, open source), custom systems with compute shaders.

#### 2D Shaders

- **Common effects**: Outline (Sobel edge detection on alpha), dissolve (noise-based alpha cutoff), flash/hit (lerp to white), distortion (UV offset via noise texture), palette swap (index color lookup), water reflection (UV sin wave + render texture), shadow (duplicate sprite, scale, darken, offset).
- **Shader languages**: GLSL (OpenGL/Vulkan), HLSL (DirectX), Godot Shading Language (GLSL-like), Unity ShaderLab/ShaderGraph, WGSL (WebGPU).
- **Performance note**: Fragment shaders on mobile GPUs are bandwidth-limited. Minimize texture samples, avoid dependent texture reads, prefer math over lookups when possible.

### 3D Rendering Pipeline

The modern 3D pipeline follows this flow:

```
Application Stage -> Geometry Stage -> Rasterization -> Fragment/Pixel -> Post-Processing -> Display
```

#### Detailed Pipeline

1. **Application stage** (CPU):
   - Scene graph traversal, visibility determination (frustum culling, occlusion culling)
   - LOD selection, animation skinning (can be GPU-side), draw call submission
   - Sort transparent objects back-to-front, opaque objects front-to-back (early-Z optimization)

2. **Geometry stage** (GPU vertex processing):
   - **Vertex shader**: Model space -> World space -> View space -> Clip space (MVP matrix)
   - **Tessellation** (optional): Hardware subdivision of patches (hull shader -> tessellator -> domain shader)
   - **Geometry shader** (optional, generally avoided for performance): Per-primitive processing. Prefer compute shaders for geometry generation.
   - **Clipping**: Primitives clipped to view frustum
   - **Screen mapping**: Clip space -> NDC -> screen coordinates

3. **Rasterization** (GPU fixed-function):
   - Triangle setup, scanline conversion, fragment generation
   - Early depth test (if fragment shader doesn't write depth)
   - Generates fragments with interpolated attributes (position, normal, UV, color)

4. **Fragment/Pixel stage** (GPU fragment processing):
   - Texture sampling, lighting calculations, material evaluation
   - Alpha testing, stencil operations
   - Late depth test (if early-Z not possible)
   - Output: color + depth per fragment

5. **Post-processing** (GPU, typically full-screen passes):
   - Bloom (threshold -> downsample -> blur -> composite)
   - Tone mapping (Reinhard, ACES, filmic)
   - Anti-aliasing (FXAA, SMAA, TAA)
   - Color grading / LUT
   - Ambient occlusion (SSAO, HBAO, GTAO)
   - Motion blur, depth of field
   - Screen-space reflections (SSR)

#### Forward vs Deferred Rendering

| Aspect | Forward | Deferred |
|--------|---------|----------|
| **Light complexity** | O(objects * lights) | O(screen pixels * lights) |
| **Many lights** | Poor (need light culling) | Excellent |
| **Transparency** | Native support | Requires separate forward pass |
| **MSAA** | Native support | Expensive (multi-sample G-buffer) |
| **Memory** | Low | High (G-buffer: position, normal, albedo, material = 4+ render targets) |
| **Material variety** | Unlimited | Limited by G-buffer layout |
| **Best for** | Mobile, VR, few lights | Desktop, many dynamic lights |

**Forward+ (Tiled Forward)**: Hybrid approach. Divide screen into tiles, compute per-tile light lists, run forward shading with only relevant lights. Best of both worlds for many use cases. Used in Doom (2016), Halo 4.

**Clustered rendering**: Extends tiled approach to 3D clusters (tiles + depth slices). Better depth distribution of lights. Used in Doom Eternal, Just Cause 3.

#### Physically Based Rendering (PBR)

Standard material model in modern engines:
- **Albedo** (base color): Surface color without lighting
- **Metallic**: 0 = dielectric (plastic, wood), 1 = metal (conductor)
- **Roughness**: 0 = mirror, 1 = completely diffuse
- **Normal map**: Per-pixel surface detail without geometry
- **Ambient occlusion**: Baked cavity shadowing
- **Emissive**: Self-illumination

**BRDF** (Bidirectional Reflectance Distribution Function):
- Diffuse: Lambert or Burley (Disney diffuse)
- Specular: Cook-Torrance (GGX/Trowbridge-Reitz normal distribution + Smith geometry + Schlick Fresnel)
- Standard formulation: `f(l,v) = f_diffuse + D(h)*F(v,h)*G(l,v,h) / (4*(n.l)*(n.v))`

**Image-Based Lighting (IBL)**:
- Pre-filtered environment maps for specular reflections (split-sum approximation)
- Irradiance maps for diffuse (spherical harmonics or cubemap convolution)
- BRDF integration LUT (precomputed)

#### Global Illumination

- **Baked lightmaps**: Pre-computed, static only. High quality, zero runtime cost. Tools: Unity Lightmapper, Blender Cycles bake, xatlas for UV unwrapping.
- **Light probes**: Spherical harmonics stored at probe positions. Interpolated for dynamic objects. Good for diffuse GI on moving objects in mostly static scenes.
- **Voxel-based GI (VXGI)**: Voxelize scene, cone trace through voxel grid. Real-time but expensive. Used in UE4 (SVOGI), custom engines.
- **Screen-space GI (SSGI)**: Ray march in screen space. Cheap approximation, missing off-screen info.
- **Ray-traced GI**: Hardware RT cores (RTX, RDNA2+). Ground truth quality, high cost. Hybrid approaches: 1 bounce RT + denoiser.
- **Lumen (UE5)**: Combines software ray tracing (signed distance fields), hardware RT, screen-space traces, and radiance caching. State of the art for real-time GI.
- **Irradiance probes / DDGI**: Dynamic Diffuse Global Illumination. Probe grid updated with ray tracing each frame. Good balance of quality and performance.

#### Camera Systems

- **2D camera**: Position, zoom, rotation, screen shake (trauma-based: offset = max_offset * trauma^2 * noise). Smoothing via lerp or SmoothDamp. Deadzone (inner rectangle where camera doesn't follow). Look-ahead (offset in movement direction).
- **3D third-person**: Orbit camera with collision (sphere cast from target to desired position, pull in on hit). Spring arm (UE5 terminology). Pitch limits to prevent gimbal lock / ground clipping.
- **3D first-person**: Yaw + pitch from mouse delta. Sensitivity, acceleration, smoothing. Head bob (sinusoidal offset synced to walk cycle).
- **Camera cuts and transitions**: Lerp position/rotation, or use separate virtual cameras with blend weights (Cinemachine in Unity, Sequencer in UE5).
- **Cinematic cameras**: Dolly, crane, track, handheld (noise-based). Depth of field tied to focus distance. Rule of thirds framing.

#### UI Rendering

**Immediate Mode (ImGui pattern)**:
- Rebuilt every frame from code: `if (Button("Click")) { DoThing(); }`
- No persistent widget state (caller manages state)
- Extremely fast iteration, great for debug UI and tools
- Libraries: Dear ImGui (C++, most popular tool UI in gamedev), egui (Rust), Nuklear (C, minimal)
- Not ideal for complex, polished game UI (layout limitations, styling overhead)

**Retained Mode**:
- Persistent widget tree, event-driven updates
- Better for complex layouts, animations, data binding
- Libraries: Qt (heavy), GTK, platform-native
- Most game engines: Unity UI Toolkit (USS/UXML, CSS-like), Godot Control nodes, UE5 UMG/Slate

**Game UI approaches**:
- **World-space UI**: UI elements rendered in 3D space (health bars above enemies, in-world screens). Rendered as quads with render textures.
- **Screen-space overlay**: Traditional HUD. Rendered after 3D scene, no depth interaction.
- **SDF text rendering**: Signed Distance Field fonts for crisp text at any scale. Multi-channel SDF (MSDF) for sharp corners. Libraries: msdf-atlas-gen, Slug (commercial).

---

## Physics

### Collision Detection

Collision detection is typically split into two phases:

#### Broad Phase

Purpose: Quickly eliminate pairs that cannot possibly collide. Reduces O(n^2) to near-linear.

- **Spatial hashing**: Grid cells, objects hashed by cell. O(1) lookup. Best for uniform-size objects. Poor for large size variance.
- **AABB tree (dynamic BVH)**: Binary tree of axis-aligned bounding boxes. Self-balancing on insert/remove. Used by Box2D, Bullet, most modern engines. Good for varied object sizes.
- **Sweep and prune (SAP)**: Sort objects by axis, find overlapping intervals. Incremental update. Best when objects move slowly relative to frame rate. Used by PhysX.
- **Grid + loose grid**: Fixed grid with oversized cells to catch objects spanning boundaries. Simple, cache-friendly.

#### Narrow Phase

Purpose: Exact collision detection between candidate pairs.

- **AABB (Axis-Aligned Bounding Box)**: Simplest test -- 6 comparisons. Fast but loose fit for rotated objects.
- **OBB (Oriented Bounding Box)**: Separating Axis Theorem (SAT) with 15 axes. Better fit than AABB for rotated objects.
- **SAT (Separating Axis Theorem)**: If a separating axis exists, objects don't collide. Works for any convex polygon/polyhedron. Test all face normals + edge cross products. Returns minimum translation vector (MTV) for resolution.
- **GJK (Gilbert-Johnson-Keerthi)**: Iterative algorithm for convex shapes using Minkowski difference and support functions. More general than SAT -- works with any convex shape that can provide a support point. Combined with EPA (Expanding Polytope Algorithm) for contact point generation.
- **Circle/sphere tests**: Distance between centers vs sum of radii. Cheapest meaningful collision test.
- **Capsule**: Two hemispheres connected by a cylinder. Excellent for character controllers -- smooth sliding, good fit for humanoid shapes.
- **Mesh colliders**: Expensive. Use only for static geometry. BVH over triangles for ray/shape queries. Decompose into convex hulls for dynamic objects (V-HACD algorithm).

#### Continuous Collision Detection (CCD)

Prevents fast-moving objects from tunneling through thin walls:
- **Swept shapes**: Compute time of impact by sweeping shape along velocity vector.
- **Speculative contacts**: Expand AABB by velocity, generate speculative contact points. Cheaper than true CCD but can cause ghost collisions.
- **Substepping**: Multiple physics steps per frame. Simple but expensive.
- **TOI (Time of Impact)**: Binary search or conservative advancement to find exact collision time. Used by Box2D for bullets.

### Physics Engines Comparison

| Engine | Language | Dimension | License | Best For |
|--------|----------|-----------|---------|----------|
| **Box2D** | C | 2D | MIT | 2D games, well-documented, battle-tested (Angry Birds, Limbo) |
| **Rapier** | Rust | 2D + 3D | Apache 2.0 | Rust/WASM games, modern API, deterministic, excellent docs |
| **Bullet** | C++ | 3D | zlib | Open-source 3D, robotics sim, used by Blender |
| **PhysX** | C++ | 3D | BSD 3 | AAA games, GPU acceleration, best tooling (UE5, Unity default) |
| **Jolt** | C++ | 3D | MIT | Modern alternative to Bullet/PhysX, used by Horizon Forbidden West. Clean API, excellent perf |
| **Chipmunk2D** | C | 2D | MIT | Lightweight 2D, good Objective-C bindings |
| **Matter.js** | JS | 2D | MIT | Web/browser games, easy setup |
| **Havok** | C++ | 3D | Commercial | AAA standard (Halo, Zelda: TotK), now free for game dev |

**Recommendation**: For 2D, Box2D (v3.0 rewrite is excellent) or Rapier. For 3D, Jolt (clean, modern, MIT) or PhysX (industry standard, GPU accel). Rapier if targeting Rust/WASM.

### Rigid Body Dynamics

- **Integration**: Semi-implicit Euler (standard for games -- stable, fast), Verlet (position-based, good for constraints/cloth), RK4 (accurate but overkill for games).
- **Constraint solver**: Sequential impulse (iterative, used by most engines), PGS (Projected Gauss-Seidel). More iterations = more accurate stacking. Typical: 4-8 velocity iterations, 2-4 position iterations.
- **Restitution** (bounciness): Coefficient of restitution [0,1]. Combined via max, multiply, or average depending on engine.
- **Friction**: Coulomb friction model. Static vs dynamic coefficients. Combined similarly to restitution.
- **Sleeping**: Objects at rest are deactivated (removed from simulation). Wake on contact with active body or explicit force. Critical for performance -- a scene with 10,000 stacked boxes should have ~50 active bodies.
- **Fixed timestep**: Physics must run at fixed dt (typically 1/60 or 1/50). Accumulate frame time, step physics in fixed increments, interpolate render state. Variable timestep causes non-deterministic, unstable simulation.

### Soft Body & Advanced

- **Soft body**: Mass-spring systems (simple, visually okay), finite element method (FEM, accurate but expensive), position-based dynamics (PBD -- fast, stable, GPU-friendly).
- **Cloth**: PBD with distance + bending constraints. Verlet integration. Self-collision is expensive -- often faked with collision capsules. NVIDIA Flex, Bullet soft body.
- **Ragdoll**: Rigid body chain with joint constraints (hinge, cone-twist, ball-socket). Blend from animation to ragdoll on death. Powered ragdoll: motor-driven joints that try to match animation poses.
- **Destruction**: Voronoi fracture (pre-fracture mesh, hold with constraints, break on impact). NVIDIA Blast, Chaos Destruction (UE5). Pre-fractured meshes are standard -- runtime fracture is expensive.

### Raycasting & Queries

- **Raycast**: Origin + direction + max distance. Returns hit point, normal, distance, collider reference. Most-used physics query in games (line of sight, ground check, mouse picking, bullet traces).
- **Shape cast** (sweep test): Move a shape along a direction, find first collision. Sphere cast for character controllers, box cast for area checks.
- **Overlap query**: Find all colliders within a shape (sphere, box). Used for area-of-effect, proximity detection.
- **Layer/category masks**: Filter which objects participate in queries. Essential for gameplay (bullets hit enemies but not triggers, camera collision ignores small objects).

### Trigger Zones

- **Triggers vs colliders**: Triggers detect overlap without physical response. Used for: area transitions, pickup collection, damage zones, tutorial triggers, sound zones.
- **Events**: OnTriggerEnter, OnTriggerStay, OnTriggerExit (Unity terminology). Most engines provide equivalent callbacks.
- **Volumes in 3D**: Box, sphere, capsule, convex hull, or arbitrary mesh. Kill volumes, water volumes, reverb zones, fog volumes.
- **Performance**: Triggers still participate in broad phase. Minimize trigger count in dense scenes. Use layer masks aggressively.

---

## Audio

### Architecture Overview

Game audio systems typically have three layers:
1. **Low-level mixing**: Platform audio API abstraction (OS audio output)
2. **Sound engine**: Resource management, voice allocation, DSP chain, spatial audio
3. **Design layer**: Event system, adaptive music, parameter-driven mixing

### Middleware vs Built-In

#### FMOD Studio

- **Strengths**: Industry standard, excellent tooling (FMOD Studio DAW-like editor), event-driven architecture, real-time parameter control, snapshot mixing, free for indie (< $200K revenue).
- **Platform support**: All major platforms including consoles, mobile, web (via Emscripten).
- **Integration**: Unity, Unreal, Godot (community), custom C/C++ API.
- **Key concepts**: Events (not just "play sound" -- a stateful, parameterized sound instance), buses (submix routing), snapshots (mix state presets), command instruments (scripted logic within events).
- **Spatial audio**: Built-in HRTF, object-based spatialization, custom panner plugins, Resonance Audio integration.

#### Wwise (Audiokinetic)

- **Strengths**: Most powerful for AAA. Advanced profiling, memory budgeting, SoundSeed (procedural audio), interactive music system (segments, transitions, stingers). Free for indie (< $150K, 200 sound limit waived for non-commercial).
- **Complexity**: Steeper learning curve than FMOD. Authoring tool is more complex. Better suited for teams with dedicated audio designers.
- **Key advantage**: SoundCaster (standalone auditioning tool), Reflect (geometric acoustics), Spatial Audio with portals/rooms.
- **Integration**: Unity, Unreal native, custom SDK.

#### Built-In Engine Audio

- **Unity**: Native audio is basic (AudioSource/AudioListener, mixer groups). Adequate for simple needs. For anything complex, use FMOD or Wwise.
- **Unreal**: MetaSounds (UE5) -- node-based audio DSP system. Significant upgrade over UE4 audio. Approaching middleware capability for procedural audio.
- **Godot**: AudioStreamPlayer2D/3D, AudioBus system with effects. Adequate for indie. No dedicated external middleware integration -- community addons for FMOD exist.
- **Custom engines**: OpenAL Soft (3D audio, open source), miniaudio (single-header C, playback/capture), SoLoud (free, game-oriented, C++ with C API), FMOD Core API (lower-level than Studio).

**Recommendation**: FMOD Studio for most indie-to-mid projects. Wwise for AAA with dedicated audio staff. Built-in engine audio only for very simple needs or prototyping.

### Spatial Audio / 3D Sound

- **Distance attenuation**: Inverse distance, linear, logarithmic, custom curves. Real-world: inverse square law. Games often use modified curves for artistic control.
- **HRTF (Head-Related Transfer Function)**: Binaural spatialization for headphones. Simulates how sound reaches each ear differently based on direction. Libraries: Steam Audio, Resonance Audio (Google), Project Acoustics (Microsoft).
- **Occlusion/Obstruction**: Sound blocked by geometry. Raycast-based (cheap, inaccurate) or geometric acoustics (expensive, realistic). Occlusion = sound source fully blocked, Obstruction = partially blocked (different filter profiles).
- **Reverb zones**: Per-area reverb settings (cathedral, cave, outdoor). Blend between zones based on listener position. Convolution reverb (impulse responses) vs algorithmic reverb (parametric).
- **Portals and rooms**: Model sound propagation through doorways and between rooms. Wwise Spatial Audio, Steam Audio, Project Acoustics all support this.
- **Doppler effect**: Pitch shift based on relative velocity between source and listener. Often subtle in games -- exaggerated for racing/flight games.

### Adaptive Music Systems

- **Horizontal re-sequencing**: Multiple sections of music, transitions triggered by game state. Intro -> Explore -> Combat -> Boss -> Victory. Transition rules: beat-synced, bar-synced, immediate, crossfade.
- **Vertical remixing (layering)**: Multiple stems playing simultaneously, faded in/out based on parameters. Exploration = melody + pad. Combat = add drums + bass + stingers. Most flexible approach.
- **Stingers**: Short musical phrases triggered by events (item pickup, enemy alert, checkpoint). Quantized to musical beat for seamless integration.
- **Generative/procedural music**: Algorithmic composition based on rules. Markov chains, L-systems, constraint-based systems. Examples: No Man's Sky (65daysofstatic + procedural), Spore. Libraries: Tone.js (web), SuperCollider, Pure Data.
- **FMOD adaptive music**: Timeline + parameter sheets, transition markers, quantization to beats/bars.
- **Wwise interactive music**: Segments (musical phrases), playlists (sequence/random), transition rules (matrix of source->destination with crossfade/stinger options).

### Sound Design Workflow

1. **Asset creation**: Record foley -> clean/edit in DAW (Reaper, Pro Tools, Audacity) -> process (EQ, compression, layering, pitch shifting) -> export as WAV/OGG/FLAC.
2. **Format considerations**: WAV for lossless quality (large), OGG Vorbis for compressed (standard for games), Opus for even better compression at low bitrates (good for voice), ADPCM for console (fast decode, moderate compression). MP3 has licensing baggage -- avoid.
3. **Naming conventions**: `sfx_footstep_wood_01.ogg`, `mus_combat_layer_drums.wav`, `amb_forest_day_loop.ogg`, `ui_button_hover.ogg`. Consistent naming is critical at scale (AAA games have 50,000+ sound files).
4. **Voice management**: Limit simultaneous sounds (voice count). Priority system: music > dialog > SFX > ambient. Voice stealing: lowest priority, quietest, or oldest. Typical budget: 32-64 voices on mobile, 128-256 on console/PC.
5. **Memory budget**: Stream large files (music, ambience), preload short SFX. Compressed in-memory vs decode-on-play tradeoff. Bank system (FMOD/Wwise): load/unload groups of sounds by game area.

---

## Networking / Multiplayer

### Architecture Models

#### Client-Server

- **Authoritative server**: Server owns game state. Clients send inputs, server simulates, broadcasts results. Prevents most cheating (speed hacks, teleportation). Standard for competitive games.
- **Dedicated server**: Separate process/machine running game simulation. No player has host advantage. Required for competitive play. Hosting: bare metal, cloud VMs (AWS GameLift, Azure PlayFab, Hathora), containerized (Agones on Kubernetes).
- **Listen server**: One player's machine acts as server. Simpler to set up, host has latency advantage. Acceptable for co-op, casual games.
- **Relay server**: Clients connect to relay, relay forwards packets. No direct P2P connection needed (NAT traversal solved). Used by Steam Networking, Unity Relay, Epic Online Services.

#### Peer-to-Peer

- **Full mesh P2P**: Every peer connected to every other peer. O(n^2) connections. Only viable for 2-4 players.
- **NAT traversal**: STUN (discover external IP), TURN (relay fallback), ICE (try direct, fall back to relay). Libraries: libnice, WebRTC (has NAT traversal built in).
- **Deterministic lockstep**: All peers run same simulation with same inputs. Only inputs are transmitted (tiny bandwidth). Requires bit-identical simulation across platforms (no floating point divergence -- use fixed-point math). Used by: StarCraft, Age of Empires, most fighting games.
- **When to use P2P**: Fighting games (2 players, input-only), RTS (deterministic lockstep), co-op with trusted friends.

### Netcode Patterns

#### Client-Side Prediction

- Client immediately applies input locally (responsive feel). Server processes same input, sends authoritative state.
- On mismatch: client rewinds to last confirmed server state, re-applies unconfirmed inputs (re-simulation / replay).
- Requires: deterministic simulation for re-sim, circular buffer of past states and inputs.
- Used by virtually every modern FPS/TPS.

#### Server Reconciliation

- Server sends periodic state snapshots (typically 20-60Hz, called "tick rate").
- Client compares predicted state to server state. If close enough, no correction. If diverged, smoothly correct (don't teleport -- interpolate toward correct state over a few frames).
- **Snap threshold**: If error exceeds threshold, hard snap to server position (player was definitely cheating or desynced).

#### Entity Interpolation

- Other players' positions are always in the past (network latency).
- Buffer 2+ server snapshots, interpolate between them. Render other entities at time = now - interpolation_delay (typically 100ms).
- Creates smooth movement at the cost of slight visual delay. Players perceive this as other players' latency, not their own.

#### Rollback Netcode (GGPO)

- Primarily for fighting games / fast-paced 1v1.
- Predict opponent input (assume same as last frame). Simulate forward. When actual input arrives, if prediction was wrong, rollback to last confirmed state, re-simulate with correct inputs.
- **GGPO** (Good Game Peace Out): Open-source rollback library. De facto standard for fighting games. Now MIT licensed.
- **Rollback considerations**: Need to snapshot and restore game state extremely fast (< 1ms). Limit rollback window (typically 7 frames / ~117ms at 60fps). Visual artifacts on misprediction ("teleporting" opponents).
- Used by: Street Fighter V/6, Guilty Gear Strive, Skullgirls, most modern fighting games.

#### Lag Compensation

- **Server-side rewind**: When processing a player's shot, rewind other players' hitboxes to where they were when the shooter fired (accounting for that player's latency). Then do hit detection in the past.
- Used by Source engine (Counter-Strike), Overwatch, most competitive FPS games.
- Trade-off: Shooter sees fair hits ("I was aiming right at them"), but victim might get hit after moving behind cover from their perspective ("I was already behind the wall!"). No perfect solution -- favor the shooter is standard.

### Transport Protocols

| Protocol | Reliability | Ordering | Latency | Use Case |
|----------|-------------|----------|---------|----------|
| **TCP** | Guaranteed | Ordered | Higher (head-of-line blocking) | Chat, inventory, login, turn-based |
| **UDP** | None | None | Lowest | Real-time game state, voice |
| **WebSocket** | Guaranteed (TCP) | Ordered | Moderate | Browser games, lobby systems |
| **WebRTC** | Configurable (SCTP data channels) | Configurable | Low | Browser P2P, voice chat |
| **ENet** | Configurable per channel | Configurable | Low | Game networking (reliable + unreliable channels) |
| **Steam Networking** | Configurable | Configurable | Low | Steam games (relay + P2P, free) |
| **KCP** | Reliable over UDP | Ordered | Low | When you need TCP reliability without TCP latency |

**Recommendation**: ENet or a custom UDP protocol for real-time games. WebSocket for browser-based or turn-based. Steam Networking Sockets if targeting Steam (free relay infrastructure). For custom engines: build on UDP with your own reliability layer (sequencing, ack, selective retransmit) -- libraries like GameNetworkingSockets (Valve, open source), yojimbo (Glenn Fiedler), or laminar (Rust).

### Lobby & Matchmaking

- **Lobby system**: Room-based (players create/join rooms) or queue-based (matchmaker assigns). State machine: Lobby -> Ready Check -> Loading -> In-Game -> Results.
- **Matchmaking algorithms**: ELO/Glicko-2 (skill rating), TrueSkill (Microsoft, accounts for team games), OpenSkill (open-source TrueSkill alternative). Parameters: skill range, ping, wait time (expand range over time).
- **Session management**: Track player connections, handle disconnects (grace period for reconnect), handle host migration (in P2P/listen server).
- **Backend services**: Nakama (open-source game server), Colyseus (Node.js, real-time), PlayFab (Microsoft), AccelByte, Heroic Labs. These provide matchmaking, leaderboards, player data, and more.

### Bandwidth & Optimization

- **Delta compression**: Only send what changed since last acknowledged state.
- **Quantization**: Reduce precision (position: 2 bytes per axis instead of 4, angles: 1-2 bytes, health: 1 byte).
- **Interest management**: Only send entities relevant to a player (spatial area of interest, relevancy sets). Critical for large worlds (MMOs).
- **Prioritization**: Nearby/visible entities update at higher rate than distant ones.
- **Typical budgets**: 64-128 kbps upload per player for FPS, 10-30 kbps for casual, 1-5 kbps for turn-based.

---

## Asset Pipeline

### Art Tools

#### 2D Art

- **Aseprite**: Pixel art gold standard. Indexed color, onion skinning, animation timeline, tilemap mode, scripting (Lua), export to sprite sheets. $20, open-source code (compile free). Alternatives: LibreSprite (free fork), Piskel (web-based, free), Pyxel Edit (tileset focus).
- **Krita**: Digital painting, illustration, concept art. PSD-compatible, extensive brush engine, animation support (improving rapidly). Free, open source. Best free alternative to Photoshop for game art.
- **Affinity Designer 2**: Vector art, UI design, icons. One-time purchase (no subscription). Good Illustrator alternative.
- **Inkscape**: Free vector editor. SVG native. Adequate for UI elements, icons, vector game art.
- **Photoshop**: Industry standard for textures, concept art, photo manipulation. Subscription model is the main drawback.
- **Substance Painter/Designer**: PBR texture authoring. Painter for hand-painting textures on 3D models. Designer for procedural material graphs. Industry standard for 3D texturing. Now owned by Adobe (subscription).

#### 3D Art

- **Blender**: Free, open source, comprehensive. Modeling, sculpting, UV unwrapping, texturing, rigging, animation, rendering (Cycles/Eevee), compositing, video editing, geometry nodes (procedural). Massive community, extensive addon ecosystem. De facto standard for indie. Used increasingly in AAA pipelines.
- **Maya**: Industry standard for animation and rigging in AAA. MEL/Python scripting. Expensive (Autodesk subscription). Strengths: animation workflow, rigging tools, established pipelines.
- **3ds Max**: Popular for environment art, architectural viz. Modifier stack workflow. Less common in game dev than Maya.
- **ZBrush**: Digital sculpting. Millions of polygons. Character art, creature design, organic modeling. Retopology workflow: sculpt high -> retopo low -> bake normal maps. Now free (as of 2024: Maxon acquired, free version available).
- **Houdini**: Procedural modeling and VFX. Node-based workflow. Used for: procedural level generation, VFX, terrain, destruction. Apprentice version is free (watermarked renders, non-commercial). Houdini Engine integrates with Unity/Unreal.
- **MagicaVoxel**: Free voxel art editor. Great for prototyping, voxel-style games.

### Animation

#### 2D Animation Approaches

**Sprite Sheet Animation**:
- Frame-by-frame: Each frame drawn manually. Most control, most labor.
- Works: Aseprite -> export strip/grid -> import to engine.
- Typical frame rates: 8-12 fps for retro feel, 15-24 for smooth animation.
- Memory: Can be large for complex characters at high resolution. Texture atlas packing critical.

**Skeletal Animation (2D)**:
- **Spine**: Industry standard for 2D skeletal animation. Mesh deformation, IK constraints, skin system, event triggers. Runtime libraries for all major engines. Commercial ($70-$340). Used by: Dead Cells, Darkest Dungeon, Hades.
- **DragonBones**: Free, open-source alternative to Spine. Less polished but capable. Good Unity/Cocos2d integration.
- **Creature**: Advanced 2D animation with automated mesh deformation using machine learning.
- **COA Tools**: Free Blender addon for 2D cutout animation. Good Godot integration.

**Comparison**:

| Aspect | Sprite Sheet | Skeletal |
|--------|-------------|----------|
| Memory | High (many frames) | Low (bones + mesh) |
| Blend/mix | Difficult | Native (blend trees) |
| Runtime cost | Cheap (texture swap) | Moderate (bone transforms, mesh deform) |
| Art effort | High per animation | High setup, low per animation |
| Visual quality | Pixel-perfect control | Smooth but can look "puppet-like" |
| Best for | Pixel art, retro, short anims | HD 2D, many animations, cutscenes |

#### 3D Animation

- **Keyframe animation**: Set key poses at specific frames, interpolate between. Standard workflow.
- **Motion capture (mocap)**: Record real human movement. Requires cleanup/retargeting. Services: Rokoko (affordable inertial suit), OptiTrack (optical, studio), AI-based (DeepMotion, Plask -- from video). Mixamo: free auto-rigging + mocap library (Adobe).
- **Procedural animation**: IK-based foot placement, procedural walk cycles, ragdoll blending, look-at constraints, aim IK. Libraries: Final IK (Unity), Control Rig (UE5), custom IK solvers (FABRIK, CCD).
- **Animation state machines**: Blend trees (1D/2D), state transitions with conditions, layers (upper body + lower body). Every major engine has a visual graph editor for this.
- **Root motion**: Movement driven by animation data rather than code. Ensures visual accuracy (feet don't slide). Trade-off: less responsive gameplay feel. Hybrid: extract root motion velocity, apply programmatically with smoothing.

### Tileset Tools

- **Tiled** (mapeditor.org): Industry-standard open-source tile map editor. Orthogonal, isometric, hexagonal grids. Object layers, collision editing, terrain brushes, scripting (JavaScript), custom properties. Export: JSON, TMX (XML), CSV. Integrations for every major engine.
- **LDtk** (Level Designer Toolkit): Created by Sebastien Benard (Dead Cells developer). Modern alternative to Tiled. Entity-based design, auto-tiling rules, multi-world support, live-reload. Export: JSON. Growing engine support. Free, open source. Designed specifically for game dev (vs Tiled's general-purpose tiling).
- **Ogmo Editor**: Free level editor. Entity and tile-based. JSON export. Less feature-rich than Tiled/LDtk but simpler.
- **LDtk vs Tiled**: LDtk is more opinionated (game-first design), better entity workflow, better auto-tiling. Tiled is more flexible, more mature, better plugin ecosystem. **Recommendation**: LDtk for new projects, Tiled if you need hexagonal or specific plugins.

### Version Control for Game Assets

**The Problem**: Game assets (textures, audio, 3D models) are large binary files. Git is bad at binary files (no delta compression, full copy on change, bloated history).

**Solutions**:

- **Git LFS (Large File Storage)**: Store large files on a separate server, Git tracks pointers. Setup: `git lfs track "*.png" "*.psd" "*.wav" "*.fbx"`. Hosting: GitHub (1GB free, $5/50GB), GitLab (10GB free), Gitea. Drawback: Still stores full file on each version (no binary delta). Can get expensive at scale.
- **Perforce (Helix Core)**: Industry standard for AAA. Binary delta storage, file locking (exclusive checkout), huge repo support (terabytes). Free for up to 5 users / 20 workspaces. Complex to administer. Often used alongside Git (code in Git, assets in Perforce).
- **Plastic SCM (Unity Version Control)**: Visual diff for meshes/textures, exclusive file locking, semantic merge for Unity scenes. Integrated into Unity Hub. Free for 5 users / 5GB. Good middle ground.
- **SVN**: Still used for assets at some studios. Simple, handles binaries okay. Centralized (single point of failure).

**Hybrid approach** (recommended for small-mid teams):
- Code: Git (GitHub/GitLab)
- Assets: Git LFS for small-mid projects (< 50GB total), Perforce for large projects
- Lock critical files (`.psd`, `.blend`, `.max`) to prevent merge conflicts
- Asset naming conventions + folder structure are more important than the VCS choice

**Folder structure conventions**:
```
assets/
  art/
    characters/
      player/
        player_idle.aseprite
        player_walk.aseprite
        player_spritesheet.png
    environment/
      tilesets/
      backgrounds/
    ui/
      icons/
      fonts/
    vfx/
      particles/
  audio/
    sfx/
      footsteps/
      weapons/
      ui/
    music/
    voice/
  models/       (3D)
    characters/
    props/
    environment/
  animations/
    characters/
```

### Import Pipeline

Modern engines have asset import pipelines that convert source formats to engine-optimized formats:

1. **Source asset** (PSD, FBX, WAV) placed in project
2. **Importer** detects file type, applies import settings (texture compression format, audio sample rate, mesh LOD generation)
3. **Processed asset** stored in engine-specific format (Unity: Library/, Unreal: DerivedDataCache/)
4. **Runtime loading**: Processed assets loaded from disk/bundle. Async loading for streaming.

**Asset bundles / packaging**: Group assets for download/streaming. Unity Asset Bundles / Addressables, UE5 Pak files. Critical for: DLC, live-service content updates, reducing initial download size, platform-specific assets.

---

## Procedural Generation

### Noise Functions

Noise is the foundation of most procedural generation. Understanding noise types is essential.

#### Perlin Noise

- Gradient noise: Random gradients at integer points, smooth interpolation between them.
- Properties: Continuous, repeatable with same seed, range approximately [-1, 1], visually organic/cloudy.
- **Octaves (fractal Brownian motion / fBm)**: Layer multiple frequencies of noise. Each octave doubles frequency and halves amplitude. Parameters: octaves (detail levels), lacunarity (frequency multiplier, typically 2.0), persistence/gain (amplitude multiplier, typically 0.5).
- **Limitations**: Axis-aligned artifacts (grid bias visible at certain scales), slower than Simplex.

#### Simplex Noise (OpenSimplex)

- Improved Perlin: uses simplex grid (triangles in 2D, tetrahedra in 3D) instead of square grid.
- **Advantages over Perlin**: No axis-aligned artifacts, computationally cheaper in higher dimensions (O(n^2) vs O(2^n)), slightly better visual quality.
- **OpenSimplex2**: Patent-free alternative to Simplex noise (original Simplex had a patent from Ken Perlin, now expired). Use OpenSimplex2 or OpenSimplex2S.
- **Libraries**: FastNoiseLite (C/C++/C#/Java/HLSL/GLSL -- excellent, highly recommended), libnoise (C++), noise-rs (Rust), opensimplex (Python).

#### Other Noise Types

- **Worley/Cellular noise**: Distance to nearest feature point. Creates cell-like patterns. Used for: stone walls, cracked earth, organic cells, Voronoi diagrams.
- **Value noise**: Random values at integer points, interpolated. Simpler than Perlin, more artifacts. Rarely preferred over Perlin/Simplex.
- **Domain warping**: Feed noise output back as input coordinates. Creates swirling, organic patterns. `noise(x + noise(x,y), y + noise(x,y))`. Multiple layers of warping create increasingly complex patterns. See Inigo Quilez's articles.
- **Ridged noise**: `abs(noise)` creates ridge-like features. Good for mountain ranges, veins.
- **Billowed noise**: `1.0 - abs(noise)` -- soft, puffy. Good for clouds.

### Terrain Generation

#### Heightmap-Based

- **Diamond-Square algorithm**: Start with corner values, repeatedly subdivide and offset. Fast, simple. Produces plausible terrain with some diamond-shaped artifacts. Good for real-time generation.
- **Noise-based heightmap**: Layer fBm noise, apply erosion simulation, clamp/remap for sea level. Most flexible approach.
- **Hydraulic erosion**: Simulate water droplets flowing downhill, eroding and depositing sediment. Dramatically improves realism. Implementation: Sebastian Lague's hydraulic erosion (GPU compute shader version). Libraries: libnoise, FastNoiseLite for noise, custom erosion simulation.
- **Thermal erosion**: Material slides downhill when slope exceeds threshold. Simpler than hydraulic, smooths sharp peaks.
- **Biome assignment**: Temperature + moisture -> biome (Whittaker diagram). Temperature decreases with altitude and latitude. Moisture from precipitation patterns. Each biome defines: terrain features, vegetation, colors, prop placement.
- **Marching Cubes/Squares**: Convert scalar field to mesh. Marching Squares for 2D (contour extraction), Marching Cubes for 3D (volumetric terrain like Minecraft with smooth surfaces). Dual Contouring for sharp features.

#### Wave Function Collapse (WFC)

- **Concept**: Constraint-solving algorithm inspired by quantum mechanics. Given example tiles/patterns, generate new content that locally resembles the input.
- **Tile-based WFC (simple)**: Define tile adjacency rules (which tiles can be neighbors on each side). Propagate constraints until all cells are resolved. Backtrack on contradiction.
- **Overlapping WFC**: Extract NxN patterns from example image, generate new image where every NxN window matches a pattern from the input. More flexible, no manual rule definition.
- **Use cases**: Level generation, texture synthesis, dungeon layouts, city blocks, puzzle levels.
- **Libraries**: WFC by mxgmn (reference implementation, C#), wfc-rs (Rust), fast-wfc (C++, optimized).
- **Limitations**: Can be slow for large outputs (backtracking), contradictions require restart or fallback. Not suitable for real-time generation of large areas.
- **Reference**: Maxim Gumin's original repository -- comprehensive examples and documentation.

### Dungeon Generation

#### BSP (Binary Space Partition)

- Recursively divide rectangle into two sub-rectangles. Place rooms in leaf nodes. Connect rooms with corridors along partition lines.
- **Strengths**: Guaranteed full connectivity, rooms don't overlap, clear spatial hierarchy, predictable density.
- **Weaknesses**: Rooms tend to be rectangular, corridors follow partition tree (predictable). Variations: randomize split positions, post-process with organic room shapes.
- **Best for**: Roguelikes, procedural interiors, space stations.

#### Cellular Automata (Cave Generation)

- Initialize grid randomly (e.g., 45% wall). Apply rule: if neighbors with walls >= threshold (typically 5), become wall, else become floor. Iterate 4-6 times.
- **Result**: Organic, cave-like shapes. Variant: Different birth/survival thresholds for different cave styles.
- **Post-processing**: Flood fill to find connected regions. Remove small regions. Connect disconnected regions with tunnels (A* or random walk between region centers).
- **Best for**: Natural caves, organic environments, islands.

#### Graph Grammars / L-Systems

- Define grammar rules for room/corridor placement. Start with a seed graph, apply production rules iteratively.
- **L-Systems**: String rewriting system. Rules like `F -> F+F-F-F+F`. Interpret as: F = forward, + = turn left, - = turn right. Generates fractal-like structures, branching dungeons, tree-like layouts.
- **Graph grammars**: More general than L-Systems. Replace graph patterns with other graph patterns. Can enforce gameplay constraints (key before door, boss at end, increasing difficulty).
- **Best for**: Structured dungeons with gameplay constraints, Zelda-like progression.

#### Drunkard's Walk (Random Walk)

- Start at center, randomly walk and carve floor tiles. Stop at target fill percentage.
- **Result**: Organic, winding tunnels. Simple to implement.
- **Variations**: Weighted random walk (bias toward unexplored areas), multiple walkers, walker size variation.
- **Best for**: Simple cave systems, tunnel networks.

#### Room Templates + Corridors

- Predefined room templates (hand-designed or parameterized). Place rooms with spacing/overlap rules. Connect with corridors (A* pathfinding, L-shaped, or straight).
- **Best for**: Games needing specific room layouts (combat arenas, puzzle rooms, shops) mixed with procedural connectivity.
- **Reference**: Spelunky's generation -- 4x4 grid of room templates with guaranteed path from top to bottom.

### Loot / Item Generation

- **Rarity tiers**: Common -> Uncommon -> Rare -> Epic -> Legendary. Weighted random selection. Adjust weights by: game progression, area level, boss vs trash mob.
- **Affix system**: Base item + random modifiers. Diablo-style: prefix + suffix ("Blazing Sword of the Whale" = fire damage + health bonus). Each affix has weight, level range, valid item types, stat ranges.
- **Stat rolling**: Uniform random within range, or bell curve (higher chance of mid-range values). Rarer items get more affixes and wider stat ranges.
- **Loot tables**: Hierarchical. Enemy -> LootTable -> [WeightedEntry(Item/SubTable, weight, minLevel, maxLevel)]. Nested tables enable shared pools (all enemies can drop potions, specific enemies add unique items).
- **Pity systems**: Guarantee drop after N attempts without rare drop. Pseudo-random distribution (Dota 2, Warframe): probability increases each failure. Prevents long dry spells.
- **Balancing**: Loot affects game economy. Track drop rates, player acquisition rates, item power curves. Adjust weights based on telemetry. Separate tables for testing/live.

### Name Generation

- **Markov chains**: Learn character/syllable transition probabilities from a corpus. Generate by sampling chain. Order 2-3 for character-level, order 1-2 for syllable-level. Produces names that "sound like" the training data.
- **Syllable-based**: Define syllable pools (onset, nucleus, coda). Combine randomly with rules. More control than Markov, less natural variation. Example: Tolkien-esque = CV(C) with specific consonant clusters.
- **Grammar-based**: Rules like `Name -> Prefix + Root + Suffix`. Prefix = {El, Mor, Zan, ...}, Root = {dor, gar, wynn, ...}, Suffix = {iel, oth, wyn, ...}. Most control, least variation.
- **Compound names**: Dwarf Fortress style -- combine two words ("Ironhammer", "Stormcrown"). Word pools categorized by theme.
- **Libraries**: tracery (JavaScript, grammar-based generation), Calyx (Ruby), custom is often best.
- **Red Blob Games**: Amit Patel's articles on name generation are excellent references.

### Procedural Generation -- Key References

**Red Blob Games (redblobgames.com)** by Amit Patel:
- Interactive tutorials on: A* pathfinding, hex grids, map generation, line-of-sight, Voronoi-based maps, noise, probability.
- Considered the best freely available resource for game algorithm education.
- Specifically recommended: "Making Maps with Noise Functions", "Polygonal Map Generation", hexagonal grid reference (the definitive guide).

**Other key references**:
- **Roguelike Dev Tutorial** (rogueliketutorials.com): Complete roguelike in Python (libtcod) or Rust (bracket-lib).
- **Procedural Content Generation in Games** (pcgbook.com): Academic textbook, freely available online.
- **Galaxy Kate (Kate Compton)**: Tracery creator, generative art/design research.
- **Herbert Wolverson (bracket-lib)**: "Hands-on Rust" book, roguelike toolkit, extensive proc-gen tutorials.

---

## Testing & CI/CD

### Automated Gameplay Testing

#### Bot Testing

- **Scripted bots**: Predefined action sequences. Replay specific paths through the game. Good for regression testing known flows (tutorial, specific level, menu navigation).
- **Random bots (monkey testing)**: Random inputs. Finds crashes, stuck states, unreachable areas. Run overnight on headless builds. Seed random for reproducibility.
- **ML-trained bots**: Train agents to play the game (Unity ML-Agents, custom RL). Better coverage than random, can find exploits. Expensive to train, need reward function design.
- **Record/replay**: Record player inputs during playtesting, replay on new builds to detect regressions. Requires deterministic simulation or tolerance for drift.

#### Integration Testing

- **Scene/level loading**: Test that every scene loads without errors. Automated: iterate all scenes, load each, verify no exceptions.
- **Entity spawn testing**: Spawn every entity type, verify it initializes correctly, has required components, doesn't immediately error.
- **Save/load round-trip**: Save game state -> load -> verify state matches. Test with various game states (early game, mid-game, edge cases).
- **Dialogue/quest testing**: Automated traversal of dialogue trees, quest state machines. Verify all paths are reachable, no dead ends.

### Screenshot Regression Testing

- **Approach**: Render specific scenes/frames -> save screenshot -> compare to reference screenshot.
- **Comparison methods**: Pixel-diff (exact match -- too brittle), perceptual diff (SSIM, DSSIM), ML-based visual regression.
- **Tools**: BackstopJS (web), Percy (cloud service), custom per-engine solutions.
- **Game-specific challenges**: Non-deterministic rendering (particles, physics), animation timing, floating point differences across GPUs/platforms.
- **Practical approach**: Deterministic test scenes (no particles, fixed camera, disabled post-processing), tolerance thresholds, platform-specific reference images. Use for: UI regression, shader changes, material/lighting changes.

### Performance Regression Testing

- **Automated benchmarks**: Run specific scenes with fixed camera paths, measure frame time (min/avg/max/p99), draw calls, memory usage, load times.
- **Budget tracking**: Define performance budgets per scene/area. CI fails if frame time exceeds budget. Track over time -- catch gradual degradation.
- **Metrics to track**: Frame time (ms, not FPS -- ms is linear, FPS is not), GPU time, CPU time, draw calls, triangle count, texture memory, total memory, load time, GC pauses.
- **Tools**: Engine profilers (Unity Profiler, Unreal Insights), RenderDoc (GPU analysis), Tracy (C++ profiler, excellent for games), PIX (Windows/Xbox), NSight (NVIDIA), Xcode Instruments (Apple).
- **CI integration**: Run benchmarks on consistent hardware. Cloud GPU instances (AWS G4dn) for reproducible GPU benchmarks. Compare against baseline, alert on regression.

### Playtesting Methodology

#### Internal Playtesting

- **Smoke testing**: Does the build run? Can you complete the core loop? Run after every significant merge.
- **Feature-specific playtests**: After implementing a feature, structured testing with specific scenarios and success criteria.
- **Bug bashes**: Whole team plays, everyone files bugs. Time-boxed (2-4 hours). Good for finding edge cases, UX issues, visual bugs.
- **Metrics collection**: Analytics events for: player position heatmaps, death locations, time-per-area, feature usage, drop-off points. Tools: custom telemetry -> InfluxDB/Grafana, Unity Analytics, GameAnalytics (free tier).

#### External Playtesting

- **Closed alpha/beta**: Small group, NDA, detailed feedback forms. Steam has built-in beta branch support.
- **A/B testing**: Live-service games. Compare metrics between cohorts with different game parameters. Feature flags for gradual rollout.
- **Feedback collection**: In-game feedback tool (screenshot + annotation + player state dump), post-session surveys (keep short -- 5-10 questions max), recorded sessions with think-aloud protocol.
- **Key metrics**: Session length, retention (D1/D7/D30), completion rates, difficulty curve (deaths per area over time), monetization funnel (F2P).

### CI/CD Pipeline for Games

```
Push -> Build -> Test -> Package -> Deploy
```

#### Build

- **Multi-platform builds**: Windows, macOS, Linux, consoles, mobile. Each platform has different SDKs, signing requirements, shader compilation.
- **Build systems**: Engine CLI (Unity: `-batchmode -buildTarget`, Unreal: UAT BuildCookRun), custom CMake/Meson for custom engines.
- **Build cache**: Incredibuild (distributed building), ccache (C++ compilation cache), Unity Accelerator (asset import cache for teams).
- **Build time optimization**: Precompiled headers, unity builds (not Unity engine -- compiler unity builds that combine .cpp files), module builds, header-only library minimization.

#### Test

- **Unit tests**: Game logic, math utilities, serialization. Frameworks: Google Test (C++), NUnit/xUnit (C#/Unity), Catch2 (C++), built-in (Godot GDScript).
- **Integration tests**: Scene loading, system interaction, save/load.
- **Performance tests**: Automated benchmarks (see above).
- **Platform-specific tests**: Console cert requirements, mobile store guidelines.

#### Package & Deploy

- **Steam**: Steamworks SDK, SteamPipe for uploading builds, depot system for multi-platform, beta branches for testing.
- **Itch.io**: Butler CLI for uploading (`butler push build.zip user/game:channel`). Simple, indie-friendly.
- **Console**: Platform-specific submission tools, certification requirements (weeks-long process for first submission).
- **Mobile**: Fastlane (automate iOS/Android builds, signing, store submission), Google Play Internal Testing, Apple TestFlight.
- **CI services**: GitHub Actions (free tier generous), GitLab CI, Jenkins (self-hosted, common in game studios), TeamCity (JetBrains, common in Unity shops).

---

## Performance

### The 16ms Budget

At 60 FPS, each frame has 16.67ms to complete all work:
- **CPU game logic**: 2-4ms (input, AI, physics prep, gameplay systems)
- **Physics**: 2-4ms (collision detection, solving, raycasts)
- **Rendering prep** (CPU): 2-4ms (culling, sorting, batching, draw call submission)
- **GPU rendering**: 6-10ms (vertex processing, rasterization, fragment shading, post-process)
- **Audio**: < 1ms (mixing runs on separate thread, buffered)
- **Headroom**: 1-2ms (spikes, GC, OS interrupts)

At 30 FPS: 33.3ms budget. At 120 FPS (VR minimum): 8.3ms -- extremely tight.

**Measure in milliseconds, not FPS**: 60->30 FPS means you lost 16.67ms. 1000->500 FPS means you lost 1ms. FPS is not linear -- always think in frame time.

### Profiling

#### CPU Profiling

- **Instrumentation profiling**: Insert timing code around functions/sections. Precise, targeted. Manual or macro-based (`PROFILE_SCOPE("Physics")`). Overhead: moderate.
- **Sampling profiling**: Periodically sample call stack. Statistical, low overhead, no code changes. Tools: perf (Linux), VTune (Intel), Instruments (macOS), Very Sleepy (Windows).
- **Frame profiling**: Per-frame timeline view. See exactly what runs when, identify stalls, thread contention. Tools: Tracy (excellent, open source), Chrome Tracing (JSON format), Optick, Superluminal.
- **Tracy** (deserves special mention): Open-source, real-time C++ profiler. Nanosecond resolution, GPU timing, memory allocation tracking, lock contention, per-frame timeline, network streaming. The best open-source profiler for games. Minimal overhead when inactive.

#### GPU Profiling

- **RenderDoc**: Open source, frame capture, draw call inspection, shader debugging, resource viewer, mesh viewer. Works with Vulkan, OpenGL, D3D11/12. Essential tool.
- **NSight Graphics** (NVIDIA): GPU profiling, shader profiling, ray tracing debugging. NVIDIA-specific but deep insight.
- **PIX** (Microsoft): DirectX profiling, GPU capture, timing analysis. Windows/Xbox.
- **GPU timestamp queries**: Insert GPU timer queries around render passes. Measure per-pass cost. Built into most graphics APIs.
- **Overdraw visualization**: Render scene with additive blending, no textures. Bright areas = high overdraw. Target: average overdraw < 2x for mobile, < 4x for desktop.

#### Memory Profiling

- **Allocation tracking**: Override new/delete (C++) or use allocator hooks. Track: allocation count, total bytes, per-frame allocations (should be near zero in gameplay -- allocate at load, pool at runtime).
- **Tools**: Tracy (memory), Valgrind/Massif (Linux), Heaptrack (Linux, visual), Visual Studio diagnostic tools, Unity Memory Profiler, Unreal Memory Insights.
- **Common leaks**: Textures not released on scene change, entity components not cleaned up, event listeners not unsubscribed, pooled objects never returned.

### Object Pooling

**The Problem**: Runtime allocation (new/malloc) causes GC pauses (managed languages) or fragmentation (native). Instantiating game objects is expensive (constructor, component setup, physics registration).

**Pattern**:
```
Pool<Bullet> bulletPool = new Pool<Bullet>(initialSize: 100, maxSize: 500);

// Acquire from pool (instead of new)
Bullet b = bulletPool.Get();
b.Initialize(position, velocity);

// Return to pool (instead of destroy)
b.Deactivate();
bulletPool.Return(b);
```

**What to pool**: Bullets/projectiles, particles (if CPU-side), enemies (especially short-lived), VFX instances, audio sources, UI elements (list items, inventory slots), network messages/packets.

**Implementation considerations**:
- Pre-warm: Allocate pool objects during loading, not gameplay
- Growth strategy: Fixed size (fail/recycle oldest if exhausted) or grow-only (allocate more, never shrink)
- Reset contract: Objects must have a clean `Reset()` method. Forgetting to reset state = bugs
- Thread safety: Lock-free ring buffer for producer-consumer patterns (projectile spawning from multiple systems)

### Spatial Partitioning

Purpose: Accelerate spatial queries (collision, rendering, AI perception, audio). Avoid O(n^2) checks.

#### Quadtree (2D) / Octree (3D)

- Recursively subdivide space into 4 (2D) or 8 (3D) children.
- Objects stored in the smallest node that contains them. Large objects stored in parent nodes.
- **Query**: Traverse tree, prune branches that don't intersect query region. Typical: O(log n) to O(n) worst case.
- **Loose quadtree**: Nodes overlap slightly. Objects always stored in leaf nodes (even if they span boundaries). Simpler insertion, slightly more nodes to check.
- **Best for**: Static or slowly-moving objects, varied object sizes, point/region queries.

#### Grid (Spatial Hashing)

- Fixed-size cells. Objects mapped to cells by position. Multiple cells if object spans boundaries.
- **Advantages**: O(1) lookup, cache-friendly, simple implementation, trivially parallelizable.
- **Disadvantages**: Cell size is a tuning parameter. Too large = too many objects per cell. Too small = objects span many cells. Poor for varied object sizes.
- **Best for**: Uniform-size objects, 2D games, particle collision, agent/flocking systems.

#### BVH (Bounding Volume Hierarchy)

- Binary tree of bounding volumes (AABB). Leaf nodes contain objects.
- **Dynamic BVH**: Rebalance on object movement. Used by physics engines (Box2D, Bullet, Jolt).
- **SAH-optimized BVH**: Surface Area Heuristic for build. Used by ray tracers. Minimizes expected traversal cost.
- **Best for**: Ray casting, physics broad phase, varied object sizes, dynamic scenes.

#### R-tree

- Balanced tree for spatial indexing. Minimum bounding rectangles at each node.
- **Best for**: Database-style spatial queries, GIS, large static datasets. Less common in real-time games (BVH preferred).

#### Comparison

| Structure | Build | Query | Update | Memory | Best For |
|-----------|-------|-------|--------|--------|----------|
| Grid | O(n) | O(1) | O(1) | O(cells) | Uniform objects, 2D |
| Quadtree | O(n log n) | O(log n) | O(log n) | O(n) | Varied sizes, 2D |
| Octree | O(n log n) | O(log n) | O(log n) | O(n) | 3D worlds |
| BVH | O(n log n) | O(log n) | O(log n) | O(n) | Physics, raycasting |
| Grid + BVH | O(n) | O(1)+O(log n) | O(1) | O(n+cells) | Hybrid (grid for fast coarse, BVH for fine) |

### LOD (Level of Detail)

- **Discrete LOD**: Multiple mesh versions at different poly counts. Switch based on distance. Pop artifacts at transitions -- mitigate with cross-fade (alpha blend between LODs for a few frames).
- **Continuous LOD**: Progressive mesh simplification. Smooth transitions. More complex, rarely used in modern games (discrete LOD with cross-fade is good enough).
- **HLOD (Hierarchical LOD)**: Group distant objects into single combined mesh. Reduces draw calls at distance. UE5's Nanite effectively supersedes manual LOD.
- **Nanite (UE5)**: Virtualized geometry. Millions of triangles, automatically streamed and LOD'd per-cluster. No manual LOD setup needed. Game-changer for 3D asset pipelines. Hardware mesh shaders.
- **LOD for non-geometry**: Texture mipmaps (built-in to GPUs), animation LOD (reduce bone count, lower update rate), physics LOD (simplified colliders, reduced simulation rate), AI LOD (simpler decision making for distant entities).

### Culling

- **Frustum culling**: Don't render objects outside camera view frustum. Test object bounding sphere/box against 6 frustum planes. Virtually free -- always enabled.
- **Occlusion culling**: Don't render objects hidden behind other objects. Methods:
  - **Portal-based**: Define portals (doorways) between rooms. Only render rooms visible through portal chain. Best for indoor scenes. Manually or automatically placed portals.
  - **GPU occlusion queries**: Draw bounding box, query if any pixels passed depth test. One frame latency (query result available next frame). Can cause popping.
  - **Hierarchical Z-buffer (HiZ)**: Downsample depth buffer, test bounding boxes against mip chain. Fast GPU-based occlusion.
  - **Software rasterization**: CPU-rasterize simplified occluder meshes. Test candidate objects against CPU depth buffer. Used by Frostbite, Guerrilla (Horizon). No GPU latency, fully predictable.
- **Backface culling**: Don't rasterize triangles facing away from camera. GPU hardware, essentially free.
- **Distance culling**: Hard cutoff distance beyond which objects aren't rendered. Combined with LOD: LOD0 -> LOD1 -> LOD2 -> cull.

### Batching & Instancing

- **Static batching**: Combine meshes that never move into single draw call. Trade memory for draw calls.
- **Dynamic batching**: Combine small moving meshes sharing material. CPU overhead for combining -- only worth it for very small meshes (< 300 vertices in Unity).
- **GPU instancing**: Draw N copies of same mesh with single draw call. Each instance can have different transform, color, etc. (per-instance data). Perfect for: foliage, crowds, particles, bullets.
- **Indirect rendering**: GPU decides what to draw (GPU-driven rendering). Compute shader culls and builds draw command buffer. GPU fills indirect draw arguments. Minimizes CPU involvement. Used in: UE5 Nanite, custom AAA engines.
- **SRP Batcher (Unity)**: Persistent CBUFFER per material. Reduces CPU cost of setting up draw calls. Not true batching -- reduces overhead per draw call rather than reducing draw call count.

### Memory Management

#### Native (C/C++/Rust)

- **Custom allocators**: Arena/linear (bump pointer -- fastest, bulk free only), pool (fixed-size blocks), stack (LIFO, scoped), slab (pool with size classes). Use per-system: frame allocator (arena, reset each frame), entity allocator (pool), asset allocator (persistent heap).
- **Fragmentation**: Use pools and arenas to avoid. Virtual memory + commit/decommit for large allocations.
- **Cache optimization**: Data-Oriented Design (DOD). Structure of Arrays (SoA) over Array of Structures (AoS). Keep hot data contiguous. ECS enables this naturally (components of same type stored contiguously).
- **Memory budgets**: Console games have fixed memory. Budget per system: textures (40-50%), geometry (10-15%), audio (5-10%), gameplay (10-15%), engine/OS (10-20%). Track per-system watermarks.

#### Managed (C#/Java/GDScript)

- **GC pressure**: Avoid allocations during gameplay. Zero-allocation APIs where possible. Cache everything.
- **Common allocation sources**: String concatenation (use StringBuilder/StringBuffer), LINQ/lambda (allocates delegate + iterator), boxing value types, temporary collections (List, Dictionary -- pool them).
- **Struct vs class** (C#): Structs are stack-allocated (no GC). Use for small, short-lived data (Vector3, Color, RaycastHit).
- **Object pooling**: Essential in managed languages. See Object Pooling section above.
- **GC tuning**: Unity: incremental GC (spread collection over frames), disable auto-GC and manually trigger during load screens.

### ECS (Entity Component System)

Not just an architecture pattern -- a performance architecture:
- **Entities**: Just an ID (integer). No data, no behavior.
- **Components**: Pure data structs. `Position { x, y }`, `Velocity { dx, dy }`, `Health { current, max }`.
- **Systems**: Logic that operates on entities with specific component combinations. `MovementSystem` processes all entities with `Position` + `Velocity`.
- **Performance benefit**: Components of the same type stored in contiguous arrays. Systems iterate linearly over data. Cache-friendly. Trivially parallelizable across systems that don't share mutable component types.
- **Implementations**: Unity DOTS/ECS (C#, Burst compiler + Jobs), Bevy ECS (Rust, excellent), EnTT (C++, header-only, fast), flecs (C/C++, used by Unreal + others), Arch (C#, used with Godot), specs (Rust).
- **When to use**: Performance-critical systems with many entities (thousands+). Not necessary for every game -- traditional OOP is fine for small entity counts. ECS adds complexity.

---

## Architecture Decision Points

### 1. Engine vs Custom

| Factor | Commercial Engine | Custom Engine |
|--------|------------------|---------------|
| **Time to playable** | Days-weeks | Months-years |
| **Control** | Limited by engine design | Total |
| **Performance ceiling** | Engine overhead | Optimize everything |
| **Learning curve** | Engine-specific, transferable | Deep systems knowledge |
| **Team size** | 1-100+ | Need engine programmers |
| **Cost** | Free-to-revenue-share (Unity/Godot/Unreal) | Developer time |
| **Best for** | Most games, especially first projects | Specific needs, learning, AAA-custom |

**Decision heuristic**: Use an engine unless you have a specific technical requirement the engine can't meet AND the engineering resources to build an alternative. For a first game: always use an engine.

### 2. ECS vs Traditional OOP

| Factor | ECS | OOP (Component-based) |
|--------|-----|----------------------|
| **Entity count** | 10,000+ efficiently | Hundreds comfortably |
| **Cache performance** | Excellent (SoA, linear iteration) | Poor (scattered heap allocations) |
| **Flexibility** | Add/remove components at runtime | Inheritance hierarchies are rigid |
| **Debugging** | Harder (data spread across arrays) | Easier (object has all its data) |
| **Prototyping speed** | Slower setup | Faster, more intuitive |
| **Parallelism** | Natural (system-level) | Manual thread management |

**Decision heuristic**: Use ECS when entity count or iteration performance matters. Use traditional component-based OOP for prototypes, small games, and when the team isn't experienced with ECS.

### 3. Scripting Language Choice

| Factor | C++ | C# | Rust | GDScript | Lua |
|--------|-----|-----|------|----------|-----|
| **Performance** | Highest | High (JIT/Burst) | Highest | Low | Low |
| **Safety** | Manual memory | GC | Borrow checker | GC | GC |
| **Iteration speed** | Slow (compile) | Fast (hot reload) | Moderate | Fastest (live edit) | Fast (hot reload) |
| **Ecosystem** | Massive | Large (Unity) | Growing fast | Godot-only | Embedded everywhere |
| **Best for** | Engine, perf-critical | Unity, game logic | Custom engine, WASM | Godot | Mod support, config |

### 4. Networking Model

| Factor | Client-Server Authoritative | Deterministic Lockstep | Rollback |
|--------|---------------------------|----------------------|----------|
| **Cheat resistance** | High | High (verifiable) | Moderate |
| **Bandwidth** | High (full state) | Low (inputs only) | Low-moderate |
| **Latency feel** | Moderate (prediction helps) | Bad (waits for all) | Best |
| **Player count** | 2-100+ | 2-8 | 2-4 |
| **Complexity** | Moderate | Low (but determinism is HARD) | High |
| **Best for** | FPS, MMO, most games | RTS, turn-based | Fighting, fast-paced 1v1 |

### 5. 2D Renderer Architecture

| Factor | Sprite Batching | Tilemap Chunks | GPU Instancing |
|--------|----------------|----------------|----------------|
| **Setup complexity** | Low | Moderate | Moderate |
| **Draw calls** | 1 per texture atlas | 1 per visible chunk | 1 per unique mesh |
| **Dynamic objects** | Excellent | Poor (static tiles) | Excellent |
| **Overdraw** | Can be high | Low (opaque tiles) | Low |
| **Best for** | Sprites, UI, particles | Terrain, backgrounds | Repeated objects (forest, crowd) |

### 6. Physics Timestep

| Approach | Fixed | Variable | Fixed with Interpolation |
|----------|-------|----------|------------------------|
| **Determinism** | Yes | No | Yes |
| **Stability** | High | Low (can explode) | High |
| **Visual smoothness** | Stutters if framerate != physics rate | Smooth | Smooth |
| **Complexity** | Simple | Simple | Moderate |
| **Recommendation** | Debug/lockstep only | Never for physics | **Always use this** |

### 7. Asset Loading Strategy

| Strategy | Eager (Load All) | Lazy (On-Demand) | Streaming |
|----------|-----------------|------------------|-----------|
| **Load time** | Long initial | Fast initial | Minimal |
| **Runtime hitches** | None | Stalls on first use | Smooth if prefetched |
| **Memory** | High (everything loaded) | Moderate | Optimal |
| **Complexity** | Trivial | Low | High |
| **Best for** | Small games, levels | Medium games | Open worlds, large games |

### 8. Rendering API

| API | Platform | Complexity | Performance | Maturity |
|-----|----------|-----------|-------------|----------|
| **OpenGL 4.x** | Cross-platform (not Apple) | Moderate | Good | Mature, legacy |
| **Vulkan** | Cross-platform (not Apple natively) | Very High | Highest | Modern |
| **DirectX 12** | Windows/Xbox | Very High | Highest | Modern |
| **Metal** | Apple only | High | Highest (Apple) | Modern |
| **WebGPU** | Browsers + native (wgpu) | Moderate | Good | Emerging |
| **OpenGL ES 3.x** | Mobile, web (WebGL2) | Moderate | Good | Mature |

**For custom engines**: Use an abstraction layer. bgfx (C++, multi-backend), wgpu (Rust, WebGPU spec on all backends), SDL_GPU (new in SDL3, multi-backend), sokol_gfx (C, single-header, multi-backend).

**Recommendation**: For new custom engines targeting desktop + web: wgpu (Rust) or WebGPU (WGSL shaders). For C/C++: bgfx or sokol_gfx. Avoid raw Vulkan/DX12 unless you specifically need their features and have the engineering resources.

---

## Key Takeaways

1. **Fixed physics timestep with render interpolation is non-negotiable.** Variable timestep physics causes non-deterministic, unstable simulation. Accumulate frame time, step in fixed increments (1/60s), interpolate visual state between physics states. This is the single most common architecture mistake in beginner game projects.

2. **Spatial partitioning pays for itself immediately.** Whether it's a grid, quadtree, or BVH, moving from O(n^2) brute-force checks to spatial acceleration structures is often the single biggest performance win. Start with a simple grid for 2D or BVH for 3D -- optimize from there only when profiling demands it.

3. **Profile before optimizing, but design for performance from the start.** Object pooling, batch-friendly rendering (texture atlases, shared materials), and cache-friendly data layout (ECS or at minimum contiguous arrays for hot paths) should be architectural decisions, not afterthoughts. But never optimize code you haven't profiled -- intuition about bottlenecks is wrong more often than it's right.

4. **Networking architecture must be chosen early -- it cannot be retrofitted.** Client-server authoritative, deterministic lockstep, or rollback each impose fundamentally different constraints on game simulation, state management, and input handling. Choosing the wrong model and trying to switch later means rewriting the core game loop. Match the model to the game type: authoritative server for most multiplayer, rollback for fighting/fast-paced 1v1, lockstep only if you can guarantee determinism.

5. **Use middleware for audio, don't build it.** FMOD Studio (free for indie) provides event-driven audio, adaptive music, spatial audio, and mixing tools that would take months to replicate. Audio is the most underinvested system in indie games -- middleware closes the gap with minimal integration effort. The ROI is among the highest of any middleware decision.

---

## References

### Books
- **"Game Programming Patterns"** by Robert Nystrom -- free online (gameprogrammingpatterns.com). Essential reading for game architecture (object pool, component, observer, state, command patterns).
- **"Real-Time Rendering"** (4th ed) by Akenine-Moller et al -- the definitive rendering reference.
- **"Game Engine Architecture"** (3rd ed) by Jason Gregory -- comprehensive engine design from Naughty Dog's lead.
- **"Physically Based Rendering"** (4th ed) by Pharr, Jakob, Humphreys -- free online (pbr-book.org). Deep rendering math.
- **"Hands-on Rust"** by Herbert Wolverson -- roguelike development with bracket-lib.
- **"Procedural Content Generation in Games"** -- free online (pcgbook.com).

### Websites & Blogs
- **Red Blob Games** (redblobgames.com) -- Amit Patel. Best interactive tutorials for game algorithms.
- **Gaffer on Games** (gafferongames.com) -- Glenn Fiedler. Definitive articles on game networking, physics timestep ("Fix Your Timestep!"), client-server architecture.
- **The Book of Shaders** (thebookofshaders.com) -- interactive GLSL shader tutorial.
- **Catlike Coding** (catlikecoding.com) -- excellent Unity tutorials, goes deep on rendering, math, procedural generation.
- **Alan Zucconi** (alanzucconi.com) -- shader tutorials, procedural generation, game math.
- **Inigo Quilez** (iquilezles.org) -- SDF functions, noise, procedural art. Mathematical beauty in code.

### Libraries & Tools (Quick Reference)

| Category | Recommended | Alternatives |
|----------|-------------|-------------|
| **Noise** | FastNoiseLite | libnoise, noise-rs |
| **Physics 2D** | Box2D v3, Rapier | Chipmunk2D, Matter.js |
| **Physics 3D** | Jolt, Rapier | Bullet, PhysX |
| **Audio middleware** | FMOD Studio | Wwise, SoLoud |
| **2D animation** | Spine | DragonBones, COA Tools |
| **Tile editor** | LDtk | Tiled, Ogmo |
| **Pixel art** | Aseprite | LibreSprite, Piskel |
| **3D modeling** | Blender | Maya, ZBrush |
| **Profiler** | Tracy | RenderDoc (GPU), Optick |
| **GPU abstraction** | wgpu, bgfx | sokol_gfx, SDL_GPU |
| **ECS** | Bevy ECS, flecs, EnTT | specs, Unity DOTS |
| **Networking** | ENet, Steam Networking | yojimbo, laminar |
| **Rollback** | GGPO | custom |
| **Proc-gen (WFC)** | mxgmn/WaveFunctionCollapse | wfc-rs, fast-wfc |
| **CI** | GitHub Actions | GitLab CI, Jenkins |
| **Asset VCS** | Git LFS | Perforce, Plastic SCM |

### Community Resources
- **GDC Vault** (gdcvault.com) -- Thousands of professional game dev talks. Many free.
- **Handmade Hero** (handmadehero.org) -- Casey Muratori. Building a game from scratch in C. Deep systems understanding.
- **TheCherno** (YouTube) -- Game engine development series (Hazel engine). C++ / OpenGL / Vulkan.
- **Sebastian Lague** (YouTube) -- Procedural generation, ray marching, hydraulic erosion. Beautiful visualizations.
- **Freya Holmer** (YouTube/acegikmo.com) -- Math for game devs, shader tutorials, bezier curves. Exceptional visual explanations.
- **Roguelike Dev subreddit** (r/roguelikedev) -- Active community, annual tutorial event, proc-gen discussion.

---

*This document covers the major technical systems in game development. Each section could be expanded into its own deep-dive -- the rendering and networking sections in particular have extensive academic and industry literature behind them. For implementation, start with the recommended libraries/tools and the referenced learning resources.*
