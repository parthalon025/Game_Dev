# Game Dev Research: Engine & Framework Comparison

**Agent:** game-engines-research
**Date:** 2026-03-21
**Scope:** Full comparison of game engines and frameworks across three tiers
**Confidence:** High (well-established ecosystem, extensive public documentation and source analysis)
**Cynefin Domain:** Complicated (multiple valid choices, decision depends on context)

---

## BLUF

**Godot 4.x is the best default choice for solo/indie developers** starting in 2026. It is MIT-licensed, has excellent 2D support, rapidly improving 3D capabilities, a lightweight editor, and zero revenue-based licensing. Unity remains the pragmatic choice for mobile-first and asset-heavy projects despite its 2023 pricing controversy fallout. Unreal Engine 5 is the clear winner for AAA-quality 3D but carries a steep learning curve and heavy hardware requirements. For developers wanting framework-level control, Bevy (Rust) and Raylib (C) stand out in their respective niches.

The decision hinges on three factors: **(1) target platform**, **(2) 2D vs 3D emphasis**, and **(3) whether you want an engine or a framework** (i.e., how much do you want the engine to own vs. how much do you want to build yourself).

---

## Table of Contents

1. [Methodology](#methodology)
2. [Tier 1 -- Full Engines](#tier-1----full-engines)
   - [Godot 4.x](#godot-4x)
   - [Unity](#unity)
   - [Unreal Engine 5](#unreal-engine-5)
3. [Tier 2 -- Lightweight / Specialized Engines](#tier-2----lightweight--specialized-engines)
   - [Bevy](#bevy-rust-ecs-native)
   - [Defold](#defold)
   - [GameMaker](#gamemaker)
   - [RPG Maker](#rpg-maker)
   - [Construct](#construct)
   - [Stride](#stride)
   - [Flax Engine](#flax-engine)
4. [Tier 3 -- Frameworks & Libraries](#tier-3----frameworks--libraries)
   - [Web-Based](#web-based): Phaser, PixiJS, Three.js, Babylon.js, PlayCanvas
   - [Python](#python): Pygame / Pygame-ce, Arcade, Ursina
   - [Lua](#lua): Love2D
   - [C / C++](#c--c): Raylib, SDL2, SFML, Allegro
   - [C#](#c-sharp): MonoGame / FNA
   - [Rust](#rust): macroquad, ggez, Fyrox
5. [Decision Matrix](#decision-matrix)
6. [Scenario-Based Recommendations](#scenario-based-recommendations)
7. [Performance Benchmarks (Relative)](#performance-benchmarks-relative)
8. [Ecosystem & Tooling Comparison](#ecosystem--tooling-comparison)
9. [Licensing Deep Dive](#licensing-deep-dive)
10. [Learning Curve Analysis](#learning-curve-analysis)
11. [Recommendation](#recommendation)
12. [Key Takeaways](#key-takeaways)
13. [Appendix A: Glossary](#appendix-a-glossary)
14. [Appendix B: Sources & Further Reading](#appendix-b-sources--further-reading)

---

## Methodology

Engines and frameworks were evaluated across these dimensions:

| Dimension | Weight | Rationale |
|---|---|---|
| Language & Tooling | High | Determines developer velocity and hiring pool |
| 2D Capability | Medium | Many indie games are 2D-first |
| 3D Capability | Medium | Required for certain genres |
| Performance | Medium | Matters for target platform constraints |
| Export Targets | High | Reach determines commercial viability |
| Community & Ecosystem | High | Tutorials, plugins, forums, Discord activity |
| Licensing & Cost | High | Revenue impact, freedom to fork |
| Solo Dev Fit | High | Most indie devs are solo or tiny teams |
| Learning Curve | Medium | Time-to-first-game matters for motivation |
| Long-term Viability | Medium | Will this engine exist in 5 years? |

Scoring: 1-5 scale where 1 = poor/high barrier, 5 = excellent/low barrier. Scores reflect the engine's fitness for indie/solo development specifically, not AAA studio use.

---

## Tier 1 -- Full Engines

These are complete, integrated development environments with editors, asset pipelines, physics, audio, animation, UI systems, and multi-platform export built in.

---

### Godot 4.x

**Version:** 4.4 stable / 4.6 beta (March 2026)
**Language:** GDScript (Python-like), C# (.NET 6+), GDExtension (C/C++/Rust via FFI)
**Architecture:** Scene tree, nodes, signals, resources
**License:** MIT (engine and editor, fully open source)
**Download size:** ~40 MB
**Repository:** github.com/godotengine/godot (~108K stars -- 76th most-starred repo on GitHub)

#### Architecture

Godot's architecture is built around **scenes and nodes**. Everything in Godot is a node -- sprites, cameras, physics bodies, UI elements. Nodes are composed into scenes (reusable prefabs), and scenes can be instanced inside other scenes, creating a tree structure. Communication between nodes uses **signals** (a type-safe observer pattern) or direct method calls via `get_node()`.

This is fundamentally different from Unity/Unreal's component-based architecture. In Godot, you don't attach behaviors to generic GameObjects -- you extend specialized node types (e.g., `CharacterBody2D`, `RigidBody3D`, `AnimationPlayer`). This means less boilerplate for common patterns but can feel constraining for unconventional designs.

**Key architectural features:**
- **Scene tree:** Hierarchical node graph. Every game is a tree of scenes.
- **Signals:** Decoupled event system. Nodes emit signals; other nodes connect to them.
- **Resources:** Data objects (textures, materials, scripts) that are reference-counted and cached.
- **Autoloads:** Singleton scenes/scripts that persist across scene changes (game state, audio managers).
- **Servers:** Low-level rendering, physics, and audio run on separate servers (threads), with the scene tree as a high-level API.

#### GDScript

GDScript is Godot's primary language -- dynamically typed (with optional static typing), Python-like, designed specifically for game development. Tight editor integration (autocomplete, documentation, debugging), runs on a custom VM, compiles to bytecode.

**Strengths:**
- Very fast iteration (no compilation step for small changes)
- First-class engine integration (node paths, signals, exports are language features)
- Easy to learn for Python developers
- Static typing optional but available (`var x: int = 5`) with performance benefits
- Built-in `@export` annotations for inspector variables
- `await` keyword for coroutines

**Weaknesses:**
- Not a general-purpose language (skills don't transfer outside Godot)
- Performance ceiling lower than C#/C++ for compute-heavy logic
- No package manager (addons exist via AssetLib)
- Refactoring tooling basic compared to C# IDEs

#### GDScript vs C# Performance

This is a common question. Real benchmarks tell a nuanced story:
- GDScript is dynamically typed/interpreted -- adequate for game logic, UI, scripting
- C# is **4-140x faster** on CPU-intensive loops (inventory benchmarks: C# 140x faster at 100 iterations)
- GDScript is ~**2x faster** than C# on simple per-node scripts due to lower marshalling overhead in Godot 4.x
- Can mix both languages in the same project; C++ via GDExtension for truly hot paths
- For 95% of indie game code, GDScript performance is not the bottleneck

#### C# Support

Godot 4.x uses .NET 6+ (not Mono like Godot 3). C# support is solid and improving:
- Full .NET ecosystem access (NuGet packages, LINQ, async/await)
- Near-parity with GDScript for engine API access
- Better performance than GDScript for CPU-bound logic
- Familiar for Unity refugees

**Caveats:** C# builds are a separate Godot download (.NET version). Web export with C# is experimental. Some engine features work differently in C#. GDScript still gets new features first.

#### 2D Engine

Godot's 2D is its strongest suit. Unlike Unity and Unreal, which bolt 2D onto a 3D engine, Godot has a **dedicated 2D rendering pipeline** with:
- True 2D coordinate system (no Z-fighting, no camera tricks)
- Pixel-perfect rendering with configurable stretch modes
- TileMap with autotiling, layers, physics integration, terrain sets
- Dedicated 2D physics engine (separate from 3D)
- 2D lights and shadows with normal maps
- Particle systems optimized for 2D
- AnimationPlayer with keyframe animation for any property
- Built-in 2D navigation meshes

This is genuinely best-in-class for 2D game development among full engines.

#### 3D Engine

Godot 4.x made a major leap in 3D with the Vulkan renderer:
- **Rendering:** Forward+ and mobile renderers. Clustered lighting. Vulkan backend (OpenGL compatibility mode for older hardware).
- **Global Illumination:** SDFGI (Signed Distance Field GI), VoxelGI, LightmapGI
- **Post-processing:** Glow, SSAO, SSR, SSIL, fog, volumetric fog, depth of field, motion blur
- **Materials:** PBR workflow, shader graph (VisualShader), custom GLSL-like shading language
- **Terrain:** No built-in terrain system (major gap -- use addons like Terrain3D)
- **Animation:** AnimationPlayer, AnimationTree with state machines, blend trees, IK
- **Physics:** Jolt Physics integration (replacing GodotPhysics for 3D in 4.4+)
- **4.6 additions:** AGX tone mapping, SSR overhaul, GDScript profiling, native IK

**Honest assessment:** Godot's 3D is good and improving rapidly, but it is not at Unity or Unreal's level for production 3D. Missing or immature areas: terrain (addon-dependent), large open worlds (LOD/streaming basic), advanced VFX (no visual effects graph), and AAA-grade character animation tools.

#### Export Targets

- Windows (x86_64, ARM64)
- macOS (Universal)
- Linux (x86_64, ARM64)
- Android
- iOS
- Web (HTML5/WebAssembly)
- Consoles: Via W4 Games middleware (paid, third-party). No direct export template due to NDA requirements.

#### Community & Ecosystem

- **Asset Library (AssetLib):** ~3,000+ addons. Smaller than Unity's Asset Store but growing. Quality varies.
- **Community:** Extremely active. Discord (~150K+), Reddit (r/godot ~350K+), forums, YouTube tutorials proliferating.
- **Tutorials:** GDQuest, Brackeys (returned for Godot), HeartBeast, KidsCanCode. Quality is high.
- **Commercial games:** Dome Keeper ($6.1M), Buckshot Roulette ($6.9M), Turing Complete ($2.1M, 96% positive), Brotato, Halls of Torment, Tiny Pasture ($740K first month), Windowkill, Cassette Beasts
- **Funding:** Godot Foundation (non-profit), significant growth post-Unity controversy
- **GitHub growth:** 108K stars as of March 2026, making it the 76th most-starred repo on GitHub

#### Pros

1. **MIT license** -- truly free, no royalties, no revenue caps, no runtime fees, irrevocable
2. **Best-in-class 2D** -- dedicated pipeline, not a 3D afterthought
3. **Lightweight** -- ~40 MB download, runs on modest hardware, fast startup
4. **Excellent iteration speed** -- hot reload, fast builds, editor is the engine
5. **Open source** -- read, modify, and fork the engine
6. **GDScript is approachable** -- low barrier to entry for beginners
7. **Integrated editor** -- animation, shader, tilemap, particle editors all built in
8. **No vendor lock-in** -- MIT means you can never be rug-pulled
9. **Proven revenue** -- shipped titles in the $2-7M range prove commercial viability
10. **Fastest-growing community** -- post-Unity controversy momentum is accelerating

#### Cons

1. **3D is still maturing** -- no terrain, LOD system basic, fewer 3D-specific tools
2. **Smaller asset ecosystem** -- fewer ready-made assets and plugins than Unity
3. **Console export requires third parties** -- W4 Games (paid)
4. **GDScript is Godot-only** -- skills don't transfer to other engines
5. **No visual scripting** (removed in 4.0)
6. **Fewer AAA success stories** -- harder to convince stakeholders/publishers
7. **Breaking changes** between major versions (3.x to 4.x was painful)
8. **C# web export is experimental** -- limits C# projects targeting browsers

#### Best For

- Solo/indie 2D games (top pick)
- Developers who value open source and freedom
- Prototyping and game jams
- Learning game development
- Small 3D projects (stylized, low-poly)
- Developers migrating from Unity post-pricing controversy

#### Not Ideal For

- AAA 3D projects requiring photorealistic rendering
- Projects needing extensive marketplace assets
- Teams requiring proven console deployment pipelines
- Projects where C# .NET web export is critical

---

### Unity

**Version:** Unity 6 (LTS, 2025+)
**Language:** C# (Mono / IL2CPP)
**Architecture:** GameObject/Component (classic), DOTS/ECS (newer)
**License:** Free (Personal) under $200K revenue; Plus ($399/yr per seat); Pro ($2,200/yr, 8% increase Jan 2025, 5% Jan 2026); Enterprise (required above $25M, 25% increase 2025)
**Company:** Unity Technologies (public, NYSE: U)

#### Architecture

Unity uses a **GameObject/Component** architecture. GameObjects are containers; Components give them behavior. A sprite is a GameObject with a SpriteRenderer component. A player character is a GameObject with Transform, Rigidbody, Collider, and custom script components.

**DOTS (Data-Oriented Technology Stack):** Unity's newer ECS architecture for performance. Entities replace GameObjects, Components are pure data structs, Systems contain logic. Massive performance gains for large entity counts but steep learning curve. Not the default workflow.

**Key architectural features:**
- **Prefabs:** Reusable GameObject templates with nested prefab support and variant overrides
- **ScriptableObjects:** Data containers that live as assets (game config, item databases)
- **Coroutines / async:** `IEnumerator` coroutines (legacy) and `async/await` (modern)
- **Event system:** UnityEvents (inspector-configurable), C# events/delegates
- **Package Manager:** NuGet-like system for Unity packages (official + community)

#### Language: C#

Unity's C# is mature and well-supported:
- Modern C# features (up to C# 9/10 depending on Unity version)
- Excellent IDE support (Rider, Visual Studio, VS Code)
- Strong type system, refactoring tools, static analysis
- IL2CPP ahead-of-time compilation for native performance
- Massive C# ecosystem (libraries, patterns, community knowledge)

This is Unity's strongest differentiator vs. Godot for experienced programmers. C# is a production-grade language with decades of tooling, and Unity developers' skills transfer to other C# domains.

#### 2D Engine

Unity's 2D is good but not purpose-built:
- **Tilemap:** Isometric, hexagonal, rectangular. Rule tiles for autotiling.
- **2D Physics:** Box2D-based (solid)
- **Sprite Shape:** Deformable 2D geometry
- **2D Lights:** Universal Render Pipeline (URP) 2D lighting system
- **2D Animation:** Sprite rigging with bones, IK
- **Pixel Perfect Camera:** Package for retro pixel art games

It works well but always feels like a layer on top of a 3D engine, because it is. Z-ordering and camera setup require more configuration than Godot's native 2D.

#### 3D Engine

Unity's 3D is excellent and battle-tested:
- **Render Pipelines:** URP (performance), HDRP (high fidelity), Built-in (legacy)
- **Lighting:** Real-time + baked. Light probes, reflection probes, enlighten GI
- **Shader Graph:** Node-based shader editor (powerful)
- **VFX Graph:** GPU-accelerated particle/effects system
- **Terrain:** Built-in terrain system with splatmaps, trees, grass, wind
- **Animation:** Mecanim (state machines, blend trees, IK, avatar masks)
- **ProBuilder:** In-editor 3D modeling for level design
- **Cinemachine:** Advanced camera system

HDRP can produce near-photorealistic results. URP is well-optimized for mobile and VR. The 3D tooling is mature and comprehensive.

#### Export Targets

Unity exports to essentially everything:
- Windows, macOS, Linux
- Android, iOS
- WebGL
- PlayStation 4/5, Xbox One/Series, Nintendo Switch
- Meta Quest, Apple Vision Pro, other XR platforms
- tvOS, embedded platforms

**Console export is a major advantage.** Unity provides official console export modules (requires platform holder developer agreements but no third-party porting).

#### The 2023 Pricing Controversy

In September 2023, Unity announced a "Runtime Fee" -- a per-install charge that would have affected games retroactively. The backlash was immediate and severe:
- Developers threatened to leave en masse
- Open letters from major studios
- Stock price dropped significantly
- CEO John Riccitiello resigned

Unity cancelled the Runtime Fee entirely and reverted to seat-based pricing. But the damage to trust was lasting. Many developers diversified to Godot or Unreal. Unity 6 attempted to rebuild trust with clearer pricing and no runtime fee for any tier.

**Current status (2026):** Unity remains widely used but trust is permanently dented. The precedent that "rules can change mid-project" lingers. Annual price increases (8% Pro in 2025, 5% in 2026, 25% Enterprise in 2025) reinforce the concern.

#### Community & Ecosystem

- **Asset Store:** Tens of thousands of assets, tools, plugins. This is Unity's killer feature for small teams. Complete game templates, AI systems, networking solutions, art packs.
- **Community:** Largest game dev community in the world. Forums, Stack Overflow, Reddit (r/Unity3D ~500K+), Discord, YouTube (Brackeys, Sebastian Lague, Code Monkey, thousands more).
- **Documentation:** Extensive official docs, scripting API reference, manual.
- **Commercial games:** Hollow Knight, Cuphead, Ori and the Blind Forest, Genshin Impact, Among Us, Cities: Skylines, Beat Saber, Escape from Tarkov.

#### Pros

1. **Massive asset store** -- buy solutions instead of building them
2. **Excellent 3D pipeline** -- URP/HDRP are production-proven
3. **C# language** -- industry-standard, great tooling, transferable skills
4. **Console export** -- official, first-party support for all major consoles
5. **Enormous community** -- answers exist for nearly every problem
6. **XR/VR leader** -- dominant in VR/AR development
7. **Mature 2D tools** -- not best-in-class but fully capable
8. **Visual scripting** -- Bolt (now built-in) for non-programmers
9. **DOTS/ECS** -- path to extreme performance when needed
10. **Industry recognition** -- resume value, studio adoption, largest job market

#### Cons

1. **Trust erosion** -- 2023 pricing controversy; annual price increases continue
2. **Revenue-based licensing** -- free tier has limits; costs scale with success
3. **Bloat** -- editor is heavy (~5-10 GB install), slow startup, large project sizes
4. **Complexity** -- multiple render pipelines, legacy systems, configuration overload
5. **2D is second-class** -- functional but not designed for 2D from the ground up
6. **Closed source** -- reference source available but not modifiable/redistributable
7. **Package instability** -- some packages remain "preview" for years
8. **Splash screen** -- required on free tier
9. **DOTS adoption pain** -- powerful but completely different programming model
10. **Havok Physics being removed** from Pro/Enterprise tiers (Unity 6.3)

#### Best For

- Mobile games (dominant market share)
- VR/AR applications
- 2D or 3D projects needing extensive ready-made assets
- Teams that need console export without third-party porting
- Developers with C# experience wanting largest community
- Projects where the Asset Store can accelerate development significantly

#### Not Ideal For

- Developers who refuse proprietary/revenue-linked licensing
- Ultra-lightweight 2D projects (Godot is leaner)
- Developers wanting to modify/fork the engine
- AAA photorealistic 3D (Unreal is stronger)

---

### Unreal Engine 5

**Version:** 5.5 (2025/2026)
**Language:** C++, Blueprints (visual scripting)
**Architecture:** Actor/Component with subsystems
**License:** Free until $1M gross; 5% royalty above (or 3.5% with Epic Games Store simultaneous launch); 0% on EGS-only sales
**Non-game commercial:** $1,850/seat/year (companies over $1M annual revenue)
**Company:** Epic Games (private)

#### Architecture

Unreal uses an **Actor/Component** model:
- **Actors:** Base class for anything placed in a level
- **Components:** Attached to Actors (SceneComponent for transform hierarchy, ActorComponent for logic-only)
- **GameMode / GameState / PlayerState / PlayerController:** Framework classes that structure multiplayer-ready game logic
- **Subsystems:** Singleton-like systems scoped to engine, editor, game instance, world, or player
- **Gameplay Ability System (GAS):** Built-in RPG-style ability/effect framework

The architecture is opinionated and deep. Unreal provides entire gameplay frameworks (not just rendering) -- accelerates development for games that fit these patterns but constrains games that don't.

#### Language: C++ and Blueprints

**C++:**
- Full engine source access (Epic's GitHub, requires account linking)
- Unreal's C++ uses macros extensively (`UCLASS`, `UPROPERTY`, `UFUNCTION`) for reflection/serialization
- Not standard C++ -- learning "Unreal C++" is its own skill
- Compilation is slow (minutes for non-trivial changes)
- Maximum performance and control

**Blueprints:**
- Node-based visual scripting
- Surprisingly powerful -- many shipped games are Blueprint-heavy or Blueprint-only
- Full access to engine APIs
- Easy prototyping, then optimize hot paths to C++
- Can become "spaghetti" in complex systems without discipline

Most projects use both: Blueprints for gameplay logic and iteration, C++ for performance-critical systems.

#### 3D Engine (Industry-Leading)

UE5 introduced technologies that pushed real-time 3D forward significantly:

- **Nanite:** Virtualized geometry. Import film-quality meshes (millions of polygons) directly -- the engine handles LOD automatically. Eliminates traditional LOD workflow for static meshes.
- **Lumen:** Fully dynamic global illumination and reflections. No more baking lightmaps for many use cases. Hardware and software ray tracing paths.
- **MetaHuman:** Photorealistic digital human creation framework.
- **World Partition:** Automatic streaming for open worlds. No more manual level streaming.
- **PCG (Procedural Content Generation):** Node-based framework for procedural world building.
- **Chaos Physics:** Destruction, cloth, fluids, vehicles.
- **Niagara:** GPU particle/VFX system (extremely powerful).
- **Materials:** PBR, node-based material editor, material instances, material functions.
- **Quixel Megascans:** Free photoscanned assets for all UE users.

**No other engine matches UE5's 3D rendering quality at the indie price point (free until $1M).** Over half of Summer Game Fest 2025 small-team games used UE5 -- Nanite+Lumen have genuinely democratized AAA visuals.

#### 2D Engine

Effectively nonexistent. Paper2D is deprecated and unsupported. You *can* make 2D games using 3D sprites/cameras, but this is working against the engine, not with it. **Do not choose Unreal for 2D games.**

#### Export Targets

- Windows, macOS, Linux
- PlayStation 4/5, Xbox One/Series, Nintendo Switch
- Android, iOS
- Meta Quest, Apple Vision Pro, other XR
- Web: **Not supported** (no HTML5/WebAssembly export -- notable gap)

#### Community & Ecosystem

- **Marketplace:** Substantial (thousands of assets). Smaller than Unity's but high average quality. Epic frequently gives away packs.
- **Community:** Large. Forums, Discord, Reddit (r/unrealengine ~400K+). More professional/studio-oriented than Godot's indie community.
- **Learning:** Extensive official docs and learning portal. Many YouTube channels. Steeper curve means fewer beginner tutorials.
- **Commercial games:** Fortnite, Final Fantasy VII Remake, Hellblade II, Rocket League, Hogwarts Legacy, Black Myth: Wukong, Clair Obscur: Expedition 33 (2025 GOTY, small team), Manor Lords, Palworld, S.T.A.L.K.E.R. 2

#### Pros

1. **Industry-leading 3D** -- Nanite, Lumen, MetaHuman are generational advances
2. **Free until $1M** -- accessible for indies despite being AAA-grade
3. **Blueprints** -- powerful visual scripting lowers the coding barrier
4. **Full source access** -- read and modify engine C++ source
5. **Console export** -- first-class support for all major platforms
6. **Built-in gameplay frameworks** -- GAS, networking, AI behavior trees
7. **Niagara VFX** -- best-in-class particle/effects system
8. **World Partition** -- open world streaming built in
9. **Film/viz crossover** -- used in virtual production, archviz, simulation
10. **Epic's investment** -- billions in R&D funded by Fortnite revenue

#### Cons

1. **Steep learning curve** -- months to become productive; "Unreal C++" is its own dialect
2. **Heavy** -- 50+ GB install, long compile times, needs powerful hardware
3. **No 2D support** -- Paper2D is dead, no replacement planned
4. **5% royalty** -- bites at scale (though $1M threshold is generous)
5. **C++ compilation** -- slow iteration compared to GDScript/C# hot reload
6. **Overkill for simple games** -- bringing a tank to a knife fight
7. **Blueprint spaghetti** -- visual scripting can become unmaintainable at scale
8. **No web export** -- can't target browsers
9. **Vendor dependency** -- Epic controls the engine (source access mitigates but doesn't eliminate)
10. **Performance floor** -- even empty UE5 projects have significant overhead

#### Best For

- AAA-quality 3D games (nothing else competes)
- Open world games (World Partition)
- Photorealistic rendering needs
- Architectural visualization, film/virtual production
- VR experiences requiring high visual fidelity
- Teams with C++ expertise

#### Not Ideal For

- 2D games (any kind)
- Solo developers without C++ background
- Web-targeted games
- Simple/casual games (massive overhead for minimal benefit)
- Developers on older/modest hardware

---

## Tier 2 -- Lightweight / Specialized Engines

These are complete engines with editors but more focused in scope than Tier 1. They excel in specific niches.

---

### Bevy (Rust, ECS-Native)

**Version:** 0.18 (Feb 2026, pre-1.0, rapidly evolving)
**Language:** Rust
**Architecture:** ECS (Entity Component System) -- core design, not optional
**License:** MIT / Apache 2.0 (dual-licensed)
**Repository:** github.com/bevyengine/bevy (~44K stars)

#### Overview

Bevy is a data-driven game engine built in Rust from the ground up using ECS architecture. It is not a traditional engine with a GUI editor -- it's a code-first framework that happens to be powerful enough to be called an engine.

**Key features:**
- **Pure ECS:** Entities are IDs, Components are data, Systems are functions. Everything is ECS.
- **Hot reloading:** Asset hot reload (scenes, textures, etc.)
- **Renderer:** wgpu-based (Vulkan/Metal/DX12/WebGPU), PBR, clustered forward rendering
- **2D and 3D:** Both supported, neither an afterthought
- **Parallelism:** Automatic system scheduling -- systems run in parallel when they don't conflict
- **Plugin architecture:** Everything is a plugin, including engine internals

#### Pros

1. Rust's safety guarantees (no null pointers, no data races, memory safety at compile time)
2. Excellent performance (Rust + ECS = very fast, with automatic parallelism)
3. Modern, clean API design
4. Dual MIT/Apache license
5. Active and enthusiastic community (44K stars)
6. wgpu backend means WebGPU/WASM support

#### Cons

1. **Pre-1.0** -- breaking API changes ~every 3 months. Migration guides provided but not always smooth
2. **No visual editor** (in development but not shipped)
3. **Rust learning curve** -- borrow checker, lifetimes, trait system
4. **Small ecosystem** -- fewer plugins/assets than mature engines
5. **ECS-everywhere** -- forces architectural decisions that may not fit all game types
6. **Compile times** -- Rust compilation is slow (mitigated by incremental builds)
7. **Documentation gaps** -- improving but uneven

#### Best For

- Rust developers who want a modern game engine
- Performance-critical games with many entities (simulation, RTS)
- ECS purists comfortable with instability
- People contributing to an open-source engine

#### Not Ideal For

- Beginners (Rust + ECS + no editor = steep cliff)
- Anyone who needs a visual editor today
- Projects needing a stable, non-breaking API for multi-year development
- Quick prototyping / game jams (compile times, setup overhead)

---

### Defold

**Version:** 1.9.x
**Language:** Lua (with native extensions in C/C++/Objective-C/Java)
**Architecture:** Game objects with components, message passing
**License:** Source-available, completely free (no royalties ever)
**Backed by:** Defold Foundation (non-profit, originally King/Activision)

#### Overview

Defold is a lightweight, cross-platform engine designed primarily for **mobile and web games**. Originally created by King (Candy Crush) for internal use, then open-sourced.

**Key features:**
- Extremely small build sizes (often <2-5 MB for mobile)
- Deterministic builds (binary identical across machines)
- Built-in support for in-app purchases, push notifications, ads
- Message-passing architecture (game objects communicate via messages)
- Asset hot reload over WiFi to mobile devices
- Fast compilation (2-5 seconds)
- Console export support

#### Pros

1. Tiny build sizes (critical for mobile)
2. Lua is simple and fast to iterate with
3. Excellent mobile performance
4. Built-in monetization/ad SDKs
5. Free, no royalties, source-available
6. Deterministic builds are unique and valuable
7. HTML5 export is very good

#### Cons

1. Lua is niche (limited transferability)
2. 3D support is minimal (exists but not the focus)
3. Smaller community than Godot/Unity
4. Message-passing architecture can be verbose
5. Editor is functional but basic
6. Less well-known (harder to find tutorials)

#### Best For

- Mobile-first 2D games where binary size matters
- Web games requiring small download sizes
- Developers familiar with Lua
- Games needing quick mobile deployment with monetization

---

### GameMaker

**Version:** 2024.x (now simply "GameMaker")
**Language:** GML (GameMaker Language, C/JS-like) + GML Visual (drag-and-drop)
**License:** Free (non-commercial, no watermark); $99.99 one-time commercial; Enterprise for console
**Company:** Opera (acquired YoYo Games)

#### Overview

GameMaker is one of the oldest and most established 2D game engines, with roots going back to 1999. Laser-focused on 2D game development with an enormous track record.

**Key features:**
- Dedicated 2D engine (no 3D pretense, though basic 3D is possible)
- Drag-and-drop visual programming (GML Visual)
- GML scripting language (C-like syntax, easy to learn)
- GML can be source-compiled to C++ via LLVM
- Sprite editor, room editor, tile editor built in
- Sequences (timeline-based animation system)

#### Pros

1. **Proven for 2D:** Undertale, Hyper Light Drifter, Hotline Miami, Katana ZERO, Nuclear Throne
2. Very beginner-friendly with GML Visual
3. Fast iteration speed
4. Good documentation and large tutorial library
5. Console export available (Enterprise tier)
6. Lightweight and fast
7. One-time commercial license ($99.99) -- no subscription required

#### Cons

1. GML is proprietary and non-transferable
2. 3D is extremely limited
3. Not open source
4. Opera's ownership raises long-term governance questions
5. IDE can feel dated
6. Less suitable for large/complex projects

#### Best For

- Beginners learning 2D game development
- Solo devs making action games, platformers, top-down shooters
- Game jams (fast prototyping)
- Developers who want proven 2D tooling without learning a general-purpose language

---

### RPG Maker

**Version:** RPG Maker Unite (Unity-based), RPG Maker MZ (standalone, JS-based)
**Language:** Built-in event system (low/no-code), JavaScript plugins (MZ/MV)
**License:** One-time purchase ($70-80 for MZ)
**Company:** Gotcha Gotcha Games / Kadokawa

#### Overview

RPG Maker is a specialized engine for creating JRPGs and story-driven RPGs. Provides a complete framework for menus, battle systems, dialogue, inventory, and tile-based maps out of the box.

**Key features:**
- Complete RPG framework (battle systems, menus, inventory, dialogue, shops, quests)
- Tile-based map editor (MZ: 4 map layers)
- Event system for scripting without code
- Plugin architecture (community plugins are extensive)
- Built-in database for items, skills, enemies, classes
- RTP (Run-Time Package) provides default art assets
- **MZ:** Effekseer particles, autosave, PC only
- **UNITE:** Modern UI, Full HD, console export via Unity (troubled launch)
- **MV:** Mature plugin ecosystem, multiplatform

#### Pros

1. Make an RPG with zero programming knowledge
2. Massive plugin ecosystem (especially MZ/MV)
3. One-time purchase, no recurring costs
4. Perfect for narrative-driven games
5. Active community with decades of knowledge

#### Cons

1. Only suitable for RPGs (extremely narrow scope)
2. Games look similar without custom art
3. Performance limitations for large projects
4. JavaScript engine (MZ) is not high-performance
5. UNITE had a troubled launch
6. Stigma in some gaming communities ("RPG Maker game")
7. Plugin ecosystem fragmented across versions

#### Best For

- Making JRPGs or story-driven RPGs specifically
- Non-programmers who want to make RPGs
- Solo developers focused on narrative over mechanics

---

### Construct

**Version:** Construct 3
**Language:** Event sheets (visual), optional JavaScript
**Architecture:** Browser-based editor, HTML5 runtime
**License:** Free (limited), Personal ($7.49/mo), Business ($42.49/mo)
**Company:** Scirra Ltd.

#### Overview

Construct is a browser-based 2D game engine that runs entirely in the browser. Its primary interface is the "event sheet" -- a visual scripting system that reads like pseudocode.

**Key features:**
- Entire editor runs in a web browser (no install needed)
- Event sheets for visual logic (condition/action pairs)
- JavaScript SDK for custom plugins and advanced logic
- Instant preview (play-test in browser immediately)
- Timeline animation system
- Built-in image editor, physics, pathfinding, tilemap, particles, networking
- Exports to web, mobile, desktop

#### Pros

1. Zero install -- works in any browser
2. Event sheets are extremely beginner-friendly
3. Fastest time-to-first-game of any engine
4. Excellent for web games (HTML5-native)
5. Good mobile export via Cordova/WebView
6. Active marketplace for plugins and assets

#### Cons

1. 2D only (no 3D at all)
2. Subscription pricing (no perpetual license option)
3. Performance ceiling for complex games
4. Limited without JavaScript for advanced features
5. Browser-based editor requires internet connection
6. Less suitable for large-scale projects

#### Best For

- Complete beginners and educators
- Web-targeted 2D games
- Rapid prototyping
- Students and classrooms
- Zero-code preferred

---

### Stride

**Version:** 4.2.x
**Language:** C#
**Architecture:** Entity-Component, scene editor
**License:** MIT (fully open source)
**Repository:** github.com/stride3d/stride

#### Overview

Stride (formerly Xenko) is an open-source C# game engine originally by Silicon Studio. Offers a full editor similar to Unity's, PBR rendering, and a VFX system.

**Pros:** MIT license, C# (Unity-familiar), full editor, PBR rendering, open source
**Cons:** Very small community, limited documentation, uncertain long-term maintenance, Windows-only editor
**Best For:** C# developers wanting an open-source Unity alternative with an editor; hobbyists exploring engine development

---

### Flax Engine

**Version:** 1.9.x
**Language:** C#, C++
**Architecture:** Actor/Component (Unity-like)
**License:** Free under $250K revenue, then 4% royalty
**Repository:** github.com/FlaxEngine/FlaxEngine

#### Overview

Flax is a modern, high-performance game engine with a full visual editor. Positions itself as a Unity alternative with better performance and a more modern architecture.

**Pros:** High-performance Vulkan/DX12 renderer, C# and C++ support, full editor, Foliage/Terrain built-in, modern architecture
**Cons:** Small community, limited asset ecosystem, less documentation, revenue-based licensing
**Best For:** Developers wanting a modern Unity-like engine with C# and better raw performance

---

## Tier 3 -- Frameworks & Libraries

These are not engines -- they don't come with editors, asset pipelines, or integrated tooling. They provide rendering, input, audio, and sometimes physics while leaving project structure, tools, and workflow up to you.

**Trade-off:** More control and flexibility, but more work. You build your own editor (or don't), your own asset pipeline, your own scene management.

---

### Web-Based

#### Phaser 3 / Phaser 4

**Language:** JavaScript / TypeScript
**Rendering:** WebGL (Canvas fallback)
**License:** MIT
**Repository:** github.com/phaserjs/phaser (~37K stars)

Phaser is the most popular 2D game framework for the web. Batteries-included:
- Scenes, cameras, game objects
- Physics (Arcade, Matter.js, Impact)
- Tilemaps (Tiled editor import)
- Animation, tweens, particles
- Audio (Web Audio API)
- Input (keyboard, mouse, touch, gamepad)
- Bundle size ~1.2MB
- Phaser 4 in beta (TypeScript rewrite, WebGPU, smaller bundle)

**Pros:** Mature, well-documented, huge community, TypeScript support, MIT license, runs everywhere with a browser
**Cons:** 2D only, web only (Electron/Capacitor for desktop/mobile), performance ceiling in browser, Phaser 4 API uncertainty
**Best for:** Web-based 2D games, HTML5 game portals, educational games, rapid prototyping

#### PixiJS

**Language:** JavaScript / TypeScript
**License:** MIT
**Repository:** github.com/pixijs/pixijs (~44K stars)

PixiJS is a fast 2D rendering engine (not a game framework). Handles sprites, text, filters, rendering -- you provide game logic, physics, and everything else. ~450KB bundle (3x smaller than Phaser), ~2x faster for pure rendering.

**Pros:** Extremely fast WebGL rendering, excellent for custom 2D renderers, advanced WebGL filters/shaders
**Cons:** Not a game framework (no physics, audio, input abstraction), you build everything yourself
**Best for:** Maximum rendering performance, data visualization, interactive applications, custom game frameworks built on top

#### Three.js

**Language:** JavaScript / TypeScript
**License:** MIT
**Repository:** github.com/mrdoob/three.js (~104K stars)

The dominant 3D rendering library for the web. 2.7M NPM downloads/week (270x more than Babylon.js). Abstracts WebGL/WebGPU into a scene graph with cameras, lights, materials, geometries, and post-processing. WebGPU production-ready since r171 (Sept 2025).

**Pros:** Massive community, extensive examples, React integration (React Three Fiber / R3F), PBR, post-processing, VR/AR via WebXR
**Cons:** Not a game engine (no physics, ECS, asset pipeline -- use cannon-es/rapier), browser-limited, managing complexity at scale is on you
**Best for:** Web-based 3D experiences, product configurators, data visualization, WebXR, interactive websites

#### Babylon.js

**Language:** TypeScript / JavaScript
**License:** Apache 2.0
**Repository:** github.com/BabylonJS/Babylon.js (~23K stars)
**Backed by:** Microsoft

More batteries-included than Three.js as a game engine:
- Built-in physics (Havok integration)
- GUI system
- Node Material Editor (visual shader editor)
- Particle system, animation system
- Playground (web-based live coding environment)

**Pros:** More built-in than Three.js, Microsoft backing, Havok physics, TypeScript-first, excellent playground/docs
**Cons:** Smaller community than Three.js, browser-limited, less React ecosystem integration
**Best for:** Web 3D games and applications where you want more batteries than Three.js, enterprise web 3D

#### PlayCanvas

**Language:** JavaScript
**License:** MIT (engine), paid tiers for editor/hosting
**Repository:** github.com/playcanvas/engine (~10K stars)

Web-first 3D engine with a cloud-based visual editor. Used by Snapchat for AR Lenses.

**Pros:** Cloud editor (collaborative, browser-based), good mobile WebGL performance, lightweight, production-proven
**Cons:** Editor requires account/subscription, smaller community
**Best for:** Collaborative web 3D development, lightweight web 3D games

---

### Python

#### Pygame / Pygame-ce

**Language:** Python
**License:** LGPL (Pygame), Zlib/LGPL (Pygame-ce)
**Version:** pygame-ce 2.5.7 (March 2026)

pygame-ce (Community Edition) is the actively maintained fork. Wraps SDL2 in Python:
- Surface-based rendering (software and hardware accelerated)
- Sprite groups and collision detection
- Mixer for audio, font rendering
- Input handling (keyboard, mouse, joystick)

**Pros:** Python (accessible to beginners), great for learning, huge tutorial ecosystem, immediate visual feedback, no compilation
**Cons:** Python performance ceiling, no built-in physics engine, no scene management, no editor, 2D only, not suitable for commercial games at scale, distribution painful (PyInstaller/cx_Freeze), no WASM/mobile without significant effort
**Best for:** Learning programming through games, prototyping, game jams (Python devs), education

#### Arcade

**Language:** Python | **License:** MIT

Modern Python game library built on Pyglet (OpenGL). Cleaner API than Pygame, better defaults, active development, type hints.

**Pros:** Cleaner than Pygame, OpenGL-backed, better documentation
**Cons:** Smaller community, still Python performance limits

#### Ursina

**Language:** Python | **License:** MIT

Python game engine built on Panda3D. High-level API for both 2D and 3D.

**Pros:** Surprisingly capable 3D in Python, clean API, rapid prototyping
**Cons:** Performance limited by Python, small community, Panda3D dependency can be heavy

---

### Lua

#### Love2D (LOVE)

**Language:** Lua
**License:** Zlib
**Repository:** github.com/love2d/love (~5K stars)
**Platforms:** Windows, macOS, Linux, Android, iOS

Lightweight 2D game framework. Three callbacks -- `love.load()`, `love.update(dt)`, `love.draw()` -- and you're making a game. Minimal boilerplate, maximum clarity.

**Key features:**
- Built-in Box2D physics
- Simple clean API covering graphics, audio, input, networking
- LuaJIT performance (fast for a scripting language)

**Pros:** Dead simple API, fast (LuaJIT), tiny framework, great for learning, excellent for game jams, Lua is pleasant to write
**Cons:** 2D only, no editor, asset pipeline is manual, distributing games requires bundling Love runtime, Lua ecosystem is small
**Best for:** Small 2D games, prototyping, game jams, learning game dev with minimal ceremony

---

### C / C++

#### Raylib

**Language:** C (with 60+ language bindings: Python, Rust, Go, C#, Lua, Zig, etc.)
**License:** Zlib
**Repository:** github.com/raysan5/raylib (~24K stars)
**Platforms:** Desktop, Raspberry Pi, Android, HTML5

"Simple and easy-to-use library to enjoy videogames programming." Clean C API for 2D/3D rendering, audio, input, math. Designed to be learned from a cheatsheet + examples. No external dependencies.

**Pros:**
1. Incredibly clean API (one header, one lib)
2. 2D and 3D support
3. 60+ language bindings (write raylib games in nearly any language)
4. No dependencies beyond platform libs
5. Excellent for learning graphics programming
6. Active development and community
7. Works everywhere including Raspberry Pi

**Cons:**
1. Not a game engine -- no scene management, no editor, no asset pipeline
2. 3D is basic (limited lighting, no PBR in core)
3. No built-in physics
4. C API can be verbose for complex games

**Best for:** Learning graphics/game programming, small games in any language (via bindings), embedded/constrained platforms, maximum control with minimal framework

#### SDL2 (Simple DirectMedia Layer)

**Language:** C (with bindings for C++, Python, Rust, Go, C#, etc.)
**License:** Zlib
**Repository:** github.com/libsdl-org/SDL (~10K stars)
**Platforms:** All, including consoles

SDL2 is not a game engine -- it's a cross-platform abstraction layer for window management, 2D rendering, audio, input, timers, threading, networking, file I/O. It's the foundation many other engines/frameworks are built on (Pygame wraps SDL2). Supports DirectX (important for Xbox).

**Industry-proven:** Portal, Don't Starve, VVVVVV, Left 4 Dead 2.

**Companion libraries:** SDL_image, SDL_mixer, SDL_ttf, SDL_net

**Pros:** Battle-tested (Valve uses it), extremely portable, minimal overhead, industry standard
**Cons:** Very low-level (no rendering beyond 2D rects without OpenGL/Vulkan), requires significant code for anything game-like
**Best for:** Custom engine development, platform abstraction layer, console dev requiring DirectX, maximum control

**Note:** SDL3 is in development with GPU API (cross-platform GPU abstraction), improved audio, better defaults. Worth watching but SDL2 remains stable.

#### SFML (Simple and Fast Multimedia Library)

**Language:** C++ (with bindings for C, Python, Rust, Go, etc.)
**License:** Zlib
**Repository:** github.com/SFML/SFML (~10K stars)
**Platforms:** Windows, macOS, Linux (OpenGL only -- no DirectX = no Xbox)

C++'s answer to "higher-level than SDL2, lower-level than a game engine":
- 2D rendering (sprites, shapes, text, shaders)
- Audio (OpenAL, spatial)
- Networking (TCP/UDP sockets)
- Window management

**Pros:** Clean C++ API (object-oriented, RAII), higher-level than SDL2, built-in networking, good documentation
**Cons:** 2D only (no 3D), slower development pace, no mobile support (desktop only)
**Best for:** C++ developers making 2D desktop games wanting a cleaner API than SDL2

#### Allegro

**Language:** C | **License:** Zlib

One of the oldest game programming libraries (since 1990). Allegro 5 provides 2D rendering, audio, input, windowing.

**Pros:** Mature, stable, well-documented, lightweight
**Cons:** Small community (has declined over decades), 2D only, fewer resources than SDL2/Raylib

---

### C Sharp

#### MonoGame

**Language:** C# | **License:** MIT (code), MS-PL (content pipeline) | **Repository:** github.com/MonoGame/MonoGame (~12K stars)

Open-source implementation of Microsoft's XNA framework. Code-first C# game framework with no editor.

**Key features:**
- Content Pipeline (asset processing and optimization)
- SpriteBatch for 2D rendering
- 3D rendering via direct API access
- Audio, input abstraction, math library
- Console support (via community/commercial middleware)

**Commercial games:** Celeste, Stardew Valley, Axiom Verge, Streets of Rage 4, FEZ, Bastion, Owlboy, Rogue Legacy

**Pros:**
1. Proven track record -- Celeste and Stardew Valley are iconic
2. C# with full .NET ecosystem
3. MIT license
4. Very lightweight -- you build what you need

**Cons:**
1. No editor -- pure code, pure IDE
2. You build everything (scene management, ECS, etc.) yourself
3. Community is smaller than it once was (MonoGame v3.9 overdue)
4. Learning resources are aging

**Best for:** C# developers wanting full control, fans of XNA, projects inspired by Celeste/Stardew

#### FNA

FNA is a strict reimplementation of XNA 4.0 by Ethan "flibitijibibo" Lee. Preservation-focused (XNA 4.0 accuracy). Primarily desktop. Vulkan backend via FNA3D. More actively maintained than MonoGame. Used to port Celeste, Bastion, FEZ, Owlboy, Rogue Legacy, Axiom Verge.

**Pros:** More accurate XNA compatibility, active maintainer, Vulkan backend
**Cons:** XNA 4.0 API is frozen (no new features), smaller community, desktop-only focus

---

### Rust

#### macroquad

**Language:** Rust | **License:** MIT / Apache 2.0
**Inspired by:** Raylib

Simple, cross-platform Rust game library. Minimal dependencies. Avoids Rust complexity (no lifetimes/borrowing in game code). Desktop, WASM, mobile. Built-in UI, 2D rendering, sound. Fast compilation (16s clean on old hardware).

**Best for:** Rust dev wanting simple 2D without Bevy's complexity, prototyping, game jams

#### ggez

**Language:** Rust | **License:** MIT
**Inspired by:** Love2D

Rust game library focused on 2D with a clean, functional API.

**Pros:** Love2D-like simplicity in Rust
**Cons:** Slower development pace, smaller community, 2D only

#### Fyrox

**Language:** Rust | **License:** MIT
**Repository:** github.com/FyroxEngine/Fyrox

Full-featured 3D game engine in Rust with a visual editor (FyroxEd). Closest to "Godot in Rust":
- Visual editor, scene graph, PBR, physics (rapier), sound

**Pros:** Visual editor (unique among Rust engines), 3D capable
**Cons:** Smaller community than Bevy, Rust learning curve, less momentum

---

## Decision Matrix

Ratings: 1 = poor/limited, 5 = excellent/low barrier. Oriented toward solo/indie development.

### Tier 1 -- Full Engines

| Engine | Language | Learning Curve | 2D | 3D | Performance | Export Targets | Community | Asset Ecosystem | Cost | Solo Dev Fit |
|--------|----------|---------------|-----|-----|-------------|---------------|-----------|----------------|------|-------------|
| **Godot 4** | GDScript/C#/C++ | 4 | **5** | 3.5 | 3.5 | 4 | 4 | 2.5 | **5** (MIT) | **5** |
| **Unity** | C# | 3 | 3.5 | 4.5 | 4 | **5** | **5** | **5** | 3 | 4 |
| **Unreal 5** | C++/Blueprints | 1.5 | 1 | **5** | **5** | 4.5 | 4 | 3.5 | 4 | 2 |

### Tier 2 -- Lightweight / Specialized

| Engine | Language | Learning Curve | 2D | 3D | Performance | Export Targets | Community | Asset Ecosystem | Cost | Solo Dev Fit |
|--------|----------|---------------|-----|-----|-------------|---------------|-----------|----------------|------|-------------|
| **Bevy** | Rust | 2 | 3.5 | 3 | **5** | 3.5 | 3 | 2 | **5** (MIT) | 2.5 |
| **Defold** | Lua | 3.5 | 4 | 1.5 | 4 | 4.5 | 2.5 | 2 | **5** | 3.5 |
| **GameMaker** | GML | 4.5 | 4.5 | 1 | 3.5 | 3.5 | 3.5 | 3 | 4 | 4.5 |
| **RPG Maker** | JS/Events | **5** (RPGs) | 3 | 1 | 2 | 2.5 | 3.5 | 4 | 4 | 4 (RPGs) |
| **Construct** | Events/JS | **5** | 4 | 1 | 2.5 | 3 | 3 | 3 | 3 | 4 |
| **Stride** | C# | 2.5 | 2 | 3.5 | 4 | 2.5 | 1.5 | 1 | **5** (MIT) | 2 |
| **Flax** | C#/C++ | 3 | 2 | 4 | 4.5 | 3 | 2 | 1.5 | 3.5 | 3 |

### Tier 3 -- Frameworks & Libraries

| Framework | Language | Learning Curve | 2D | 3D | Performance | Export Targets | Community | Cost | Solo Dev Fit |
|-----------|----------|---------------|-----|-----|-------------|---------------|-----------|------|-------------|
| **Phaser 3** | JS/TS | 4 | 4.5 | 1 | 3 | 3 | 4 | **5** (MIT) | 4 |
| **PixiJS** | JS/TS | 3 | 4 | 1 | 4 | 3 | 3.5 | **5** (MIT) | 3 |
| **Three.js** | JS/TS | 3 | 1 | 4 | 3 | 3 | **5** | **5** (MIT) | 3 |
| **Babylon.js** | TS/JS | 3 | 1 | 4.5 | 3.5 | 3 | 3.5 | **5** (Apache) | 3 |
| **Pygame-ce** | Python | 4 | 3 | 1 | 2 | 2 | 4 | **5** (LGPL) | 3 |
| **Love2D** | Lua | 4.5 | 4 | 1 | 3.5 | 3 | 3 | **5** (Zlib) | 4 |
| **Raylib** | C (+60 binds) | 3.5 | 3.5 | 2.5 | 4.5 | 4.5 | 3.5 | **5** (Zlib) | 3.5 |
| **SDL2** | C | 2 | 2 | 1 | **5** | **5** | 4 | **5** (Zlib) | 2 |
| **SFML** | C++ | 3 | 3.5 | 1 | 4 | 2.5 | 3 | **5** (Zlib) | 3 |
| **MonoGame** | C# | 2.5 | 3.5 | 3 | 4 | 4 | 3 | **5** (MIT) | 3 |
| **macroquad** | Rust | 3 | 3.5 | 1.5 | 4.5 | 3.5 | 2 | **5** (MIT) | 3 |

---

## Scenario-Based Recommendations

### Scenario 1: "I want to make a 2D pixel art platformer"

| Priority | Recommendation | Rationale |
|----------|---------------|-----------|
| 1st | **Godot 4** | Best-in-class 2D, free, lightweight, excellent tilemap/animation |
| 2nd | GameMaker | Proven for this exact genre (Undertale, Katana ZERO, Hyper Light Drifter) |
| 3rd | Love2D | Minimal framework + Lua simplicity |

### Scenario 2: "I want to make a 3D open world RPG"

| Priority | Recommendation | Rationale |
|----------|---------------|-----------|
| 1st | **Unreal Engine 5** | Nanite, Lumen, World Partition built for this |
| 2nd | Unity (HDRP) | If you prefer C# and the Asset Store |
| 3rd | Godot 4 | Only for stylized/low-poly -- not competitive for realistic open worlds yet |

### Scenario 3: "I want to make a web browser game"

| Priority | Recommendation | Rationale |
|----------|---------------|-----------|
| 1st (2D) | **Phaser 3** | Most complete web 2D framework, huge community |
| 1st (3D) | **Three.js** or **Babylon.js** | Three.js for flexibility, Babylon.js for batteries-included |
| 2nd | Godot 4 (Web export) | Works but larger binary size than native web frameworks |
| 3rd | Construct | Visual scripting preferred |

### Scenario 4: "I want to learn game development as a beginner"

| Priority | Recommendation | Rationale |
|----------|---------------|-----------|
| 1st | **Godot 4** | Free, lightweight, GDScript approachable, great tutorials |
| 2nd | Pygame-ce | Already know Python and want to learn from scratch |
| 3rd | GameMaker | GML Visual (drag-and-drop) is lowest barrier to entry |
| 4th | Construct | Zero install, event sheets extremely intuitive |

### Scenario 5: "I want to make a mobile game for iOS and Android"

| Priority | Recommendation | Rationale |
|----------|---------------|-----------|
| 1st | **Unity** | Dominant mobile market share, best mobile tooling, Asset Store SDKs |
| 2nd | Defold | Tiny build sizes, built-in monetization SDKs |
| 3rd | Godot 4 | Good mobile export, less mature mobile tooling |

### Scenario 6: "I want maximum performance (simulation, many entities)"

| Priority | Recommendation | Rationale |
|----------|---------------|-----------|
| 1st | **Bevy** | Rust + ECS + automatic parallelism = raw throughput |
| 2nd | Unity DOTS | ECS with C#, proven at scale |
| 3rd | Custom (Raylib/SDL2 + ECS lib) | Maximum control if you can invest time |

### Scenario 7: "I want to make a VR/AR application"

| Priority | Recommendation | Rationale |
|----------|---------------|-----------|
| 1st | **Unity** | Dominant VR market share, Meta SDK, extensive XR toolkit |
| 2nd | Unreal Engine 5 | Higher visual fidelity, good VR support |
| 3rd | Godot 4 | XR support exists but ecosystem smaller |

### Scenario 8: "I need console export (PS5, Switch, Xbox)"

| Priority | Recommendation | Rationale |
|----------|---------------|-----------|
| 1st | **Unity** or **Unreal** | First-class console export modules |
| 2nd | Godot 4 | Via W4 Games (third-party, paid) |
| Caution | Most Tier 2/3 | Console export limited or nonexistent |

### Scenario 9: "I'm a Rust developer and want to make games"

| Priority | Recommendation | Rationale |
|----------|---------------|-----------|
| 1st (stable) | **macroquad** | Simple, fast compiles, good for small 2D games |
| 1st (experimental) | **Bevy** | Most mature Rust engine, strong community, pre-1.0 |
| 2nd | Fyrox | If you want a visual editor in Rust |
| 3rd | Raylib (raylib-rs) | C library with Rust bindings, simpler than Bevy |

### Scenario 10: "I want to make an RPG with minimal coding"

| Priority | Recommendation | Rationale |
|----------|---------------|-----------|
| 1st | **RPG Maker MZ** | Purpose-built for RPGs, event system needs no code |
| 2nd | Godot 4 | More flexible but requires more coding |

### Scenario 11: "Maximum control / build my own engine"

| Priority | Recommendation | Rationale |
|----------|---------------|-----------|
| 1st (C) | **SDL2** | Industry standard platform layer, maximum control |
| 2nd (C) | **Raylib** | Higher-level than SDL2, still minimal |
| 3rd (C++) | **SFML** | Clean C++ API, good for 2D |

---

## Performance Benchmarks (Relative)

These are directional, not rigorous benchmarks. Performance depends heavily on workload, but relative rankings hold across typical game scenarios.

### Raw Rendering Throughput (2D sprites, 10K+ objects)

| Tier | Engine/Framework |
|------|-----------------|
| S | SDL2 + custom renderer, Raylib, Bevy, macroquad |
| A | Unreal, Unity (DOTS), PixiJS, SFML |
| B | Godot 4, Unity (classic), MonoGame, Love2D, Phaser |
| C | GameMaker, Construct, Pygame-ce |
| D | RPG Maker |

### 3D Rendering Quality (visual output ceiling)

| Tier | Engine/Framework |
|------|-----------------|
| S | Unreal Engine 5 (Nanite + Lumen) |
| A | Unity HDRP, Babylon.js, Flax Engine |
| B | Godot 4, Unity URP, Three.js, Stride |
| C | Bevy, MonoGame, Raylib |

### Iteration Speed (change-to-test cycle)

| Tier | Engine/Framework |
|------|-----------------|
| S | Construct (instant), Love2D, GDScript (Godot), Phaser (browser reload) |
| A | Pygame-ce, GameMaker, Defold, Blueprints (Unreal), Raylib |
| B | Unity (C#), Godot (C#), MonoGame |
| C | Bevy (Rust incremental), macroquad |
| D | Unreal (C++), custom C++ engines |

### Build Size (minimum viable game export)

| Size Range | Engine/Framework |
|-----------|-----------------|
| < 1 MB | Love2D, Raylib, SDL2 |
| 1-5 MB | Defold, Phaser (web), macroquad (WASM) |
| 5-20 MB | Godot 4, GameMaker, Pygame (packaged), MonoGame |
| 20-50 MB | Godot 4 (C#/.NET), Construct (wrapped) |
| 50-100 MB | Unity (IL2CPP stripped) |
| 100+ MB | Unreal Engine 5 |

---

## Ecosystem & Tooling Comparison

### Asset Stores & Marketplaces

| Engine | Marketplace | Size | Quality | Free Content |
|--------|------------|------|---------|-------------|
| Unity | Asset Store | Massive (100K+) | Variable (mostly good) | Many free assets |
| Unreal | Marketplace | Large (20K+) | High average | Monthly free packs from Epic + Megascans |
| Godot | AssetLib | Growing (3K+) | Variable | All free (open source ethos) |
| GameMaker | Marketplace | Medium | Good | Some free |
| RPG Maker | DLC + Community | Large (for RPGs) | Good | RTP included |
| Construct | Asset Store | Small-Medium | Good | Some free |

### IDE & Editor Support

| Engine | Primary Editor | External IDE Support |
|--------|---------------|---------------------|
| Godot 4 | Built-in (code + visual) | VS Code, Rider (via plugins) |
| Unity | Built-in | Rider (excellent), VS, VS Code |
| Unreal | Built-in | Rider (C++), VS (official) |
| Bevy | None (code-only) | VS Code + rust-analyzer, RustRover |
| GameMaker | Built-in | None (editor is the IDE) |
| Raylib | None | Any C IDE |
| MonoGame | None | Rider, VS, VS Code |

### Version Control Friendliness

| Engine | Git-Friendly | Merge Conflicts | Notes |
|--------|-------------|----------------|-------|
| Godot 4 | **Excellent** | Text-based scenes (.tscn), resources (.tres) | Minimal binary format |
| Unity | Moderate | YAML scenes (large, conflict-prone), meta files | Force Text serialization helps |
| Unreal | **Poor** | Binary .uasset format | Perforce recommended over Git |
| Bevy | **Excellent** | Pure code, RON config files | Assets are just files |
| Frameworks | **Excellent** | Source code only | Assets are just files |

### Debugging & Profiling

| Engine | Built-in Debugger | Profiler | Remote Debug |
|--------|------------------|---------|-------------|
| Godot 4 | Yes (GDScript) | Yes (monitors, visual profiler) | Yes (remote scene tree) |
| Unity | VS/Rider integration | Yes (deep: CPU, GPU, memory) | Yes |
| Unreal | VS integration | Yes (Unreal Insights, extremely detailed) | Yes |
| Bevy | Rust debugger (gdb/lldb) | bevy_diagnostics + Tracy | Limited |
| Frameworks | Language debugger | Platform-dependent | Varies |

---

## Licensing Deep Dive

Licensing is one of the most critical and often overlooked factors. A wrong choice here can cost real money or restrict your freedom.

### Fully Free (No Restrictions)

| License | Engines/Frameworks |
|---------|-------------------|
| MIT | Godot, Bevy, MonoGame, Phaser, PixiJS, Three.js, macroquad, Stride |
| Zlib | Raylib, SDL2, SFML, Love2D, Allegro |
| Apache 2.0 | Babylon.js, Bevy (dual) |
| LGPL | Pygame-ce |

These are truly free. No royalties, no revenue thresholds, no restrictions on commercial use. Fork, modify, sell -- never owe anyone anything. MIT is irrevocable.

### Revenue-Based / Conditional Free

| Engine | Free Until | Then |
|--------|-----------|------|
| Unity | $200K annual revenue | $399-$2,200+/yr per seat subscription (annual increases) |
| Unreal | $1M gross per product | 5% royalty on gross revenue (3.5% with EGS launch) |
| Flax | $250K annual revenue | 4% royalty |
| GameMaker | Non-commercial use | $99.99 one-time commercial |
| Construct | Limited features | $7.49-$42.49/mo subscription |

### Key Licensing Risks

1. **Unity's 2023 precedent:** Attempted retroactive per-install fee. Reversed, but proved proprietary licensing can change under you. Annual price increases (8%, 5%, 25%) compound the concern.
2. **Unreal's 5% gross:** On *gross revenue*, not profit. If your game grosses $2M but costs $1.5M to make, you owe $50K (5% of $1M over threshold). Platform fees (Steam's 30%) come out of gross before your cut but after Unreal's cut calculation.
3. **Subscription lock-in:** Construct requires ongoing payment. Stop paying, can't build/export.
4. **MIT/Zlib freedom:** The only truly safe options. You can never be rug-pulled. If licensing risk matters -- and after 2023 it should -- weight these heavily.

---

## Learning Curve Analysis

### Time to First Playable Game (solo developer, no prior engine experience)

| Engine/Framework | Estimated Time | Prerequisite Knowledge |
|-----------------|---------------|----------------------|
| Construct | 1-2 hours | None |
| RPG Maker | 2-4 hours | None (for an RPG) |
| Godot 4 (GDScript) | 1-2 days | Basic programming concepts |
| GameMaker | 1-2 days | None (GML Visual) or basic programming |
| Love2D | 1-2 days | Lua basics |
| Pygame-ce | 2-3 days | Python basics |
| Phaser 3 | 2-3 days | JavaScript/HTML basics |
| Unity | 3-7 days | C# basics |
| Raylib | 3-5 days | C basics |
| MonoGame | 5-10 days | C# + framework concepts |
| Bevy | 1-2 weeks | Rust + ECS concepts |
| Unreal (Blueprints) | 1-2 weeks | General programming concepts |
| Unreal (C++) | 3-4 weeks | C++ + Unreal patterns |

### Learning Resource Quality

| Engine | Official Docs | YouTube Tutorials | Books | Online Courses |
|--------|-------------|-------------------|-------|----------------|
| Unity | Excellent | Abundant | Many | Many |
| Unreal | Excellent | Abundant | Some | Many |
| Godot 4 | Good (improving fast) | Abundant (growing fast) | Several | Growing |
| GameMaker | Good | Good | Few | Some |
| Bevy | Good (for pre-1.0) | Limited | None | Few |
| Phaser | Good | Good | Few | Some |
| Raylib | Good (examples-driven) | Growing | None | Few |
| Pygame | Good | Abundant | Many | Many |
| Love2D | Good | Moderate | Few | Few |
| MonoGame | Moderate (aging) | Moderate | Few | Few |

---

## Recommendation

### Top Pick: Godot 4 (for most indie/solo developers)

**Confidence: High**

Godot 4 is the recommended default for indie and solo developers in 2026:

1. **Zero licensing risk.** MIT license means no revenue thresholds, no royalties, no subscription fees, no rug-pull risk. This is irrevocable. After Unity's 2023 precedent, this matters more than ever.

2. **Best 2D engine.** If your game is 2D (and most indie games are), Godot's dedicated 2D pipeline is superior to Unity's bolted-on 2D and infinitely superior to Unreal's nonexistent 2D.

3. **Good enough 3D.** For stylized, low-poly, or medium-fidelity 3D, Godot 4 is capable. Not Unreal, but doesn't need to be for most indie projects.

4. **Fast iteration.** GDScript's hot-reload and the lightweight editor (~40 MB, instant launch) mean more time making your game, less time waiting.

5. **Proven revenue.** Shipped titles in the $2-7M range (Buckshot Roulette $6.9M, Dome Keeper $6.1M, Turing Complete $2.1M). Not a toy.

6. **Fastest-growing community.** 108K GitHub stars. Post-Unity controversy momentum continues accelerating tutorials, plugins, and commercial success stories.

7. **Low barrier, high ceiling.** GDScript for beginners, C# for experienced developers, GDExtension (C++/Rust) for performance-critical code. Grow with the engine.

### Alternative Picks by Scenario

| If you need... | Pick instead | Why |
|---|---|---|
| Maximum 3D quality | **Unreal Engine 5** | Nanite, Lumen, MetaHuman -- nothing else competes |
| Mobile-first + monetization | **Unity** | Asset Store SDKs, dominant mobile market share |
| Console export (proven) | **Unity or Unreal** | First-party console modules |
| Web game (2D) | **Phaser 3** | Native web framework, lighter than engine + web export |
| Web game (3D) | **Three.js or Babylon.js** | Purpose-built for WebGL/WebGPU |
| Maximum performance (Rust) | **Bevy** | ECS + Rust, accept pre-1.0 instability |
| RPG with minimal coding | **RPG Maker MZ** | Nothing else is as turnkey for RPGs |
| Learning (Python dev) | **Pygame-ce** | Learn by building everything; skills transfer |
| VR/AR | **Unity** | Dominant XR ecosystem |
| Absolute simplest start | **Construct** | Browser-based, event sheets, zero install |
| Build your own engine | **SDL2** | Industry-standard platform layer |

### Anti-Recommendations

| Avoid... | When... | Because... |
|---|---|---|
| Unreal | Making 2D games | No 2D support whatsoever |
| Bevy | Stable API needed for multi-year project | Pre-1.0, breaking changes guaranteed |
| RPG Maker | Making anything other than RPGs | The framework fights you for non-RPG games |
| Pygame | Making a commercial-quality game | Performance ceiling, distribution pain, no engine features |
| Custom engine (SDL2/Raylib) | You want to ship a game, not build an engine | 80% time on engine, 20% on game |

---

## Key Takeaways

1. **Godot 4 is the new default for indie developers.** MIT license, excellent 2D, improving 3D, fast iteration, explosive community growth. The 2023 Unity controversy permanently shifted the landscape, and Godot is the primary beneficiary. Revenue data ($2-7M from shipped titles) proves commercial viability.

2. **The engine matters less than finishing the game.** Every engine on this list has shipped commercial hits. The best engine is the one you'll actually complete a project in. Analysis paralysis about engine choice is itself a risk -- pick one and build.

3. **Licensing is a strategic decision, not a checkbox.** Unity's 2023 attempted retroactive fee change proved proprietary licensing can change under you. If licensing risk matters (and it should), weight MIT/Zlib options heavily. For revenue-based engines, model actual cost at target revenue.

4. **Match the tool to the job, not the hype.** Unreal is overkill for a 2D platformer. Pygame is insufficient for a commercial 3D game. RPG Maker is perfect for RPGs and terrible for everything else. The right answer depends on your specific game, platform, team size, and timeline.

5. **Framework vs. engine is a fundamental choice.** Engines (Godot, Unity, Unreal) give you an editor, asset pipeline, and integrated tools -- trade control for velocity. Frameworks (Raylib, MonoGame, Phaser) give you libraries and leave architecture to you -- trade velocity for control. Most solo developers should choose engines unless they specifically want to learn low-level systems.

---

## Appendix A: Glossary

| Term | Definition |
|------|-----------|
| **ECS** | Entity Component System. Architecture where entities are IDs, components are data, systems are functions operating on components. Favors data locality and parallelism. |
| **GameObject/Component** | Unity's architecture. GameObjects are containers; Components give them behavior. |
| **Scene Tree** | Godot's architecture. Everything is a node in a tree hierarchy. Scenes are reusable sub-trees. |
| **GDScript** | Godot's built-in scripting language. Python-like syntax, designed for game development. |
| **GML** | GameMaker Language. C-like syntax, designed for GameMaker. |
| **Blueprints** | Unreal's visual scripting system. Node-based, can replicate most C++ functionality. |
| **PBR** | Physically Based Rendering. Material/lighting model simulating real-world light behavior. |
| **Nanite** | UE5's virtualized geometry system. Handles LOD automatically for massive polygon counts. |
| **Lumen** | UE5's dynamic global illumination system. Real-time bounced light without baking. |
| **DOTS** | Unity's Data-Oriented Technology Stack. ECS + Job System + Burst Compiler for performance. |
| **IL2CPP** | Unity's Intermediate Language to C++ transpiler. Converts C# to native code. |
| **wgpu** | Cross-platform GPU abstraction layer (Vulkan/Metal/DX12/WebGPU). Used by Bevy. |
| **LOD** | Level of Detail. Simpler meshes for distant objects to improve performance. |
| **GI** | Global Illumination. Simulated indirect lighting (light bouncing off surfaces). |
| **WASM** | WebAssembly. Binary instruction format for browsers, near-native performance. |
| **XR** | Extended Reality. Umbrella for VR, AR, and MR. |
| **Content Pipeline** | Tool that processes raw assets into optimized runtime formats. |
| **SDFGI** | Signed Distance Field Global Illumination. Godot 4's real-time GI solution. |
| **URP** | Universal Render Pipeline. Unity's lightweight, mobile-optimized renderer. |
| **HDRP** | High Definition Render Pipeline. Unity's high-fidelity renderer. |
| **GDExtension** | Godot 4's FFI system for using C, C++, Rust, and other languages. |

---

## Appendix B: Sources & Further Reading

### Official Resources

- Godot Engine: https://godotengine.org / https://docs.godotengine.org
- Unity: https://unity.com / https://docs.unity3d.com
- Unreal Engine: https://unrealengine.com / https://dev.epicgames.com/documentation
- Bevy: https://bevyengine.org / https://bevyengine.org/learn
- Defold: https://defold.com / https://defold.com/learn
- GameMaker: https://gamemaker.io / https://manual.gamemaker.io
- Phaser: https://phaser.io / https://newdocs.phaser.io
- Raylib: https://www.raylib.com / https://www.raylib.com/examples.html
- MonoGame: https://monogame.net / https://docs.monogame.net
- Three.js: https://threejs.org / https://threejs.org/docs
- Babylon.js: https://babylonjs.com / https://doc.babylonjs.com
- Love2D: https://love2d.org / https://love2d.org/wiki
- SDL2: https://libsdl.org / https://wiki.libsdl.org
- Pygame-ce: https://pyga.me
- SFML: https://www.sfml-dev.org
- Fyrox: https://fyrox.rs
- macroquad: https://macroquad.rs

### Research Sources

- [Godot Engine Reviews 2026 - Capterra](https://www.capterra.com/p/234843/Godot-Engine/reviews/)
- [Godot 4.6 Beta 2 Dev Snapshot](https://godotengine.org/article/dev-snapshot-godot-4-6-beta-2/)
- [Godot vs Unity 2026 - RocketBrush](https://rocketbrush.com/blog/godot-vs-unity)
- [Godot Engine Review: Mobile - Genieee](https://genieee.com/godot-engine-review-is-it-ready-for-pro-level-mobile-game-development/)
- [Godot 4.6 Production Focus - GameEngineHub](https://gameenginehub.com/insights/godot-4-6-production-focus-and-feature-progress)
- [Game Engine Showdown 2025 - itch.io](https://itch.io/blog/1067028/game-engine-showdown-2025-unity-vs-godot-vs-unreal-which-should-you-choose)
- [Unity vs Godot vs Unreal vs Cave 2026 - Uniday Studio](https://www.uniday.studio/blog/5-unity-vs-godot-vs-unreal-vs-cave-which-game-engine-should-you-use-in-2026)
- [Godot vs Unity 2026 - DEV Community](https://dev.to/linou518/godot-vs-unity-in-2026-which-engine-should-indie-developers-choose-50g4)
- [Unity vs Unreal vs Godot 2025 - DEV Community](https://dev.to/philipjohnbasile/unity-vs-unreal-vs-godot-finding-your-perfect-game-engine-in-2025-4ecg)
- [GDScript vs C# Performance - Godot Forum](https://forum.godotengine.org/t/state-of-gdscript-vs-c-performance-in-godot-4-0/5875)
- [GDScript vs C# - Chickensoft](https://chickensoft.games/blog/gdscript-vs-csharp)
- [C# vs GDScript Benchmark - GitHub](https://github.com/RaidTheory/csharp-gd-inventory-test)
- [UE5 Future Gaming Industry - Artemisia College](https://www.artemisiacollege.com/blog/unreal-engine-5-future-gaming-industry/)
- [UE5 Top Choice for Indie and AAA - SDLC Corp](https://sdlccorp.com/post/unreal-engine-5-top-choice-for-indie-and-aaa-studios/)
- [Nanite and Lumen Impact - ChicMic](https://www.chicmicstudios.in/blogs/how-unreal-engines-nanite-and-lumen-are-changing-game-development/)
- [Bevy in 2025 - Medium](https://medium.com/solo-devs/bevy-in-2025-rusts-game-engine-taking-over-indie-dev-caec2ae50c09)
- [Rust Game Engines 2026 - Medium](https://aarambhdevhub.medium.com/rust-game-engines-in-2026-bevy-vs-macroquad-vs-ggez-vs-fyrox-which-one-should-you-actually-use-9bf93669e83f)
- [Phaser vs PixiJS - DEV Community](https://dev.to/ritza/phaser-vs-pixijs-for-making-2d-games-2j8c)
- [Best JS/HTML5 Game Engines 2025 - LogRocket](https://blog.logrocket.com/best-javascript-html5-game-engines-2025/)
- [Raylib Interview - Software Engineering Daily](https://softwareengineeringdaily.com/2025/01/29/the-raylib-c-library-for-game-development-with-ramon-santamaria/)
- [MonoGame vs FNA - Aircada](https://aircada.com/blog/monogame-vs-fna)
- [Three.js 2026 Changes - Utsubo](https://www.utsubo.com/blog/threejs-2026-what-changed)
- [SDL vs SFML - Oreate AI](https://www.oreateai.com/blog/sdl-vs-sfml-choosing-the-right-framework-for-your-game-development-journey/)
- [Unity Runtime Fee Cancellation](https://support.unity.com/hc/en-us/articles/30322080156692-Cancellation-of-the-Runtime-Fee-and-Pricing-Changes)
- [Unity Pricing Updates](https://unity.com/products/pricing-updates)
- [Unity 2026 Price Increases](https://www.cgchannel.com/2025/11/price-of-paid-unity-subscriptions-to-rise-but-free-subs-extended/)
- [Epic Royalty Rate Cut to 3.5%](https://rocketbrush.com/blog/epic-games-lowers-unreal-engine-royalty-fee-to-3-5)
- [Most Successful Godot Games Revenue](https://alihan98ersoy.medium.com/most-successful-games-made-with-godot-engine-revenue-sales-analysis-2025-9b69af569585)
- [Game Engines on Steam 2025](https://gamedevreports.substack.com/p/video-game-insights-game-engines)
- [Top Game Engine Rankings - GameEngineHub](https://gameenginehub.com/ranking)
- [OSSInsight Game Engine Rankings](https://ossinsight.io/collections/game-engine)

### Community Resources

- r/gamedev (Reddit) -- general game development discussion
- r/godot, r/Unity3D, r/unrealengine -- engine-specific subreddits
- GDQuest, Brackeys, Sebastian Lague, HeartBeast -- YouTube channels
- itch.io game jams -- see what engines people actually ship with
- GitHub Trending (game-engine topic) -- track rising engines/frameworks

---

*This document reflects the game engine landscape as of March 2026. Engine versions, pricing, and features change. Verify current details on official sites before making project-critical decisions.*
