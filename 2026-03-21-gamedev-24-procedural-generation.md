# Procedural Content Generation for Games — Exhaustive Research

**Date:** 2026-03-21
**Domain:** Game Development — Procedural Generation
**Scope:** Noise functions, terrain, dungeons, WFC, items, quests, music, animation, world building
**Confidence:** High (well-established field with decades of published research and shipped games)

---

## Table of Contents

1. [Noise Functions (Deep Dive)](#noise-functions-deep-dive)
2. [Terrain Generation](#terrain-generation)
3. [Dungeon / Level Generation](#dungeon--level-generation)
4. [Wave Function Collapse (In-Depth)](#wave-function-collapse-in-depth)
5. [Procedural Content Types](#procedural-content-types)
6. [Key Resources](#key-resources)
7. [Sources](#sources)

---

## Noise Functions (Deep Dive)

Noise functions are the bedrock of procedural generation. They produce pseudo-random values that vary
smoothly and continuously across space, enabling natural-looking terrain, textures, clouds, and organic
forms. Every noise function maps an N-dimensional coordinate to a scalar value, typically in [-1, 1]
or [0, 1].

### Value Noise

**What it is:** The simplest coherent noise. Random values are assigned to integer lattice points,
then interpolated (bilinear, bicubic, or cosine) between them.

**Visual description:** Looks like a blurry checkerboard — soft blobs with visible grid alignment.
At low frequency it resembles gently rolling hills; at high frequency it looks like frosted glass.

**Characteristics:**
- Fastest to compute
- Most artifacts — strong axis-aligned banding visible at all frequencies
- Grid structure bleeds through because gradients are absent
- Interpolation method matters: linear produces blocky seams; cubic is smoother but slower

**Best for:** Quick prototyping, learning noise concepts, situations where visible grid structure
is acceptable (e.g., pixel-art terrain drafts).

**Implementation:** Generate random floats at each integer coordinate. For any query point,
find the surrounding lattice cell, fetch the four (2D) or eight (3D) corner values, interpolate.

---

### Perlin Noise

**What it is:** Gradient noise invented by Ken Perlin in 1983 for the film *Tron*. Instead of
interpolating random values, it interpolates random *gradients* (direction vectors) at lattice
points. The dot product between each gradient and the vector from the lattice point to the query
point produces a contribution; contributions are smoothly blended.

**Visual description:** Smoother than value noise with less obvious grid structure. Resembles
natural cloud formations or gently undulating terrain. However, careful inspection reveals
axis-aligned artifacts — subtle "cross" patterns where the noise tends to align with the X and Y
axes. These become pronounced when layered into fBm.

**Characteristics:**
- Gradient-based: each lattice point stores a random unit vector (gradient)
- Uses a smoothstep or quintic interpolant: `6t^5 - 15t^4 + 10t^3` (improved Perlin, 2002)
- Axis-aligned artifacts from the square/cubic lattice
- Computational complexity: O(2^n) per sample in n dimensions
- The original 1983 version used a 3rd-degree Hermite curve `3t^2 - 2t^3`; the improved 2002
  version uses the 5th-degree curve above for C2 continuity (no second-derivative discontinuities)
- Output range is approximately [-1, 1] but not exactly bounded; actual range depends on dimension

**Key parameters:**
- **Frequency:** Controls the "zoom level" — higher frequency = smaller features
- **Amplitude:** Controls the vertical range of the output
- **Seed / permutation table:** Determines the specific pattern; same seed = same noise

**Best for:** Terrain heightmaps, cloud textures, water caustics, general-purpose organic variation.
The most widely used noise function in games despite its artifacts.

**Notable uses:** Minecraft (terrain), Terraria, countless Unity/Unreal terrain tools.

---

### Simplex Noise

**What it is:** Also created by Ken Perlin (2001) as a successor to his original noise. Instead of
a square/cubic lattice, it uses a *simplex* grid — the simplest shape that tiles N-dimensional space
(triangle in 2D, tetrahedron in 3D). This eliminates axis-aligned artifacts and scales better to
higher dimensions.

**Visual description:** Visually similar to Perlin noise but without the subtle cross-shaped
artifacts. The patterns look more isotropic (equally detailed in all directions). In 2D it has a
faint hexagonal quality if you look very closely, but this is far less noticeable than Perlin's
square grid bias.

**Characteristics:**
- Uses a simplex lattice (equilateral triangles in 2D, tetrahedra in 3D)
- Fewer gradient evaluations per sample: O(n^2) vs O(2^n) for Perlin in n dimensions
- No axis-aligned artifacts — visually isotropic
- Slightly more complex to implement (coordinate skewing to/from simplex space)
- **Patent issue:** Perlin's original simplex noise implementation was covered by US Patent 6,867,776
  (filed 2001, expired 2022). This led to the creation of OpenSimplex as an unencumbered alternative
- Continuous first derivative everywhere (C1 continuous)

**Comparison with Perlin:**

| Property           | Perlin          | Simplex                  |
|--------------------|-----------------|--------------------------|
| Lattice            | Square/cubic    | Simplex (triangle/tetra) |
| Artifacts          | Axis-aligned    | Minimal                  |
| Scaling (dim)      | O(2^n)          | O(n^2)                   |
| Visual isotropy    | Poor            | Good                     |
| Implementation     | Simpler         | More complex             |
| 2D performance     | Comparable      | Slightly faster           |
| 4D+ performance    | Much slower     | Significantly faster      |

**Best for:** Any application where Perlin would be used but artifacts are unacceptable. Preferred
for higher-dimensional noise (4D+ for animated 3D textures). Terrain generation where isotropy
matters.

---

### OpenSimplex Noise

**What it is:** Created by Kurt Spencer in 2014 as a patent-free alternative to Simplex noise.
Uses a different lattice construction (based on the A* lattice / body-centered cubic) to avoid
the patented simplex lattice while achieving similar visual quality.

**Visual description:** Very similar to Simplex noise — smooth, isotropic, no axis-aligned artifacts.
Slightly different character in fine detail, but indistinguishable at typical game scales.

**Characteristics:**
- Unencumbered by patents — free for commercial use
- Available in Java (original), Python, C++, JavaScript, Rust, Go, and more
- **OpenSimplex2** (successor) comes in two variants:
  - **OpenSimplex2S** ("smooth"): smoother output, closer to original OpenSimplex
  - **OpenSimplex2F** ("fast"): faster computation, slightly different visual character
- Integrated into Godot Engine (3.1-3.x as `OpenSimplexNoise`, 4.0+ via `FastNoiseLite`)
- Performance is competitive with Perlin noise

**Best for:** Any project where Simplex noise would be ideal but patent-free licensing is required.
Default choice for open-source game projects.

**Key implementations:**
- [KdotJPG/OpenSimplex2](https://github.com/KdotJPG/OpenSimplex2) — reference implementation
- FastNoiseLite (C/C++/C#/Java/HLSL/GLSL) — includes OpenSimplex2 variants
- Godot Engine built-in

---

### Worley / Voronoi / Cellular Noise

**What it is:** Invented by Steven Worley in 1996. Scatter random "feature points" (seeds) across
space. For any query point, calculate the distance to the nearest (or Nth-nearest) feature point.
That distance becomes the noise value.

**Visual description:** Looks like biological cells under a microscope — rounded cell shapes with
clear boundaries. Varying the distance metric (Euclidean, Manhattan, Chebyshev) changes the cell
shapes:
- **Euclidean:** Rounded, organic cells (like soap bubbles or honeycomb)
- **Manhattan:** Diamond-shaped cells (like tilted squares)
- **Chebyshev:** Square cells aligned to axes
Using `F2 - F1` (second-nearest minus nearest distance) produces visible cell *edges* — looks
like cracked earth, stone walls, or giraffe skin patterns.

**Characteristics:**
- Cell-based rather than gradient-based
- Multiple distance functions available (Euclidean, Manhattan, Chebyshev, Minkowski)
- Multiple distance orderings: F1 (nearest), F2 (second nearest), F2-F1, F1*F2
- Naturally produces Voronoi diagrams
- More expensive than Perlin/Simplex (requires searching neighboring cells for feature points)
- Can be optimized by dividing space into a grid and only checking nearby cells

**Common texture applications:**
- **F1 (nearest):** Rounded cell interiors — cobblestones, scales, bubbles
- **F2 (second nearest):** Similar but with different boundary shapes
- **F2 - F1:** Cell edges only — cracks, veins, leaf patterns, giraffe spots
- **F1 * F2:** Organic membrane-like patterns

**Best for:** Stone/rock textures, biological tissue, cracked earth, procedural water caustics,
crystal formations, cell structures, organic surfaces.

---

### Noise Layering Techniques

Raw noise from any single function rarely looks natural enough for game use. Real terrain and
textures have detail at multiple scales simultaneously. Layering techniques combine multiple
noise evaluations ("octaves") to build complex, multi-scale patterns.

#### Fractal Brownian Motion (fBm)

**What it is:** The most common layering technique. Sum multiple octaves of noise, each with
increasing frequency and decreasing amplitude. The result has self-similar detail at multiple scales,
like real mountains or coastlines.

**Formula:**
```
fBm(p) = sum(i=0..N-1) { amplitude_i * noise(frequency_i * p) }

where:
  frequency_i = frequency_0 * lacunarity^i
  amplitude_i = amplitude_0 * persistence^i
```

**Visual description:** Low-frequency octaves provide the broad shape (mountain ranges, continent
outlines). Each additional octave adds finer detail (ridgelines, boulders, pebbles). The result
looks like a realistic aerial photograph of terrain.

**Parameters explained:**

| Parameter      | What it controls                                    | Typical value | Effect of increase              |
|----------------|-----------------------------------------------------|---------------|---------------------------------|
| **Octaves**    | Number of noise layers summed                       | 4-8           | More fine detail, slower        |
| **Lacunarity** | Frequency multiplier between octaves                | 2.0           | Faster frequency growth         |
| **Persistence**| Amplitude multiplier between octaves (aka "gain")   | 0.5           | More high-frequency detail      |
| **Frequency**  | Base frequency of the first octave                  | 1.0           | Scales all features uniformly   |
| **Amplitude**  | Base amplitude of the first octave                  | 1.0           | Scales output range             |

**Rule of thumb:** `lacunarity * persistence` should be close to 1.0 for balanced detail. If
`persistence` is too high, high-frequency noise dominates and the result looks chaotic. If too
low, the result is too smooth.

#### Ridged Noise (Ridged Multifractal)

**What it is:** Take the absolute value of the noise, then invert it: `ridge = 1.0 - abs(noise(p))`.
This creates sharp ridges where the noise crosses zero. Layer with fBm for mountain ridgelines.

**Visual description:** Sharp, dramatic ridges and valleys — looks like the spine of a mountain
range viewed from above. The ridges form connected networks, creating realistic-looking watersheds
and erosion patterns.

**Characteristics:**
- Creates sharp features from smooth noise
- Often uses the previous octave's value to modulate the next octave's amplitude (spectral
  weighting), producing more detail in valleys and less on ridgeline peaks
- Excellent for mountain terrain, canyon systems, alien landscapes

#### Turbulence

**What it is:** Sum the absolute values of each octave: `turbulence = sum(abs(noise_i))`. Similar
to fBm but all values are positive and there are sharp creases where noise crosses zero.

**Visual description:** Looks like billowing smoke, fire, or marble texture. The sharp creases at
zero crossings create vein-like or flame-like patterns.

**Best for:** Fire effects, marble textures, smoke, turbulent water.

#### Domain Warping

**What it is:** Use one noise function to distort the input coordinates of another:
`result = noise(p + noise(p))`. Can be nested for increasingly complex distortion:
`result = noise(p + noise(p + noise(p)))`.

**Visual description:** Organic, flowing distortions — looks like swirling paint, geological
strata deformed by tectonic forces, or alien biological surfaces. Multi-level warping creates
extremely complex, unique patterns from simple noise functions.

**Technical detail (Inigo Quilez formulation):**
```
f(p) = noise(p + fbm(p))                          // single warp
f(p) = noise(p + fbm(p + fbm(p)))                 // double warp
f(p) = noise(p + fbm(p + fbm(p + fbm(p))))        // triple warp
```

**Best for:** Alien landscapes, fantasy terrain, stylized clouds, flowing lava, organic textures,
geological formations, anything that needs to look "otherworldly" while remaining coherent.

**Reference:** [Inigo Quilez — Domain Warping](https://iquilezles.org/articles/warp/)

---

## Terrain Generation

### Heightmap-Based Terrain

The most common approach: generate a 2D grid of height values, then render as a 3D mesh.

**Pipeline:**
1. **Generate base heightmap** using fBm (layered Perlin/Simplex noise)
2. **Apply erosion** (hydraulic and/or thermal) for realism
3. **Assign biomes** based on elevation + moisture (Whittaker diagram)
4. **Place features** (rivers, lakes, roads, settlements)
5. **Apply LOD** for runtime rendering

#### Step 1: Base Heightmap from Noise

Use fBm with 6-8 octaves of Simplex/Perlin noise. Combine with ridged noise for mountain
ranges. Apply continent-scale masks (large-radius noise or manually painted) to define
ocean/land boundaries.

**Common technique stack:**
```
height = continent_mask(p)
       * lerp(fbm(p), ridged_noise(p), mountain_mask(p))
       + detail_noise(p) * detail_mask(p)
```

Multiple noise layers at different scales define macro features (continents), meso features
(mountain ranges, valleys), and micro features (hills, boulders).

#### Step 2: Hydraulic Erosion Simulation

Raw noise terrain lacks the realistic patterns created by water flow. Hydraulic erosion
simulation fixes this by simulating thousands to millions of water droplets flowing downhill,
dissolving terrain, carrying sediment, and depositing it.

**Particle-based approach (most common in games):**
1. Spawn a water droplet at a random position on the heightmap
2. Calculate the surface gradient (steepest descent) at the droplet's position
3. Move the droplet downhill following the gradient (with inertia for smooth paths)
4. Calculate erosion/deposition based on:
   - **Carrying capacity:** How much sediment the droplet can hold (proportional to speed and water volume)
   - **Current sediment load:** How much it's already carrying
   - If `load < capacity`: erode terrain, pick up sediment
   - If `load > capacity`: deposit sediment
5. Evaporate a fraction of the droplet's water each step
6. Terminate when water volume drops below threshold or droplet exits the map

**Key parameters:**
- **Erosion rate:** How aggressively droplets dissolve terrain (0.01-0.1)
- **Deposition rate:** How quickly excess sediment is dropped (0.01-0.1)
- **Evaporation rate:** Water loss per step (0.01-0.05)
- **Inertia:** Resistance to direction changes (0.0-1.0) — higher = smoother paths
- **Minimum slope:** Prevents infinite erosion on flat terrain

**Results:** Realistic river valleys, alluvial fans, sediment deposits at slope bases, natural
ridgelines. Transforms procedural noise from "mathematically plausible" to "geologically credible."

**Performance:** Sebastian Lague's implementation handles ~100K droplets in real-time. GPU compute
shader implementations (WGSL, GLSL) can simulate millions of droplets in seconds.

**Reference:** [Sebastian Lague — Hydraulic Erosion](https://sebastian.itch.io/hydraulic-erosion)
| [Nick McDonald — Simple Particle-Based Hydraulic Erosion](https://nickmcd.me/2020/04/10/simple-particle-based-hydraulic-erosion/)

#### Step 2b: Thermal Erosion

Simulates material slumping when slopes exceed a threshold angle (talus angle). Material from
steep slopes slides downhill and accumulates at the base.

**Algorithm:**
1. For each cell, calculate slope to all neighbors
2. If slope exceeds talus threshold, transfer material from higher to lower cell
3. Transfer amount is proportional to `(slope - talus_threshold)`
4. Repeat for N iterations

**Results:** Smooth, tapered slopes at mountain bases. Fills sharp valleys. Creates scree slopes
and talus deposits. Complements hydraulic erosion — hydraulic carves, thermal smooths.

#### Step 3: Biome Assignment (Whittaker Diagram)

The Whittaker biome diagram maps two environmental variables — **temperature** and **precipitation
(moisture)** — to biome types. It is derived from real-world ecology (R.H. Whittaker, 1975) and
adapted for procedural generation in games like Dwarf Fortress and Minecraft.

**Implementation:**
1. Generate a **temperature map**: typically decreases with elevation and latitude. Use noise +
   elevation-based falloff.
2. Generate a **moisture map**: independent noise layer, possibly modified by proximity to water
   bodies and rain shadow effects.
3. Look up biome type in a 2D table indexed by discretized temperature and moisture:

```
                    Cold        Cool        Temperate    Warm         Hot
Driest    |  Scorched     Bare        Tundra       Desert       Desert
Dry       |  Tundra       Shrubland   Shrubland    Grassland    Savanna
Moist     |  Snow         Taiga       Forest       Forest       Tropical Dry
Wet       |  Snow         Taiga       Rain Forest  Rain Forest  Tropical Rain
Wettest   |  Ice          Marsh       Swamp        Swamp        Tropical Rain
```

**Advanced techniques:**
- **Biome blending:** Interpolate terrain properties (ground texture, vegetation density, tree
  types) across biome boundaries over a transition zone (typically 10-50 tiles)
- **Biome-specific features:** Each biome defines its own feature generators (desert → dunes +
  oasis, forest → clearings + dense canopy, tundra → permafrost lakes)
- **Wind and rain shadow:** Temperature decreases with altitude (~6.5C per 1000m). Moisture
  decreases on the leeward side of mountains. Simulate prevailing wind direction for realistic
  rain shadow effects.

**Reference:** [PCG Wiki — Whittaker Diagram](http://pcg.wikidot.com/pcg-algorithm:whittaker-diagram)
| [Red Blob Games — Making Maps with Noise](https://www.redblobgames.com/maps/terrain-from-noise/)

#### Step 4: Terrain Features

**Rivers:**
- **Approach A (simulation):** Spawn water at high elevation, flow downhill following gradient,
  merge streams. Use A* or Dijkstra from source to sea with elevation as cost.
- **Approach B (Red Blob Games):** Build a drainage tree using a hybrid BFS/Dijkstra approach.
  Noise-modulated walking order produces natural-looking meandering.
- **Approach C (drunk walk):** Random walk from map edge biased downhill. Simple but effective
  for 2D maps.
- Width increases downstream (proportional to drainage area). Carve a channel into the heightmap.

**Lakes:** Flood-fill depressions in the heightmap. Any local minimum that doesn't drain to the
map edge becomes a lake. Water level equals the lowest point on the depression's rim.

**Coastlines:** Threshold the heightmap at sea level. Apply noise to the threshold for irregular
coastlines. Add beach zones as a thin band above sea level.

**Roads / Paths:** A* pathfinding from settlement to settlement with a cost function that penalizes
steep slopes and water crossings. Smooth the path with spline interpolation. Flatten terrain
under the road.

**Settlement Placement:** Score candidate locations based on: proximity to fresh water, flat terrain,
arable land (biome), distance from other settlements, strategic value (chokepoints, harbors).
Use Poisson disk sampling for even distribution with minimum spacing.

#### Step 5: Level of Detail (LOD) for Terrain

Large terrains require LOD systems to maintain frame rate. Key algorithms:

**GeoMipMapping (de Boer, 2000):**
- Divide terrain into square patches (e.g., 33x33 vertices)
- Each patch has multiple LOD levels (full resolution, half, quarter, etc.)
- Select LOD per-patch based on distance to camera
- Stitch seams between patches of different LOD levels using skirt geometry or T-junction removal
- Simple, GPU-friendly, widely used in older engines

**Chunked LOD (Ulrich, 2002):**
- Quadtree of pre-tessellated mesh chunks
- Root = coarse full-terrain mesh; each child = higher detail for that quadrant
- Runtime: traverse quadtree, select chunks based on screen-space error metric
- Chunks are pre-built (offline), so runtime cost is just tree traversal + draw calls
- Good for static terrain with pre-computed mesh complexity

**CDLOD — Continuous Distance-Dependent LOD (Strugar, 2009):**
- Quadtree-based with smooth geomorphing between LOD levels
- GPU-based: vertex shader displaces a flat grid using heightmap texture lookups
- Continuous transitions (no popping) via vertex morphing
- Combines quadtree structure of Chunked LOD with GPU displacement of clipmapping
- Modern and efficient — suitable for current-gen games

**ROAM (Duchaineau, 1997):**
- Real-time Optimally Adapting Meshes
- Triangle bintree that splits/merges triangles based on screen-space error
- Continuous, frame-coherent LOD
- Complex to implement, largely superseded by GPU-based approaches

**Clipmapping (Losasso & Hoppe, 2004):**
- Nested rectangular grids centered on the camera, each at a different resolution
- Inspired by texture clipmaps
- Efficient for GPU rendering — regular grid structure maps well to instanced draw calls
- Used in many modern engines

### Voxel Terrain (Minecraft-Style)

Instead of a 2D heightmap, terrain is stored as a 3D grid of voxels (volume elements). Each
voxel represents a block type (air, stone, dirt, water, etc.).

**Generation pipeline:**
1. For each voxel position (x, y, z), evaluate a 3D density function
2. If `density(x, y, z) > threshold`, the voxel is solid; otherwise, air
3. The density function typically combines:
   - 2D heightmap noise (defines surface height)
   - 3D cave noise (carves tunnels and caverns below the surface)
   - Biome-specific modifiers (desert = sand layer, snow biome = snow cap)

**Rendering — Marching Cubes:**
For smooth voxel terrain (not Minecraft's cubic blocks), the Marching Cubes algorithm extracts a
polygonal isosurface from the voxel density field.

**How marching cubes works:**
1. Examine each cube of 8 adjacent voxels
2. Each vertex is either inside (solid) or outside (air) the surface
3. 2^8 = 256 possible configurations, reduced to 15 unique cases by symmetry
4. Look up the triangle configuration for each cube in a pre-computed table
5. Interpolate vertex positions along cube edges based on density values
6. Output triangles form a smooth surface approximating the isosurface

**Challenges:**
- Ambiguous cases (cases 3, 6, 7, 10, 12, 13) can produce holes — solved by Marching Cubes 33
  or asymptotic decider
- Sharp features are smoothed away — addressed by Dual Contouring (uses Hermite data: surface
  normals at edge crossings) or Extended Marching Cubes
- LOD transitions between chunks of different resolution create seams — solved by the
  **Transvoxel Algorithm** (Eric Lengyel), which generates special transition meshes

**Transvoxel Algorithm:**
- Provides seamless stitching between voxel chunks at different LOD levels
- Generates special transition cells at LOD boundaries
- Preserves watertight mesh across LOD transitions
- Essential for large-scale voxel terrain with distance-based LOD
- Reference: [Transvoxel.org](https://transvoxel.org/)

**Performance considerations:**
- Chunk-based generation (typically 16x16x16 or 32x32x32)
- Generate/mesh chunks on background threads
- GPU compute shaders for marching cubes (significant speedup)
- Greedy meshing for cubic voxels (reduces triangle count 5-10x by merging adjacent faces)

---

## Dungeon / Level Generation

### Algorithm Comparison Table

| Algorithm          | Room Shape    | Connectivity | Designer Control | Performance | Organic Feel | Best For                          |
|--------------------|---------------|--------------|------------------|-------------|--------------|-----------------------------------|
| BSP                | Rectangular   | Guaranteed   | Moderate         | Fast        | Low          | Traditional roguelikes, Zelda-like|
| Cellular Automata  | Organic       | Not guaranteed| Low             | Very fast   | Very high    | Caves, natural caverns            |
| Drunkard's Walk    | Organic       | Guaranteed   | Low              | Fast        | High         | Organic tunnels, winding paths    |
| Graph Grammars     | Any           | Designed     | Very high        | Moderate    | Variable     | Structured progression, puzzles   |
| Room Templates     | Designed      | Moderate     | Very high        | Fast        | Low-moderate | Hand-crafted feel with variation  |
| Voronoi            | Irregular     | Configurable | Low              | Moderate    | Moderate     | Irregular caves, alien structures |
| Agent-Based        | Variable      | Guaranteed   | Moderate         | Moderate    | High         | Mining-style tunnels, ant colonies|
| WFC                | Tile-defined  | Constraint   | High (via tiles) | Slow        | Variable     | Tile-based levels, city blocks    |
| Prefab Assembly    | Designed      | Designed     | Very high        | Fast        | Low          | Polished hand-crafted rooms       |

### Algorithm Deep Dives

#### 1. BSP (Binary Space Partition)

**How it works:**
1. Start with the full dungeon area as a single rectangle
2. Choose a random split direction (horizontal or vertical)
3. Choose a random split position within the rectangle (with min-size constraints)
4. Split the rectangle into two children
5. Recursively split each child until minimum size is reached
6. At each leaf node, place a room smaller than the leaf rectangle (with random offset/padding)
7. Connect rooms: for each parent node, connect a random point in the left child's room to a
   random point in the right child's room with an L-shaped corridor

**Pros:**
- Rooms never overlap (guaranteed by the partition structure)
- Every room is reachable (connectivity guaranteed by tree structure)
- Simple to implement (< 200 lines in most languages)
- Predictable room count and size distribution
- Easy to control room density via min/max split ratios

**Cons:**
- Rooms are always rectangular
- Corridors follow the partition tree, which can feel artificial
- Room placement within partitions can leave large empty areas
- Less interesting than organic methods — "boxy" feel

**Enhancements:**
- Post-process with cellular automata to roughen walls
- Add secondary corridors that cross partition boundaries (cycles in the graph)
- Vary room shapes within partitions (L-shapes, circles)
- Decorate corridors with alcoves, doors, traps

**Reference:** [RogueBasin — Basic BSP Dungeon Generation](https://www.roguebasin.com/index.php/Basic_BSP_Dungeon_generation)

#### 2. Cellular Automata

**How it works:**
1. Initialize a grid randomly: each cell has a probability (typically 45-55%) of being a wall
2. Apply rules for N iterations (typically 4-5):
   - **Birth rule:** An empty cell becomes a wall if it has >= `birthLimit` wall neighbors (typically 5)
   - **Death rule:** A wall cell becomes empty if it has < `deathLimit` wall neighbors (typically 4)
3. The "4-5 rule" is the classic: a tile becomes a wall if it was a wall and 4+ of its 8
   neighbors were walls, or if it was not a wall and 5+ neighbors were

**Visual description:** After several iterations, the random static coalesces into smooth, organic
cave shapes — rounded chambers connected by winding passages. The shapes resemble real limestone
caverns, with stalactite-like protrusions and irregular walls.

**Pros:**
- Very fast (simple per-cell operations, parallelizable)
- Produces highly organic, natural-looking caves
- Easy to tune via initial density and birth/death limits
- Almost always converges within 5-15 steps (unlike Conway's Game of Life)
- GPU-friendly (each cell is independent per iteration)

**Cons:**
- No guarantee of connectivity — caves may have isolated chambers
- No control over room count, size, or placement
- Difficult to ensure specific layout requirements (entrance/exit placement)
- Post-processing required: flood fill to find connected regions, then either connect them
  with tunnels or discard smaller ones

**Connectivity fix:** After CA finishes, flood-fill to identify disconnected regions. For each
pair of disconnected regions, find the shortest wall segment between them and carve a tunnel.
Alternatively, keep only the largest connected region.

**Variants:**
- **Smoothing pass:** Run extra iterations with more conservative rules to round off rough edges
- **Multiple rule sets:** Use aggressive rules (high birth/death limits) for first iterations to
  form large chambers, then conservative rules to refine
- **Initial seeding:** Instead of uniform random, seed specific areas with walls/floors to
  influence the final shape

**Reference:** [RogueBasin — Cellular Automata Method](https://www.roguebasin.com/index.php/Cellular_Automata_Method_for_Generating_Random_Cave-Like_Levels)
| [Jeremy Kun — Cellular Automaton Method for Cave Generation](https://www.jeremykun.com/2012/07/29/the-cellular-automaton-method-for-cave-generation/)

#### 3. Drunkard's Walk / Random Walk

**How it works:**
1. Start with a completely solid grid (all walls)
2. Place a "drunkard" at a random position (or center)
3. Each step: move in a random cardinal direction, carve out the destination cell
4. After N steps (or a percentage of the map is carved), stop
5. Optionally: spawn multiple drunkards from different starting positions

**Pros:**
- Guarantees a single connected cave (all carved space is reachable)
- Very simple to implement (< 50 lines)
- Produces natural, winding passages

**Cons:**
- Slow (many wasted steps revisiting already-carved areas)
- Limited control over room shapes and sizes
- Can produce very long, narrow tunnels with few open areas
- Convergence is stochastic — hard to predict completion time

**Variants:**
- **Biased walk:** Weight directions toward unexplored areas or specific targets
- **Tunneling walk:** Carve in a straight line for a random length, then change direction
- **Multi-drunkard:** Spawn new drunkards at random carved cells for faster coverage

#### 4. Graph Grammars

**How it works:**
1. Define a set of graph transformation rules (productions)
2. Start with a simple seed graph (e.g., Start → Boss)
3. Apply rules iteratively:
   - Match a pattern in the current graph
   - Replace the matched subgraph with the production's output
   - Example rule: `(A → B)` becomes `(A → C → D → B)` (insert rooms between A and B)
4. Rules encode design knowledge: "before the boss, there must be a save point" or "a locked
   door requires a key placed earlier in the graph"

**Pros:**
- Encodes high-level design intent (pacing, progression, gating)
- Guarantees structural properties by construction
- Can enforce key-lock dependencies, difficulty curves, backtracking
- Separates *topology* (how rooms connect) from *geometry* (room shapes/positions)
- Highly extensible — add rules for new design patterns

**Cons:**
- Complex to implement and debug
- Rules must be carefully designed to avoid degenerate outputs
- Spatial layout (placing rooms in 2D/3D space without overlap) is a separate problem
- Can feel formulaic if the rule set is small

**Reference:** [Antonios Liapis — PCG Book Chapter: Constructive Generation Methods](https://antoniosliapis.com/articles/pcgbook_dungeons.php)

#### 5. Room Templates + Hallway Connection

**How it works:**
1. Define a library of hand-designed room templates (prefabs) with tagged connection points
2. Place rooms sequentially:
   - Pick a random template
   - Attach it to an open connection point on the existing layout
   - Check for overlaps; if collision, try a different template or connection point
3. Connect rooms with hallways between matched connection points

**Pros:**
- High designer control (every room is hand-crafted)
- Consistent visual quality
- Easy to ensure gameplay requirements (tutorial rooms, boss arenas, shops)
- Players encounter carefully designed encounters in randomized order

**Cons:**
- Requires a large template library to avoid repetition
- Connection logic can be complex (ensuring valid attachment without overlap)
- Less variety than fully procedural methods
- Creating templates is labor-intensive

**Used in:** Enter the Gungeon, The Binding of Isaac (room templates + random layout),
Dead Cells (biome-specific room pools).

#### 6. Agent-Based Generation

**How it works:**
1. Deploy one or more autonomous "digger" agents into a solid grid
2. Each agent follows behavior rules:
   - Move forward, carving a tunnel
   - Occasionally turn (random direction changes)
   - Occasionally widen the tunnel (carve a room)
   - Occasionally spawn a new agent (branching)
   - Die after carving N cells or hitting a boundary
3. Different agent types create different features:
   - "Miner" agents: straight tunnels with rooms
   - "Borer" agents: wide, slow-moving chambers
   - "Explorer" agents: long, winding passages

**Pros:**
- Produces connected, organic layouts
- Agent behaviors are intuitive to tune
- Multiple agent types create diverse features in one dungeon
- Natural branching and dead-end creation

**Cons:**
- Harder to control than BSP or templates
- Can produce unbalanced layouts (agent clustering)
- Overlap handling needed when agents cross paths

### Dungeon Design Patterns

Beyond the generation algorithm, good dungeon design requires attention to pacing, gating,
and player experience.

#### Room Types

| Room Type  | Purpose                          | Generation Notes                              |
|------------|----------------------------------|-----------------------------------------------|
| Combat     | Enemy encounters                 | Sized for the encounter; cover/obstacles       |
| Treasure   | Reward exploration               | Often at dead ends or behind optional doors    |
| Puzzle     | Mental challenge, variety        | Requires specific interactive elements         |
| Shop       | Resource management              | Safe zone, no enemies spawn                    |
| Boss       | Climactic encounter              | Large arena, typically at dungeon end           |
| Rest       | Recovery, save point             | Safe zone, guaranteed before boss              |
| Transition | Connect areas, set mood          | Corridors, stairs, elevators                   |

#### Pacing

- **Combat density curve:** Don't make every room a fight. A common rhythm: combat → combat →
  treasure → combat → rest → combat → combat → boss.
- **Guaranteed rest before boss:** Players should always have a safe room to prepare before a
  boss encounter.
- **Dead ends = reward:** If the player goes out of their way to explore a dead end, reward them
  with treasure or a useful item. Empty dead ends frustrate players.
- **Escalating difficulty:** Difficulty should increase with depth/floor. Use the dungeon graph's
  topological distance from the entrance as a difficulty multiplier.

#### Key-Lock Systems

The most common gating mechanism in dungeon design.

- **Item gating:** Player needs a specific key/item to open a door. The key is always placed in
  a room reachable without passing through the locked door.
- **Ability gating (Metroidvania):** Player needs a specific ability (double jump, wall climb)
  to access new areas. Requires careful ordering of ability grants.
- **Graph constraint:** In the room connectivity graph, the key must be in a subtree that doesn't
  require passing through the corresponding lock. This is often enforced during generation by
  placing the lock, partitioning the graph, and ensuring the key goes in the "before" partition.

#### Backtracking and Shortcuts

- **Shortcuts:** After progressing deep into a dungeon, provide a shortcut back to an earlier area
  (one-way door, elevator, unlockable gate). Reduces tedious backtracking while preserving the
  sense of depth.
- **Loops:** Create cycles in the room graph (not just a tree) so players have multiple paths.
  This enables strategic routing and reduces linearity.

---

## Wave Function Collapse (In-Depth)

Wave Function Collapse (WFC) is a constraint-satisfaction algorithm that generates patterns
matching a set of adjacency rules. Named by analogy with quantum mechanics: each cell starts
in a superposition of all possible states and "collapses" to a single state through observation
and constraint propagation.

### Two Models

#### Tile Model (Simple Tiled Model)

**Input:** A set of tiles and explicit adjacency rules (which tiles can be placed next to which,
on each side).

**Best for:** Game levels with a defined tile set (platformers, top-down RPGs, city grids).
The designer creates tiles and rules; WFC handles arrangement.

#### Overlapping Model

**Input:** A small example image. The algorithm extracts all NxN patches from the example and
learns adjacency rules automatically by observing which patches appear next to each other.

**Best for:** Texture generation, organic patterns, artistic styles. No manual rule definition
needed — the algorithm learns from the example.

### Core Algorithm

```
1. INITIALIZE:
   - Create a grid of cells, each in superposition (all tiles are possible)
   - Calculate initial entropy for each cell

2. OBSERVE:
   - Find the cell with the lowest entropy (fewest remaining possibilities)
   - If all cells are collapsed → DONE (success)
   - If any cell has zero possibilities → CONTRADICTION (backtrack or restart)
   - Collapse this cell: choose one tile from its possibilities
     (weighted random selection based on tile frequency/weight)

3. PROPAGATE:
   - For each neighbor of the collapsed cell:
     - Remove any tile options that violate adjacency constraints with the
       collapsed tile
     - If a neighbor's possibilities changed, add its neighbors to the
       propagation queue
   - Continue until the queue is empty (all constraints are satisfied)

4. REPEAT from step 2
```

### Entropy

Entropy measures uncertainty. A cell with many possible tiles has high entropy; a cell with
one possible tile has zero entropy (it's already determined).

**Shannon entropy formula:**
```
H = -sum(w_i * log(w_i)) / sum(w_i) + log(sum(w_i))
```
where `w_i` is the weight (frequency) of tile `i`.

**Simplified:** For unweighted tiles, entropy approximately equals the count of remaining
possible tiles. The algorithm always observes the lowest-entropy cell first — this is the
heuristic that makes WFC work well (most constrained first).

### Propagation (Arc Consistency)

When a cell is collapsed, propagation enforces arc consistency (AC-3 algorithm):

1. For each tile remaining in a neighbor's possibility set, check if at least one tile in the
   collapsed cell's set supports it (according to adjacency rules)
2. If no supporting tile exists, remove the unsupported tile from the neighbor
3. If the neighbor's set changed, propagate to *its* neighbors
4. Propagation is the expensive part — can cascade across the entire grid

### Backtracking on Contradiction

A contradiction occurs when propagation leaves a cell with zero possibilities. Options:
- **Restart:** Discard everything and start over. Simple but wasteful.
- **Backtracking:** Undo the most recent collapse and try a different tile. Can use a stack of
  saved states or copy-on-write grid snapshots.
- **Intelligent backtracking:** Track which collapse caused the contradiction (conflict-directed
  backjumping) and undo only that decision.

**In practice:** Most WFC implementations use restart on contradiction. The algorithm is fast
enough that restarts are cheap, and contradictions are rare with well-designed tile sets.

### Performance Optimization

- **Priority queue:** Use a min-heap for entropy to avoid scanning all cells each iteration
- **Sparse propagation:** Only propagate to cells whose neighbors changed (BFS queue)
- **Tile symmetry:** Reduce tile count by handling rotations/reflections programmatically
- **Chunked generation:** Generate the world in chunks, using border constraints to ensure
  chunk-to-chunk consistency
- **Precomputed adjacency:** Store adjacency rules in bitmasks for fast constraint checking

### Practical Implementation Steps

1. **Define your tile set:** Draw tiles with matching edges. Each edge has a "socket" type.
   Tiles connect when their facing edge sockets match.
2. **Define adjacency rules:** For each pair of tiles, for each direction (N/S/E/W), specify
   whether they can be adjacent. Often derived automatically from socket matching.
3. **Assign weights:** More common tiles get higher weights. This controls the "feel" — high
   weight for grass tiles makes grass-dominated landscapes.
4. **Implement the algorithm:** Grid initialization → observe (min entropy) → collapse → propagate
   → repeat.
5. **Handle contradictions:** Start with restart-on-contradiction. Add backtracking if contradiction
   rate is high.
6. **Add constraints:** Pin specific tiles at specific positions (e.g., force an entrance tile at
   the bottom, boss room at the top).

### WFC + Hand-Placed Constraints (Hybrid)

The most practical approach for game development: designers manually place key elements (entrance,
exit, boss room, checkpoints), then WFC fills in the rest of the level while respecting those
constraints.

**How it works:**
1. Pre-collapse specific cells to designer-chosen tiles
2. Run initial propagation from these pinned cells (eliminates many possibilities early)
3. Run standard WFC on the remaining uncollapsed cells
4. Result: a level that respects the designer's intent while being procedurally varied

**This is the approach used by Townscaper and Bad North.**

### WFC Tools and Libraries

| Tool / Library         | Platform       | Model     | Notes                                        |
|------------------------|----------------|-----------|----------------------------------------------|
| mxgmn/WaveFunctionCollapse | C# (reference) | Both | Original reference implementation             |
| Tessera               | Unity          | Tile      | Visual editor for tile constraints             |
| WFC for Godot         | Godot          | Tile      | GDScript / C# plugin                          |
| wfc-rs                | Rust           | Both      | High-performance Rust implementation           |
| fastwfc               | C++ / Python   | Both      | Optimized C++ with Python bindings             |
| BorisTBrave's DeBroglie| C#            | Both      | Advanced features: backtracking, constraints   |

**Games using WFC:** Bad North, Caves of Qud, Townscaper, Dead Static Drive, The Matrix Awakens.

**Reference:** [mxgmn/WaveFunctionCollapse](https://github.com/mxgmn/WaveFunctionCollapse)
| [Robert Heaton — WFC Explained Very Clearly](https://robertheaton.com/2018/12/17/wavefunction-collapse-algorithm/)
| [BorisTheBrave — WFC Tips and Tricks](https://www.boristhebrave.com/2020/02/08/wave-function-collapse-tips-and-tricks/)

---

## Procedural Content Types

### Items / Loot

#### Affix Systems (Diablo-Style)

The gold standard for procedural loot, pioneered by Diablo (1997) and refined in Diablo II (2000).

**Structure:** `[Prefix] + Base Item + [Suffix]`
- Example: **Glowing** *Ring* **of the Mind** (prefix = Glowing, suffix = of the Mind)
- Each affix provides one or more stat modifiers

**Generation rules (Diablo II model):**
- **Magic items:** Up to 1 prefix + 1 suffix
  - 50% chance: suffix only
  - 25% chance: prefix only
  - 25% chance: both prefix and suffix
- **Rare items:** 3-6 random affixes (max 3 prefixes, max 3 suffixes)
  - Equal 25% chance for 3, 4, 5, or 6 affixes
- **Unique items:** Fixed affixes defined by the designer (not procedurally generated)
- **Set items:** Fixed base stats + set bonus when wearing multiple pieces

**Affix selection:**
1. Build the pool of eligible affixes (filtered by item type, item level, and affix group)
2. Each affix has a **frequency** (weight) value
3. Probability of selecting an affix = `affix_frequency / sum(all_eligible_frequencies)`
4. **Group exclusion:** Affixes belong to groups (e.g., "+Mana" group). Only one affix per group
   can appear on an item — prevents "+10 Mana" and "+20 Mana" stacking.
5. No duplicate affixes on the same item

#### Rarity Tiers

| Tier       | Color (convention) | Generation                                | Example System        |
|------------|--------------------|-------------------------------------------|-----------------------|
| Common     | White / Gray       | Base stats only, no affixes               | Most drops             |
| Uncommon   | Green              | 1-2 minor affixes                         | Low magic bonus        |
| Rare       | Blue / Yellow      | 3-4 affixes, higher stat ranges           | Named items            |
| Epic       | Purple             | 5-6 affixes, expanded affix pool          | Harder content drops   |
| Legendary  | Orange / Gold      | Fixed unique affixes + special abilities   | Boss drops, quests     |
| Mythic     | Red                | Strongest fixed affixes + build-defining   | End-game only          |

**Weight tables:** Each rarity has a base drop weight. Drop probability is modified by:
- Monster level / difficulty
- Monster type (bosses have higher legendary weight)
- Player magic find stat
- Area-specific loot tables

#### Procedural Stat Generation

Stats are rolled within ranges defined by the affix:
```
affix: "of Strength"
  stat: strength
  min_value: 5
  max_value: 20
  eligible_items: [armor, ring, amulet]
  required_level: 10
  group: "strength_bonus"
  frequency: 15
```

**Constraint systems prevent degenerate items:**
- Stat caps per item slot
- Budget systems (total stat points allocated, distributed across affixes)
- Level-gated affixes (powerful affixes only appear on high-level items)
- Slot restrictions (weapon affixes don't appear on armor)

#### Visual Variation

Procedural visual variation without unique art assets:
- **Color shifts:** HSV rotation applied to base texture. Rarity can influence hue (legendary = golden tint)
- **Material swaps:** Base mesh with interchangeable material slots (iron → steel → mithril)
- **Model component swaps:** Modular items (blade + guard + pommel) with component pools
- **Particle effects:** Rarity-based particle systems (common = none, legendary = glowing aura)
- **Procedural patterns:** Apply noise-based patterns to item surfaces (Damascus steel, wood grain)

**Reference:** [Diablo Wiki — Item Generation Tutorial](https://diablo2.diablowiki.net/Item_Generation_Tutorial)
| Borderlands (> 1 million procedural guns) | Path of Exile (deep affix + crafting system)

---

### Names and Text

#### Markov Chains

**How it works:** Build a statistical model from a corpus of example names. For each sequence of
N characters (or phonemes), record the probability distribution of the next character. Generate
new names by starting with a random seed and repeatedly sampling the next character from the
learned distribution.

**Parameters:**
- **Order (N):** Length of the context window. Higher = more similar to training data.
  - Order 2: Very random, sometimes unpronounceable
  - Order 3: Good balance of novelty and readability
  - Order 4+: Very close to original names, less novel

**Example (order 2, trained on fantasy names):**
```
Training: "Aragorn", "Arwen", "Gandalf", "Gimli", "Legolas"
Generate: "Arwenalf" (plausible), "Gimlego" (plausible), "Argor" (plausible)
```

**Best for:** Character names, place names, species names. Works for any language if trained on
appropriate corpus.

#### Context-Free Grammars (Tracery)

**What it is:** A rule-based text generation system where named symbols expand into random
selections from predefined lists, which can themselves contain other symbols.

**Tracery** (by Kate Compton) is the most popular implementation for games.

**Example grammar:**
```json
{
  "origin": ["The #adjective# #creature# #action# the #place#."],
  "adjective": ["ancient", "fearsome", "cunning", "ethereal"],
  "creature": ["dragon", "sphinx", "wraith", "golem"],
  "action": ["guards", "haunts", "protects", "destroyed"],
  "place": ["temple", "forest", "mountain", "crypt"]
}
```

**Output examples:**
- "The fearsome sphinx guards the temple."
- "The ethereal wraith haunts the crypt."
- "The cunning dragon destroyed the mountain."

**Features:**
- Nested expansion (symbols within symbols)
- Modifiers: `.s` (pluralize), `.ed` (past tense), `.capitalize`, `.a` (a/an)
- Memory/actions: save generated values for consistency within a text
  (`"#[hero:#name#]story#"` — save a random name, then use `#hero#` throughout the story)

**Best for:** Item descriptions, NPC dialogue, quest text, lore entries, random encounters.

**Reference:** [Tracery on GitHub](https://github.com/galaxykate/tracery)

#### Template-Based Generation

The simplest approach: predefined sentences with variable slots.

```
"{enemy_name} has been terrorizing {location}. Bring me {count} {item} as proof of your victory."
```

**Advantages:** Full control over grammar and tone. Easy to localize.
**Disadvantages:** Limited variety. Players notice patterns quickly.

**Enhancement:** Combine with Markov/Tracery for variable slot fillers, and use multiple template
pools sorted by quest type, NPC personality, and context.

#### LLM-Augmented Text Generation

Modern games are beginning to use large language models for real-time text generation.

**Approaches:**
- **Runtime generation:** Query a local or API-based LLM for dialogue, item descriptions, lore.
  Requires careful prompt engineering and output filtering.
- **Offline generation:** Use LLMs to bulk-generate text during development, then curate and
  integrate the best results. Keeps runtime simple while leveraging AI creativity.
- **Hybrid:** Template structure with LLM-generated fills. Templates ensure grammatical
  correctness and game logic compliance; LLMs add variety and personality.

**Challenges:** Consistency (LLMs may contradict established lore), latency (runtime queries add
delay), content moderation, cost (API calls), and reproducibility (same seed should produce same
content for multiplayer consistency).

---

### Quests / Missions

#### Template-Based Quest Generation

Define quest templates as data structures:

```
QuestTemplate:
  type: "kill"
  title: "Eliminate the {enemy}"
  description: "{npc} needs you to defeat {count} {enemy} in {location}."
  objectives:
    - type: "kill"
      target: "{enemy}"
      count: "{count}"
  rewards:
    - type: "xp"
      amount: "{count * enemy.xp_value}"
    - type: "gold"
      amount: "{count * enemy.gold_value}"
  prerequisites:
    - player_level: ">= {enemy.level - 2}"
```

**Quest type taxonomy:**
- Kill (defeat N enemies)
- Fetch (collect N items from location/enemies)
- Escort (protect NPC from A to B)
- Deliver (carry item from NPC A to NPC B)
- Explore (visit N locations)
- Defend (protect location for N waves/time)
- Craft (create item using specific materials)
- Talk (dialogue chain with multiple NPCs)

#### Graph-Based Quest Structures

Model quests as directed graphs where nodes are objectives and edges are dependencies.

**Linear:** A → B → C → D (simple progression)
**Branching:** A → (B or C) → D (player choice)
**Parallel:** A → (B and C) → D (complete both in any order)
**Nested:** A → [subquest: X → Y → Z] → B (quest within a quest)

**CONAN System** (academic): Uses automated planning to generate quest graphs from a world state.
Takes world description (characters, locations, items, relationships) and produces novel quest
sequences based on character motivations and world constraints.

#### Motivation-Action-Reward Framework

Structure procedural quests around three pillars:

1. **Motivation:** Why does the quest giver need help? (threat, desire, curiosity, duty)
2. **Action:** What must the player do? (derived from quest type taxonomy)
3. **Reward:** What does the player get? (scaled to difficulty and player level)

**Motivation drives variety:** The same "kill" quest feels different when motivated by revenge
("That beast killed my family") vs. duty ("The king commands it") vs. curiosity ("I need a
specimen for my research").

#### Dynamic Quest Adaptation

Modern procedural quest systems adapt to player behavior:
- **Skill-based:** If the player excels at combat, generate more combat quests. If they prefer
  stealth, generate infiltration quests.
- **Narrative-based:** Track player choices and generate quests that reference/follow up on
  previous decisions.
- **World-state-based:** Quests react to world conditions — if the player caused a famine by
  burning crops, NPCs generate quests related to food scarcity.
- **Pacing-based:** If the player has done many combat quests in a row, generate a
  dialogue/puzzle quest for variety.

**Reference:** [Procedural Branching Quest Generation](https://www.sciencedirect.com/science/article/pii/S1875952122000155)
| [CONAN — Procedural Quest Generation](https://arxiv.org/abs/1808.06217)
| [StoryWorld — Variety and Believability](https://dl.acm.org/doi/fullHtml/10.1145/3582437.3587181)

---

### Worlds / Maps

#### Biome Generation (Voronoi + Noise)

**Approach (Amit Patel / Red Blob Games):**
1. Scatter seed points using Poisson disk sampling (even distribution with minimum spacing)
2. Compute Voronoi diagram from seed points — each cell becomes a map region
3. Apply Lloyd relaxation (1-3 iterations) to regularize cell shapes
4. Generate elevation using noise + distance-from-center falloff (island shape)
5. Generate moisture using noise + distance-from-water
6. Assign biomes using Whittaker diagram (elevation → temperature, moisture → precipitation)
7. Rivers: trace downhill paths from high-elevation cells to the coast

**Why Voronoi:** Unlike grid-based maps, Voronoi cells have irregular shapes that look natural.
No visible grid artifacts. Edges between cells naturally form ridgelines and watershed boundaries.

**Reference:** [Red Blob Games — Polygonal Map Generation](https://www.redblobgames.com/)
| [Mapgen4](https://github.com/redblobgames/mapgen4)

#### River / Road Network Generation

**Rivers:**
- Trace from high elevation to low, following steepest descent
- Merge streams when paths converge (drainage tree)
- Width increases with drainage area
- Meander by adding noise to the path
- Rivers terminate at ocean or lakes (depression filling)
- Red Blob Games approach: build a drainage tree using modified BFS with noise-weighted priority

**Roads:**
- A* pathfinding between settlements
- Cost function: `base_cost + slope_penalty + water_crossing_penalty`
- Smooth resulting path with Catmull-Rom splines
- Flatten terrain under road (carve a gentle grade)
- T-junctions and intersections where roads meet
- Highway hierarchy: major roads connect cities, minor roads connect towns/villages

**L-System roads:** Formal grammar approach where road segments grow according to production
rules. Parameters control branching angle, segment length, population-density seeking behavior.
Good for city street grids and suburban sprawl patterns.

**Reference:** [Procedural Generation for Dummies: Roads](https://martindevans.me/game-development/2015/12/11/Procedural-Generation-For-Dummies-Roads/)

#### Settlement Placement

**Scoring function approach:**
```
score(location) = water_proximity
                + flat_terrain_bonus
                + arable_land_bonus
                + strategic_value (chokepoints, harbors, crossroads)
                - distance_penalty (too close to other settlements)
                + trade_route_proximity
```

1. Evaluate score for all candidate locations (sampled via Poisson disk or grid)
2. Place the highest-scoring settlement
3. Update scores (nearby candidates get distance penalties)
4. Repeat until desired number of settlements placed

**Settlement sizing:** Population proportional to resource richness of surrounding area.
Larger settlements get walls, markets, temples. Smaller ones get farms, inns, shrines.

#### Points of Interest Distribution (Poisson Disk)

Poisson disk sampling ensures points are randomly distributed but maintain a minimum distance
from each other — no clumping, no large empty regions.

**Bridson's Algorithm (O(n) expected time):**
1. Place a random initial point
2. For each active point, generate k candidate points (typically k=30) at distance [r, 2r]
3. For each candidate, check if it's at least distance r from all existing points
   (use a background grid for O(1) neighbor lookup)
4. If valid, add the candidate as a new active point
5. If all k candidates fail, deactivate the point
6. Continue until no active points remain

**Applications:** Placing trees, rocks, buildings, dungeons, quest markers, treasure caches —
anything that should be evenly but naturally distributed across a landscape.

**Reference:** [Dev.Mag — Poisson Disk Sampling](http://devmag.org.za/2009/05/03/poisson-disk-sampling/)

---

### Procedural City Generation

#### Street Network Generation

**Tensor field method:**
1. Define a tensor field over the city area (encodes preferred street directions)
2. Trace streamlines through the tensor field (these become streets)
3. Near city centers: radial tensor field → radial street pattern
4. In suburbs: grid-aligned tensor field → rectangular street grid
5. Blend tensor fields by weighted average at boundaries

**L-System method:**
1. Start with a seed road segment
2. Apply growth rules:
   - Extend road forward
   - Branch at intersections (90-degree for grid, other angles for organic)
   - Terminate at water/terrain boundaries
3. Parameters: branch probability, segment length, grid alignment strength

**Reference:** [CityGen — Interactive Procedural City Generation](https://www.researchgate.net/publication/357658334_Citygen_An_Interactive_System_for_Procedural_City_Generation)

#### Building Lot Division

After streets are placed, the space between streets is divided into building lots:
1. Identify city blocks (polygons bounded by streets)
2. Recursively subdivide blocks into lots using BSP or OBB (oriented bounding box) splitting
3. Lot size varies by zone type (commercial = large, residential = small)
4. Set back from streets by a consistent margin (sidewalk width)

#### Building Generation

**Shape grammar approach:**
1. Start with a box filling the lot
2. Apply rules: add floors, extrude roof, add windows, add entrance
3. Style parameters: window density, roof type, material, floor count
4. Zone-dependent: commercial = glass + steel, residential = brick + shingle
5. LOD: distant buildings are simple boxes; close buildings get full detail

**Notable game:** Townscaper uses a Voronoi-based system where buildings organically grow from
placed nodes, with procedural rules for arches, bridges, stairs, and rooftop gardens.

---

### Music (Procedural)

#### Algorithmic Composition Approaches

**Rule-based systems:**
- Define musical rules: key, scale, chord progressions, rhythmic patterns
- Generate melodies by sampling notes from the current chord/scale
- Apply constraints: melodic contour (ascending/descending tendency), interval limits,
  rhythmic regularity, phrase structure (question-answer)

**Markov chain melodies:**
- Train on a corpus of existing melodies (MIDI data)
- Build transition probabilities between notes (or note sequences)
- Generate by sampling from the trained model
- Order 1: very random; Order 2-3: recognizable style; Order 4+: near-plagiarism

**Layered adaptive music:**
1. Define musical layers: drums, bass, harmony, melody, atmosphere
2. Each layer has multiple variations at different intensity levels
3. Game state (combat, exploration, tension) selects which layers/variations are active
4. Crossfade between variations for smooth transitions

#### Adaptive Procedural Music Systems

**Horizontal re-sequencing:** Multiple pre-composed segments that can play in variable order
based on game state. Segments share key/tempo for seamless transitions.

**Vertical layering:** All layers play simultaneously but are mixed in/out. Combat adds drums
and brass; exploration emphasizes strings and ambient pads.

**Quartz (Unreal Engine):**
- Built-in procedural music system in Unreal Engine
- Generates non-looping music in real-time
- Used in Fortnite for a 10-hour non-repeating "downtime" music experience
- Quantizes events to musical timing for synchronized audio

**AutoMusic (Unity):**
- Generates music in real-time directly in Unity
- No pre-composed audio required
- Parameters control mood, intensity, genre

**Notable game implementations:**
- **Rez Infinite:** Quantizes player actions to EDM timing grid
- **Spore:** Music evolves as the player's creature evolves
- **No Man's Sky:** 65daysofstatic composed stems that are procedurally arranged
- **Crypt of the NecroDancer:** Gameplay synced to procedural music beat

**Reference:** [Unreal Engine — Procedural Music with Quartz](https://www.unrealengine.com/en-US/tech-blog/procedural-music-generation-with-quartz)
| [Experience-Driven Procedural Music Generation](https://www.researchgate.net/publication/260583920_Experience-Driven_Procedural_Music_Generation_for_Games)

---

### Procedural Animation

#### Inverse Kinematics (IK)

**What it is:** Given a desired end-effector position (e.g., foot placement), calculate the joint
angles needed to reach it. The reverse of forward kinematics (given joint angles, calculate end
position).

**Common IK algorithms:**
- **FABRIK (Forward And Backward Reaching IK):** Iteratively adjusts joint positions. Fast,
  handles multiple chains, easy to implement. Works by alternately reaching from end to base
  and base to end.
- **CCD (Cyclic Coordinate Descent):** Rotates each joint one at a time, starting from the end
  effector. Simple but can oscillate.
- **Jacobian methods:** Compute the Jacobian matrix relating joint velocities to end-effector
  velocity. Accurate but computationally expensive.
- **Gradient descent:** Minimize the distance between current and target end-effector position
  by adjusting joint angles along the error gradient. Works for exotic riggings (spider legs,
  tentacles).

**Game applications:**
- Foot placement on uneven terrain (characters step on slopes/stairs naturally)
- Head tracking (character looks at points of interest)
- Hand placement (grabbing ledges, holding weapons at correct positions)
- Spider/creature leg placement (procedural walking on any surface)

#### Ragdoll Physics

**What it is:** Replace animated skeleton with a physically simulated ragdoll on character death
(or other events). Each bone becomes a rigid body connected by joints with angular constraints.

**Implementation:**
1. Define rigid bodies for major bones (head, torso, upper arm, lower arm, thigh, calf)
2. Connect with constrained joints (hinge for knees/elbows, ball-socket for hips/shoulders)
3. Set angular limits to prevent unnatural poses
4. On activation: transfer current animation velocity to rigid bodies, enable physics simulation
5. Optional: blend between animation and ragdoll for partial ragdoll effects (hit reactions)

#### Procedural Locomotion

**Approaches:**
- **Target-based foot placement:** Cast rays from hip to ground, place feet at intersection
  points using IK. Alternate legs in a gait pattern.
- **Gait scheduling:** Define phase offsets for each leg (walk = alternating, trot = diagonal
  pairs, gallop = front-then-back). Trigger step when target position diverges too far from
  current foot position.
- **Spring-mass body dynamics:** Simulate the body as a spring-mass system. When the body moves
  forward, legs reach forward to keep balance. Creates natural weight shifting.

**Spider/multi-legged walking:**
1. Define "rest positions" for each leg relative to the body
2. As the body moves, track how far each foot is from its rest position
3. When a foot exceeds the step threshold, initiate a step:
   - Predict the new rest position based on body velocity
   - Animate the foot along an arc (up-forward-down) to the new position using IK
4. **Alternation rules:** Never move adjacent legs simultaneously. Use a phase offset pattern
   (e.g., legs 1,3,5,7 step while 2,4,6,8 are planted, then swap)

**Notable games:**
- **Spore:** User-created creatures automatically animate all actions
- **Rain World:** Slugcat uses procedural animation for organic movement
- **Grow Home:** Plant-climbing robot uses procedural IK for all limb placement
- **Overgrowth:** Rabbit character uses procedural combat animations

**Reference:** [Alan Zucconi — Procedural Animations](https://www.alanzucconi.com/2017/04/17/procedural-animations/)
| [Wall-Walking Spider IK](https://github.com/PhilS94/Unity-Procedural-IK-Wall-Walking-Spider)

---

## Key Resources

### Websites

| Resource | URL | Specialty |
|----------|-----|-----------|
| **Red Blob Games** (Amit Patel) | [redblobgames.com](https://www.redblobgames.com/) | The gold standard. Interactive tutorials on noise, terrain, pathfinding, hex grids, Voronoi maps. Mapgen4 is a real-time procedural map generator. |
| **RogueBasin** | [roguebasin.com](https://www.roguebasin.com/) | Comprehensive wiki of roguelike algorithms. BSP, cellular automata, field of view, pathfinding, dungeon generation. The algorithm reference library. |
| **The Book of Shaders** | [thebookofshaders.com](https://thebookofshaders.com/) | Interactive guide to GLSL shaders. Chapters 11-13 cover noise, fBm, and cellular noise with live-editable code. |
| **Inigo Quilez** | [iquilezles.org](https://iquilezles.org/) | Definitive articles on signed distance functions, domain warping, fBm, and procedural modeling. Math-heavy but visually stunning. |
| **PCG Wiki** | [pcg.wikidot.com](http://pcg.wikidot.com/) | Academic-oriented procedural content generation wiki. Algorithms, references, taxonomies. |
| **Sebastian Lague** | [YouTube channel](https://www.youtube.com/c/SebastianLague) | Video tutorials: hydraulic erosion, marching cubes, mesh generation, solar system simulation. Code on GitHub. |
| **Catlike Coding** | [catlikecoding.com](https://catlikecoding.com/) | Unity-focused tutorials on noise, mesh generation, rendering. Step-by-step with complete code. |
| **r/proceduralgeneration** | [reddit.com/r/proceduralgeneration](https://www.reddit.com/r/proceduralgeneration/) | Active community. Showcases, discussions, algorithm comparisons, beginner questions. |

### Books

| Title | Authors | Year | Focus |
|-------|---------|------|-------|
| **Procedural Generation in Game Design** | Tanya X. Short, Tarn Adams (eds.) | 2017 | 23 chapters by different authors. Covers dungeon generation, music, narrative, loot, world building. Accessible and practical. |
| **Procedural Content Generation in Games** | Noor Shaker, Julian Togelius, Mark J. Nelson | 2016 | Academic textbook. Search-based PCG, grammar-based, constraint-based. Free online: [pcgbook.com](http://pcgbook.com/) |
| **Hands-On Rust** | Herbert Wolverson | 2022 | Learn Rust by building a roguelike. Covers BSP, cellular automata, drunkard's walk, WFC, prefabs. Practical and code-heavy. |
| **Texturing & Modeling: A Procedural Approach** | Ebert, Musgrave, Peachey, Perlin, Worley | 2003 | The bible of procedural texturing. Perlin noise, Worley noise, fBm, turbulence, solid texturing. Technical reference. |
| **Real-Time Rendering** | Akenine-Moller, Haines, Hoffman | 2018 (4th ed.) | Chapter on procedural texturing and terrain. Industry-standard rendering reference. |

### Libraries and Tools

| Library | Language | Features |
|---------|----------|----------|
| **FastNoiseLite** | C/C++/C#/Java/HLSL/GLSL | All noise types (Perlin, Simplex, OpenSimplex2, Cellular/Worley, Value). fBm, ridged, domain warping. Single header file. GPU-ready. |
| **libnoise** | C++ | Perlin, ridged, Voronoi, turbulence. Module system for combining noise. Heightmap output. |
| **noise-rs** | Rust | Perlin, Simplex, Worley, Value, fBm, ridged, turbulence. Composable noise modules. |
| **opensimplex** | Python | OpenSimplex noise 2D/3D/4D. Simple API. |
| **Tracery** | JavaScript | Context-free grammar text generation. Widely used in game jams and indie games. |
| **Wave Function Collapse** | C# (reference) | mxgmn's original WFC implementation. Tile model + overlapping model. |
| **FastNoise2** | C++ (SIMD) | SIMD-optimized noise generation. Significantly faster than FastNoiseLite for batch generation. |
| **Mapbox GL** | JavaScript | Terrain rendering and tiling. Uses noise for procedural terrain in web contexts. |

### Academic Papers (Foundational)

| Paper | Authors | Year | Contribution |
|-------|---------|------|--------------|
| "An Image Synthesizer" | Ken Perlin | 1985 | Introduced Perlin noise |
| "Improving Noise" | Ken Perlin | 2002 | Improved Perlin noise (quintic interpolant) |
| "Simplex noise demystified" | Stefan Gustavson | 2005 | Accessible explanation of Simplex noise |
| "A Cellular Texture Basis Function" | Steven Worley | 1996 | Introduced Worley/cellular noise |
| "Wave Function Collapse" | Maxim Gumin | 2016 | WFC algorithm (GitHub, not a paper) |
| "Procedural Modeling of Cities" | Parish & Muller | 2001 | L-system based city generation |
| "Fast Hydraulic Erosion..." | Various | 2019 | GPU-accelerated erosion for games |
| "Terrain Generation Using Procedural Models Based on Hydrology" | Genevaux et al. | 2013 | Hydrology-driven terrain |
| "The Transvoxel Algorithm" | Eric Lengyel | 2010 | Seamless LOD transitions for voxel terrain |

---

## Sources

### Noise Functions
- [Perlin Noise Implementation, Procedural Generation, and Simplex Noise — GarageFarm](https://garagefarm.net/blog/perlin-noise-implementation-procedural-generation-and-simplex-noise)
- [Red Blob Games — Making Maps with Noise](https://www.redblobgames.com/maps/terrain-from-noise/)
- [Red Blob Games — Noise Functions and Map Generation](https://www.redblobgames.com/articles/noise/introduction.html)
- [Perlin Noise — Wikipedia](https://en.wikipedia.org/wiki/Perlin_noise)
- [Noise Functions — GameIdea](https://gameidea.org/2023/12/16/noise-functions/)
- [OpenSimplex Noise — Wikipedia](https://en.wikipedia.org/wiki/OpenSimplex_noise)
- [KdotJPG/OpenSimplex2 — GitHub](https://github.com/KdotJPG/OpenSimplex2)
- [OpenSimplex Noise — Barbe Generative Diary](https://barbegenerativediary.com/en/tutorials/opensimplex-noise/)
- [Worley Noise — Wikipedia](https://en.wikipedia.org/wiki/Worley_noise)
- [The Book of Shaders — More Noise (Voronoi)](https://thebookofshaders.com/12/)
- [Voronoi and Worley Noise — Godot Shaders](https://godotshaders.com/snippet/voronoi/)
- [The Book of Shaders — Fractal Brownian Motion](https://thebookofshaders.com/13/)
- [Inigo Quilez — Domain Warping](https://iquilezles.org/articles/warp/)
- [Inigo Quilez — fBm](https://iquilezles.org/articles/fbm/)
- [Procedural Terrain Generation with fBm — Game Developer](https://www.gamedeveloper.com/programming/sponsored-feature-procedural-terrain-generation-with-fractional-brownian-motion)

### Terrain Generation
- [Sebastian Lague — Hydraulic Erosion](https://sebastian.itch.io/hydraulic-erosion)
- [Nick McDonald — Simple Particle-Based Hydraulic Erosion](https://nickmcd.me/2020/04/10/simple-particle-based-hydraulic-erosion/)
- [Nick McDonald — SoilMachine: Multi-Layer Terrain Erosion](https://nickmcd.me/2022/04/15/soilmachine/)
- [Three Ways of Generating Terrain with Erosion — GitHub](https://github.com/dandrino/terrain-erosion-3-ways)
- [Job Talle — Simulating Hydraulic Erosion](https://jobtalle.com/simulating_hydraulic_erosion.html)
- [Realtime Procedural Terrain Generation — MIT](https://web.mit.edu/cesium/Public/terrain.pdf)
- [AutoBiomes: Procedural Multi-Biome Landscapes — Springer](https://link.springer.com/article/10.1007/s00371-020-01920-7)
- [Whittaker Diagram — PCG Wiki](http://pcg.wikidot.com/pcg-algorithm:whittaker-diagram)
- [Biomes Generation and Rendering — Azgaar](https://azgaar.wordpress.com/2017/06/30/biomes-generation-and-rendering/)
- [Transvoxel Algorithm](https://transvoxel.org/)
- [Marching Cubes on Unity 3D — GitHub](https://github.com/Javier-Garzo/Marching-cubes-on-Unity-3D)
- [Terrain LOD Papers — VTerrain](http://vterrain.org/LOD/Papers/)
- [CDLOD Paper](https://aggrobird.com/files/cdlod_latest.pdf)

### Dungeon / Level Generation
- [RogueBasin — Basic BSP Dungeon Generation](https://www.roguebasin.com/index.php/Basic_BSP_Dungeon_generation)
- [RogueBasin — Cellular Automata Cave Generation](https://www.roguebasin.com/index.php/Cellular_Automata_Method_for_Generating_Random_Cave-Like_Levels)
- [Jeremy Kun — Cellular Automaton for Cave Generation](https://www.jeremykun.com/2012/07/29/the-cellular-automaton-method-for-cave-generation/)
- [Antonios Liapis — PCG Book Chapter: Dungeon Generation](https://antoniosliapis.com/articles/pcgbook_dungeons.php)
- [Procedural Dungeon Generation Algorithm — Game Developer](https://www.gamedeveloper.com/programming/procedural-dungeon-generation-algorithm)
- [Dungeon Generation — PCG Wiki](http://pcg.wikidot.com/pcg-algorithm:dungeon-generation)
- [BSP Dungeon Generation — Eskerda](https://eskerda.com/bsp-dungeon-generation/)
- [Cogmind — Procedural Map Generation](https://www.gridsagegames.com/blog/2014/06/procedural-map-generation/)
- [Survey of Procedural Dungeon Generation (PDF)](https://www.sbgames.org/sbgames2019/files/papers/ComputacaoFull/198359.pdf)
- [Roguelike Tutorial in Rust — Section 3: Generating Maps](https://bfnightly.bracketproductions.com/chapter23-prefix.html)
- [Envato Tuts+ — Cave Levels with Cellular Automata](https://code.tutsplus.com/generate-random-cave-levels-using-cellular-automata--gamedev-9664t)

### Wave Function Collapse
- [mxgmn/WaveFunctionCollapse — GitHub (Reference Implementation)](https://github.com/mxgmn/WaveFunctionCollapse)
- [Robert Heaton — WFC Explained Very Clearly](https://robertheaton.com/2018/12/17/wavefunction-collapse-algorithm/)
- [BorisTheBrave — WFC Tips and Tricks](https://www.boristhebrave.com/2020/02/08/wave-function-collapse-tips-and-tricks/)
- [WFC in Excalibur.js](https://excaliburjs.com/blog/Wave%20Function%20Collapse/)
- [DEV Community — The Fascinating WFC Algorithm](https://dev.to/kavinbharathi/the-fascinating-wave-function-collapse-algorithm-4nc3)
- [Marian42 — Infinite Procedural City with WFC](https://marian42.de/article/wfc/)
- [WFC for Roguelikes — Rust Tutorial](https://bfnightly.bracketproductions.com/chapter_33.html)
- [WFC in Unity — PVS-Studio](https://pvs-studio.com/en/blog/posts/csharp/1027/)
- [UpRoom Games — Wave Function Collapse](https://www.uproomgames.com/dev-log/wave-function-collapse)

### Items / Loot
- [Diablo Wiki — Item Generation Tutorial](https://diablo2.diablowiki.net/Item_Generation_Tutorial)
- [Diablo Wiki — Affixes](https://www.diablowiki.net/Affix)
- [Pure Diablo — Item Generation](https://www.purediablo.com/diablo-2/item-generation)
- [Rule-based Procedural Generation of Items in RPGs — ResearchGate](https://www.researchgate.net/publication/320747216_Rule-based_Procedural_Generation_of_Item_in_Role-playing_Game)

### Text / Names
- [Tracery — GitHub (Kate Compton)](https://github.com/galaxykate/tracery)
- [Tracery: An Author-Focused Generative Text Tool — ResearchGate](https://www.researchgate.net/publication/300137911_Tracery_An_Author-Focused_Generative_Text_Tool)
- [Comp Form — Text Generation](https://compform.net/text/)

### Quests / Narrative
- [CONAN: Procedural Quest Generation — arXiv](https://arxiv.org/abs/1808.06217)
- [Procedural Branching Quest Generation — ScienceDirect](https://www.sciencedirect.com/science/article/pii/S1875952122000155)
- [StoryWorld: Quest Generation with Variety and Believability — ACM](https://dl.acm.org/doi/fullHtml/10.1145/3582437.3587181)
- [QuestVille: Procedural Quest Generation Using NLP — ACM](https://dl.acm.org/doi/abs/10.1145/3582437.3587188)
- [AI-Powered Procedural Quest Generation — DaydreamSoft](https://www.daydreamsoft.com/blog/ai-powered-procedural-quest-generation-transforming-narrative-depth-in-modern-games)

### World / Map Generation
- [Red Blob Games — Procedural River Drainage Basins](https://www.redblobgames.com/x/1723-procedural-river-growing/)
- [Red Blob Games — Mapgen4 (GitHub)](https://github.com/redblobgames/mapgen4)
- [Procedural Generation for Dummies: Roads](https://martindevans.me/game-development/2015/12/11/Procedural-Generation-For-Dummies-Roads/)
- [Poisson Disk Sampling — Dev.Mag](http://devmag.org.za/2009/05/03/poisson-disk-sampling/)
- [Poisson Disk Sampling — GameIdea](https://gameidea.org/2023/12/27/poisson-disk-sampling/)
- [Procedural L-System Road Networks (PDF)](https://liu.diva-portal.org/smash/get/diva2:1467574/FULLTEXT01.pdf)

### Cities
- [CityGen: Interactive Procedural City Generation — ResearchGate](https://www.researchgate.net/publication/357658334_Citygen_An_Interactive_System_for_Procedural_City_Generation)
- [City Generator by ProbableTrain — itch.io](https://probabletrain.itch.io/city-generator)
- [Procedural City Generation Beyond Game Development — ResearchGate](https://www.researchgate.net/publication/328944888_Procedural_city_generation_beyond_game_development)

### Music
- [Unreal Engine — Procedural Music with Quartz](https://www.unrealengine.com/en-US/tech-blog/procedural-music-generation-with-quartz)
- [Experience-Driven Procedural Music Generation — ResearchGate](https://www.researchgate.net/publication/260583920_Experience-Driven_Procedural_Music_Generation_for_Games)
- [Brief History of Machine-Assisted Music in Games — Medium](https://medium.com/the-sound-of-ai/a-brief-history-of-machine-assisted-music-in-video-games-4f249d6b7ef5)
- [AutoMusic: Procedural Music Generation — Unity Discussions](https://discussions.unity.com/t/released-automusic-procedural-music-generation/943334)
- [Dynamic Procedural Music from NPC Attributes — ACM](https://dl.acm.org/doi/10.1145/3402942.3409785)

### Animation
- [Alan Zucconi — Introduction to Procedural Animations](https://www.alanzucconi.com/2017/04/17/procedural-animations/)
- [Procedural Animation in Video Games: A Guide — Bluebird International](https://bluebirdinternational.com/procedural-animation/)
- [Procedural Animation — Wikipedia](https://en.wikipedia.org/wiki/Procedural_animation)
- [Unity Procedural IK Wall-Walking Spider — GitHub](https://github.com/PhilS94/Unity-Procedural-IK-Wall-Walking-Spider)
- [Procedural Creature Generation and Animation for Games (PDF)](https://nccastaff.bournemouth.ac.uk/jmacey/MastersProject/MSc22/01/ProceduralCreatureGenerationandAnimationforGames.pdf)
- [Breathing Life into Games: Procedural Animation — Wayline](https://www.wayline.io/blog/procedural-animation-techniques)

### General / Overviews
- [Red Blob Games — Main Site](https://www.redblobgames.com/)
- [RogueBasin — Dungeon-Building Algorithm](https://www.roguebasin.com/index.php/Dungeon-Building_Algorithm)
- [Roguelike Dev Resources — GitHub](https://github.com/marukrap/RoguelikeDevResources)
- [Procedural Generation — Wikipedia](https://en.wikipedia.org/wiki/Procedural_generation)
- [List of Games Using Procedural Generation — Wikipedia](https://en.wikipedia.org/wiki/List_of_games_using_procedural_generation)
- [Procedural Content Generation for Games: A Survey (PDF)](https://atlarge-research.com/pdfs/2013-hendrikx-procedural.pdf)
