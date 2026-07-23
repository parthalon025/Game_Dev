# Game Dev Research: Game AI Systems

**Agent:** game-ai-research
**Date:** 2026-03-21
**Scope:** Pathfinding, decision-making (FSM, BT, GOAP, Utility), steering, combat AI, LLM integration
**Sources:** 23 web searches across pathfinding algorithms, decision architectures, steering behaviors, combat AI, LLM/ML integration, and reference literature

---

## Findings

### 1. Pathfinding

#### A* Algorithm and Variants

**A* (core):** The foundational graph search algorithm for finding shortest paths. Used extensively with both grid-based maps and navigation meshes. Remains the baseline against which all pathfinding algorithms are measured.

**Jump Point Search (JPS):** Grid-specific optimization developed by Daniel Harabor and Alban Grastien (2012). Prunes intermediate nodes by identifying "jump points" — nodes where direction changes matter. Always produces optimal solutions and runs over an order of magnitude faster than vanilla A* (up to 1000x speedup in some cases). An "inventory-driven" variant (InvJPS) handles games where characters need specific items to traverse locations while preserving optimality guarantees. ([GameDev.net tutorial](https://gamedev.net/tutorials/programming/artificial-intelligence/jump-point-search-fast-a-pathfinding-for-uniform-cost-grids-r4220/), [Harabor & Grastien ICAPS14](https://users.cecs.anu.edu.au/~dharabor/data/papers/harabor-grastien-icaps14.pdf))

**Theta*:** Any-angle pathfinding that checks line-of-sight to ancestors when building parent pointers, skipping intermediate grid nodes for smoother paths. Does *not* guarantee shortest paths. Lazy Theta* reduces line-of-sight checks; Block A* preprocesses grid into small blocks (size 3-5) for faster but slightly longer paths. ([Theta* paper](https://arxiv.org/pdf/1401.3843))

**D* Lite / Field D*:** Incremental replanning algorithms suited for dynamic environments. Field D* removes grid constraints entirely, producing smooth any-angle paths via interpolation. Useful when the environment changes after initial planning. ([Amit Patel's overview](http://theory.stanford.edu/~amitp/GameProgramming/Variations.html))

#### Navigation Meshes (NavMesh)

A navigation mesh is a collection of 2D convex polygons defining traversable areas, popularized in game AI around 2000. Pathfinding between polygons uses A* on the polygon adjacency graph. Modern engines (Unity, Unreal) provide built-in NavMesh generation and runtime queries.

**Key optimization:** Divide the world into chunks and only recalculate NavMesh for chunks that changed. Use hierarchical NavMesh — high-level mesh for long-range planning, detailed mesh for local movement. AI-driven NavMesh generation allows more dynamic, realistic environments in open-world games. ([Wikipedia](https://en.wikipedia.org/wiki/Navigation_mesh), [GameDev.net tutorial](https://gamedev.net/tutorials/programming/artificial-intelligence/navigation-meshes-and-pathfinding-r4880/))

#### Flow Fields

Flow fields use Dijkstra's algorithm from a goal cell to fill a grid with distance values, then derive direction vectors on each cell. Entities apply these vectors to their velocity as they move. First used in *Supreme Commander 2* and *Planetary Annihilation*. *StarCraft 2* uses a hybrid: NavMesh with hierarchical A* at high levels, then flow field requests for needed sectors.

**When to use:** Large numbers of agents (hundreds to thousands) pathfinding to a common destination — the per-agent cost amortizes across the group. Initial cost is higher than NavMesh for a single agent, but scales better at volume. *Fieldrunners 2* combined flow fields with steering behaviors for thousands of mobile agents.

**Challenge:** Formation-based movement is still hard — units tend to cluster into single-file lines around corners rather than maintaining group shape. ([jdxdev](https://www.jdxdev.com/blog/2020/05/03/flowfields/), [howtorts](https://howtorts.github.io/2014/01/04/basic-flow-fields.html))

#### Hierarchical Pathfinding (HPA*)

HPA* (Botea et al., 2004) abstracts a map into linked local clusters, pre-computes and caches optimal distances for crossing each cluster, and traverses clusters in a single step at the global level. Supports arbitrary numbers of hierarchy levels — more levels reduce search effort on large maps at the cost of more storage and preprocessing.

**Variants:**
- **DHPA*:** Up to 10x faster than HPA* but uses significantly more memory and produces slightly less optimal paths
- **SHPA*:** Up to 5x faster than HPA* with less memory, but only works for static environments

HPA* is particularly valuable for quickly finding paths for many units simultaneously — fewer nodes to check due to smaller search spaces. ([GitHub implementation](https://github.com/hugoscurti/hierarchical-pathfinding), [Alexandru Ene blog](https://alexene.dev/2019/06/02/Hierarchical-pathfinding.html))

#### Dynamic Obstacle Avoidance (RVO/ORCA)

**Reciprocal Velocity Obstacles (RVO):** Calculates velocity vectors for each agent to avoid collision with nearby agents. Extends the Velocity Obstacle concept to reciprocal scenarios — each agent assumes nearby agents travel at constant velocity within each timestep and selects the optimal velocity closest to its preferred direction.

**ORCA (Optimal Reciprocal Collision Avoidance):** Formal extension of RVO with provable collision-free guarantees. Detailed in [Game AI Pro 3, Chapter 19](http://www.gameaipro.com/GameAIPro3/GameAIPro3_Chapter19_RVO_and_ORCA_How_They_Really_Work.pdf).

**Integration with steering behaviors:** RVO and steering can be combined by giving priority to RVO collision avoidance — compute the desired steering force, then correct it by braking/swerving if it would enter an RVO region. The [RVO2 Library](https://gamma.cs.unc.edu/RVO2/) provides a simple API: specify static obstacles, agents, and preferred velocities; the library performs stepwise simulation.

---

### 2. Decision-Making Systems

#### Finite State Machines (FSM)

The simplest and most intuitive decision-making architecture. Each state represents a distinct mode of operation (patrol, chase, attack, flee), with explicit transitions between them.

**Strengths:** Easy to understand, implement, and debug. Fast execution. Excellent for simple behaviors with few states.

**Weakness — state explosion:** FSMs struggle past ~20 states. Transition counts grow combinatorially (every state potentially needs transitions to every other state). Debugging large FSMs becomes impractical. ([Opsive docs](https://opsive.com/support/documentation/behavior-designer/behavior-trees-or-finite-state-machines/))

#### Hierarchical FSM (HFSM)

Addresses state explosion by nesting FSMs — a parent state ("MoveState") contains substates ("RunState", "JumpState") that are themselves state machines. The active state is always a leaf; being in a leaf means being in all enclosing superstates. Transitions propagate from root down through current substates.

**Benefits:** Cuts transition count by grouping states with common outgoing transitions. Improves modularity and reusability. Very fast due to fixed structure. Practical example: two root states — "Patrolling and Searching" vs. "Chasing and Attacking" — each with their own substates. ([Medium article](https://medium.com/dotcrossdot/hierarchical-finite-state-machine-c9e3f4ce0d9e), [UnityHFSM](https://github.com/Inspiaaa/UnityHFSM), [Stanford lecture](https://web.stanford.edu/class/cs123/lectures/CS123_lec08_HFSM_BT.pdf))

#### Behavior Trees (BT)

Modular, hierarchical decision structures using composite nodes (sequence, selector/fallback, parallel), decorator nodes (inverter, repeater, condition guards), and leaf nodes (actions, conditions). Tick-based evaluation from root each frame.

**Strengths:** Highly modular — nodes are reusable building blocks. Easy to expand complex behaviors without spaghetti transitions. Many modern "alive-feeling" enemy AIs use behavior trees. Well-tooled in Unity, Unreal, Godot.

**vs. FSM:** BTs excel at dynamic reactions to changing conditions and complex branching logic. FSMs excel at stable modes and structured sequences. BTs scale much better past 20+ behaviors. In practice, hybrid approaches are common — FSM for state management, BT for decision-making within states. ([arxiv 2405.16137](https://arxiv.org/abs/2405.16137), [Polymathrobotics comparison](https://www.polymathrobotics.com/blog/state-machines-vs-behavior-trees))

#### GOAP (Goal-Oriented Action Planning)

Developed by Jeff Orkin for *No One Lives Forever 2* (2002) and *F.E.A.R.* (2005), adapting STRIPS planning (Stanford, 1971) for games. Agents have a set of available actions (each with preconditions and effects) and goals. The planner uses A* to search through action sequences that transform the current world state into a goal state.

**Key advantage:** Agents determine *how* to achieve goals autonomously — the designer defines actions and goals, not the specific sequences. This produces emergent tactical behavior (find cover → suppress → flank) that appears intelligent without scripting every combination.

**Legacy:** F.E.A.R.'s AI is still cited as some of the best enemy AI in gaming. GOAP adopted by *S.T.A.L.K.E.R.*, *Just Cause 2*, *Deus Ex: Human Revolution*, *Tomb Raider*, *Shadow of Mordor/War*. ([Gamedeveloper.com](https://www.gamedeveloper.com/design/building-the-ai-of-f-e-a-r-with-goal-oriented-action-planning), [GDC Vault 2015](https://www.gdcvault.com/play/1022019/Goal-Oriented-Action-Planning-Ten))

#### Utility AI

Every possible action is scored simultaneously based on weighted "considerations" (world state factors normalized to 0-1 range). The action with the highest utility score is selected. Response curves (linear, exponential, logistic, etc.) map raw inputs to scores — curve selection "makes or breaks" utility AI.

**Aggregation caveat:** When multiplying consideration scores, more considerations push the product toward 0 (nine considerations at 0.9 each = 0.387 total). Compensation functions or additive approaches can mitigate this.

**Personality modeling:** Weights on different considerations emulate personality — an aggressive NPC weights damage-dealing higher; a cautious one weights self-preservation higher.

**Advantage over BT/GOAP:** Less hand-authored interaction between behaviors. Priorities emerge from scoring rather than explicit trees or goal hierarchies. Continuous-valued decisions rather than binary branching. ([Game AI Pro Ch.9](http://www.gameaipro.com/GameAIPro/GameAIPro_Chapter09_An_Introduction_to_Utility_Theory.pdf), [Game AI Pro 3 Ch.13](http://www.gameaipro.com/GameAIPro3/GameAIPro3_Chapter13_Choosing_Effective_Utility-Based_Considerations.pdf), [Wikipedia](https://en.wikipedia.org/wiki/Utility_system))

#### HTN (Hierarchical Task Networks)

Automated planning approach that recursively decomposes compound tasks into primitive (executable) actions via "methods" (decomposition rules). Planning produces an ordered sequence of atomic tasks.

**Game applications:** Used in Guerrilla Games' Decima engine (drives NPC high-level decisions in *Horizon* series). HTN plans can be computed offline and represented as game scripts — a form of automatic script generation. High modularity and fast runtime execution.

**Comparison to GOAP:** HTN encodes domain knowledge in its decomposition hierarchy (designer specifies *how* tasks decompose), while GOAP searches more freely. HTN tends to be faster because the search space is more constrained, but requires more upfront design work. ([Game AI Pro Ch.12](https://www.gameaipro.com/GameAIPro/GameAIPro_Chapter12_Exploring_HTN_Planners_through_Example.pdf), [Guerrilla Games](https://www.guerrilla-games.com/read/htn-planning-in-decima))

---

### 3. Steering & Movement

#### Craig Reynolds' Steering Behaviors

Developed in the early 1990s, these algorithmic behaviors allow autonomous agents to navigate environments using simple forces that combine for complex emergent movement:

- **Seek:** Steer toward a target position
- **Flee:** Steer away from a target position
- **Arrive:** Seek with deceleration as target approaches
- **Pursue/Evade:** Seek/flee with prediction of target's future position
- **Wander:** Random steering with temporal coherence (each frame's direction relates to the next)
- **Obstacle avoidance:** Steer around static obstacles
- **Path following:** Follow a predefined path

All behaviors follow the same pattern: compute a desired velocity, then apply a steering force (desired minus current). Multiple behaviors combine via weighted blending or priority-based selection. ([Reynolds' GDC 1999 paper](https://www.red3d.com/cwr/steer/gdc99/))

#### Boids / Flocking

Craig Reynolds' Boids model (1986, SIGGRAPH 1987) simulates flocking with three rules:
1. **Separation:** Steer to avoid crowding local flockmates
2. **Alignment:** Steer toward average heading of local flockmates
3. **Cohesion:** Steer toward average position (center of mass) of local flockmates

Classic example of emergent behavior — complex flocking arises from three simple local rules. Extended with obstacle avoidance and goal seeking for game applications. Widely used in computer graphics for birds, fish schools, herds. ([Reynolds' original paper](https://www.cs.toronto.edu/~dt/siggraph97-course/cwr87/), [red3d.com](https://www.red3d.com/cwr/boids/))

#### Group Movement and Formations

Formation planning is a core RTS micro-management concern. **Leader-based approaches** use one unit as the pivot point; others maintain relative offsets. Formation transitions (line to wedge, etc.) require replanning agent distributions.

**Challenges:** Few crowd simulation algorithms handle collective formations well. Recent research proposes sketch-based interfaces for generating freestyle formations with automatic agent distribution computation. Coordinated group movement combines flow fields, steering behaviors, and slot-based formation systems. ([IEEE paper](https://ieeexplore.ieee.org/document/6051405/), [AI-Formations GitHub](https://github.com/EezehDev/AI-Formations))

#### Crowd Simulation

Three primary approaches:
- **Flow-based:** Treats crowd as a continuum — no individual behavior, estimates bulk movement. Best for large dense crowds.
- **Agent-based:** Each agent acts autonomously with individual decision-making. More realistic but computationally expensive.
- **Hybrid:** Agent-based at close range, flow-based at distance. *Fieldrunners 2* used flow fields + steering for thousands of mobile agents.

---

### 4. Combat AI

#### Threat Assessment and Cover Systems

**Tactical position evaluation** combines static (sight lines, distance to objectives, cover quality) and dynamic (enemy positions, health states, squad distribution) factors into a single score. AI selects positions to hide, obtain better fire angles, close distance, or obey squad commands.

**Cover types:** Soft cover (bushes, light debris — limited protection) vs. hard cover (concrete, steel — absorbs heavy fire). AI evaluates cover positions based on protection level, firing angles, and flanking exposure.

**Killzone's approach:** Dynamic procedural combat tactics with real-time position evaluation and squad coordination. ([Killzone AI paper](http://cse.unl.edu/~choueiry/Documents/straatman_remco_killzone_ai.pdf), [Game AI Pro Ch.26](http://www.gameaipro.com/GameAIPro/GameAIPro_Chapter26_Tactical_Position_Selection.pdf))

#### Squad Tactics

Industry techniques for squad AI include:
- **Suppression and advancing:** One element suppresses while another advances
- **Flanking:** Squad members coordinate to attack from multiple angles
- **Grenade usage:** Coordinated to flush enemies from cover
- **Player leading/following:** Squad adapts to player movement and positioning

Both **centralized** (squad leader issues orders) and **distributed** (each member makes autonomous decisions within constraints) coordination models are used. F.E.A.R. combined GOAP with squad coordination to produce the impression of intelligent teamwork — agents would independently decide to suppress, flank, and advance based on their individual goal planning. ([GDC Vault](https://www.gdcvault.com/play/1015665/Believable-Tactics-for-Squad))

#### Dynamic Difficulty Adjustment (DDA)

DDA automatically adjusts game parameters in real-time based on player ability to maintain engagement. Methods include:

- **Rubber-banding:** Opponents speed up when player leads, slow down when player trails (most visible in racing games like *Mario Kart*). Widely criticized because it's easily noticed.
- **AI Director (Left 4 Dead):** Valve's system monitors player health, ammo, skill, and location to control enemy spawning, item placement, and pacing through Build Up → Peak → Relax cycles. L4D2 added dynamic map design — physically altering level layout based on player performance.
- **Invisible parameter tuning:** Adjusting accuracy, reaction time, damage, health pools. Most effective when the player cannot detect it.

**Key design principle:** For DDA to succeed, it must be invisible. The player should never feel it happening. ([Gamedeveloper.com](https://www.gamedeveloper.com/design/more-than-meets-the-eye-the-secrets-of-dynamic-difficulty-adjustment), [Valve AI Systems paper](https://steamcdn-a.akamaihd.net/apps/valve/2009/ai_systems_of_l4d_mike_booth.pdf))

#### Enemy Design Patterns

- **Behavior variety:** Different enemies challenge different player mechanics — some counter melee, others counter ranged, forcing tactical adaptation
- **State-based platformer AI:** Simple FSMs (patrol → detect → chase → attack → return) work well for most platformer enemies
- **RPG combat:** Separate short-range/long-range, physical/magical attacker archetypes. Adding defend probability makes some enemies more challenging without increasing damage output
- **Performance:** Optimize collision detection and pathfinding with spatial data structures; minimize per-frame computation in Update loops

---

### 5. LLM/ML in Game AI

#### Current State of LLM-Powered NPCs (2025-2026)

**Major platforms:**
- **Inworld AI:** Leading AI character development platform with ~200ms response time (much faster than typical 1-2s cloud API latency). Deeper character modeling than general-purpose LLMs.
- **Convai:** Voice-based AI NPCs with unified speech-to-text → LLM → text-to-speech pipeline optimized for low latency.
- **NVIDIA ACE:** Hardware-accelerated AI NPCs with real-time voice dialogue, speech recognition, and facial animation. Embedded in titles from KRAFTON (PUBG voice-controlled AI teammate), Ubisoft, NetEase, Perfect World.

**Adoption scale:** 20% of new Steam games in 2025 use generative AI (7,818 games identified). 96% of game studios integrating AI/ML tools per 2025 Unity Gaming Report. In 2026, major studios are shipping games with voice-controlled NPC interaction — no longer just tech demos. ([Naavik analysis](https://naavik.co/digest/ai-npcs-the-future-of-game-characters/), [AI and Games](https://www.aiandgames.com/p/exploring-convais-llm-powered-npc), [ARM Developer Labs](https://arm-university.github.io/Arm-Developer-Labs/2025/08/28/NPC-LLM-Runtime.html))

#### Performance and Latency Reality

- Cloud APIs: 200-800ms latency from network round-trips
- Local deployment: Some systems report delays up to 20 seconds without optimization
- Inworld AI achieves ~200ms through purpose-built infrastructure
- **Critical insight:** "The biggest challenge isn't latency — LLMs have zero understanding of your game systems, don't know what functions exist in your codebase, or which game states are valid." The real bottleneck is building translation layers between LLM output and game state.

#### Hybrid Approaches (Scripted + LLM)

The emerging practical architecture uses **fine-tuned Small Language Models (SLMs)** constrained to narrow generation tasks rather than general-purpose LLMs. Benefits:
- Predictable success rates and latency
- Generation masked by pre-scripted sequences (brief dialogue, cutscenes)
- Even heavily quantized versions achieve acceptable performance

Key NPC behaviors (movement, planning, combat) still depend on traditional scripting. LLMs enhance language-based interactions only. The future is building robust translation layers between LLMs and traditional AI, not replacing one with the other. ([arxiv 2601.23206](https://arxiv.org/html/2601.23206), [Medium: Real Experiments](https://medium.com/@Spexso/integrating-llms-into-game-development-real-experiments-real-challenges-15518984783a))

#### Reinforcement Learning Results

**OpenAI Five (Dota 2):** Defeated world champions in 2019. Trained on ~180 years of gameplay using Proximal Policy Optimization across 256 GPUs and 128,000 CPU cores. Demonstrated RL can handle multi-agent real-time environments with imperfect information.

**AlphaStar (StarCraft II):** DeepMind's agent reached Grandmaster level (top 0.2% of human players) using deep RL, multi-agent learning, and imitation learning from human gameplay data. First defeated pro player MaNa 5-0 in December 2018.

**Practical takeaway:** Both systems proved agents can be trained without explicit hierarchical macro-actions to reach superhuman skill in games requiring thousands of actions before reaching a goal. However, compute requirements (hundreds of GPUs, years of simulated gameplay) make this impractical for most game studios. Primary practical application is automated playtesting and balancing rather than shipping RL agents as game AI. ([OpenAI Five paper](https://arxiv.org/abs/1912.06721), [AlphaStar Wikipedia](https://en.wikipedia.org/wiki/AlphaStar_(software)))

#### AI Market Growth

Global AI in gaming market projected to grow from $3.28B (2024) to $51B+ by 2033.

---

### 6. Reference Resources

#### Books

| Book | Author | Notes |
|------|--------|-------|
| *AI for Games* (3rd ed.) | Ian Millington | Comprehensive reference to most widely used game AI techniques. C++ source code library included. Considered "the real gem in the field." ([Amazon](https://www.amazon.com/AI-Games-Third-Ian-Millington/dp/1138483974)) |
| *Programming Game AI by Example* | Mat Buckland | Industrial-strength solutions to steering, goal-oriented behavior. Foundation robust enough for real games. Author of ai-junkie.com. ([Amazon](https://www.amazon.com/Programming-Example-Wordware-Developers-Library/dp/1556220782)) |
| *Game AI Pro* series (3 volumes) | Steve Rabin (ed.) | Collected wisdom of 54+ game AI professionals per volume. Covers behavior trees, utility theory, spatial representation, path planning, motion control, tactical reasoning. All chapters freely available at [gameaipro.com](http://www.gameaipro.com/). |
| *Game AI Uncovered* | Paul Roberts | Newer entry in the reference space. ([Routledge](https://www.routledge.com/Game-AI-Uncovered-Volume-One/Roberts/p/book/9781032343235)) |

#### Conferences and Online Resources

- **GDC AI Summit:** Annual two-day event at GDC with panels, lectures, and discussions from top AI programmers. GDC 2025 (March 17-21, San Francisco) featured 1,000+ speakers, 700+ sessions. Key 2024 talk: "From Text to Gameplay: Generative AI's Influence on Behavior Trees." Recorded sessions available at [GDC Vault](https://gdcvault.com/).
- **AI and Games** (Tommy Thompson): Newsletter and YouTube channel covering game AI research and industry practice. [aiandgames.com](https://www.aiandgames.com/)
- **Game Programming Patterns** (Robert Nystrom): Free online book with dedicated State pattern chapter applicable to game AI. [gameprogrammingpatterns.com](https://gameprogrammingpatterns.com/state.html)
- **Nature of Code** (Daniel Shiffman): Chapter on autonomous agents covering steering behaviors. [natureofcode.com](https://natureofcode.com/book/chapter-6-autonomous-agents/)

---

## Key Takeaways

1. **Decision architecture selection is the highest-leverage AI design choice.** FSMs for simple/few states, BTs for complex reactive behavior, GOAP for emergent tactical AI, Utility AI for personality-driven continuous decisions, HTN for structured multi-step plans. Hybrid approaches (FSM + BT, BT + Utility) are the industry norm for non-trivial games.

2. **Pathfinding is a solved-enough problem — the challenge is scaling it.** A* works for single agents, JPS for grid optimization (up to 1000x speedup), NavMesh for 3D environments, flow fields for hundreds+ units with common goals, HPA* for large maps. The real engineering is in combining these layers (HPA* for global, NavMesh for local, RVO for avoidance).

3. **LLM NPCs are real but narrow.** Adoption is accelerating (20% of 2025 Steam releases use generative AI), but LLMs only enhance dialogue/language — movement, planning, and combat still require traditional AI. The practical path is fine-tuned SLMs for constrained tasks, not general-purpose LLMs. Translation layers between LLM output and game state are the unsolved bottleneck.

4. **The AI Director pattern from Left 4 Dead remains the gold standard for dynamic difficulty.** Its Build Up → Peak → Relax pacing cycle, combined with per-player state monitoring and invisible parameter adjustment, is more sophisticated than simple rubber-banding and has influenced a decade of game design.

5. **Game AI Pro (3 volumes, free at gameaipro.com) is the single best practical resource.** 150+ chapters from working professionals covering every major technique. Ian Millington's *AI for Games* is the best single textbook.

---

## AI System Selection Guide

| Game Type | Recommended System | Confidence |
|-----------|-------------------|------------|
| Simple platformer enemies | FSM or HFSM | **High** — proven, minimal overhead, easy to tune |
| Complex action game enemies (melee combat, varied tactics) | Behavior Trees | **High** — modular, scalable, well-tooled in major engines |
| Tactical shooter AI (cover, flanking, suppression) | GOAP or BT + Utility hybrid | **High** — F.E.A.R. proved GOAP; modern games often use BT+Utility for similar results with less planning overhead |
| RTS unit AI (many units, common goals) | Flow fields + steering behaviors + FSM | **High** — flow fields for pathfinding, steering for local movement, FSM for unit state |
| RPG companion/party AI | HTN or Behavior Trees | **Medium** — HTN good for multi-step plan sequences; BTs good for reactive companions. Choice depends on how scripted vs. emergent you want behavior |
| Open-world NPC daily routines | Utility AI or HTN | **Medium** — Utility for natural-feeling prioritization among many possible activities; HTN for structured daily schedules |
| Boss AI with distinct phases | HFSM | **High** — phases map naturally to hierarchical states; simple, fast, debuggable |
| Dialogue/conversation NPCs | LLM (Inworld/Convai/SLM) + scripted fallbacks | **Medium** — technology is maturing fast but needs guardrails; hybrid with scripted critical-path dialogue recommended |
| Large-scale crowd/ambient NPCs | Flow-based simulation + steering behaviors | **High** — agent-based too expensive at scale; flow-based handles density well |
| Competitive multiplayer bots | Reinforcement learning (dev) → distilled BT/Utility (ship) | **Low** — RL produces superhuman play but requires massive compute for training; practical approach is training with RL then distilling learned policy into traditional AI for shipping |
| Dynamic difficulty management | AI Director pattern (pacing cycles + invisible parameter adjustment) | **High** — L4D model is proven; avoid visible rubber-banding |
