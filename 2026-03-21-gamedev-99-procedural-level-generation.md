# Procedural Level Generation — Deep Research (#99)

**Date:** 2026-03-21
**Scope:** Procedural level generation algorithms, techniques, case studies, quality metrics, and testing
**Distinction:** This covers *level generation* specifically — spatial layout, room connectivity, encounter placement — distinct from general procgen (#24) which covers broader content generation (items, narratives, textures, etc.)
**Confidence:** HIGH — well-documented domain with 15+ years of academic research and shipped commercial implementations

---

## Table of Contents

1. [Room-and-Corridor Algorithms](#1-room-and-corridor-algorithms)
2. [Constraint-Based Generation](#2-constraint-based-generation)
3. [Template/Prefab Assembly (Spelunky Method)](#3-templateprefab-assembly-spelunky-method)
4. [Guaranteed Solvability](#4-guaranteed-solvability)
5. [Difficulty Scaling in Generated Levels](#5-difficulty-scaling-in-generated-levels)
6. [Genre-Specific Procgen](#6-genre-specific-procgen)
7. [Quality Metrics](#7-quality-metrics)
8. [Case Study: Spelunky Deep Dive](#8-case-study-spelunky-deep-dive)
9. [Case Study: Dead Cells Biomes](#9-case-study-dead-cells-biomes)
10. [Case Study: Hades Room Encounters](#10-case-study-hades-room-encounters)
11. [Testing Procedural Levels at Scale](#11-testing-procedural-levels-at-scale)
12. [ML-Based Level Generation (PCGML)](#12-ml-based-level-generation-pcgml)
13. [Taxonomy and Classification](#13-taxonomy-and-classification)
14. [Key Takeaways](#14-key-takeaways)

---

## 1. Room-and-Corridor Algorithms

The most fundamental family of level generation algorithms. Two primary philosophies: place rooms first and connect them, or carve corridors first and widen sections into rooms.

### 1.1 Binary Space Partitioning (BSP)

BSP is the workhorse of structured dungeon generation. It guarantees non-overlapping rooms and produces clean, readable layouts.

**Algorithm:**
1. Start with the entire dungeon area as the root node of a BSP tree
2. Split the area along a randomly chosen vertical or horizontal line
3. Recursively split each resulting partition until cells reach minimum size (typically w=4, h=4)
4. For each leaf cell, place a room with stochastically chosen corners within the partition boundaries
5. Connect rooms by linking children of the same parent node with corridors

**Strengths:**
- Guaranteed non-overlapping rooms — no collision detection needed
- Hierarchical structure makes corridor routing trivial (connect siblings)
- Produces structured, architecturally readable layouts
- Fast: O(n) where n is number of desired rooms

**Weaknesses:**
- Tends toward rectangular, grid-aligned layouts that can feel predictable
- Corridor routing via parent-child connection reduces intersecting corridors but also reduces organic feel
- Room density is constrained by partition depth

**Variants:**
- **Quadtrees:** Split into four equal quadrants instead of two halves — produces more regular subdivisions
- **Octrees:** 3D extension for volumetric dungeon generation
- **Relaxed BSP:** Allow rooms to bleed slightly across partition boundaries for more organic results

**Implementation: Diablo 1 (Cathedral/Hell Levels)**

Diablo 1 uses a variant of BSP with stage-specific algorithms across its 40x40 tile grid:

- **Cathedral:** Recursive "budding" via `L5roomGen` — starts with 1-3 central 10x10 rooms, then randomly grows new rooms (2, 4, or 6 tiles per side) attached to existing ones. Minimum floor tile threshold triggers restart if not met.
- **Catacombs:** True recursive subdivision — `CreateRoom` divides the 40x40 space into rooms of 4-9 tiles per side. Records hallway connections between adjacent rooms. Draws hallways (width 1-3) with door markers. A "fill voids" operation adds rectangles (5x5 to 12x14) until reaching 700+ floor tiles.
- **Hell:** Mirrors the cathedral approach but constrained to a 20x20 area, then mirrors vertically and horizontally to fill the full 40x40 grid.

The generation uses a two-stage pipeline: predungeon generation (abstract walkability map) followed by tile conversion via marching squares. Set pieces (pre-authored chunks) are pasted verbatim into the otherwise procedural layout.

Sources:
- [Procedural Dungeon Generator — Future Data Lab](https://slsdo.github.io/procedural-dungeon/)
- [Constructive Generation Methods for Dungeons — Liapis](https://antoniosliapis.com/articles/pcgbook_dungeons.php)
- [Procedural Dungeons with BSP in Unity — Wayline](https://www.wayline.io/blog/procedural-dungeons-bsp-unity)
- [Dungeon Generation in Diablo 1 — BorisTheBrave](https://www.boristhebrave.com/2019/07/14/dungeon-generation-in-diablo-1/)

### 1.2 Agent-Based Diggers (Drunkard's Walk and Variants)

Rather than an omniscient architect, agent-based approaches use autonomous "diggers" that carve tunnels through solid rock.

**Stochastic "Blind" Digger:**
- Direction change probability (Pc) starts at 5%, increases by 5% per tile without direction change
- Room placement probability (Pr) starts at 5%, increases by 5% per tile without room placement
- Room dimensions: randomly 3-7 tiles wide and long
- Agent digs until dungeon reaches target size

**Informed "Look-Ahead" Digger:**
- Checks for collisions before placing rooms
- Picks non-intersecting corridors (length 3-7 tiles) when intersection would occur
- Prevents overlaps but may terminate prematurely with incomplete dungeons

**Drunkard's Walk Algorithm:**
- A random walker carves floor tiles as it moves
- Guarantees a connected path from start to end
- Produces cave-like, organic layouts
- Low control over room count or corridor structure

**Strengths:** Organic, unpredictable layouts; simple implementation
**Weaknesses:** Low controllability; may produce degenerate results; hard to guarantee specific structural properties

Source: [Procedural Map Generation — Cogmind](https://www.gridsagegames.com/blog/2014/06/procedural-map-generation/)

### 1.3 Cellular Automata (Cave Generation)

Cellular automata produce organic, cave-like environments that contrast sharply with the rectangular rooms of BSP.

**Core Algorithm:**
1. **Initialization:** Fill the map randomly with ~40-45% walls
2. **Iteration:** Apply the transition rule for n generations
3. **Post-processing:** Handle connectivity

**The 4-5 Rule:** A tile becomes a wall if it was a wall and 4+ of its 8 neighbors were walls, OR if it was not a wall and 5+ of its neighbors were walls.

**Enhanced Two-Radius Rule:**
- R1(p) = wall count within 1 step (8 neighbors)
- R2(p) = wall count within 2 steps
- W'(p) = R1(p) >= 5 || R2(p) <= 2
- Phase 1: 4 iterations with the two-radius rule
- Phase 2: 3 iterations with R1 >= 5 only

**Connectivity Solutions:**
1. **Flood fill:** Pick a random open point, flood fill, convert any unreached open areas back to walls
2. **Horizontal blanking:** Clear a horizontal strip before iterations to prevent vertical wall formation
3. **Tunnel drilling:** After generation, connect isolated caves with carved corridors

**Application:** Brogue uses cellular automata as its primary level generator. The Diablo 1 Cave levels use a variant: start with a 2x2 room near center, recursively expand from edges with 3-4 tile blocks, apply erosion (50% chance per edge tile of being floor).

Sources:
- [Cellular Automata Method for Cave-Like Levels — RogueBasin](https://www.roguebasin.com/index.php/Cellular_Automata_Method_for_Generating_Random_Cave-Like_Levels)
- [Cellular Automaton Method for Cave Generation — Jeremy Kun](https://www.jeremykun.com/2012/07/29/the-cellular-automaton-method-for-cave-generation/)

---

## 2. Constraint-Based Generation

Constraint-based approaches treat level generation as a constraint satisfaction problem (CSP), where the generator must produce output satisfying a set of declarative rules.

### 2.1 Wave Function Collapse (WFC)

WFC is a family of constraint-solving algorithms inspired by quantum mechanics, originally created by Maxim Gumin (2016). It operates like solving a Sudoku puzzle with thousands of valid solutions — randomized guessing transforms a solver into a generator.

**Algorithm Steps:**
1. **Initialization:** Each grid cell has a domain containing all possible tiles
2. **Selection:** Pick the cell with lowest entropy (fewest remaining possibilities) — the "least entropy" heuristic
3. **Collapse:** Randomly choose one tile from that cell's domain, remove all others
4. **Propagation:** Update adjacent cells' domains based on tile compatibility rules (queue-based — only re-evaluate cells adjacent to changed cells)
5. **Repeat** until all cells are determined or a contradiction occurs

**Entropy Calculation:**
For weighted tile distributions: `entropy = -Σ pᵢ log(pᵢ)` where pᵢ is each tile's probability.

**Two Models:**
- **Simple Tiled Model:** Constraints govern adjacent tile pairs. Tiles must match along shared edges. Fast, explicit control.
- **Overlapping Model:** Uses NxN (typically 3x3) pattern constraints extracted from a sample image. Preserves larger-scale structures but is slower and more sensitive to sample characteristics.

**Backtracking:** When a cell's domain becomes empty (contradiction), restore to last save state, remove the failed value, and resume. Rarely needed in practice for tile-based scenarios because randomization usually avoids dead ends.

**Critical Optimizations:**
1. Queue-based propagation — only check constraints involving changed cells
2. Support caching — pre-compute compatibility counts for each cell/tile/direction combination

**Practical Considerations:**
- Works on non-square topologies (hexagonal grids, 3D, arbitrary graphs)
- Large-scale structure often requires additional constraints beyond local adjacency
- Guarantees termination because domain reduction is monotonic

Sources:
- [Wave Function Collapse Explained — BorisTheBrave](https://www.boristhebrave.com/2020/04/13/wave-function-collapse-explained/)
- [WaveFunctionCollapse GitHub — mxgmn](https://github.com/mxgmn/WaveFunctionCollapse)
- [Model Synthesis — Wikipedia](https://en.wikipedia.org/wiki/Model_synthesis)

### 2.2 Answer Set Programming (ASP)

ASP is a declarative logic programming approach where constraints and logical relations define the design space. Solutions (answer sets) are guaranteed to satisfy all constraints.

**Connection to WFC:** WFC has been shown to be equivalent to constraint solving. A surrogate WFC implementation using ASP demonstrates the connection — ASP can express both local adjacency constraints and global design constraints.

**Advantages over WFC:**
- Can express non-local constraints (e.g., "at least 3 rooms must contain treasure")
- Incrementally specify the design space by excluding undesired solutions
- Formal guarantee: all outputs satisfy all declared constraints
- Better for puzzle games where logical consistency is paramount

**Disadvantages:** Slower than purpose-built algorithms; requires expertise in logic programming.

Sources:
- [WaveFunctionCollapse is Constraint Solving in the Wild — Karth & Smith](https://www.semanticscholar.org/paper/210ea2e4a14503db1d39969c7cbb88b7ce4022ea)
- [Enhancing WFC with Design-Level Constraints — FDG 2019](https://dl.acm.org/doi/10.1145/3337722.3337752)

### 2.3 Graph Grammars and Cyclic Dungeon Generation

Joris Dormans' work on graph rewriting represents a paradigm shift from spatial generation to mission-driven generation.

**Two-Stage Process (Dormans & Bakes):**
1. **Graph grammar** generates a mission as a directed graph modeling sequential player tasks
2. **Shape grammar** translates the abstract mission graph into game space geometry

**Cyclic Dungeon Generation (Unexplored):**

Rather than branching trees with dead ends, Unexplored constructs dungeons around cycles — closed loops where players can traverse in multiple directions.

**How it works:**
1. Draw a large circular loop with entrance and goal nodes
2. The entrance and exit divide the loop into two independent arcs
3. Apply transformational grammar rules to insert new nodes into existing cycles
4. Nest secondary lock-and-key cycles within primary paths
5. Create asymmetrical paths with different risk/reward profiles
6. Convert abstract graph to spatial layout via Ludoscope

**Lock-and-Key Types:**
- **Conditional locks:** Require specific keys to unlock
- **Non-conditional locks:** Passable without keys but easier with them
- **Perishable keys:** Consumable items (potions, temporary buffs)
- **Abstract locks:** Enemies as locks, weapons as keys; lava pits with immunity potions

**Solvability:** The cyclic structure inherently guarantees bidirectional paths exist. Locked doors force specific traversal sequences: traverse path A, discover lock, traverse path B to find key, return to path A.

**Spatial Translation Pipeline:**
1. Grid initialization — empty nodes in 2D grid
2. Graph application — cyclic generation rules applied
3. Low-resolution mapping — convert graph to initial tilemap
4. Progressive refinement — multiple passes increase resolution
5. Entity placement — monsters, traps, keys, locks distributed from graph metadata

Sources:
- [Unexplored's Secret: Cyclic Dungeon Generation — Gamedeveloper](https://www.gamedeveloper.com/design/unexplored-s-secret-cyclic-dungeon-generation-)
- [Graph Rewriting for Procedural Level Generation — BorisTheBrave](https://www.boristhebrave.com/2021/04/02/graph-rewriting/)
- [Dungeon Generation in Unexplored — BorisTheBrave](https://www.boristhebrave.com/2021/04/10/dungeon-generation-in-unexplored/)

---

## 3. Template/Prefab Assembly (Spelunky Method)

Template-based generation uses human-authored room chunks assembled procedurally. This is the dominant approach in shipped commercial games because it combines designer control with procedural variety.

### 3.1 Core Concept

The level is divided into a grid of cells. Each cell is filled with a pre-designed template selected based on connectivity requirements. Templates contain internal randomization zones ("chunks") where obstacles, enemies, and items are placed stochastically.

**Advantages:**
- Every room feels hand-crafted because each one *was* hand-crafted
- Designer retains full control over micro-level quality
- Guaranteed playability per template (each template is individually playtested)
- Fast generation — just template selection and random parameter rolls

**Disadvantages:**
- Content-heavy — requires large template libraries to avoid repetition
- Macro-level structure can feel formulaic if the assembly rules are too simple
- Each template is a fixed-cost asset that must be authored and tested

### 3.2 Spelunky's 4x4 Grid System

Spelunky divides each level into a 4x4 grid of 16 rooms. A guaranteed solution path connects the entrance (top row) to the exit (bottom row). Each room has a type determining its connectivity:

- **Type 0:** Not on the solution path — filled with generic templates
- **Type 1:** Left and right exits (horizontal path segment)
- **Type 2:** Left, right, and bottom exits (descending path segment)
- **Type 3:** Left, right, and top exits (ascending connection)

Path generation walks from a random top-row position: 40% chance left, 40% chance right, 20% chance down. When the path hits a side wall, it forces downward movement and reverses direction. This guarantees a traversable path from top to bottom without requiring tile destruction.

Each template is an 8x10 tile matrix with designated randomization zones. After path layout, obstacle placement scans for predefined 5x3 zones and inserts traps, spikes, or webs. Monster spawning scans for valid locations (bricks with adequate empty space) with per-type probability rolls (e.g., 20% giant spider probability, reset to 0 after spawn).

### 3.3 Occupancy-Regulated Extension (ORE)

ORE (Mawhorter et al.) is a more sophisticated chunk-based method supporting mixed-initiative authoring:

1. Choose a random potential player location (occupancy) for chunk placement
2. Select a context-compatible chunk from the library
3. Integrate new chunk with existing geometry
4. Repeat until no valid placements remain
5. Post-process to place objects (power-ups, enemies)

**Control mechanism:** Chunk library composition and probability weights serve as implicit parameters. The designer can pre-place content before the algorithm fills generic spaces — highest designer control among automated methods.

### 3.4 Infinite Mario Bros. (Probabilistic Multi-Pass Generator)

Uses six left-to-right passes with 14 weighted probability events per pass:

1. Ground structure modification (height changes, gap initiation/termination)
2. Background hill placement
3. Static enemies (pipes, cannons) based on platform geometry
4. Moving enemies (koopas, goombas)
5. Unconnected horizontal blocks
6. Coin distribution

**Playability constraint:** Gap width is limited by maximum player jump distance; pipe heights ensure traversability.

Sources:
- [How Spelunky Random Generation Works — Shane Martin](https://shanemartin2797blog.wordpress.com/2015/11/20/how-spelunky-random-generation-works/)
- [A Procedural Method for Automatic Generation of Spelunky Levels — Springer](https://link.springer.com/chapter/10.1007/978-3-319-16549-3_25)
- [Constructive Generation Methods for Dungeons — Liapis](https://antoniosliapis.com/articles/pcgbook_dungeons.php)

---

## 4. Guaranteed Solvability

The hardest problem in procedural level generation: ensuring every generated level can be completed by the player. Four complementary strategies exist.

### 4.1 Construction-Based Guarantees

Build levels in a way that solvability is an inherent property of the construction process.

**Path-first generation:** Spelunky's solution path is laid down before any obstacle placement. Since the path defines room connectivity, and each template is individually validated, every level has at least one viable route.

**Program inversion:** Start from a solved level and apply inverse operations. The game's source code is inverted to create a program that undoes player moves. Starting from a solved state, the inverted program generates variations that are guaranteed solvable.

**Reverse simulation (Sokoban):** Generate puzzles by simulating the game in reverse from correct answers. Start with an empty room of walls, slip boxes in reverse, and excavate walls along the way. Every generated puzzle has a known solution.

### 4.2 Constraint-Based Guarantees

Express solvability as a constraint within the generation framework.

**Answer Set Programming:** All constraints including reachability are declared in the logic program. Answer sets are guaranteed to satisfy all constraints — if a solution exists, it is solvable by construction.

**WFC with solvability constraints:** Extend local adjacency rules with global reachability constraints (e.g., "entrance and exit must be connected by a walkable path").

### 4.3 Verification-Based Guarantees

Generate first, verify second, discard or repair failures.

**BFS/DFS connectivity checks:** After generation, run a graph traversal from start to goal. If the goal is unreachable, regenerate or repair.

**Flood-fill reachability tests:** Fill from the entrance; any floor tile not reached is either inaccessible (trim it) or indicates a broken level (regenerate).

**Automated solvers:** Run an AI agent through the level. If it can complete the level, the level is solvable. Sokoban solvers use BFS and A* with the caveat that solving Sokoban is NP-hard.

**Neural network verification:** Neural networks trained against classical solvers can verify puzzle validity with ~99% accuracy, offering faster (though imperfect) verification for known NP-hard puzzle types.

### 4.4 Grammar-Based Guarantees

Cyclic dungeon generation (Dormans) guarantees solvability structurally: the graph grammar only produces graphs where the goal is reachable from the entrance. Lock-and-key placement follows from the graph structure, ensuring keys are always accessible before their corresponding locks.

**Grammar-based evolutionary algorithms** combine formal grammars with evolutionary search. A graph-based two-phase level encoding scheme encodes both structure and contents, with fitness functions evaluating solvability alongside other quality metrics.

Sources:
- [Procedural Level Generation via Program Inversion — CEUR](https://ceur-ws.org/Vol-4090/short4.pdf)
- [Constrained Level Generation Through Grammar-Based EA — Springer](https://link.springer.com/chapter/10.1007/978-3-319-31204-0_36)
- [Procedural Generation of Sokoban Levels — Parberry](https://ianparberry.com/pubs/GAMEON-NA_METH_03.pdf)

---

## 5. Difficulty Scaling in Generated Levels

Three paradigms for managing difficulty in procedurally generated content.

### 5.1 Static Difficulty Curves

The designer defines a target difficulty curve; the generator produces content matching it.

**Implementation:** Fitness functions calculate the difference between the designer's intended difficulty curve and the calculated difficulty of candidate content. Evolutionary algorithms optimize levels to minimize this gap.

**Constraint relaxation (Sure Footing):** Constraints are applied at startup and gradually relaxed during play, allowing harder sprints to be generated over time while injecting variety by swapping generation modes and introducing new tools.

### 5.2 Dynamic Difficulty Adjustment (DDA)

Real-time adjustment based on player performance.

**Performance metrics:**
- Accuracy, survival time, objectives completed
- Death frequency, health at encounter end, time per room
- A 40-second moving average smooths adjustments to avoid abrupt changes

**Implementation approaches:**
- **Reactive:** Adjust current encounter parameters (enemy count, damage, health) based on recent performance
- **Predictive:** Use accumulated player model to select from pre-generated difficulty-appropriate rooms
- **Generative:** Produce new content in real-time targeting the player's estimated skill level

**Dead Cells' AI Director approach:** Inspired by Left 4 Dead, Dead Cells structures dramatic peaks and relaxation breaks to maintain engagement. Rather than adjusting individual encounters, it modulates the *pacing* of challenge sequences.

### 5.3 Difficulty Estimation

Predicting how hard a procedurally generated level will be *before* a player attempts it.

**Approaches:**
- **Feature-based:** Extract level features (enemy count, trap density, path length, resource availability) and map to estimated difficulty via regression models
- **Simulation-based:** Run AI agents of varying skill levels through the level; the weakest agent that can complete it defines the difficulty floor
- **Human evaluation:** Collect playtest data across skill levels; expensive but most accurate

**Challenge:** Difficulty is not a single dimension. A level can be mechanically easy but navigationally complex, or vice versa. Multi-dimensional difficulty models better capture player experience.

Sources:
- [An Approach to Level Design Using PCG and Difficulty Curves — IEEE](https://ieeexplore.ieee.org/document/6633640/)
- [Dynamic Difficulty Adjustment in PCG — Bard Digital Commons](https://digitalcommons.bard.edu/cgi/viewcontent.cgi?article=1005&context=senproj_f2017)
- [DDA in Computer Games: A Review — Wiley](https://onlinelibrary.wiley.com/doi/10.1155/2018/5681652)
- [Keep Running: Procedural Level Generation in Sure Footing — Gamedeveloper](https://www.gamedeveloper.com/design/keep-running-procedural-level-generation-in-sure-footing)

---

## 6. Genre-Specific Procgen

Different game genres impose fundamentally different constraints on level generation.

### 6.1 Roguelike Dungeons

The original and most mature procgen domain. Key algorithms:

- **BSP trees** — rectangular rooms with corridors (Rogue, Angband)
- **Cellular automata** — organic caves (Brogue, Dwarf Fortress)
- **Agent-based diggers** — unpredictable tunnel networks (Cogmind)
- **Graph grammars** — mission-driven layouts with lock-and-key puzzles (Unexplored)
- **Hybrid approaches** — combining multiple algorithms per biome (Diablo, Dead Cells)

**Unique roguelike requirements:**
- Permadeath demands fair but challenging layouts
- Item and enemy placement must support emergent gameplay
- Stairs/exits must be reachable; no softlocks
- Multiple biomes with distinct visual and mechanical identities

### 6.2 Platformer Levels

Platformers face unique constraints because player movement is physics-based and levels must be *kinetically* traversable.

**Rhythm-Based Generation (Smith et al.):**

Two-layered grammar approach:
1. **First layer:** Generate a sequence of player actions (jump, run, wait)
2. **Second layer:** Convert action sequences into geometry

Rhythm groups are short, non-overlapping sets of components encapsulating an area of challenge. Parameters include:
- Jump frequency per rhythm group
- Special geometry occurrence rates
- Rhythm parameters: length, density, beat type, beat pattern
- Collectible distribution: coins per group, probability over gaps

**Constraint:** Gap width must not exceed maximum player jump distance. Platform heights must ensure traversability.

**Application to Mario:** The Probabilistic Multi-Pass Generator (PMPG) for Infinite Mario Bros. uses six left-to-right passes, each adding a layer of content. Each pass respects playability constraints derived from the player's physics model.

### 6.3 Puzzle Levels

Puzzle generation is fundamentally different — the generator must produce levels that are not just *traversable* but *intellectually engaging* with a specific solution difficulty.

**Sokoban Generation Approaches:**
- **Reverse simulation:** Start from solved state, apply inverse moves to create the puzzle
- **MCTS-based:** Monte Carlo Tree Search with heuristic metrics (box path congestion, tile layout) guides generation toward interesting puzzles through simulated gameplay — guarantees solvability
- **Wall excavation:** Create an entirely walled room, then excavate as boxes are slipped in reverse

**Verification:** BFS, A*, or specialized solvers verify solvability. Neural networks trained against classical solvers achieve ~99% accuracy for faster (imperfect) verification. Sokoban solving is NP-hard.

**Difficulty control:** Solution length, number of moves, and box-box interactions correlate with perceived difficulty. Generators can target specific difficulty ranges by constraining reverse simulation depth.

### 6.4 Metroidvania / Exploration

Dead Cells exemplifies this genre (see Section 9). Key challenges:
- Non-linear progression with ability-gated areas
- Backtracking must feel purposeful, not tedious
- World connectivity must respect unlock progression
- Each biome needs distinct identity while fitting the whole

Sources:
- [Roguelike Dev Resources — GitHub](https://github.com/marukrap/RoguelikeDevResources)
- [Rhythm-Based Level Generation for 2D Platformers — Smith et al.](https://eis.ucsc.edu/papers/smith-fdg-09.pdf)
- [Procedural Generation of Sokoban Levels — Parberry](https://ianparberry.com/research/sokoban/)
- [Procedural Puzzle Generation: A Survey — ResearchGate](https://www.researchgate.net/publication/333226463_Procedural_Puzzle_Generation_A_Survey)

---

## 7. Quality Metrics

Evaluating procedural generators requires quantifiable metrics. The field has evolved from ad-hoc testing to formal evaluation frameworks.

### 7.1 Expressive Range Analysis (ERA)

Introduced by Smith and Whitehead, ERA is the standard visualization technique for evaluating generative models.

**Method:** Generate a large sample of levels (typically 1000+), measure two quantifiable metrics per level, and plot the distribution on a 2D scatter plot or heatmap.

**Common Metrics:**
- **Linearity:** How straight is the path from start to goal? (0 = highly branching, 1 = single corridor)
- **Leniency:** How forgiving is the level? (enemy density, resource availability, hazard frequency)
- **Density:** How filled is the level space? (ratio of floor to wall tiles)
- **Difficulty:** Composite score from multiple factors
- **Exploration:** How much of the level is off the critical path?

**What ERA reveals:**
- **Generator bias:** Which regions of the metric space are over/under-represented
- **Range:** How diverse is the output (narrow cluster = low variety; wide spread = high variety)
- **Impossible outputs:** What the generator structurally cannot produce
- **Mode collapse:** When the generator clusters around one type of output

**Limitations:** Results depend heavily on metric selection. Two metrics may miss important variation. Summerville addressed this with corner plots to visualize multiple metric pairs simultaneously.

### 7.2 Generative Shift Analysis

A newer evaluation method that measures how output distributions change when generator parameters are altered. Unlike ERA's static snapshot, generative shift captures *controllability* — does adjusting a knob produce the expected effect?

### 7.3 Playability Metrics

- **Solvability rate:** Percentage of generated levels that can be completed (MarioGPT achieves 88.4%)
- **Completion time variance:** How much does path length vary across generated levels?
- **Chokepoint frequency:** How often is the player funneled through a single-tile-wide passage?
- **Dead-end ratio:** What fraction of explorable space leads nowhere?
- **Resource balance:** Are health packs, ammo, and upgrades distributed fairly relative to difficulty?

### 7.4 Player Experience Metrics

- **Flow state maintenance:** Does the level sustain engagement without boredom or frustration?
- **Surprise/novelty:** Does the level contain unexpected elements?
- **Fairness:** When the player dies, do they feel it was their fault?
- **Learning curve:** Does the level teach new mechanics incrementally?

### 7.5 Structural Metrics

- **Connectivity:** Is every room reachable? (graph connectivity)
- **Cyclicity:** Are there multiple paths between key points? (graph cycle count)
- **Symmetry:** Is the layout balanced or skewed?
- **Tile diversity:** How many unique tile types appear?

Sources:
- [Analyzing the Expressive Range of a Level Generator — Smith & Whitehead](https://dl.acm.org/doi/10.1145/1814256.1814260)
- [Expanding Expressive Range: Evaluation — AAAI](https://ojs.aaai.org/index.php/AIIDE/article/download/13012/12860/16529)
- [On the Evaluation of Procedural Level Generation Systems — arXiv](https://arxiv.org/html/2404.18657v1)
- [Level Generation with Constrained Expressive Range — arXiv](https://arxiv.org/html/2504.05334)

---

## 8. Case Study: Spelunky Deep Dive

### 8.1 System Architecture

Spelunky's level generation is a masterclass in constrained template assembly. Every level is a 4x4 grid (16 rooms), each room an 8x10 tile matrix with designated randomization zones.

**Three-Phase Pipeline:**

**Phase 1 — Layout (Path Generation):**
1. Place a starting room in a random top-row position
2. Set all rooms to Type 1 (horizontal corridors)
3. Roll random number 1-5:
   - 1-2 (40%): Move path left
   - 3-4 (40%): Move path right
   - 5 (20%): Move path down
4. On hitting a side wall: force downward, reverse direction
5. Convert rooms along the path to appropriate types (Type 2 for descending, Type 3 for ascending connections)
6. Place exit in the bottom row
7. Fill remaining cells with Type 0 rooms from preset libraries

**Phase 2 — Obstacles:**
- Scan each room for predefined 5x3 placement zones
- Insert obstacle blocks (spikes, webs, arrow traps) via random number generators
- Each template has marked zones where randomization occurs

**Phase 3 — Monsters:**
- Agents scan for valid spawning locations (bricks with adequate empty space above)
- Per-type probability rolls (e.g., 20% giant spider probability, reset to 0 after successful spawn)
- Probability resets prevent clustering

### 8.2 Room Type System

| Type | Connectivity | Role |
|------|-------------|------|
| 0 | No guaranteed exits | Off-path filler |
| 1 | Left + Right | Horizontal path segment |
| 2 | Left + Right + Bottom (+ Top if Type 2 above) | Descending path segment |
| 3 | Left + Right + Top | Ascending connection |
| 7-9 | Vertical snake pit variants | Special vertical feature |

### 8.3 Spelunky 2 Improvements

Spelunky 2 expands the system significantly:
- Maximum level size: 8x15 (vs. Spelunky 1's 4x4)
- Back layer generation for parallel dimensions
- Biome-specific rules with more varied room template pools
- Cosmic Ocean: 94 sequential levels as the final challenge, with procedurally placed Floating Orbs
- Liquid simulation interacts with generated geometry (water, lava, poison)

### 8.4 Design Insights

Derek Yu's key insight: constraints produce better results than pure randomness. By controlling how pieces fit together and ensuring a critical path exists, Spelunky achieves the balance between replayability and quality that makes every run feel both fresh and fair.

The template system means every individual room was playtested by a human designer. The procedural system only controls *which* rooms appear *where* and *what* fills their randomization zones. This is a fundamentally different philosophy from pure algorithmic generation.

Sources:
- [How Spelunky Random Generation Works — Shane Martin](https://shanemartin2797blog.wordpress.com/2015/11/20/how-spelunky-random-generation-works/)
- [Spelunky Level Generation/2 — Fandom Wiki](https://spelunky.fandom.com/wiki/Level_Generation/2)
- [Spelunky PCG Wiki — Fandom](https://procedural-content-generation.fandom.com/wiki/Spelunky)
- [Spelunky: A Deep Dive into Game Design — StudyLib](https://studylib.net/doc/27817071/dlscrib.com-pdf-spelunky-derek-yupdf-dl-31bb379dccbab9d3b...)

---

## 9. Case Study: Dead Cells Biomes

### 9.1 Hybrid Architecture

Dead Cells (Motion Twin, 2018) is the definitive example of hybrid procedural/handcrafted level design. The system operates on six layers, from fixed to fully procedural:

**Layer 1 — Fixed World Structure:**
The overall island map, biome interconnections, and unlock progression are permanently designed by hand. This provides the Metroidvania backbone — players unlock new paths through boss defeats and ability acquisition.

**Layer 2 — Hand-Designed Tile Library:**
Each biome has its own library of room "tiles" — carefully designed chunks with built-in variations. Tiles are categorized by function:
- Combat rooms (varied configurations)
- Treasure chambers
- Merchant spaces
- Exploration zones
- Transition corridors

Tiles are biome-exclusive: prison tiles never appear in sewers. This gives each biome a strongly defined visual and mechanical identity.

**Layer 3 — Concept Graphs:**
Each biome has a concept graph — a schematic node-based blueprint defining:
- Level length (total number of tiles)
- Number and type of special tiles (treasure, merchant, secrets)
- Labyrinth density (branching factor)
- Distance from entrance to nearest exit
- Tile distances between key landmarks

The ramparts graph is straightforward and linear. The sewers graph is maze-like with high branching. This is where biome personality lives.

**Layer 4 — Procedural Room Selection:**
For each node in the concept graph, the algorithm:
1. Selects a random room from the biome-specific tile pool
2. Validates against graph constraints (entrance/exit count, room type, connectivity requirements)
3. If the room doesn't comply, tries another until one fits

**Layer 5 — Enemy Placement:**
Monster density derives from combat tile count using a formula:
- Count total combat-based tiles in the level
- Apply monster-per-tile ratio (e.g., 1 monster per 5 tiles)
- Example: 250 combat tiles = 50 monsters to place

Each enemy type has individual constraints:
- Danger level (more dangerous = counts for more tiles)
- Maximum count per tile or per level
- Platform requirements (some enemies need specific surface types)
- Exclusion rules (certain enemy combinations are forbidden on the same platform)

**Layer 6 — Loot Distribution:**
Gold, cells, and loot follow biome-specific distribution rules (exact formulas undisclosed).

### 9.2 Pacing System (AI Director)

Inspired by Left 4 Dead's AI Director, Dead Cells structures each biome run as a sequence of dramatic peaks and relaxation breaks. The system modulates *pacing* rather than individual encounter difficulty — ensuring players experience tension-release cycles that maintain engagement without relying on level memorization.

### 9.3 Biome Design Philosophy

| Biome | Character | Graph Type |
|-------|-----------|------------|
| Prisoners' Quarters | Tutorial, introduction | Short, linear |
| Promenade of the Condemned | Open exploration | Wide, branching |
| Toxic Sewers | Maze-like, disorienting | High labyrinth density |
| Ramparts | Linear progression, speed | Straight, minimal branching |
| Ossuary | Dense combat | Compact, high combat tile ratio |

### 9.4 Key Design Decision

Motion Twin chose to keep procedural generation "in the most restrained way possible." The procedural system decides *which* handcrafted rooms to place *where*, but never generates room geometry from scratch. This ensures every individual combat encounter was designed and tested by a human, while the macro-level layout changes every run.

Sources:
- [The Level Design of Dead Cells — Deepnight Games](https://deepnight.net/tutorial/the-level-design-of-dead-cells-a-hybrid-approach/)
- [Building the Level Design of a Procedurally Generated Metroidvania — Gamedeveloper](https://www.gamedeveloper.com/design/building-the-level-design-of-a-procedurally-generated-metroidvania-a-hybrid-approach-)
- [Motion Twin Discuss Procedural Generation in Dead Cells — Big Boss Battle](https://www.bigbossbattle.com/motion-twin-discuss-procedural-generation-in-dead-cells/)

---

## 10. Case Study: Hades Room Encounters

### 10.1 Philosophy: Curated Randomness

Hades (Supergiant Games, 2020) represents the "curated randomness" end of the procedural generation spectrum. Layouts still have preset designs that are pieced together — players see the same room layouts even though selection is randomized. The system feels procedural but is far more controlled than true generation.

### 10.2 Biome Design Principles

Each biome has unified design principles that both challenge and teach the player:

**Tartarus (Biome 1):**
- Medium-sized chambers, almost always completely walled in
- Forgiving for players learning Cast mechanics
- Walls provide extra Wall Slam damage opportunities
- Smaller chambers appear early; larger chambers appear later (escalating encounters)
- 13 reward rooms (including bosses)

**Asphodel (Biome 2):**
- Archipelago-style layouts surrounded by lava
- Each enemy type has individual traversal mechanics: hopping, floating, or dashing
- The Barge of Death creates illusion of vast horizontal space via camera movement
- 8 reward rooms (including bosses)

**Elysium (Biome 3):**
- Premium combat encounters with elite enemies
- Open arenas favoring tactical positioning
- 10 reward rooms (including bosses)

**Temple of Styx (Biome 4):**
- Compact, claustrophobic chambers
- Satyr-infested tunnels with mandatory clearing
- Hub-and-spoke structure (pick tunnels from a central hub)

### 10.3 Room Selection System

Hades uses a **bag-based reward system** rather than pure random selection:

**Two reward categories:**
- **Major Finds:** Boons, Daedalus Hammers, Centaur Hearts, Poms of Power, Bags of Obol
- **Minor Finds:** Gemstones, Darkness, Nectar, Keys

**Rules:**
- Rewards not chosen are removed from the bag until it refills
- Daedalus Hammers and Hermes Boons cap at 2 per run
- Some Major Find bag items require having at least 1 Olympian Boon first
- NPC encounters, Charon's Shop, and bosses cannot be re-rolled
- Fated Authority allows re-rolling an upcoming room reward within the same pool category

**Door preview system:** When leaving a room, the door shows a preview of the next encounter's reward, allowing strategic path selection.

### 10.4 Encounter Escalation

Within each biome, difficulty escalates through:
- **Room size progression:** Smaller rooms early, larger rooms later
- **Enemy composition:** More enemies and tougher combinations as chamber count increases
- **Elite/mini-boss encounters:** Appear in later chambers with enhanced enemy modifiers
- **Pact of Punishment:** Post-first-clear system adding specific difficulty modifiers (extra enemies, reduced health, tighter timers, harder traps)

### 10.5 Hades II Innovations

Hades II extends the system with:
- **Fields of Mourning:** Breaks the level-design convention with expansive open areas featuring multiple rewards and encounters within a single map
- **Chaos Trials:** Structured alternative challenges with predetermined loadouts and reward sequences — no randomness
- **Bag system refinements:** Major/Minor Find bags with copy mechanics (some items have second copies gated behind having an Olympian Boon)
- **New biome structures:** Erebus (13 chambers), Oceanus (10 chambers), Tartarus (6 main chambers), each with distinct encounter and reward rules

### 10.6 Development Insight

Adding dedicated designers (Ed Gorinstein and technical designer Alice Lai) to the team significantly improved the level design quality compared to previous Supergiant titles. The key insight: procedural selection of handcrafted rooms requires just as much design expertise as building the rooms themselves — the *selection rules* are the game design.

Sources:
- [Hades' Level Design Is Less Random Than It Seems — Kotaku](https://kotaku.com/hades-level-design-is-less-random-than-it-seems-1845254545)
- [Chambers and Encounters — Hades Wiki](https://hades.fandom.com/wiki/Chambers_and_Encounters)
- [Gods and Game Loops: A Deep Dive — Uppsala University](https://uu.diva-portal.org/smash/get/diva2:1972814/FULLTEXT01.pdf)
- [Pact of Punishment — Hades Wiki](https://hades.fandom.com/wiki/Pact_of_Punishment)

---

## 11. Testing Procedural Levels at Scale

Testing procedural content is fundamentally different from testing handcrafted content. Every possible output must be valid, not just the specific levels a QA team plays.

### 11.1 Automated Playtesting with Procedural Personas

**Concept:** Create archetypal player models (procedural personas) implemented as game-playing AI agents. Each persona represents a different playstyle (aggressive, cautious, explorer, speedrunner). Generate thousands of levels and run each persona through each level.

**Implementation (Holmgard et al.):**
- Procedural personas use a variation of Monte Carlo Tree Search (MCTS)
- Node selection criteria evolved using evolutionary computation
- Each persona has different evaluation heuristics reflecting playstyle preferences
- Reveals whether levels support multiple valid playstyles

### 11.2 Simulation-Based QA at Scale

**Unity Game Simulation:** Studios create Virtual Players (game-playing agents) and run automated playtests at scale. Case studies show studios offloading ~40,000 hours (~4.5 years) of automated playtesting to simulation.

**Key metrics gathered:**
- Completion rate per difficulty level
- Average completion time and variance
- Death locations and frequency (heatmaps)
- Resource consumption patterns
- Path diversity (how many unique routes do agents find?)
- Chokepoint identification

### 11.3 Nightly Generation Pipelines

Production-grade procedural systems run nightly batch generation:
- Generate thousands of dungeons/maps overnight
- Run automated agents through each one
- Optimize layouts using genetic algorithms for gameplay balance
- Flag statistical outliers (too easy, too hard, unsolvable, degenerate)
- Report metrics to designers for parameter tuning

### 11.4 Statistical Testing Approaches

**Distribution testing:** Generate N levels (typically 10,000+), measure key metrics, and verify:
- Mean difficulty falls within designer-specified bounds
- Variance is neither too high (inconsistent experience) nor too low (boring)
- No metric exceeds hard failure thresholds (e.g., 0% solvability, 0 enemies, unreachable exit)
- Output distribution matches the intended expressive range

**Regression testing:** After algorithm changes, compare new output distributions against baseline distributions using statistical tests (KS test, chi-squared) to detect unintended shifts.

**Edge case hunting:** Specifically target boundary conditions:
- Minimum-size levels (fewest possible rooms)
- Maximum-density levels (every tile filled)
- Pathological seeds (known to produce degenerate results in previous versions)
- Extreme parameter combinations

### 11.5 Human-in-the-Loop Testing

Automated testing catches structural bugs but misses *experiential* problems. Best practice combines:
1. **Static review** (1-2 expert designers) — eyeball generated levels for obvious issues
2. **Automated agents** — verify solvability, measure metrics
3. **Playtest sessions** — real players experience generated content
4. **Telemetry analysis** — aggregate data from live players post-release

The key insight: AI identifies ~95% of structural bugs pre-alpha, but the remaining 5% (unfun layouts, unfair encounters, pacing issues) requires human judgment.

Sources:
- [Automated Playtesting with Procedural Personas — IEEE](https://ieeexplore.ieee.org/document/8295256/)
- [Automate Your Playtesting: Create Virtual Players — Unity Blog](https://blog.unity.com/games/automate-your-playtesting-create-virtual-players-for-game-simulation)
- [Artificial Players in the Design Process — ResearchGate](https://www.researchgate.net/publication/346639217_Artificial_Players_in_the_Design_Process_Developing_an_Automated_Testing_Tool_for_Game_Level_and_World_Design)

---

## 12. ML-Based Level Generation (PCGML)

The newest frontier: training machine learning models on existing levels to generate new ones.

### 12.1 PCGML Taxonomy

Procedural Content Generation via Machine Learning (PCGML) uses ML models trained on existing content. Methods include:
- **Neural networks:** LSTMs, autoencoders, deep convolutional networks
- **GANs:** Generate levels via adversarial training on real level datasets
- **Markov models:** N-grams and multi-dimensional Markov chains
- **Transformers/LLMs:** Fine-tuned language models treating levels as text

### 12.2 MarioGPT

The highest-profile PCGML system: a fine-tuned GPT-2 model generating Super Mario Bros. levels from text prompts.

**Key Results:**
- **88.4% solvability rate** — dramatically better than the best previous baseline (LSTM at ~31%)
- Supports text-prompted controllable generation (e.g., "many pipes, few enemies, lots of coins")
- Diversity enhanced via novelty search augmented genetic algorithm (NS-MarioGPT) where the language model serves as the mutation operator

**Significance:** Demonstrates that large language models can generate spatially coherent game levels, not just text. The text-prompt interface makes the generator accessible to non-technical designers.

### 12.3 GAN-Based Level Generation

GANs can generate levels that statistically match a training set, but:
- Require costly search processes for tunable generation
- May produce unplayable levels without additional verification
- Struggle with hard constraints (solvability, connectivity)
- Need large training datasets of quality levels

### 12.4 Hybrid ML + Traditional Approaches

The most practical systems combine ML generation with traditional verification:
1. ML model generates candidate levels
2. Traditional solver/pathfinder verifies solvability
3. Constraint system checks structural requirements
4. Repair algorithms fix minor issues
5. Output the verified level

This captures ML's ability to produce *stylistically* diverse content while maintaining the hard guarantees that pure ML cannot provide.

Sources:
- [MarioGPT: Open-Ended Text2Level Generation — NeurIPS 2023](https://proceedings.neurips.cc/paper_files/paper/2023/file/a9bbeb2858dfbdbd4c19814e5d80ec60-Paper-Conference.pdf)
- [Procedural Content Generation via Machine Learning — arXiv](https://arxiv.org/abs/1702.00539)
- [Deep Learning for Procedural Content Generation — Springer](https://link.springer.com/article/10.1007/s00521-020-05383-8)
- [Procedural Content Generation via Generative AI — arXiv 2024](https://arxiv.org/html/2407.09013v1)

---

## 13. Taxonomy and Classification

### 13.1 By Generation Philosophy

| Approach | Control | Speed | Quality Floor | Examples |
|----------|---------|-------|---------------|----------|
| **Constructive** | Low | Very fast | Variable | BSP, cellular automata, agent diggers |
| **Search-based** | High | Slow | High | Evolutionary algorithms, MCTS |
| **Solver-based** | High | Medium | High | WFC, ASP, constraint satisfaction |
| **Template-based** | Very high | Fast | Very high | Spelunky, Dead Cells |
| **Grammar-based** | High | Medium | High | Graph rewriting, Unexplored |
| **ML-based** | Medium | Fast (inference) | Medium | MarioGPT, GANs, LSTMs |

### 13.2 By Timing

- **Offline:** Generate before play begins (most dungeon generators)
- **Online:** Generate during play, extending ahead of the player (Infinite Mario, endless runners)
- **Mixed:** Generate structure offline, populate details online (Dead Cells)

### 13.3 By Authorship Model

- **Fully automated:** No human input beyond algorithm design (cellular automata caves)
- **Mixed-initiative:** Human designs components, algorithm assembles (Spelunky, Dead Cells, ORE)
- **AI-assisted:** Human designs structure, AI fills details (WFC interior decoration)

### 13.4 By Abstraction Level

- **Tile-level:** Generate individual tiles (WFC, cellular automata)
- **Room-level:** Generate rooms and connections (BSP, graph grammars)
- **Mission-level:** Generate objectives and progression (Dormans' mission grammars)
- **World-level:** Generate biome layout and interconnection (Dead Cells' fixed map, Metroidvania progression)

### 13.5 Constructive vs. Search-Based (Key Distinction)

**Constructive methods** run in fixed time and do not evaluate output to re-generate. They produce a single output per execution. Fast but limited control.

**Search-based methods** evaluate candidate outputs against fitness functions and iteratively improve. They can target specific quality thresholds but are computationally expensive. The fitness function encodes designer intent.

Sources:
- [Search-Based PCG: A Taxonomy and Survey — Togelius et al.](http://julian.togelius.com/Togelius2011Searchbased.pdf)
- [A Survey of Procedural Content Generation for Games — ResearchGate](https://www.researchgate.net/publication/363931780_A_Survey_of_Procedural_Content_Generation_for_Games)
- [PCG in Games: A Survey with Insights on Emerging — UCalgary 2024](https://wpsites.ucalgary.ca/serious-games/wp-content/uploads/sites/136/2024/09/2024aiide-PCG-in-games.pdf)

---

## 14. Key Takeaways

### 14.1 The Spectrum of Control

Every shipped procedural level system sits on a spectrum from "fully algorithmic" to "curated selection of handcrafted content":

```
Pure Algorithm ←————————————————————→ Pure Handcraft
  Cellular      BSP     WFC     Graph    Spelunky   Dead Cells   Hades
  Automata     Trees          Grammars   Templates   Tiles      Rooms
```

The trend in commercial games is toward the right side: more designer control, less algorithmic freedom. The most successful implementations (Spelunky, Dead Cells, Hades) all use handcrafted micro-level content with procedural macro-level assembly.

### 14.2 The Five Laws of Level Generation

1. **Solvability is non-negotiable.** Every generated level must be completable. Build it into the construction, verify it post-generation, or both.

2. **Constraints produce quality.** More constraints = better levels. Pure randomness produces garbage. Spelunky's path guarantee, Dead Cells' concept graphs, and Hades' bag system all demonstrate that tight constraints produce the illusion of freedom.

3. **Separate structure from content.** The most maintainable systems have clear layers: world structure → room layout → entity placement → loot distribution. Each layer can be tuned independently.

4. **Genre determines algorithm.** There is no universal level generator. Roguelikes need BSP/cellular automata. Platformers need rhythm-based generation. Puzzles need reverse simulation. Metroidvanias need graph-based progression. Match the algorithm to the genre's core constraints.

5. **Test at distribution, not instance.** A single good level means nothing. The *distribution* of generated levels must be consistently good. Expressive range analysis, automated playtesting, and statistical testing over thousands of outputs are essential.

### 14.3 Common Failure Modes

| Failure | Cause | Fix |
|---------|-------|-----|
| Unsolvable levels | No path verification | BFS connectivity check, construction-based guarantee |
| Repetitive layouts | Small template library, narrow expressive range | More templates, parameter variety, ERA monitoring |
| Difficulty spikes | No difficulty estimation | Feature-based difficulty model, DDA, playtest data |
| Disconnected areas | Cellular automata isolation | Flood fill + tunnel drilling post-processing |
| Boring pacing | Uniform encounter density | AI Director pacing, concept graph tension/release |
| Degenerate geometry | Edge cases in generation rules | Statistical outlier detection, nightly regression |

### 14.4 Implementation Recommendation

For a new project, start with:

1. **Template-based assembly** (Spelunky method) — fastest path to quality levels
2. **Add concept graphs** (Dead Cells method) — control macro-level pacing and structure
3. **Add bag-based selection** (Hades method) — ensure reward variety and prevent streaks
4. **Add BFS verification** — catch any solvability failures the construction missed
5. **Add expressive range monitoring** — measure output quality continuously
6. **Add automated playtesting** — verify at scale before release

This layered approach gives you designer control where it matters (individual room quality), procedural variety where it helps (room selection and sequencing), and quality guarantees where they are essential (solvability and pacing).

---

## References (Consolidated)

### Academic Papers
- [Constructive Generation Methods for Dungeons and Levels — Liapis et al.](https://antoniosliapis.com/articles/pcgbook_dungeons.php)
- [Search-Based PCG: A Taxonomy and Survey — Togelius et al.](http://julian.togelius.com/Togelius2011Searchbased.pdf)
- [Analyzing the Expressive Range of a Level Generator — Smith & Whitehead, 2010](https://dl.acm.org/doi/10.1145/1814256.1814260)
- [Rhythm-Based Level Generation for 2D Platformers — Smith et al., 2009](https://eis.ucsc.edu/papers/smith-fdg-09.pdf)
- [WaveFunctionCollapse is Constraint Solving in the Wild — Karth & Smith](https://www.semanticscholar.org/paper/210ea2e4a14503db1d39969c7cbb88b7ce4022ea)
- [Enhancing WFC with Design-Level Constraints — FDG 2019](https://dl.acm.org/doi/10.1145/3337722.3337752)
- [A Procedural Method for Automatic Generation of Spelunky Levels — Baghdadi et al.](https://link.springer.com/chapter/10.1007/978-3-319-16549-3_25)
- [Procedural Level Generation via Program Inversion — CEUR 2024](https://ceur-ws.org/Vol-4090/short4.pdf)
- [Constrained Level Generation Through Grammar-Based EA — Font et al.](https://link.springer.com/chapter/10.1007/978-3-319-31204-0_36)
- [MarioGPT: Open-Ended Text2Level Generation — NeurIPS 2023](https://proceedings.neurips.cc/paper_files/paper/2023/file/a9bbeb2858dfbdbd4c19814e5d80ec60-Paper-Conference.pdf)
- [PCGML — Summerville et al., 2017](https://arxiv.org/abs/1702.00539)
- [Deep Learning for Procedural Content Generation — Springer](https://link.springer.com/article/10.1007/s00521-020-05383-8)
- [PCG via Generative AI — arXiv 2024](https://arxiv.org/html/2407.09013v1)
- [Automated Playtesting with Procedural Personas — IEEE 2018](https://ieeexplore.ieee.org/document/8295256/)
- [DDA in Computer Games: A Review — Wiley 2018](https://onlinelibrary.wiley.com/doi/10.1155/2018/5681652)
- [On the Evaluation of PCG Systems — arXiv 2024](https://arxiv.org/html/2404.18657v1)
- [Level Generation with Constrained Expressive Range — arXiv 2025](https://arxiv.org/html/2504.05334)
- [Procedural Generation of Sokoban Levels — Taylor & Parberry](https://ianparberry.com/pubs/GAMEON-NA_METH_03.pdf)
- [Procedural Puzzle Generation: A Survey — ResearchGate](https://www.researchgate.net/publication/333226463_Procedural_Puzzle_Generation_A_Survey)
- [A Survey of PCG for Games — ResearchGate 2022](https://www.researchgate.net/publication/363931780_A_Survey_of_Procedural_Content_Generation_for_Games)
- [PCG in Games: A Survey with Insights on Emerging — UCalgary 2024](https://wpsites.ucalgary.ca/serious-games/wp-content/uploads/sites/136/2024/09/2024aiide-PCG-in-games.pdf)

### Technical Articles and Postmortems
- [Dungeon Generation in Diablo 1 — BorisTheBrave](https://www.boristhebrave.com/2019/07/14/dungeon-generation-in-diablo-1/)
- [Wave Function Collapse Explained — BorisTheBrave](https://www.boristhebrave.com/2020/04/13/wave-function-collapse-explained/)
- [Graph Rewriting for Procedural Level Generation — BorisTheBrave](https://www.boristhebrave.com/2021/04/02/graph-rewriting/)
- [Dungeon Generation in Unexplored — BorisTheBrave](https://www.boristhebrave.com/2021/04/10/dungeon-generation-in-unexplored/)
- [Unexplored's Secret: Cyclic Dungeon Generation — Gamedeveloper](https://www.gamedeveloper.com/design/unexplored-s-secret-cyclic-dungeon-generation-)
- [The Level Design of Dead Cells — Deepnight Games](https://deepnight.net/tutorial/the-level-design-of-dead-cells-a-hybrid-approach/)
- [Building the Level Design of a Procedurally Generated Metroidvania — Gamedeveloper](https://www.gamedeveloper.com/design/building-the-level-design-of-a-procedurally-generated-metroidvania-a-hybrid-approach-)
- [Hades' Level Design Is Less Random Than It Seems — Kotaku](https://kotaku.com/hades-level-design-is-less-random-than-it-seems-1845254545)
- [How Spelunky Random Generation Works — Shane Martin](https://shanemartin2797blog.wordpress.com/2015/11/20/how-spelunky-random-generation-works/)
- [Keep Running: Procedural Level Generation in Sure Footing — Gamedeveloper](https://www.gamedeveloper.com/design/keep-running-procedural-level-generation-in-sure-footing)
- [Cellular Automata Method for Cave-Like Levels — RogueBasin](https://www.roguebasin.com/index.php/Cellular_Automata_Method_for_Generating_Random_Cave-Like_Levels)
- [Procedural Map Generation — Cogmind](https://www.gridsagegames.com/blog/2014/06/procedural-map-generation/)
- [Procedural Dungeon Generation Algorithm — Gamedeveloper](https://www.gamedeveloper.com/programming/procedural-dungeon-generation-algorithm)
- [Procedurally Generated Dungeons — VAZGRIZ](https://vazgriz.com/119/procedurally-generated-dungeons/)
- [Automate Your Playtesting — Unity Blog](https://blog.unity.com/games/automate-your-playtesting-create-virtual-players-for-game-simulation)
- [Motion Twin Discuss Procedural Generation in Dead Cells — Big Boss Battle](https://www.bigbossbattle.com/motion-twin-discuss-procedural-generation-in-dead-cells/)
- [An Introduction to Graph Rewriting for PCG — Shaggy Dev](https://shaggydev.com/2022/11/20/graph-rewriting/)

### Wikis and Reference
- [Dungeon Generation — PCG Wiki](http://pcg.wikidot.com/pcg-algorithm:dungeon-generation)
- [Adaptive Difficulty — PCG Wiki](http://pcg.wikidot.com/pcg-algorithm:adaptive-difficulty)
- [Chambers and Encounters — Hades Wiki](https://hades.fandom.com/wiki/Chambers_and_Encounters)
- [Pact of Punishment — Hades Wiki](https://hades.fandom.com/wiki/Pact_of_Punishment)
- [Spelunky Level Generation/2 — Fandom Wiki](https://spelunky.fandom.com/wiki/Level_Generation/2)
- [Spelunky — PCG Wiki](https://procedural-content-generation.fandom.com/wiki/Spelunky)
- [WaveFunctionCollapse GitHub — mxgmn](https://github.com/mxgmn/WaveFunctionCollapse)
- [Roguelike Dev Resources — GitHub](https://github.com/marukrap/RoguelikeDevResources)
- [Dynamic Game Difficulty Balancing — Wikipedia](https://en.wikipedia.org/wiki/Dynamic_game_difficulty_balancing)
- [Model Synthesis — Wikipedia](https://en.wikipedia.org/wiki/Model_synthesis)

### Tools
- [Ludoscope — Game Design Tool by Joris Dormans](https://www.gamedeveloper.com/design/unexplored-s-secret-cyclic-dungeon-generation-)
- [GraphDungeonGenerator — Zelda-like dungeon generator using mission graphs](https://github.com/amidos2006/GraphDungeonGenerator)
- [Dungeon Architect — Procedural dungeon tool](https://dungeonarchitect.dev/)
- [Procedural Dungeon Generator — Interactive web demo](https://slsdo.github.io/procedural-dungeon/)
